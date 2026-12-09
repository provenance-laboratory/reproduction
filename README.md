# Reproduce a small model, and report what you get

A small numpy model was trained deterministically, and everything needed to train it again is
published here. The question is whether the weights come out bit-for-bit identical on your machine.
A failed or divergent run is a result, the same as a matching one.

**The reporting window closed on 7 December 2026.** Reports filed after that date are still welcome.
They are published and labelled post-cutoff, and they do not reopen the window. This README was added
on 9 December 2026, after the close.

## To take part

1. Optional, and best done before you look at any result: file a one-line **commitment** issue at
   https://github.com/provenance-laboratory/reproduction/issues (template "Commitment to attempt").
2. Get the package and check it:

       git clone https://github.com/provenance-laboratory/reproduction
       cd reproduction/package
       sha256sum -c SHA256SUMS

3. Train (CPU only, Python 3 and numpy, under 1 GB of memory; the training loop takes well under a minute):

       python train.py --out my-run

4. File a **reproduction report** issue (template "Reproduction report") and attach `my-run/run.json`.

The reference result is in `reference/` and in several protocol documents in this repository. Open
them after your own run, not before.

## What is here

| Path | What it is |
|---|---|
| `REPRODUCTION-CALL.md` | the call: what to run, what to report, and the rules the author follows |
| `package/` | what a reproducer runs, with `SHA256SUMS` |
| `PRE-REGISTRATION.md`, `PRE-REGISTRATION-v2-CONFIRMATORY.md` … `-v30-CONFIRMATORY.md` | the protocol and its amendments, each with a signature (`.asc`) and an OpenTimestamps proof (`.ots`) |
| `PUBKEY.asc`, `HOW-TO-RECHECK-THE-ANCHORS.md`, `ANCHORS.json` | how to check the signatures and the timestamps |
| `MEASUREMENT-*.json`, `PHASE-2-FINDINGS.md`, `PILOT-2026-08-29.md` | the author's own measurements |
| `FINDING-*.md` | defects found along the way, and how each was repaired |
| `reference/` | the reference weights and run record |

Files ending in `.superseded-*` are earlier drafts and their proofs, kept in place.

Licence: see `LICENSE`. Not money: nothing here carries monetary value.
