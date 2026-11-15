# Signing record for protocol v30

Named by v30 §2f as the place where the run over v30's final bytes is recorded. This file is not pinned:
it records, and the next version's §2f names what it records.

## The document signed

`PRE-REGISTRATION-v30-CONFIRMATORY.md`, sha256 `583d18a840b29da57a51425a1238f2eed451daa78c7bf3f0eac8fde573f68b13`
(14 November 2026). It was not edited after the run below.

## The control-suite run over the final draft

`python test_controls.py`, run on 14 November 2026 over the tree holding that document, before signing.

```
CONTROL-SUITE-VERDICT.json   sha256 b2714a5bee2803759f62d9370adc529ad22f516d8be7b81a42ec395cf89d8233
  tree_digest                     93061c6712531371
  headline                        82 of 82 declared attacks measured; 82 refused, 0 accepted that
                                  should not have been, 0 refused for the wrong reason; 0 not measured
  hygiene_failed                  false
  security_ok                     true
  positive_control_failed         true     (liveness_ok false)
```

The positive control fails for the draft's reasons and no other: `check_commitments.py` reports
`build_package.py`, `check_commitments.py` and `test_controls.py` as no longer matching v29's pins, and
v30 as a document with no proof binding it. `prepare_anchor.py` reported `v30 pins 30 file digest(s);
30 hold against the files here` and READY.

## Before that run

The publishing build under v29 was reached stage by stage in scratch copies (v30 §1;
`FINDING-2026-11-14-packager-cannot-run.md`). With the v30 code, a scratch build with the commitment and
suite gates bypassed and the v30 draft removed completed: 128 checksum entries, all OK; eighteen signature
proofs shipped; the target digest absent from every shipped file; `verify_package.py` passed (training run
completed in a directory it had not seen, no absolute paths). Inside that package, with v29 governing and
declaring no subset, the commitment check refused on the v10 retirement as v30 §2b requires.

A reviewer with no part in writing the draft read it twice. The first read found three blockers and
seven should-fix points: the finding still described v29; §2g contradicted §3a; v8 §2c and v18 §2c had
listed the suite in the package; the retirement rule rested on absence alone, not on the declared
distribution; declaring a subset changed how the source tree is checked; the two proofs of a version
could land in different blocks. The second read, of the changes, found no blocker and one should-fix,
that the new refusal named the withheld versions before a missing ordinary file. Every point of both
reads was applied before the run above. Six wrong implementations of the §2b rule were run against its
fixtures, and each was caught.

## Accepted at signing

Blocks 964878 and 964881 stay carried in §2d with no surviving proof in this folder (v30 §2e, as v29 §2e).
`pin_anchors.py --verify` refuses on them, and that is not overridden. The operator signs with this
known.

## Signed and stamped

14 November 2026, 17:27 UTC: signed with key B0145F74B78CF1DA (`PRE-REGISTRATION-v30-CONFIRMATORY.md.asc`,
verified Good signature; the operator entered the passphrase); the document and its signature stamped
with OpenTimestamps on three calendars (alice, bob, finney), proofs PENDING until a calendar anchors
them; `withdrawn_claims.py` regenerated the record; `check_signature.py`: every protocol document is
signed, and by the required key.
Next: upgrade v30's two proofs once anchored, then `pin_anchors.py --add`, `check_commitments.py`, the
first post-anchor `test_controls.py` (v30's positive-control check on its tools), and
`build_package.py --publishing`, whose commitment check inside the package is v30's check on its package.

## Anchored, and the first run after it

15 November 2026, by 08:47 UTC: both proofs carry Bitcoin attestations to blocks 975825 and 975830,
each proof naming both (merkle roots `b90ff179b838d64e3caa2577218c9fa4975fe1d6e5debe94985a207c0ae6cd49`
and `08a4cff36c63cc8f7f12e79dd7b2c4531ccbf74407c57141ade3e33a15fa24d4`). Only v30's two proofs were
upgraded; no other pending proof in the workspace was touched. `pin_anchors.py --add` pinned both blocks
(blockchain.info, blockstream and mempool agreeing; merkle roots matched our proofs) and kept 964878 and 964881 as §2d requires. `check_commitments.py`:
v30 PROVISIONAL governs, v29 CONFIRMED, and all 30 committed files hash to the digests v30 pins.

`python test_controls.py`, the first run after the anchor, which is v30's positive-control check on its
tools:

```
CONTROL-SUITE-VERDICT.json   sha256 6d03e71cb149cc5c41ad8500937bb185af2cf5a630d34164e8e833aa746186df
  tree_digest                     fbd09d27c81a1967
  headline                        73 of 82 declared attacks measured; 73 refused, 0 accepted that
                                  should not have been, 0 refused for the wrong reason; 9 not measured
  hygiene_failed                  false
  security_ok                     true
  liveness_ok                     true
  positive_control_failed         false
```

The nine not measured are the draft-window attacks, which need an unanchored draft to exist, as after
v28's and v29's anchors.

## The publishing build

15 November 2026, `python build_package.py --publishing` (target-free), completed at 09:31:25 UTC. Its own
gate re-ran the control suite over the same tree (verdict sha256
`ba6ac6224211adcbabdb1d0a5b55180e048e453f9a7cc3687f247152ab5bc63a`, tree_digest `fbd09d27c81a1967`, the
same headline as the run above, positive control passed). Inside the package it wrote, the shipped
controls ran: `check_commitments.py` exit 0, reading the package as the distribution v30 §2c declares
(sixteen pinned files not in this distribution, the v10 retirement reported with v5, v8 and v9 absent),
`check_signature.py` exit 0, `corpus/verify_shipped.py` exit 0. That is v30's check on its package, and
it passed.

`package/SHA256SUMS` sha256 `9e282df09637b920ee607acafb6ffc7af64724b213b13d5194f8b7fcee759bda` (132
entries; `BUILD-COMPLETE.json` binds to it). `python verify_package.py`, from the source tree against the
built package: 132 entries, 0 problems, no absolute paths, training run completed in a directory it had
not seen; target-free, so nothing to compare against. `sha256sum -c SHA256SUMS` inside the package: 132
OK. The reference weights digest appears in no shipped file.
