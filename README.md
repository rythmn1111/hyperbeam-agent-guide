# HyperBEAM Agent Guide

This guide is written for AI agents (and humans) to get up and running with [HyperBEAM](https://github.com/permaweb/HyperBEAM) and the AO/Arweave ecosystem — fast, without hitting the walls we hit figuring it out.

## What's in here

`HYPERBEAM_GUIDE.md` is the single file you need. It covers:

- Deploying AO processes on a HyperBEAM node
- Writing Lua smart contracts
- Building full-stack apps (React + Bun backend)
- Wallet generation and ANS-104 signing
- Reading and writing data on HyperBEAM
- Uploading to Arweave via turbo-sdk
- Every error we hit in production — with the story and the exact fix
- Links to ecosystem repos to read when docs are outdated

## For AI Agents

Read `HYPERBEAM_GUIDE.md` from top to bottom before writing any code. The **"FOR AI AGENTS"** table at the very top lists the 12 most common mistakes agents make — read it first, every mistake there will cost you significant debugging time if you skip it.

The guide is structured so you can also jump directly to what you need:

- Building something new → **Section 0**
- Hit an error → **Section 9**
- Building a frontend → **Section 13**
- Need to learn a specific ecosystem tool → **Section 14**

## For Humans

Same deal — the guide is written in plain language and every code snippet has been run against a real live node. Copy-paste and it works.

## Note on the HyperBEAM node URL

The node URL referenced in the guide (`62.146.173.162:8734`) is a personal test node — it may be reset or updated without notice. Use it for testing and learning. For production, run your own node.

## Ecosystem Repos

All referenced repos are listed in Section 14 of the guide with local paths and GitHub links. Docs for most of these are outdated — read the source code directly.
