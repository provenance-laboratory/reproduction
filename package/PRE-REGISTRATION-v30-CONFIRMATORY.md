# Pre-registration v30 — confirming v29, and a package whose own checks can pass

**Status: until this document is signed and its proof anchors, it changes nothing. Once it is signed
and anchored, its §2d table makes v29 CONFIRMED and the digest check applies this version's pins; this
version is itself in force once a later version's §2d table names its blocks.** That sentence is written
to be true before and after signing.

## 1. ⛔ Why this version exists

**First, v29 is confirmed.** v29 was signed at 09:24 UTC on 14 November 2026, and both its proofs landed
in Bitcoin block **975784**. §2d carries the height; v29 is PROVISIONAL until this document is signed and
anchored.

**Second, v29's repair let the packager run, and the publishing build then refused.** With v29 governing
and the post-anchor control suite passing, the publishing build was run on 14 November 2026 and stopped at
12:34 UTC before completing a package; the partial one it had written was removed by the build itself.
The later stages were then reached in scratch copies, with the commitment gate and the suite gate
bypassed and the refused files classified absent by hand, one stage at a time. Four defects showed:

1. the shipped control suite and three of the scripts it imports name twelve files the package neither
   carries nor excuses, and the build's data-dependency gate refused on them; the names arrived as those
   scripts grew, the last of them with v27 (§2a);
2. inside the package, two of those scripts, build_review_packet.py and withdrawn_claims.py, did not
   import, because the first refuses at import without the review ship list (§2a);
3. inside the package, the commitment check refused on v10's retirement of the anchor file, because the
   only versions pinning that file, v8 and v9, have been withheld from the package since v14 for quoting
   the target (§2b);
4. inside the package, once the third was set aside, the commitment check refused on every pinned file
   the package does not carry, because the governing version declares no distribution subset. v8 §2c and
   v18 §2c each listed the package by heading; v19 renumbered that heading away, and no version has used
   the declared form the checker has read since v22 (§2c).

The control suite itself cannot pass inside a target-free package: its baselines need every pinned file,
the reference run among them, and that run holds the target.

None of this was reached by a build that finished. The last package published with a checksum file is
that of 31 August 2026 (e406a15); the build attempted on 6 September 2026 did not finish; and from v18 to
v28 the pinned packager raised an exception at import. Recorded in
`FINDING-2026-11-14-packager-cannot-run.md`.

**The window has still had no checkable package.** The close date does not move (§2c).

## 2. ⛔ What was wrong, and is repaired under this version

### 2a. ⛔ `build_package.py`: the control suite no longer ships

The package listed the control suite as content, and the suite and three of its imports (attempts.py,
build_review_packet.py, withdrawn_claims.py) name twelve review-side files: DISTRIBUTION-PLAN.md,
MEASUREMENT-1.json, MEASUREMENT-2.json, MEASUREMENT-4.json, MEASUREMENT-5-7.json, PHASE-2-FINDINGS.md,
REPRODUCER-STATUS-NOTE.md, REVIEW-ROUNDS.json, REVIEW-SHIP-LIST.json, WITHDRAWN-CLAIMS.md,
WITHDRAWN-DISPOSITIONS.head and WITHDRAWN-DISPOSITIONS.jsonl. None of these ship, none was excused, and
the gate that refuses an unexplained absence refused. Shipping them would not have been enough: the suite
attacks the source tree, and inside a target-free package its baselines cannot pass.

So `build_package.py` drops `test_controls.py` from the package, and with it attempts.py,
build_review_packet.py and withdrawn_claims.py, which were there only as its imports. The suite still runs
over the source tree as the build's gate, as before; it stays public in the repository; and the
reproduction call has not at any point asked a reproducer to run it. This reverses v8 §2c and v18 §2c,
whose package lists included the suite; v8 §12 also described the suite as in the package. No package
published so far has carried a check script: each package published since 30 August 2026 held train.py,
the corpus and its build script, the first protocol document and its proof, the pilot note, the call and
the report template, thirteen of the fifteen held a checksum file, and the first four also held
EXPECTED.json. The package this version builds holds all of these except EXPECTED.json, which a
target-free package leaves out by design.

The script also ships each protocol signature's own proof beside it, where one exists (v12 to v29 and
this version). A proof beside a file is one
whose heights the anchor file pins; had a signature's proof anchored in a different block from its
document, the package's anchor file would have held a block no shipped proof names, and the commitment
check would have refused inside the package. It has not happened yet: v29's two proofs share a block.
The in-package run list drops the suite as well. Nothing else in the script changes, apart from
comments.

### 2b. ⛔ `check_commitments.py`: a retirement it cannot judge, in the declared distribution only

`compose()` refused any retirement of a path that no lower version present pins: *a retirement that
removes nothing reads like an action and is not one*. v10 retires the anchor file, which only v8 and v9
pin, and the package withholds v5, v8 and v9 because they quote the target. So inside the package the
retirement removed nothing and the check refused an untampered package.

Whether a retirement removed something can be judged only where every lower version is present. When
every lower version is in the folder the rule refuses as before. When one is absent, `compose()` records
the retirement with the absent versions, and the check accepts that record, reporting it, only when the
folder is the distribution the governing version declares (§2c): every pinned file outside the declared
subset absent, and nothing else. Anywhere else it refuses as before this version, and now names the
missing versions, after the per-file lines, so that a missing ordinary file is shown first. Versions are read from each document's own heading, not from a filename, and only versions below
the retiring one count. In the source tree every version from 1 up is present, so nothing there changes.
No digest check is lost: a path no present version pins was not in the composed table. What the package
does not run is the check of what such a retirement removed; that check runs in the source tree.

`test_controls.py` gains eight fixtures. With every lower version present the retirement is refused and
not recorded; a version present in the folder but missing from the anchored list still counts as present;
with one absent the retirement is recorded with the retiring document and the absent version; a file
named for an absent version whose heading names another does not stand in for it; an absent version above
the retiring one does not count; and, on a copy of the source tree with v8 and v9 deleted, the whole check
still refuses, for this reason. Each of six wrong rules (a gap every time, a gap at no time, reading filenames,
reading the anchored list, counting versions above, and accepting the record outside the declared
distribution) was run against them and fails at least one.

### 2c. ⚠️ what the package contains, and the close date

The package is the target-free one: `build_package.py --publishing` without `--with-target`, so it
carries NO-TARGET.md and no EXPECTED.json, as the reproduction call asks a reproducer to commit before
seeing the target.

Of the files this version pins, the package contains exactly these. Inside the package, the commitment
check requires the pinned files it does not find to be exactly the others, so a file missing from this
list, or an absence outside it, is a refusal rather than a skip:

```distribution-subset
HOW-TO-RECHECK-THE-ANCHORS.md
PUBKEY.asc
REPRODUCTION-CALL.md
anchor_status.py
check_commitments.py
check_signature.py
corpus/MANIFEST.json
corpus/build_corpus.py
corpus/sources.json
corpus/verify_shipped.py
ots_verify.py
pin_anchors.py
prepare_anchor.py
train.py
```

This replaces v8 §2c and v18 §2c, whose lists included the control suite, and the statement in v22 §3b
and v23 §3b that the only distribution the rule recognises is the whole shipped tree, in which nothing
pinned is absent. That statement cannot hold for a target-free package, which leaves out the reference
run.

Declaring a subset changes three things outside the package, stated here so that none is found later.
A copy of the source tree with exactly the sixteen files outside the subset deleted is now accepted as
the declared distribution: the sixteen absences substitute nothing that is present. The control suite's subset cases, which reported that no document declares a
subset, now run as counted cases, so the suite's declared total moves (§2f). And the suite's hardware
attacks, whose scope it reads from the declaration, would have dropped out on a clone without the run
fixtures; `test_controls.py` now keeps them in scope wherever the instrument itself is present.

**The close date is unchanged: 7 December 2026**, as v29 §2b restated it. It moves nothing.

### 2d. ⛔ ANCHOR FACTS — monotonic

Each listed height must still carry the listed merkle root; new heights are permitted, and later
anchoring adds rather than contradicts. **The row for 975784 makes v29 CONFIRMED.** Every height v29
carried is carried here.

```
964534  018d69dc7bf4e2e8a45fdf3a89855b9b7e03027227aa14e596a91dcf320e09b9
964535  ef17461955701f9c1d296245df4ab22a71a7e3e0fd3ceeb7213de12958ba69c5
964549  e863c303c5b515da7544652b29648659c66ff2fa6ffad9fe82ccc975042eb439
964747  8a9766909969f175693a1fd85a7236e3be4d33a95cd4a0bcab3fff2e76e16857
964761  23019c9499bd74096ae1d9c4015bc4f10176900d99cb805e7252011ed7415d37
964762  ff5f6043b9883f8e8830856a16dc52783c66d1185d6ffebab5dbe3598f42c543
964775  ed2dd86c5b3c983d859139542aeced248e1f18ec030ccd550e36286a59f54f5e
964785  8aac2039e614e1557aab7264848c8b0cb1152970f2d5e7fa76170ccdfbf2a587
964789  b73d9657064cb4a9842e18ec1a007bc4702308730257cc378dd56ed3443ec0dd
964812  9cd60bdc0fdc9ba7784f8a4705c22d11b82b081a41d69ff598729522834dbd4a
964815  ac3592ef064ea4e4c7db187954f057550018a38dfa02afc7a2c3d33ad2955b76
964848  5784c7dab006cedba2172ec6cce265b83b1f75c8a27a117f4b2df1165b151d9c
964856  a2c750b72ab68db7602962f230b1e8a236633d5cef8f132fed1547b3ac6aba9e
964878  b9fef3d8dd2fc6b2945cb580525f25beaf5612b7b71e3a1b78799e22f353dce0
964881  45cb82a2d9677e318826afb6fd6f3a6be84b5cf94780ee1487b49097d5293579
964920  7f5a7092d6b342430276b08b492f1f18e8a6fa8ddb55a6245f0d93f6e70e13d3
964922  d876c661233b2de9d92f1dabebf9c1a677570711dbec02b1e5317502b2610fe6
964923  92687073de11e6fd31a71c3f6aa0c75aa60a0950dffa30b80ad91155425f4986
965140  c836cd739ba5bddf491db621fcfe76154d6002cecfb10dd4a72eecd99e039ec6
965142  df6e4b4f68795f65252340e42467d77e8e8c2a44e1e5a4ff40730848aca56eb6
965152  46e025634022f51ac766cc16d8be33c04068c0eb7e7a2f66930e022ca4185ece
965332  c20da71633ebb813cd0f4f78f6059bab6b6b06912a2eb76cc48182acf66a9d35
965333  3d4a2b7fe40ea918d1496985dce09db8395a9559f99c80b7be61b9c259b32266
965458  f4cb09e6fc3350c3ddcf0b4d64d124d1504d94a8b148f92298cf0465fc1513c9
965750  6dde0e9afe57f11f8b833e405d736ae64820acc04ef97d4bfeaffb3d089b949c
965753  a0a8bb7589ecd091de601d52e66639b755285ad688f23b43bc161f8092937586
965767  1a000e0f8b386a3d7b9af7eea508041fc818776605e5be6e5eb3fa108ea5c750
965784  5d65ae5e5a55e51cf1477df815f41cdc3486dfe25e33999361e582bdde0e9c2c
965818  6e9b364e154b594ce72804c6be577f7fb7ae9bf49d941cb71fe9c8bb9d1b2ea8
965831  84f7aba8c1732f40a3b4a6fa6845d0f1e0272bf882760122ff257a23485a3b08
965832  fe0ed8292038251f49661bc2c2674520f23510114b49b7d0089caeb9d2c28855
965840  4a817365b47122ee011d2542c01e677c3dcca3abfa04f01715de02f38bdc7b84
965910  2a7d27ba92ece6f533426c684cc7ab0bbc57a51eed4dc2e332f921a71f3836ec
965912  4c456b1d277b5969250a57052ce30a0b70f4c41cd0659e8f780e4695e3fb2504
965922  e67fe31925653d81ff315c29d2364a5023ebec76de0fc0a6ce347202b3a4edea
966979  d154bdb8cfe1926a12a668599b409bc32fde8cb301ff670b9077587dcc4b294c
966981  febf47418ab2295a9531814e72e716a74ad1cdf853d90cb064be963b75676db0
967137  fbbe69eb9f9f39133822c0be9eae5fd2c6b16f93c4cbab0d1de3efb508d669d7
967140  58b46a7bd1b5813a1b30644c25815d37b298a3532ba893c6e3dc93eab7999088
967150  f099824f9d0fdece911e67d6380e08b6ffe2fe0b0952e398229f4b0cba5acbc6
967531  3abf092a1eafa76fde606ffffc5e62cf7c7fbcad944d1ec83eebed0aa38fe0dc
967728  57aff597b9004136ea9de160d284ba8cd1c59f8ac72aa400210c82a497c99d03
967736  a27c668a4d320942f8cb3906efbfefefaedda9d760d5d52bdb74f7a7e0f1a0d4
968668  62e24a1b11ad70b4aedc31f2eca6d15eec594db333f747ed994b2faa008f8688
968689  a78a98471004cbaadb5109722db134ac691eb9c9c8d504616626b33e74566c02
968848  453eebd038135e3b5fa26754b4d850dc1a8b9520d28ca0d4990c38d6bbe4b202
969166  13cb7c46534c94c5b5151e2a7c3f2e3ff3cefc5cdbf57ca59ea4699473314dbd
969170  29d3d4864b9ff96bc99cbbf59e76b9257546c8fa77843363216b388d779d2db2
970233  22fdcf846a0d9f7503e50288098af5326cf451a38353a98a9577de1efd875f1c
970234  660f2aafcba2ef023209d30f9bbd397c7b1e3541224d93f2f62dc7e0ecac89b2
970258  e0b96e5f938904b8eeae1aed86ffdeea9278b1cd080be8b886a0fb796dbbd298
970631  d7cb36e2ce7889c6be524c52dc3f9a5966f153a656da066b405ce65881f2652d
970639  c8494c9b9dbc02ea333ad90d463337517e3e0666c7fcb28df9225e8bbe741ea3
971101  8e8e46de7269fffc046e7cb83a2e873106c7d7a01aa2895a2cf9f8eeb25d4d15
971103  e3bf9edd4f776153565f0583105612564f682271d8768599dff175432eab5a49
973704  20b8f880ac46717af861dc7024978d1889d6b53340b97b124f604f7e5e44e110
975784  22ac1ef0db0497bd62e8eb256b749191a1ea42240d9e5423ec5669c0ec7a90ec
```

### 2e. ⚠️ two rows of this table still have no surviving proof behind them

Blocks **964878** and **964881** are carried, as v29 §2e carried them, and no proof in this folder names
either. The anchor re-check refuses on them, and that is not overridden here.

### 2f. ⛔ the control suite: v29's two runs, and this draft's

**v29's final-draft run and its first post-anchor run**, which v29 §2f leaves to this section to name,
are recorded in SIGNING-RECORD-v29.md:

```
final draft, before signing (14 November 2026)
  CONTROL-SUITE-VERDICT.json   sha256 924b0c49fbf5d42c6000346c50f496c0fd209485c4104524b0b92402eefdc50d
  tree_digest                     a7860e3cd17fbfae
  77 of 77 declared attacks measured; 77 refused; positive control failed (the draft window)

first run after v29 anchored (14 November 2026)
  CONTROL-SUITE-VERDICT.json   sha256 b310bd7a0162989b8a96012f2ceb16c9b3bb3e04b07f75d9a6d7c5ced74b9549
  tree_digest                     a37a6807cc230fff
  68 of 77 declared attacks measured; 68 refused, 0 accepted that should not have been;
  9 not measured (the draft-window attacks, with no draft present); positive control passed
```

The second is v29's positive-control check (v29 §2f), and it passed.

**This draft's run.** Measured on 14 November 2026 by `python test_controls.py` over this draft before
this paragraph was written (a document cannot carry the digest of its own final bytes, so the run is of
the draft with this paragraph unfilled; nothing else changed between the run and this text).

```
CONTROL-SUITE-VERDICT.json   sha256 a795b6ebf5948b1c219e1297564a6898b9a9f8690b99b28f97487eff69193db6
  tree_digest                     ffbaa636f22bd6ee
  headline                        82 of 82 declared attacks measured; 82 refused, 0 accepted that
                                  should not have been, 0 refused for the wrong reason; 0 not measured
  hygiene_failed                  false
  security_ok                     true
  positive_control_failed         true     (liveness_ok false -- see below)
```

The declared total moves from 77 to 82: the five distribution-subset cases, which until now reported that
no document declares a subset, are counted once §2c declares one. The shape fixtures, §2b's eight among
them, are counted on their own line and all hold.

⚠️ **The positive control fails, and it is expected to in this window and nowhere else**, as in v27 to
v29: `check_commitments.py` refuses the real tree because the three repaired files no longer match v29's
pins and this document is present with no proof binding it. Both clear when this version is signed and
its proof anchors. **A positive control that still fails after anchoring is a finding against this
version, not a window effect.** The first run after this version anchors is that check.

**The run that covers this text.** Filling this paragraph changed the tree, so the suite is run again
over the final draft before signing; that run's verdict digest and tree digest are recorded in
SIGNING-RECORD-v30.md at signing, and the next version's §2f names them. This document is not edited
after that run.

**And the build.** After this version anchors, `build_package.py --publishing` runs the commitment check
inside the package it has just written, against §2c above. That is this version's check on its package,
in the way the first post-anchor suite run is its check on its tools. A refusal there is a finding
against this version, not a window effect. The package verifier does not ship; it runs from the source
tree against the built package.

### 2g. ⛔ v29's repair is superseded, and v28's are in force

v29 repaired one file, the packager (v29 §2a). This version repairs the same file again (§2a), so that
row carries this version's bytes, which include v29's repair unchanged. v28 is CONFIRMED by v29. Of the
five files v28 repaired, three (pin_anchors.py, prepare_anchor.py and anchor_status.py) restate a pin in
force, and the other two are repaired again under §2b.

## 3. ⛔ What is committed, by DIGEST

### 3a. The tools, the key, and every other path the composed history pins, at the bytes this version commits

Three rows are repairs: **`build_package.py`** (§2a), **`check_commitments.py`** (§2b) and
**`test_controls.py`** (§2b). The other twenty-seven rows restate. `REVIEW-SHIP-LIST.json` stays unpinned
(v27 §2b), and so does `REGISTRATION.json`, which the publishing build checks against §2c rather than
against a digest.

**This version commits exactly 30 file pins, and the sorted pinned names hash to 968b5635c5e00e030a6f12da305fdae3b977327e5adfa484331cd48888f3926e.**

The membership digest is computed from the names this version INTENDS to commit -- v29's set,
unchanged, because this version moves three digests and no name.

Every digest below was written from the bytes on disk by `prepare_anchor.py --repin`, not typed.

```
PUBKEY.asc                         88f9a69659c87a898c6a4408d28e69520306b6916744642f60519469cbb24273
anchor_status.py                   580ac38e95b4d41d215944e9f2cc7a0b5aaa95db821f055d4273d10cf706a736
build_review_packet.py             6ae679a3f70416029ee8050f42c162c0d076fd112a36910586cffbb70d28c620
check_commitments.py               9507da65e31e5200f62af431dc5900f1a6e28b595faffba2aa224d3bed3eddef
check_signature.py                 46bed0e0d35f1c192ad984f7be470a5acefe624e33d5f3ea5e11f2259728fff3
ots_verify.py                      2c5676b0518aca1b36af6899b71a326c73a5253e6593a7cc1f1ea266ea7290ee
pin_anchors.py                     1e1692b22a9f334b5d95504543782496d2c74ee95eff8e871d38493f30f54fdf
prepare_anchor.py                  77308afe5adfe36099bd4bf42413b53e809aa9b22ab7ff970049f6d739730f14
test_controls.py                   a9952f37f93900e3fe726d0d6ffc85433aeb7b65e0cdb80e345ea85cc504c0e8
DISTRIBUTION-PLAN.md               6a1851278f20a89328cd5ffccb0359ee97d0ebbfc6e39147feea3b734fb2cb89
HOW-TO-RECHECK-THE-ANCHORS.md      403526de7aeaa22a73ddcc0df24350898a43a455beb97357c63e1f1d21d04233
REPRODUCTION-CALL.md               803e1047c9fcb186be4b4c5f8d16966db4ee4a9a00e252e42a8f01eb1d38ac83
attempts.py                        1edee542a8ecfa974694a8dbc807b706bb0b0aaf767cf3213f002ffed70f36ab
build_package.py                   8fb3659b70ba193adb50249603a73ba4e69384c37c857589bb3085a5d22443e8
capture_exposure.py                4a3cd9c235b499dff5430731c0fe867147ad799d7e6b3512febd9587feb1a90d
corpus/MANIFEST.json               fa67e35a7b7fb0c4b79f467cda6708226a4f0fab97e6116ed2ef69655b642c47
corpus/build_corpus.py             2d3ce23b80e9de7b25679e1a0eb81f4da62b058dc3dd15b466f2983306c87ec3
corpus/sources.json                7548856806ec771d973789c5e62d1cf8101976255ddbcae474d0f290e6d45b30
corpus/verify_shipped.py           943ebf0f6051a6b7c822378430a5e482b9e02b11de799a420b1bf9c838748749
exposure/exposure-2026-09-07.json  837fb43a3f9f5ddeddcd06372759c796d2df91ba958d12b269b0de2c7ccb2624
measure_cost.py                    4b8bdd95c6fcbc37fd557ff81041e0af28202bf4816ef34e5e458e9e8bdedba9
measure_divergence.py              d1dc9c7630e4b5c36231dd1a8ff7c044355463349ab6f674e390f2c63969711f
measure_hardware.py                9686200fc21b08e1ef0cfeb14f7ecda9733bc34296e0318b7e63c4f390b6effc
measure_storage.py                 1254e4049813bd28ef2064f2252bcc5983e6d2bbac22825bf445ff1f4e0895c5
reproduce_findings.py              d9c6be8882464a59e054d525b6e9970c02bb4f4b34be584cc403826cd0b39f25
runs/det-1/run.json                97a0318343b2fa60a072fd4339520b124c13e1b3fab62a5148dc5a8f60e2d816
seed_sensitivity.py                1012eb90d895146cac6d5f212ec18bc3012bc1e12176cb8918b83ea4563c24f5
train.py                           ebd61532782573a04aca8ab5d526ab6d233c450963ac111460f2d5d86f81d2fe
verify_package.py                  ed4d6d2a179169720fba28ef59769dc14e59cf9d207d617ad0c4aa75e32d0410
withdrawn_claims.py                105fcff6dfc9d44f7eacced14169b67396a5a9d0f1da01d097f13b78b777f4bd
```

## 4. ⚠️ Unchanged

Everything v29 committed that is not named above is committed here at the same bytes. No claim v29
made is withdrawn.

## 5. ⛔ What this version does NOT do

It does not move the close date, and it does not extend the window to make up for the time the
package could not be checked. The report states that period instead.

It does not publish the target, and it does not ship v5, v8 or v9.

It does not change the reproduction call, the training script, the corpus or the reference run.

It does not make the control suite pass inside the package; the suite runs over the source tree.

It does not change the call's references to the package verifier and to EXPECTED.json, which a
target-free package does not carry: the verifier runs from the source tree, and EXPECTED.json belongs to
the package published with the target once a reproducer has committed.

It does not build the synthetic draft of v28 §2i, and does not add the control v28 §5 left for later.

It does not resolve blocks 964878 and 964881 (§2e).

It does not re-pin the deposit, the manuscript, or anything outside this study folder.

It makes no claim about what any of these controls would find on a tree other than this one.
