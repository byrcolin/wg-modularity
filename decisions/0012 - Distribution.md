# 0012 - Distribution

| | |
|---|---|
| **Status** | Stub: the question and options are recorded; the proposal is still to be written |
| **Layer / RFC** | RFC-D |
| **Blocked by** | 0002, 0003, 0004 |
| **Reviewing SIGs** | SIG-Release, SIG-Security, SIG-Platform |
| **Decided by / date** | — |

## Question

What are the open formats for finding, versioning, downloading and verifying objects: indexes, release records, artifact channels, hashes, binaries and entitlement?

## Context

- o3de-cli implements three release channels (git ref, source archive, binary), SHA-256 verification, platform tokens such as `Windows.AMD64` with glibc floors, binary consumption through `<name>Config.cmake`, curated and uncurated indexes, and token-based registry login.
- Today all of it is written into core descriptors (`releases[]`).
- Under [decision 0001](0001%20-%20Repository%20topology%20and%20layout.md), `repo.json` splits into a core part (identity and children) and a distribution part (index entries and remote advertisements).
- Shauna asked whether objects should own their own release records rather than an index holding them.

## Options for where release records live

- (a) only in the index (`repo.json` distribution part);
- (b) in a sibling document next to each object, such as `releases.json`;
- (c) both, with the index referencing the object's records.

## First leaning

Keep the o3de-cli capabilities, move them out of core descriptors, and specify the formats openly so any organization can host a compatible index. An index may be commercial and may gate downloads behind entitlement, but its metadata and hashes use the open format.

## Salvage

- The o3de-cli store, safety checks, `object package/install`, `publish`, and the registry commands.
- The canonical index format.
