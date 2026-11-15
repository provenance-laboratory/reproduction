# Finding, 14 November 2026: the pinned packager cannot build the package

**State: the import crash is repaired under protocol v29 (§2a); the four defects behind it are repaired
under protocol v30 (`PRE-REGISTRATION-v30-CONFIRMATORY.md` §2a–§2c). The package is published once v30
is signed and anchored and the publishing build passes.**

## What was observed

1. **No package a reproducer can verify has been published in the window.** `package/` on `main`
   (5141cd5, as served by GitHub on 14 Nov 2026) holds `DO-NOT-USE-THIS-BUILD.md`,
   `PILOT-2026-08-29.md`, `PRE-REGISTRATION.md` and its proof, `REPRODUCTION-CALL.md`, `corpus/`,
   `train.py` and `.github/`. There is no `SHA256SUMS`, so step 1 of `REPRODUCTION-CALL.md`
   (`sha256sum -c SHA256SUMS`) cannot pass. All on 6 Sep 2026, UTC: `SHA256SUMS` was removed at
   18:24 (6e81665), the notice was added at 18:26 (b3295cd), and the call gained its reporting
   address and its 7 Dec 2026 close date at 19:22 (3029912). The last package published with a
   checksum file is that of 31 Aug 2026, 12:21 UTC (e406a15).

2. **The rebuild was held on purpose, and the pinned packager could not have done it.** The commit
   that published v15 to v24 (028350b, 27 Sep 2026) left `package/` untouched because its
   replacement was unfinished; a build begun on 6 Sep 2026 did not finish (`package.incomplete/`).
   Separately, on an untouched tree at 5141cd5 whose 30 files pinned by v28 all match their digests:

   ```
   python -X utf8 build_package.py
   ...
     File "build_package.py", line 225, in reference_run
       pinned = dict(_CC.commitments(found.read_text(encoding="utf-8"))).get(REFERENCE_RUN)
   AttributeError: 'list' object has no attribute 'read_text'
   ```

   `check_commitments.governing()` returns a pair whose first member is a list of
   `(version, name, pinned)` records. `build_package.py` read that list as one path in
   `reference_run()` (line 220) and in `publication_preconditions()` (line 339), while `main()`
   (line 532) sorted it correctly. `reference_run()` runs at import, so the script stops before
   writing anything. These bytes (`0c50cc17…`) are the ones v18 pinned (signed 14 Sep 2026) and v22
   to v28 restated; they first became public in 028350b.

3. **A gap the repair exposed: the close date.** `build_package.py --publishing` reads the close date
   out of the governing document. v15 to v18 state it in the form it reads; v19 to v28 do not, so
   with v28 governing the publishing build refuses on an unreadable date even with the crash fixed.
   Repaired by v29 §2b.

4. **With v29 in force, the publishing build refused again.** v29 was signed at 09:24 UTC on 14 Nov
   2026 and both its proofs anchored in block 975784; the first control-suite run after the anchor
   passed its positive control. `build_package.py --publishing` then stopped at 12:34 UTC at its
   data-dependency gate: twelve files named by `test_controls.py`, `attempts.py`,
   `build_review_packet.py` and `withdrawn_claims.py` neither ship nor are excused
   (`DISTRIBUTION-PLAN.md`, `MEASUREMENT-1.json`, `MEASUREMENT-2.json`, `MEASUREMENT-4.json`,
   `MEASUREMENT-5-7.json`, `PHASE-2-FINDINGS.md`, `REPRODUCER-STATUS-NOTE.md`, `REVIEW-ROUNDS.json`,
   `REVIEW-SHIP-LIST.json`, `WITHDRAWN-CLAIMS.md`, `WITHDRAWN-DISPOSITIONS.head`,
   `WITHDRAWN-DISPOSITIONS.jsonl`). The build had copied the contents into `package/` before that
   gate, and its own transaction removed them ("there was no previous package and none is left").

5. **The later stages, reached in scratch copies.** Each copy patched `build_package.py` to bypass
   the commitment gate and the control-suite gate, and classified absent, by hand, whatever the
   previous stage had refused, so that the next stage could run. In order:
   - `build_review_packet.py` and `withdrawn_claims.py` did not import inside the package:
     `build_review_packet.py` refuses at import without `REVIEW-SHIP-LIST.json`;
   - with that file shipped, `check_commitments.py` refused inside the package on v10's retirement of
     `ANCHORS.json`, which only v8 and v9 pin, both withheld from the package since v14 because
     they quote the target; and `test_controls.py` stopped with a `FileNotFoundError` (run again by
     hand inside the kept package, the missing file was `WITHDRAWN-DISPOSITIONS.jsonl`);
   - run by hand inside that package with the withdrawn-claims record added, the suite could not
     pass: its baselines need every pinned file, `runs/det-1/run.json` (which holds the target) among
     them, and the withdrawn-claims record describes the source folder;
   - with the retirement set aside (in a second copy), `check_commitments.py` refused
     inside the package on every pinned file it does not carry: the governing version declares no
     distribution subset. v8 and v18 listed the package under a §2c heading; v19 renumbered it away;
     no version has used the declared `distribution-subset` form the checker has read since v22.

## What it means

For the whole window so far, the call has asked reproducers to verify a package that could not be
verified. The report states that period beside the count of reports, and draws no conclusion from
the count.

## The repair

- v29 §2a: `_governing_document()` turns the list into the newest version's path; `reference_run()`,
  `publication_preconditions()` and `main()` all read the governing document through it.
- v29 §2b: the close date restated, unchanged, in the form the publishing build reads.
- `REGISTRATION.json` written from the template with the address and date the call already
  publishes.
- v30 §2a: the control suite no longer ships, and with it the three scripts that were there only as
  its imports; the suite still gates the build over the source tree. Each signature's proof ships
  beside it.
- v30 §2b: a retirement whose antecedent lies in a version absent from the folder is accepted, and
  reported, only in the declared distribution; anywhere else it is refused as before.
- v30 §2c: the package's pinned files declared in a `distribution-subset` block.

Then: sign and stamp v30, wait for its Bitcoin attestation, `python build_package.py --publishing`
(which runs the commitment check inside the package it writes), `python verify_package.py` from the
source tree against the built package, commit the rebuilt `package/` (which replaces the held
deletions and makes `package.incomplete/` obsolete) and push.

The close date does not move.
