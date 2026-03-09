# HyperBEAM VPS — Complete Setup & Operations Guide

> Written after actually doing it: debugging HyperBEAM on a live VPS, hitting every error, and getting AO processes working end-to-end. Every section reflects something that actually happened.

---

## FOR AI AGENTS — Read This First

If you are an AI agent reading this guide, here are the exact mistakes you will make if you skip this section. These are not hypothetical — every one of these was hit during the actual session that produced this guide:

| Mistake | What actually happens | Correct |
|---------|----------------------|---------|
| Using `@permaweb/aoconnect` to spawn/message | `spawnWith()` silently ignores your signer, body is undefined/empty, HB rejects with 400 | Use `@permaweb/ao-core-libs` only |
| Signing with httpsig (default) | `dev_process_lib:process_id → process_not_verified` | Always `'signing-format': 'ans104'` + `'codec-device': 'ans104@1.0'` |
| Putting custom tags in a `Tags:` key in `aoCore.request` | Tags are ignored or request malformed | All tags are **top-level fields** in the request object |
| Sending dry-run Tags as `{ Action: 'X' }` object | Parse error or wrong field | dry-run Tags are **array**: `[{ name: 'Action', value: 'X' }]` |
| Calling `aoCore.request` before patching `globalThis.fetch` | ECONNRESET on first call | Fetch patch must come **first, before everything** |
| `POST /{id}/schedule` for loading Lua | 400 Bad Request | Use `POST /{id}/push` for Eval, `/{id}/schedule` for regular messages |
| Not waiting after spawn before sending Eval | Eval arrives before process is initialized, silently fails or 500 | Always `await new Promise(r => setTimeout(r, 3000))` |
| Not waiting after schedule before dry-run | genesis-wasm hasn't computed yet, returns stale state | Always wait ~3s between scheduling and reading |
| `msg.Data.myfield` in Lua | nil — msg.Data is always a string | `msg.Data` is a string; `json.decode(msg.Data).myfield` |
| `AOCore.init({ signer: wallet })` or `{ key: wallet }` | Body is undefined, request fails silently | Always `AOCore.init({ jwk: wallet, url: HB_URL })` |
| Restarting HyperBEAM with default pm2 kill timeout | `hb@hostname name in use` on restart, HB won't start | `kill_timeout: 20000` in ecosystem.config.cjs |
| Starting genesis-wasm via pm2 ecosystem config file | pm2 runs the .cjs file as a Node script, not a config | Start genesis-wasm directly: `pm2 start src/app.js --name genesis-wasm ...` |

---

## Table of Contents

0. [START HERE — New Project from Scratch](#0-start-here--new-project-from-scratch)
1. [What We Have Running](#1-what-we-have-running)
2. [How the Stack Works](#2-how-the-stack-works)
3. [VPS Setup — How HyperBEAM Was Configured](#3-vps-setup--how-hyperbeam-was-configured)
4. [genesis-wasm CU — Setup from Scratch](#4-genesis-wasm-cu--setup-from-scratch)
5. [pm2 Management — Critical Config](#5-pm2-management--critical-config)
6. [The ANS-104 Discovery — The Biggest Unlock](#6-the-ans-104-discovery--the-biggest-unlock)
7. [Full API Reference for Our Node](#7-full-api-reference-for-our-node)
8. [Client Code — The Exact Working Pattern](#8-client-code--the-exact-working-pattern)
9. [Every Error We Hit — Story + Fix](#9-every-error-we-hit--story--fix)
10. [Building AO Processes in Lua](#10-building-ao-processes-in-lua)
11. [Day-to-Day Operations](#11-day-to-day-operations)
12. [Verified Working Code — Ground Truth](#12-verified-working-code--ground-truth)

---

## 0. START HERE — New Project from Scratch

This is the complete guide for building a new AO app using your running HyperBEAM node.

### Prerequisites

- **Bun** installed on your Mac: `curl -fsSL https://bun.sh/install | bash`
- **An Arweave wallet** (`wallet.json`) — see below
- VPS is running (verify: `curl http://62.146.173.162:8734/~meta@1.0/info/address` returns a wallet address)

### Step 1 — Get a wallet

Your wallet is a JSON file with an RSA keypair. It is your identity — the `msg.From` in every Lua message is your wallet's Arweave address, verified by the ANS-104 signature.

**Option A: You have one** — copy your existing `wallet.json` into your project.

**Option B: Generate one:**

```typescript
// generate-wallet.ts
import Arweave from 'arweave'
import { writeFileSync } from 'fs'

const arweave = Arweave.init({})
const key = await arweave.wallets.generate()
writeFileSync('./wallet.json', JSON.stringify(key))
console.log('Address:', await arweave.wallets.jwkToAddress(key))
```

```bash
bun add arweave
bun run generate-wallet.ts
```

> **Your wallet does NOT need AR tokens to use your own VPS node.** Tokens are only needed for posting to the public Arweave network. For your own node, any wallet works.

> **Never commit wallet.json to git.** It is your private key.

### Step 2 — Create a project

```bash
mkdir my-ao-app && cd my-ao-app
bun init -y
bun add @permaweb/ao-core-libs
# copy wallet.json into this folder
```

### Step 3 — Verify your node

```bash
curl http://62.146.173.162:8734/~meta@1.0/info/address
# → should print: 47uWq8DY2wpqnGGsMSZCZP_76X6trDpVw6-0YbF8ErY
```

If it hangs: SSH into VPS, run `pm2 status`, restart if needed.

### Step 4 — Write your Lua contract (`contract.lua`)

```lua
local json = require('json')
Store = Store or {}  -- "X = X or {}" pattern keeps state across Eval reloads

Handlers.add('Set',
  Handlers.utils.hasMatchingTag('Action', 'Set'),
  function(msg)
    local d = json.decode(msg.Data)  -- msg.Data is ALWAYS a string, decode it
    Store[d.key] = d.value
    msg.reply({ Data = 'ok' })
  end
)

Handlers.add('Get',
  Handlers.utils.hasMatchingTag('Action', 'Get'),
  function(msg)
    local key = msg.Data  -- msg.Data is what you put in data: field of the request
    msg.reply({ Data = Store[key] or 'not found' })
  end
)
```

### Step 5 — Write `spawn.ts` (run once to deploy)

```typescript
import AOCore from '@permaweb/ao-core-libs'
import { readFileSync, writeFileSync } from 'fs'

// ─── CRITICAL: Patch fetch BEFORE anything else ───────────────────────────
// HyperBEAM closes connections after each response.
// Bun reuses keep-alive connections → ECONNRESET on every request.
// Fix: force Connection: close on every request.
const _fetch = globalThis.fetch
globalThis.fetch = (url, opts = {}) => {
  const h = new Headers(opts.headers || {})
  h.set('connection', 'close')
  return _fetch(url, { ...opts, headers: h })
}
// ─────────────────────────────────────────────────────────────────────────

const HB_URL = 'http://62.146.173.162:8734'
const wallet = JSON.parse(readFileSync('./wallet.json', 'utf-8'))
const lua = readFileSync('./contract.lua', 'utf-8')

// Fetch the scheduler address from our node (it's the node's wallet address)
const scheduler = (await (await fetch(`${HB_URL}/~meta@1.0/info/address`)).text()).trim()
console.log('Scheduler:', scheduler)

// jwk: is the correct option — not signer:, not key:
const aoCore = AOCore.init({ jwk: wallet, url: HB_URL })

// Spawn — always ANS-104, never httpsig
const spawnRes = await aoCore.request({
  method: 'POST',
  path: '/push',
  device: 'process@1.0',
  'signing-format': 'ans104',   // ← required
  'codec-device': 'ans104@1.0', // ← required
  Authority: scheduler,
  Scheduler: scheduler,
  Module: 'ISShJH1ij-hPPt9St5UFFr_8Ys3Kj5cyg7zrMGt7H9s',  // AOS WASM module on Arweave
  data: '1984',   // arbitrary seed — content doesn't matter
  Name: 'MyApp',
  'Data-Protocol': 'ao',   // required boilerplate
  Variant: 'ao.N.1',       // required boilerplate
  Type: 'Process'
})

if (!spawnRes.ok) throw new Error(`Spawn failed: ${spawnRes.status} — check ANS-104 tags`)
const processId = spawnRes.headers.get('process')
if (!processId) throw new Error('No process header — signing format is likely wrong')
console.log('Process ID:', processId)

// WAIT before Eval — process takes ~3s to initialize inside HyperBEAM
await new Promise(r => setTimeout(r, 3000))

// Load Lua — use /push (not /schedule) for Eval
const evalRes = await aoCore.request({
  method: 'POST',
  path: `/${processId}/push`,   // ← /push for Eval, NOT /schedule
  'signing-format': 'ans104',
  'codec-device': 'ans104@1.0',
  Action: 'Eval',
  data: lua,
  'Data-Protocol': 'ao',
  Type: 'Message',
  Variant: 'ao.N.1'
})

if (!evalRes.ok) console.warn('Eval warning:', evalRes.status)
else console.log('Lua loaded, slot:', evalRes.headers.get('slot'))

writeFileSync('./process-id.txt', processId)
console.log('Done. Run your action scripts now.')
```

### Step 6 — Write `send.ts` (send messages + read results)

**The two tag formats — this is the most confusing thing:**

- In `aoCore.request` (write): tags are **top-level fields** in the JS object
- In `dry-run fetch` (read): tags are an **array of `{name, value}` objects**

They look completely different. Do not mix them.

```typescript
import AOCore from '@permaweb/ao-core-libs'
import { readFileSync } from 'fs'

const _fetch = globalThis.fetch
globalThis.fetch = (url, opts = {}) => {
  const h = new Headers(opts.headers || {})
  h.set('connection', 'close')
  return _fetch(url, { ...opts, headers: h })
}

const HB_URL = 'http://62.146.173.162:8734'
const CU_URL = 'http://62.146.173.162:6363'
const wallet = JSON.parse(readFileSync('./wallet.json', 'utf-8'))
const processId = readFileSync('./process-id.txt', 'utf-8').trim()

const aoCore = AOCore.init({ jwk: wallet, url: HB_URL })

// ── WRITE: schedule a message ─────────────────────────────────────────────
// Tags are top-level fields. No "Tags" key. "data" (lowercase) = msg.Data in Lua.
await aoCore.request({
  method: 'POST',
  path: `/${processId}/schedule`,  // ← /schedule for messages (not /push)
  'signing-format': 'ans104',
  'codec-device': 'ans104@1.0',
  Action: 'Set',          // ← top-level field → msg.Tags.Action in Lua
  Target: processId,      // ← top-level field → msg.Tags.Target in Lua
  'Data-Protocol': 'ao',
  Type: 'Message',
  Variant: 'ao.N.1',
  data: JSON.stringify({ key: 'hello', value: 'world' })  // → msg.Data in Lua (string)
})

// WAIT — HyperBEAM stores the message async, genesis-wasm computes async
// If you dry-run immediately, you get the state BEFORE this message was processed
await new Promise(r => setTimeout(r, 3000))

// ── READ: dry-run via genesis-wasm ────────────────────────────────────────
// Tags are [{name, value}] array format — completely different from aoCore.request
const res = await fetch(`${CU_URL}/dry-run?process-id=${processId}`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    Id: 'dryrun',
    Owner: 'dryrun',
    Tags: [{ name: 'Action', value: 'Get' }],  // ← array of {name, value} objects
    Data: 'hello',   // ← this becomes msg.Data in Lua for this dry-run
    Timestamp: Date.now()
  })
})

const { Messages } = await res.json()
console.log('Result:', Messages[0]?.Data)
```

### Step 7 — Run it

```bash
bun run spawn.ts    # deploys contract once, saves process-id.txt
bun run send.ts     # sends message + reads result
```

---

## 1. What We Have Running

**VPS:** `62.146.173.162`

| Service | Port | pm2 name | Description |
|---------|------|----------|-------------|
| HyperBEAM | 8734 | `hyperbeam` | Erlang/OTP AO-Core node |
| genesis-wasm | 6363 | `genesis-wasm` | Node.js Compute Unit |

**Live AO Processes:**
- Name registry (test): `C4b5dSGRce7yYqUQcJiV8SCAAHfjMtaOuCiF7Loe6JU`
- Device registry: `XOERDY27j6KR8Yn7MooEHamFrL-ojm8ujsLvCtulGYI`

---

## 2. How the Stack Works

```
Your Mac (TypeScript / Bun)
       │
       │  POST /push              → spawn a new AO process
       │  POST /{id}/push         → load Lua into process (Eval)
       │  POST /{id}/schedule     → send a message to a running process
       ▼
 HyperBEAM :8734  (Erlang/OTP)
       │  - Receives ANS-104 signed bundles
       │  - Schedules messages onto the process queue
       │  - Stores everything on Arweave (permanent)
       │  - Delegates compute to genesis-wasm
       ▼
 genesis-wasm :6363  (Node.js)
       │  - Executes the Lua contract against the message queue
       │  - Maintains a local DB cache of computed state
       │  - Answers dry-run queries (read-only, no wallet)
       ▼
       │  POST /dry-run?process-id=...   → read current state
       ▼
  Your Mac reads the result
```

**Key insight:** HyperBEAM is the scheduler and storage layer. genesis-wasm is the execution layer. They are two separate processes that must both be running. If genesis-wasm is down, HyperBEAM will still accept messages but compute will fail.

---

## 3. VPS Setup — How HyperBEAM Was Configured

> **Scope:** This guide covers operating and using HyperBEAM, not building it from source. HyperBEAM was already compiled on the VPS before this guide was written. What this section covers is the configuration we applied to make it run correctly with pm2.

### What was there before we fixed it

HyperBEAM had been started manually with `nohup` at some point, which left an orphaned `beam.smp` process running (pid 935072). This process held the Erlang node name (`hb@vmi2900041`). When pm2 tried to start HyperBEAM, Erlang immediately panicked because the node name was already taken.

### The `run.sh` startup script

HyperBEAM starts via `/root/HyperBEAM/run.sh`. This script sets the port (8734) and other config before launching beam.smp. The port 8734 is not the HyperBEAM default (which is 10000) — it was configured this way on this VPS. Do not assume port 10000 works.

### The node's wallet

`/root/HyperBEAM/wallet.json` is the VPS node's own Arweave wallet. This is the **scheduler identity** — it is what `GET /~meta@1.0/info/address` returns. When you spawn a process, you pass this address as both `Authority` and `Scheduler`. This tells the AO process "my scheduler is this node."

Your local `wallet.json` is different — it's YOUR identity as the user/developer sending messages.

### Port note

Our VPS runs HyperBEAM on **port 8734**. The default port in a fresh HyperBEAM install is 10000. Always check what port your `run.sh` actually uses. Never assume 10000.

---

## 4. genesis-wasm CU — Setup from Scratch

We set up genesis-wasm ourselves during this session. Here is the exact process:

### Build (one time)

```bash
ssh root@62.146.173.162
cd /root/HyperBEAM

# This clones genesis-wasm from the permaweb/ao repo (feat/hb-unit branch)
# and puts it in _build/genesis_wasm/genesis-wasm-server/
make setup-genesis-wasm

cd _build/genesis_wasm/genesis-wasm-server
npm install
```

### Environment

genesis-wasm reads its config from environment variables. It also reads a `.env` file via `dotenv` (the `-r dotenv/config` node arg). The required vars are:

```
UNIT_MODE=hbu           ← HyperBEAM Unit mode (talks to HB instead of standalone)
HB_URL=http://localhost:8734    ← points back to HyperBEAM
PORT=6363               ← what port genesis-wasm listens on
DB_URL=/root/HyperBEAM/cache-mainnet/genesis-wasm   ← local state database
WALLET_FILE=/root/HyperBEAM/wallet.json             ← the NODE's wallet (not yours)
```

### Starting with pm2

**Do NOT use an ecosystem config file for genesis-wasm.** When you do `pm2 start ecosystem.config.cjs`, pm2 checks the filename extension. If it doesn't recognize it as an ecosystem config (or if pm2 is confused), it runs the file as a Node.js script directly — which crashes because the file is a module.exports object, not a runnable script.

Start genesis-wasm directly:

```bash
pm2 start /root/HyperBEAM/_build/genesis_wasm/genesis-wasm-server/src/app.js \
  --name genesis-wasm \
  --node-args='--experimental-wasm-memory64 -r dotenv/config' \
  --cwd /root/HyperBEAM/_build/genesis_wasm/genesis-wasm-server \
  --env UNIT_MODE=hbu \
  --env HB_URL=http://localhost:8734 \
  --env PORT=6363 \
  --env DB_URL=/root/HyperBEAM/cache-mainnet/genesis-wasm \
  --env WALLET_FILE=/root/HyperBEAM/wallet.json
```

---

## 5. pm2 Management — Critical Config

### HyperBEAM ecosystem config

File: `/root/HyperBEAM/ecosystem.config.cjs`

```javascript
module.exports = {
  apps: [{
    name: 'hyperbeam',
    script: '/root/HyperBEAM/run.sh',
    cwd: '/root/HyperBEAM',
    interpreter: 'bash',
    kill_timeout: 20000,   // ← THE CRITICAL ONE (see explanation below)
    restart_delay: 8000,
    max_restarts: 5,
    min_uptime: 5000,
    out_file: '/root/HyperBEAM/logs/out.log',
    error_file: '/root/HyperBEAM/logs/err.log'
  }]
}
```

**Why `kill_timeout: 20000` is non-negotiable:**

Erlang registers a node name (`hb@hostname`) in the OS EPMD (Erlang Port Mapper Daemon). When pm2 kills HyperBEAM with its default 1.6 second timeout, beam.smp dies but EPMD still holds the name registration for several seconds. pm2 immediately restarts HyperBEAM, beam.smp tries to register the same name, and EPMD says "already in use" → crash loop.

With `kill_timeout: 20000`, pm2 waits 20 seconds before force-killing, giving Erlang time to shut down cleanly and release the name.

### Commands

```bash
ssh root@62.146.173.162

pm2 status                      # check both services
pm2 logs hyperbeam --lines 50   # HB logs
pm2 logs genesis-wasm --lines 50

pm2 restart hyperbeam           # restart HB (takes ~15s to boot)
pm2 restart genesis-wasm

pm2 save       # save process list to disk
pm2 startup    # generate and run the command to make pm2 start on VPS reboot
               # (run the command it prints, then run pm2 save again)
```

### After VPS reboot

If you ran `pm2 startup` and `pm2 save`, both services restore automatically. Verify with:

```bash
curl http://62.146.173.162:8734/~meta@1.0/info/address
curl http://62.146.173.162:6363/
```

If they're not up, SSH in and start manually:

```bash
pm2 start /root/HyperBEAM/ecosystem.config.cjs
pm2 start /root/HyperBEAM/_build/genesis_wasm/genesis-wasm-server/src/app.js \
  --name genesis-wasm \
  --node-args='--experimental-wasm-memory64 -r dotenv/config' \
  --cwd /root/HyperBEAM/_build/genesis_wasm/genesis-wasm-server \
  --env UNIT_MODE=hbu --env HB_URL=http://localhost:8734 \
  --env PORT=6363 \
  --env DB_URL=/root/HyperBEAM/cache-mainnet/genesis-wasm \
  --env WALLET_FILE=/root/HyperBEAM/wallet.json
pm2 save
```

---

## 6. The ANS-104 Discovery — The Biggest Unlock

This took the longest to figure out and unlocks everything. Understanding it means you will never hit the `process_not_verified` wall.

### What we tried first (and why it failed)

We started with `@permaweb/aoconnect` because it's the "official" AO client library. We called `connect()` then `spawn()`. The errors we got:

- `unsupported_tx_format` — body was empty because `spawnWith()` ignores `args.signer`
- `process_not_verified` — HyperBEAM received the request but couldn't verify the bundle

We then switched to `@permaweb/ao-core-libs` and called `aoCore.request()` directly, but still got `process_not_verified`. The request was reaching HyperBEAM but being rejected.

### The realization

HyperBEAM's process device (`dev_process`) validates incoming messages as **ANS-104 bundles**. ANS-104 is the Arweave data bundle format — it has a specific binary serialization with its own signature scheme.

HyperBEAM also supports **httpsig** (HTTP Signatures, RFC 9421) for other request types. `ao-core-libs` defaults to httpsig. When you send a process spawn or message using httpsig, HyperBEAM's `dev_codec_ans104` tries to deserialize it as an ANS-104 bundle, fails, and returns `process_not_verified`.

### Where we found the proof

In `HyperBEAM/src/hb_examples.erl`:

```erlang
hb_message:commit(Message, #{
  <<"commitment-device">> => <<"ans104@1.0">>,
  <<"codec-device">>      => <<"ans104@1.0">>
}, Wallet)
```

Every internal example in the HyperBEAM source that deals with processes uses `ans104@1.0`. That was the confirmation.

### The fix

Add these two fields to every `aoCore.request` call that involves a process:

```typescript
'signing-format': 'ans104',
'codec-device': 'ans104@1.0',
```

After adding these, the very next spawn attempt worked immediately.

---

## 7. Full API Reference for Our Node

### Check node / get scheduler address

```
GET http://62.146.173.162:8734/~meta@1.0/info/address
→ plain text: the node's scheduler wallet address
```

The scheduler address is the VPS node's own wallet address. You need it for `Authority` and `Scheduler` when spawning.

### Spawn an AO Process

```
POST http://62.146.173.162:8734/push
```

Tags (all top-level in `aoCore.request`):

```
device:         process@1.0
signing-format: ans104
codec-device:   ans104@1.0
Authority:      <scheduler address>
Scheduler:      <scheduler address>
Module:         ISShJH1ij-hPPt9St5UFFr_8Ys3Kj5cyg7zrMGt7H9s
Name:           <your process name>
Data-Protocol:  ao
Variant:        ao.N.1
Type:           Process
data:           1984   ← arbitrary, doesn't matter
```

Response header: `process` = new process ID.

If `process` header is missing: your ANS-104 signing is wrong.

### Load Lua (Eval) — called once after spawn

```
POST http://62.146.173.162:8734/{processId}/push
```

```
signing-format: ans104
codec-device:   ans104@1.0
Action:         Eval
Data-Protocol:  ao
Type:           Message
Variant:        ao.N.1
data:           <full Lua source code as string>
```

Response header: `slot` = slot number.

### Send a Message

```
POST http://62.146.173.162:8734/{processId}/schedule
```

```
signing-format: ans104
codec-device:   ans104@1.0
Action:         <your handler name>
Target:         <processId>
Data-Protocol:  ao
Type:           Message
Variant:        ao.N.1
data:           <message body — string, use JSON.stringify if complex>
```

Response header: `slot` = slot number.

### Read Results (no wallet, free)

```
POST http://62.146.173.162:6363/dry-run?process-id={processId}
Content-Type: application/json
```

```json
{
  "Id": "dryrun",
  "Owner": "dryrun",
  "Tags": [
    { "name": "Action", "value": "YourAction" }
  ],
  "Data": "optional body string",
  "Timestamp": 1234567890
}
```

Note: `Tags` here is an array of `{name, value}` objects — completely different from the `aoCore.request` tag format.

Response: `{ Messages: [{ Data: "..." }] }`

---

## 8. Client Code — The Exact Working Pattern

### What library to use

**Use `@permaweb/ao-core-libs`**, not `@permaweb/aoconnect`.

Why not aoconnect: `spawnWith()` reads the signer only from the `deps.aoCore` passed to `connect()`. If you pass a signer separately via `args.signer`, it is silently ignored. When there's no signer in `connect()`, the request body is undefined. The request reaches HyperBEAM with an empty body → 400 error. This bug cost us significant debugging time.

### Install

```bash
bun add @permaweb/ao-core-libs
```

### The full working template

```typescript
import AOCore from '@permaweb/ao-core-libs'
import { readFileSync } from 'fs'

// ── Step 1: Patch fetch FIRST — before any other code ────────────────────
const _fetch = globalThis.fetch
globalThis.fetch = (url, opts = {}) => {
  const h = new Headers(opts.headers || {})
  h.set('connection', 'close')  // prevents Bun ECONNRESET with HyperBEAM
  return _fetch(url, { ...opts, headers: h })
}

// ── Step 2: Load wallet and init ──────────────────────────────────────────
const wallet = JSON.parse(readFileSync('./wallet.json', 'utf-8'))
const aoCore = AOCore.init({ jwk: wallet, url: 'http://62.146.173.162:8734' })
//                          ^^^
//                          jwk: is the correct option — not signer:, not key:

// ── Step 3: Get scheduler address (needed for spawn) ─────────────────────
const scheduler = (await (await fetch('http://62.146.173.162:8734/~meta@1.0/info/address')).text()).trim()

// ── Step 4: Spawn ─────────────────────────────────────────────────────────
const spawnRes = await aoCore.request({
  method: 'POST',
  path: '/push',
  device: 'process@1.0',
  'signing-format': 'ans104',   // required
  'codec-device': 'ans104@1.0', // required
  Authority: scheduler,
  Scheduler: scheduler,
  Module: 'ISShJH1ij-hPPt9St5UFFr_8Ys3Kj5cyg7zrMGt7H9s',
  data: '1984',
  Name: 'MyProcess',
  'Data-Protocol': 'ao',
  Variant: 'ao.N.1',
  Type: 'Process'
})
const processId = spawnRes.headers.get('process')  // null = signing format wrong

await new Promise(r => setTimeout(r, 3000))  // wait for init

// ── Step 5: Eval (load Lua) ───────────────────────────────────────────────
await aoCore.request({
  method: 'POST',
  path: `/${processId}/push`,   // /push for Eval
  'signing-format': 'ans104',
  'codec-device': 'ans104@1.0',
  Action: 'Eval',
  data: readFileSync('./contract.lua', 'utf-8'),
  'Data-Protocol': 'ao',
  Type: 'Message',
  Variant: 'ao.N.1'
})

await new Promise(r => setTimeout(r, 3000))  // wait for Eval to be processed

// ── Step 6: Send a message ────────────────────────────────────────────────
await aoCore.request({
  method: 'POST',
  path: `/${processId}/schedule`,  // /schedule for messages
  'signing-format': 'ans104',
  'codec-device': 'ans104@1.0',
  Action: 'MyAction',    // top-level field → msg.Tags.Action in Lua
  Target: processId,
  'Data-Protocol': 'ao',
  Type: 'Message',
  Variant: 'ao.N.1',
  data: JSON.stringify({ anything: 'here' })  // → msg.Data in Lua (always string)
})

await new Promise(r => setTimeout(r, 3000))  // wait for compute

// ── Step 7: Read ──────────────────────────────────────────────────────────
const res = await fetch(`http://62.146.173.162:6363/dry-run?process-id=${processId}`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    Id: 'dryrun', Owner: 'dryrun',
    Tags: [{ name: 'Action', value: 'MyAction' }],  // array format
    Data: '',
    Timestamp: Date.now()
  })
})
const { Messages } = await res.json()
console.log(Messages[0]?.Data)
```

---

## 9. Every Error We Hit — Story + Fix

These are in the order we hit them, so you understand the context.

### Error 1: `hb@vmi2900041 name in use` (pm2 restart crashes)

**What we were doing:** Trying to restart HyperBEAM via pm2 to apply config changes.

**What happened:** pm2 killed beam.smp, immediately restarted it, but there was also an orphaned beam.smp from a previous `nohup` session still running and holding the Erlang node name. Even without the orphan, pm2's default kill timeout (1.6s) was too short — Erlang registers its node name via EPMD and EPMD holds it for a few seconds after beam dies.

**Fix:**
```bash
# Kill orphaned beam processes
ps aux | grep beam.smp
kill -9 <pids>

# Add to ecosystem.config.cjs permanently:
kill_timeout: 20000   # give beam 20s to die cleanly
restart_delay: 8000   # then wait 8s before restarting
```

---

### Error 2: `unsupported_tx_format` (spawn with aoconnect)

**What we were doing:** Using `@permaweb/aoconnect`'s `spawn()` function.

**What happened:** The function built a request but the body was empty — `spawnWith()` only reads the signer from `deps.aoCore` (the `connect()` call). We had passed a signer separately via `args.signer` which it silently ignores. Empty body → HyperBEAM tried to deserialize it as ANS-104 → `unsupported_tx_format`.

**Fix:** Abandon aoconnect. Use `@permaweb/ao-core-libs` directly.

---

### Error 3: `dev_process_lib:process_id → process_not_verified` (ao-core-libs, wrong signing)

**What we were doing:** Using `ao-core-libs` directly, but without ANS-104 tags.

**What happened:** ao-core-libs defaults to httpsig signing. HyperBEAM's process device requires ANS-104. It tried to deserialize the httpsig request as an ANS-104 bundle, couldn't verify the process identity, returned `process_not_verified`.

**Fix:** Add `'signing-format': 'ans104'` and `'codec-device': 'ans104@1.0'` to every request. Found the proof in `src/hb_examples.erl`.

---

### Error 4: `ECONNRESET` from Bun fetch

**What we were doing:** Calling `fetch()` in Bun to talk to HyperBEAM.

**What happened:** HyperBEAM closes the TCP connection after each HTTP response (no keep-alive). Bun's fetch implementation tries to reuse connections for performance. It reused a closed connection → `ECONNRESET`.

**Fix:** Patch `globalThis.fetch` to add `Connection: close` header before the first fetch call:

```typescript
const _fetch = globalThis.fetch
globalThis.fetch = (url, opts = {}) => {
  const h = new Headers(opts.headers || {})
  h.set('connection', 'close')
  return _fetch(url, { ...opts, headers: h })
}
```

Must be done **before** any fetch or `aoCore.request` call.

---

### Error 5: `{failed_connect, localhost:6363}` in HyperBEAM logs

**What we were doing:** Spawning a process and sending messages — they appeared to succeed (got slot numbers back), but when we tried to dry-run, there were no results.

**What happened:** HyperBEAM was scheduling messages fine but when it tried to hand off compute to genesis-wasm, genesis-wasm wasn't running. The compute silently failed.

**Fix:** genesis-wasm wasn't set up yet. Ran `make setup-genesis-wasm`, `npm install`, then started with pm2.

---

### Error 6: `POST /{processId}/push → 400` for messages

**What we were doing:** Trying to send a regular action message (like `Action: 'Register'`) using the same path as Eval (`/{id}/push`).

**What happened:** `/push` is the spawn/Eval endpoint. It expects a specific message structure. Regular scheduled messages go to `/{id}/schedule`.

**Fix:**
- Eval (load Lua): `POST /{id}/push`
- All other messages: `POST /{id}/schedule`

---

### Error 7: pm2 running ecosystem config as a script

**What we were doing:** Trying to start genesis-wasm via `pm2 start ecosystem.genesis.cjs`.

**What happened:** pm2 ran the `.cjs` file as a Node.js script instead of reading it as an ecosystem config. The file exports an object, it's not executable — Node crashed immediately.

**Fix:** Start genesis-wasm directly with `pm2 start src/app.js --name genesis-wasm --node-args='...'`.

---

### Error 8: Public HyperBEAM nodes all down

**What we were doing:** Initially trying to use public AO network nodes (tee-6.forward.computer, etc.) instead of our own VPS.

**What happened:** All public nodes were unreachable. The AO network infrastructure was not reliable at the time.

**Fix:** Use our own VPS node exclusively. This is actually better — we control it, no dependency on third-party uptime.

---

## 10. Building AO Processes in Lua

### The `msg` object — complete reference

```
msg.From          — sender's Arweave wallet address (verified by ANS-104 signature)
msg.Data          — message body (ALWAYS a plain string, even if you sent JSON)
msg.Timestamp     — Unix milliseconds when message was scheduled
msg.Id            — message ID
msg.Tags          — table of all tags

msg.Tags.Action   — the Action tag
msg.Tags.Target   — the Target tag
msg.Tags.Foo      — any top-level field from aoCore.request becomes msg.Tags.Foo
```

**Critical rules:**
- `msg.Data` is always a string. Use `json.decode(msg.Data)` to parse JSON.
- `msg.From` is the wallet that signed the ANS-104 bundle. You can trust it for ownership.
- The `data:` field in `aoCore.request` (lowercase) becomes `msg.Data` (uppercase) in Lua.

### Contract skeleton

```lua
local json = require('json')

-- Use "X = X or {}" so state survives if you re-Eval the contract
Devices = Devices or {}

Handlers.add(
  'HandlerName',                                             -- internal name
  Handlers.utils.hasMatchingTag('Action', 'HandlerName'),   -- matcher
  function(msg)
    -- Parse JSON body
    local ok, data = pcall(json.decode, msg.Data)
    if not ok then
      msg.reply({ Data = 'Error: invalid JSON' })
      return
    end

    -- Ownership check (msg.From is tamper-proof)
    if existing.wallet ~= msg.From then
      msg.reply({ Data = 'Error: not the owner' })
      return
    end

    -- Store state
    Devices[data.id] = { wallet = msg.From, value = data.value }

    -- Reply with JSON
    msg.reply({ Data = json.encode({ status = 'ok' }) })
  end
)
```

### Timing — why you always wait

When you call `POST /{id}/schedule`, HyperBEAM returns a slot number immediately — this is just an acknowledgment that the message was received and queued. The actual compute (genesis-wasm running your Lua) happens asynchronously. If you immediately dry-run after scheduling, genesis-wasm returns the state from before your message. The 3-second wait lets genesis-wasm catch up.

---

## 11. Day-to-Day Operations

### Health check (from your Mac)

```bash
curl http://62.146.173.162:8734/~meta@1.0/info/address
# → 47uWq8DY2wpqnGGsMSZCZP_76X6trDpVw6-0YbF8ErY

curl http://62.146.173.162:6363/
# → genesis-wasm response
```

### Deploy a new AO process

```bash
cd your-project
bun run spawn.ts   # spawns + loads Lua, saves process-id.txt
```

### Send a message

```bash
bun run your-action.ts
```

### Read state

```bash
bun run list.ts    # dry-run, no wallet needed, instant, free
```

### Restart cleanly after issues

```bash
ssh root@62.146.173.162

# Restart genesis-wasm first (stateless, fast)
pm2 restart genesis-wasm

# Then HyperBEAM (takes 10-15s to boot)
pm2 restart hyperbeam
```

### HyperBEAM won't start (node name conflict)

```bash
ps aux | grep beam.smp
kill -9 <all beam.smp pids>
sleep 10
pm2 start /root/HyperBEAM/ecosystem.config.cjs
```

---

## 12. Verified Working Code — Ground Truth

When in doubt about any pattern, these files have been run against the actual VPS and confirmed working. Copy from them.

```
/Volumes/rythmn103/code/ao merge/device-registry/spawn.ts     ← spawn + Eval
/Volumes/rythmn103/code/ao merge/device-registry/register.ts  ← schedule + dry-run read
/Volumes/rythmn103/code/ao merge/device-registry/list.ts      ← dry-run list
/Volumes/rythmn103/code/ao merge/device-registry/get.ts       ← dry-run single item
/Volumes/rythmn103/code/ao merge/device-registry/contract.lua ← Lua with JSON, ownership, multiple handlers
```

### The two tag formats — side by side (do not mix these)

```typescript
// ── aoCore.request (WRITE) ────────────────────────────────────────────────
// Tags = top-level fields in the JS object. No nested "Tags" key.
await aoCore.request({
  method: 'POST',
  path: `/${processId}/schedule`,
  'signing-format': 'ans104',
  'codec-device': 'ans104@1.0',
  Action: 'Register',          // → msg.Tags.Action in Lua
  Target: processId,           // → msg.Tags.Target in Lua
  CustomField: 'somevalue',    // → msg.Tags.CustomField in Lua
  'Data-Protocol': 'ao',
  Type: 'Message',
  Variant: 'ao.N.1',
  data: 'body string'          // → msg.Data in Lua (always string)
})

// ── dry-run fetch (READ) ─────────────────────────────────────────────────
// Tags = array of {name, value} objects. Completely different format.
await fetch(`http://62.146.173.162:6363/dry-run?process-id=${processId}`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    Id: 'dryrun',
    Owner: 'dryrun',
    Tags: [
      { name: 'Action', value: 'Register' },   // {name, value} objects
      { name: 'CustomField', value: 'x' }
    ],
    Data: 'body string',       // → msg.Data in Lua for this dry-run
    Timestamp: Date.now()
  })
})
```

---

## 13. Building a Full-Stack App with a Frontend

This section covers how to build a real web app with a UI that reads and writes data on HyperBEAM — the exact pattern used in the device-registry project.

### Recommended Stack

| Layer | Tool | Why |
|-------|------|-----|
| Frontend | Vite + React + TypeScript | Fast dev server, component model, types |
| Backend | Bun | Same runtime as scripts, fast, handles ANS-104 signing |
| Styling | Tailwind or plain CSS | Up to you |
| Language | TypeScript throughout | Consistent |

This is a recommendation, not a requirement. The key constraint is: **signing must happen server-side (Bun)**. The frontend framework is flexible.

### Why the Frontend Can't Talk to HyperBEAM Directly

HyperBEAM requires **ANS-104 signed messages** for all writes. ANS-104 signing requires your Arweave private key (wallet.json). You cannot safely expose a private key in browser code — it would be visible to anyone. Therefore:

- **Reads** (dry-run) → can be done directly from the browser, no key needed
- **Writes** (schedule a message) → must go through your Bun backend which holds the key

### The Architecture

```
User's Browser (React)
       │
       │  fetch('/api/register', { name, phone })   ← plain HTTP, no signing
       ▼
Bun Backend (your server, e.g. port 3002)
       │  - holds wallet.json on disk
       │  - does ANS-104 signing
       │  - talks to HyperBEAM
       │
       ├──→  POST /{processId}/schedule  →  HyperBEAM :8734  (write)
       └──→  POST /dry-run               →  genesis-wasm :6363  (read)
```

The React frontend never knows about wallets, ANS-104, or HyperBEAM directly. It just calls your Bun server like any normal REST API.

### Wallets — Who Has One and Why

There are two different wallets involved:

**1. The node wallet** (on the VPS)
- Located at `/root/HyperBEAM/wallet.json` on the VPS
- This is the HyperBEAM node's identity — the scheduler address
- You reference it when spawning (`Authority`, `Scheduler` tags) but you never use it to sign your messages

**2. Your app wallet** (on your Mac, in your project)
- Located at `device-registry/wallet.json`
- This is YOUR identity as the app developer / deployer
- Used to sign every `aoCore.request` call
- The `msg.From` in Lua will be this wallet's Arweave address

**3. Per-user wallets** (generated at runtime, optional)
- If your app has multiple users who each need their own identity on HB, generate a wallet per user
- Store it in browser `localStorage` (as the JWK JSON string) — never send it to your server
- When the user takes an action, they send their JWK to the Bun server with the request, the server signs with it, sends to HB
- `msg.From` in Lua will be that user's address — this is how you do ownership / access control

> **This is the pattern we use in device-registry**: each user gets a generated wallet, stored in their browser. When they claim a device, their wallet address becomes the device owner in the Lua contract, verified by the ANS-104 signature.

### Generating a Wallet

**On the server (one-time, for your deployer wallet):**

```typescript
import Arweave from 'arweave'
import { writeFileSync } from 'fs'

const arweave = Arweave.init({})
const jwk = await arweave.wallets.generate()
writeFileSync('./wallet.json', JSON.stringify(jwk))
const address = await arweave.wallets.jwkToAddress(jwk)
console.log('Address:', address)
```

```bash
bun add arweave
bun run generate-wallet.ts
```

**In the browser (per-user, at signup/login):**

```typescript
import Arweave from 'arweave'

const arweave = Arweave.init({ host: 'arweave.net', port: 443, protocol: 'https' })
const jwk = await arweave.wallets.generate()
const address = await arweave.wallets.jwkToAddress(jwk)

// Store in localStorage — this is the user's persistent identity
localStorage.setItem('wallet', JSON.stringify(jwk))
localStorage.setItem('address', address)
```

> Wallets do NOT need AR tokens to work with your own HyperBEAM node. They are just RSA keypairs used for signing. AR tokens are only needed to post to Arweave mainnet.

### Project Structure

```
my-app/
├── frontend/          ← Vite + React + TS
│   ├── src/
│   │   └── App.tsx
│   ├── index.html
│   └── package.json   (bun add react react-dom @types/react vite @vitejs/plugin-react)
│
├── server.ts          ← Bun backend (single file is fine for small apps)
├── wallet.json        ← deployer wallet (gitignore this)
├── process-id.txt     ← written by spawn.ts
├── contract.lua       ← your Lua handlers
└── spawn.ts           ← run once to deploy
```

### Setting Up the Frontend

```bash
# Create Vite project
bun create vite frontend -- --template react-ts
cd frontend && bun install
```

```typescript
// frontend/src/App.tsx — calls your Bun backend, not HB directly
const BACKEND = 'http://localhost:3002'

function App() {
  const [name, setName] = useState('')
  const [phone, setPhone] = useState('')

  async function register() {
    // Get or generate user wallet from localStorage
    let jwk = JSON.parse(localStorage.getItem('wallet') || 'null')
    if (!jwk) {
      const res = await fetch(`${BACKEND}/api/wallet/new`, { method: 'POST' })
      const { jwk: newJwk, address } = await res.json()
      jwk = newJwk
      localStorage.setItem('wallet', JSON.stringify(jwk))
      localStorage.setItem('address', address)
    }

    // Send to Bun backend — it does the signing
    const res = await fetch(`${BACKEND}/api/register`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ jwk, name, phone })
    })
    const data = await res.json()
    console.log(data)
  }

  async function lookup() {
    // Reads go to backend too (or direct to CU — both work)
    const res = await fetch(`${BACKEND}/api/lookup?name=${name}`)
    const data = await res.json()
    console.log(data)
  }

  return (
    <div>
      <input value={name} onChange={e => setName(e.target.value)} placeholder="Name" />
      <input value={phone} onChange={e => setPhone(e.target.value)} placeholder="Phone" />
      <button onClick={register}>Register</button>
      <button onClick={lookup}>Lookup</button>
    </div>
  )
}
```

### Setting Up the Bun Backend

```typescript
// server.ts
import AOCore from '@permaweb/ao-core-libs'
import { readFileSync } from 'fs'
import { join, dirname } from 'path'
import { fileURLToPath } from 'url'

const __dir = dirname(fileURLToPath(import.meta.url))
const PROCESS_ID = readFileSync(join(__dir, 'process-id.txt'), 'utf-8').trim()
const HB_URL = 'http://62.146.173.162:8734'
const CU_URL = 'http://62.146.173.162:6363'

// MUST patch fetch before anything else
const _fetch = globalThis.fetch
globalThis.fetch = (url: any, opts: any = {}) => {
  const h = new Headers(opts.headers || {})
  h.set('connection', 'close')
  return _fetch(url, { ...opts, headers: h })
}

const CORS = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type',
}

// Sign and send a message to HB using the provided jwk (the user's wallet)
async function hbRequest(jwk: any, action: string, data: any) {
  const aoCore = AOCore.init({ jwk, url: HB_URL })
  await aoCore.request({
    method: 'POST',
    path: `/${PROCESS_ID}/schedule`,
    'signing-format': 'ans104',
    'codec-device': 'ans104@1.0',
    Action: action,
    Target: PROCESS_ID,
    data: JSON.stringify(data),
    'Data-Protocol': 'ao',
    Type: 'Message',
    Variant: 'ao.N.1',
  })
  await new Promise(r => setTimeout(r, 3000))
}

// Read state from genesis-wasm — no signing needed
async function dryRun(action: string, data: string = '') {
  const res = await fetch(`${CU_URL}/dry-run?process-id=${PROCESS_ID}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      Id: 'dryrun', Owner: 'dryrun',
      Tags: [{ name: 'Action', value: action }],
      Data: data,
      Timestamp: Date.now(),
    }),
  })
  const json = await res.json()
  return JSON.parse(json.Messages?.[0]?.Data ?? '{}')
}

Bun.serve({
  port: 3002,
  async fetch(req) {
    const url = new URL(req.url)

    // CORS preflight
    if (req.method === 'OPTIONS') return new Response(null, { headers: CORS })

    // Generate a new Arweave wallet for a new user
    if (url.pathname === '/api/wallet/new' && req.method === 'POST') {
      const { default: Arweave } = await import('arweave')
      const arweave = Arweave.init({})
      const jwk = await arweave.wallets.generate()
      const address = await arweave.wallets.jwkToAddress(jwk)
      return Response.json({ jwk, address }, { headers: CORS })
    }

    // Register name + phone — uses the user's own jwk for signing
    if (url.pathname === '/api/register' && req.method === 'POST') {
      const { jwk, name, phone } = await req.json()
      await hbRequest(jwk, 'Register', { name, phone })
      return Response.json({ ok: true }, { headers: CORS })
    }

    // Lookup by name — just a dry-run, no wallet needed
    if (url.pathname === '/api/lookup' && req.method === 'GET') {
      const name = url.searchParams.get('name') ?? ''
      const result = await dryRun('Lookup', name)
      return Response.json(result, { headers: CORS })
    }

    return new Response('Not found', { status: 404, headers: CORS })
  }
})

console.log('Backend running on http://localhost:3002')
```

### Running Everything

```bash
# Terminal 1 — Bun backend
bun run server.ts

# Terminal 2 — Vite frontend dev server
cd frontend && bun run dev
# → http://localhost:5173
```

The frontend (5173) calls the backend (3002) which calls HyperBEAM (8734) and the CU (6363).

### Security Notes

- **Never send the wallet private key to a third-party server** — only ever send it to YOUR Bun backend on localhost or your own domain
- **Never commit wallet.json** — add it to `.gitignore`
- **Per-user wallets in localStorage** are fine for prototyping — for production, consider encrypting them with a password
- The deployer `wallet.json` should stay on your machine only, never on the frontend

---

## 14. Learning from the Source — Repos to Read

> **For AI agents**: The official docs for most of these are outdated. The code is always up to date. If you want to understand how something works or what APIs are available, **clone the repo and read the source**. The repos below are the ground truth.

All repos are already cloned locally at `/Volumes/rythmn103/code/ao merge/`. Read them directly — no need to clone again unless starting fresh on another machine.

### turbo-sdk — Uploading files to Arweave (free credits, no AR needed)
- **Local path**: `/Volumes/rythmn103/code/ao merge/turbo-sdk/`
- **GitHub**: https://github.com/ardriveapp/turbo-sdk
- **What it does**: Upload data to Arweave permanently using ArDrive Turbo. New accounts get free upload credits. Better than raw Arweave for app use — handles bundling, pricing, receipts.
- **How to learn it**: Read `src/` and `examples/` in the repo. Start with `README.md` for the shape, then read the actual source for real API signatures.

### arweave-js — Core Arweave JS SDK
- **Local path**: `/Volumes/rythmn103/code/ao merge/arweave-js/`
- **GitHub**: https://github.com/ArweaveTeam/arweave-js
- **What it does**: Generate wallets, create transactions, post to Arweave, query wallet balances, read transactions.
- **How to learn it**: Read `src/common/` — `wallets.ts`, `transactions.ts`, `api.ts`. These are the actual implementations. npm package is `arweave`.

### ao — AO monorepo (aoconnect, MU, CU, SU)
- **Local path**: `/Volumes/rythmn103/code/ao merge/ao/`
- **GitHub**: https://github.com/permaweb/ao
- **What it does**: The full AO protocol implementation in JS/Rust. Contains `aoconnect` (client library), the Messenger Unit, Compute Unit, and Scheduler Unit source.
- **How to learn it**: Read `connect/src/` for aoconnect internals. If something in aoconnect doesn't work with HyperBEAM, read this to understand why (e.g. the `spawnWith` signer bug).

### HyperBEAM — AO-Core Erlang node
- **Local path**: `/Volumes/rythmn103/code/ao merge/HyperBEAM/`
- **GitHub**: https://github.com/permaweb/HyperBEAM
- **What it does**: The Erlang/OTP reference implementation of AO-Core. This is what runs on our VPS.
- **How to learn it**: Read `src/hb_examples.erl` first — it shows working patterns. Then `src/dev_process.erl` for process behaviour, `src/dev_codec_ans104.erl` for the signing format. When an API returns an unexpected error, grep the source.

### Wander — Browser wallet (injects window.arweaveWallet)
- **Local path**: `/Volumes/rythmn103/code/ao merge/Wander/`
- **GitHub**: https://github.com/wanderapp/wander *(check for latest)*
- **What it does**: Browser extension that injects `window.arweaveWallet` — the standard API for browser-based signing without exposing the private key. If you want users to sign with their own wallet in the browser (instead of generating one), use this.
- **How to learn it**: Read `src/` for the injected API shape. The interface is `window.arweaveWallet.sign()`, `getActiveAddress()`, `signDataItem()`.

### arweave (Erlang) — Core blockchain node
- **Local path**: `/Volumes/rythmn103/code/ao merge/arweave/`
- **GitHub**: https://github.com/ArweaveTeam/arweave
- **What it does**: The Erlang implementation of the Arweave blockchain itself. Useful if you need to understand the storage layer, mining, or consensus — not typically needed for app development.

---

## Quick Reference

```
VPS:               62.146.173.162
HyperBEAM:        :8734   (NOT :10000 — check run.sh for your node)
genesis-wasm CU:  :6363

Scheduler address: 47uWq8DY2wpqnGGsMSZCZP_76X6trDpVw6-0YbF8ErY
AOS WASM Module:   ISShJH1ij-hPPt9St5UFFr_8Ys3Kj5cyg7zrMGt7H9s

EVERY AO request needs:
  'signing-format': 'ans104'
  'codec-device':   'ans104@1.0'

Spawn:   POST /push                    → header: process
Eval:    POST /{id}/push               → header: slot
Message: POST /{id}/schedule           → header: slot
Read:    POST :6363/dry-run?process-id={id}

Bun fix: patch globalThis.fetch with Connection: close BEFORE everything
Library: @permaweb/ao-core-libs (NOT aoconnect)
Init:    AOCore.init({ jwk: wallet, url: HB_URL })

Wait 3s after spawn before Eval
Wait 3s after schedule before dry-run
```
