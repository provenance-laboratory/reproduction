# Signing record for protocol v29

Named by v29 §2f as the place where the run over v29's final bytes is recorded. This file is not pinned:
it records, and the next version's §2f names what it records.

## The document signed

`PRE-REGISTRATION-v29-CONFIRMATORY.md`, sha256 `a0933cfc7ddd82f8143e9012b2e94061447612348fcd0d6aa27acc9c3219b9d1`
(14 November 2026). It was not edited after the run below.

## The control-suite run over the final draft

`python test_controls.py`, run on 14 November 2026 over the tree holding that document, before signing.

```
CONTROL-SUITE-VERDICT.json   sha256 924b0c49fbf5d42c6000346c50f496c0fd209485c4104524b0b92402eefdc50d
  tree_digest                     a7860e3cd17fbfae
  headline                        77 of 77 declared attacks measured; 77 refused, 0 accepted that
                                  should not have been, 0 refused for the wrong reason; 0 not measured
  hygiene_failed                  false
  security_ok                     true
  positive_control_failed         true     (liveness_ok false)
```

The positive control fails for the draft's reasons and no other: `check_commitments.py` reports
`build_package.py` as no longer matching v28's pin, and v29 as a document with no proof binding it.
`prepare_anchor.py` reported `v29 pins 30 file digest(s); 30 hold against the files here` and READY.

Before that run, a cold read of the draft by a reviewer with no part in writing it found fourteen
points; every one was applied before the draft run recorded in v29 §2f. The main ones: the crashing
bytes date from v18 (14 September 2026), not from their first publication (27 September); the
rebuild was also held on purpose (028350b); commit times are stated in UTC; v28's two signing-record
runs are named in §2f, as v28 §2f requires; and only repaired files are backticked in §2.

## Accepted at signing

Blocks 964878 and 964881 stay carried in §2d with no surviving proof in this folder (v29 §2e, as v28 §2e).
`pin_anchors.py --verify` refuses on them, and that is not overridden. The operator signs with this
known.

## Signed and stamped

14 November 2026, 09:24 UTC: signed with key B0145F74B78CF1DA (`PRE-REGISTRATION-v29-CONFIRMATORY.md.asc`,
verified Good signature; the operator entered the passphrase); the document and its signature stamped
with OpenTimestamps on three calendars (alice, bob, finney), proofs PENDING until a calendar anchors
them; `withdrawn_claims.py` regenerated the record; `check_signature.py`: every protocol document is
signed, and by the required key. `check_commitments.py` reads v29 as SIGNED and applies v28's pins
until v29's proof anchors, with `build_package.py` matching v29 and not v28, as expected.
Next: `python ../../_ots_upgrade.py` once anchored, then `pin_anchors.py --add`, `check_commitments.py`,
and the first post-anchor `test_controls.py`, which is v29's positive-control check.

## Anchored, and the first run after it

14 November 2026, 12:07 UTC: both proofs carry a Bitcoin attestation, block 975784 (merkle root
`22ac1ef0db0497bd62e8eb256b749191a1ea42240d9e5423ec5669c0ec7a90ec`; both proofs commit to the same
root). Only v29's two proofs were upgraded; no other pending proof in the workspace was touched.
`pin_anchors.py --add` pinned the block (blockchain.info, blockstream and mempool agreeing; merkle root matched our proof) and
kept 964878 and 964881 as §2d requires. `check_commitments.py`: v29 PROVISIONAL governs, and all 30
committed files hash to the digests it pins. `anchor_status.py`: every required document exists, its
proof binds its current bytes, and each proof carries a Bitcoin attestation tag.

`python test_controls.py`, the first run after the anchor, which is v29's positive-control check:

```
CONTROL-SUITE-VERDICT.json   sha256 b310bd7a0162989b8a96012f2ceb16c9b3bb3e04b07f75d9a6d7c5ced74b9549
  tree_digest                     a37a6807cc230fff
  headline                        68 of 77 declared attacks measured; 68 refused, 0 accepted that
                                  should not have been, 0 refused for the wrong reason; 9 not measured
  hygiene_failed                  false
  security_ok                     true
  liveness_ok                     true
  positive_control_failed         false
```

The nine not measured are the same draft-window attacks as after v28's anchor, for the same reason:
they need an unanchored draft to exist, and v29 §4 does not build the synthetic one.
