# Pre-registration v29 — confirming v28, and repairing the packager

**Status: until this document is signed and its proof anchors, it changes nothing. Once it is signed
and anchored, its §2d table makes v28 CONFIRMED and the digest check applies this version's pins; this
version is itself in force once a later version's §2d table names its blocks.** That sentence is written
to be true before and after signing.

## 1. ⛔ Why this version exists

**First, v28 is confirmed.** v28 was signed on 29 October 2026, and both its proofs landed in Bitcoin
block **973704**. By this protocol's own rule a version's claim about its own anchor is not evidence;
only a later version's table settles it. §2d carries the height, and v28 is PROVISIONAL until this
document is signed and anchored.

**Second, no package a reproducer can verify has been published at any point in the window.** The
published `package/` lost its `SHA256SUMS` at 18:24 UTC on 6 September 2026 (6e81665) and gained
`DO-NOT-USE-THIS-BUILD.md` two minutes later (b3295cd), so step 1 of the reproduction call cannot pass.
The call gained its reporting address and its close date at 19:22 UTC the same day (3029912). The
rebuild was then held while a replacement was prepared, as the commit that published v15 to v24 says
(028350b, 27 September 2026). The replacement could not have been built with the packager pinned
since v18 (signed 14 September 2026): run on 14 November 2026 on an untouched tree at 5141cd5, whose
30 pinned files all match v28's pins, `build_package.py` raised an exception before writing anything.
Recorded in `FINDING-2026-11-14-packager-cannot-run.md`; repaired in §2a.

**Third, the close date was no longer stated where the publishing build reads it.** §2b.

## 2. ⛔ What was wrong, and is repaired under this version

### 2a. ⛔ `build_package.py` reads the governing document as one path

`check_commitments.governing()` returns a pair whose first member lists every signed, anchored version
as `(version, name, pinned)`. `main()` took the newest by sorting that list; `reference_run()` and
`publication_preconditions()` called `.read_text()` on the list itself, and the first of them runs at
import, so the script raised `AttributeError: 'list' object has no attribute 'read_text'` before
writing anything. One function, `_governing_document()`, now turns the list into the newest version's
path, and all three readers go through it, so they cannot name different documents. Nothing else in
the script changes.

### 2b. ⚠️ the close date, restated so the publishing build can bind it

**The close date is unchanged: 7 December 2026**, as carried by v15, v16, v17 and v18 and as published
in the reproduction call. `build_package.py --publishing` reads the date out of the governing
document and refuses a `REGISTRATION.json` that disagrees with it. v19 to v28 did not restate the date
in a form it reads, so with any of them governing the publishing build would refuse on an unreadable
date. This sentence is that statement. It moves nothing; it is the same date.

### 2c. ⚠️ what the package is, once built

The package is the target-free one: `build_package.py --publishing` without `--with-target`, so it
carries `NO-TARGET.md` and no `EXPECTED.json`, as the reproduction call asks a reproducer to commit
before seeing the target. Nothing in this version changes what the package contains.

### 2d. ⛔ ANCHOR FACTS — monotonic

Each listed height must still carry the listed merkle root; new heights are permitted, and later
anchoring adds rather than contradicts. **The row for 973704 makes v28 CONFIRMED.** Every height v28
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
```

### 2e. ⚠️ two rows of this table still have no surviving proof behind them

Blocks **964878** and **964881** are carried, as v28 §2e carried them, and no proof in this folder names
either. `pin_anchors.py --verify` refuses on them, and that is not overridden here.

### 2f. ⛔ the control suite: v28's two runs, and this draft's

**v28's final-draft run and its first post-anchor run**, which v28 §2f leaves to this section to name,
are recorded in `SIGNING-RECORD-v28.md`:

```
final draft, before signing (29 October 2026)
  CONTROL-SUITE-VERDICT.json   sha256 9422e9b7a2e0ccdf73d4ce0fef4e42838c57f6cf09549fa106d78463b616b747
  tree_digest                     175e3cac36282336
  77 of 77 declared attacks measured; 77 refused; positive control failed (the draft window)

first run after v28 anchored (29 October 2026)
  CONTROL-SUITE-VERDICT.json   sha256 814f9889b6ba7338bd9fddd1690b8f9c91acc844e01874df0bfeddc5739d0876
  tree_digest                     a6f45fd3357f757f
  68 of 77 declared attacks measured; 68 refused, 0 accepted that should not have been;
  9 not measured (the draft-window attacks, with no draft present); positive control passed
```

The second is v27's and v28's positive-control check (v28 §2f), and it passed.

**This draft's run.** Measured on 14 November 2026 by `python test_controls.py` over this draft before
this paragraph was written (a document cannot carry the digest of its own final bytes, so the run is of
the draft with this paragraph unfilled; nothing else changed between the run and this text).

```
CONTROL-SUITE-VERDICT.json   sha256 14194c8d4e75df2d6d008341e0f859990c53d46161045e6aa999cfba84a62fae
  tree_digest                     4fe672b4b2860fa2
  headline                        77 of 77 declared attacks measured; 77 refused, 0 accepted that
                                  should not have been, 0 refused for the wrong reason; 0 not measured
  hygiene_failed                  false
  security_ok                     true
  positive_control_failed         true     (liveness_ok false -- see below)
```

⚠️ **The positive control fails, and it is expected to in this window and nowhere else**, as in v27 and
v28: `check_commitments.py` refuses the real tree because the repaired `build_package.py` no longer
matches v28's pin and this document is present with no proof binding it. Both clear when this version
is signed and its proof anchors. **A positive control that still fails after anchoring is a finding
against this version, not a window effect.** The first run after this version anchors is that check.

**The run that covers this text.** Filling this paragraph changed the tree, so the suite is run again
over the final draft before signing; that run's verdict digest and tree digest are recorded in
`SIGNING-RECORD-v29.md` at signing, and the next version's §2f names them. This document is not edited
after that run.

### 2g. ⛔ v28's repairs are carried at v28's bytes

v28 repaired `pin_anchors.py`, `prepare_anchor.py`, `check_commitments.py`, `anchor_status.py` and
`test_controls.py` (v28 §2a-§2c, §2g). v28 is PROVISIONAL, so the versions in force (to v27) still give
the older bytes for those five. This version names them here as rows it commits, at the bytes v28
committed. Once this version is signed and anchored, its §2d table makes v28 CONFIRMED and the two
agree. The two rows v28 carried at v27's bytes (v28 §2h) now restate a pin in force, because v27 is.

## 3. ⛔ What is committed, by DIGEST

### 3a. The tools, the key, and every other path the composed history pins, at the bytes this version commits

One row is a repair: **`build_package.py`** carries §2a. Five are v28's repairs carried at v28's bytes
(§2g). The other twenty-four rows restate. `REVIEW-SHIP-LIST.json` stays unpinned (v27 §2b), and so does
`REGISTRATION.json`, which the publishing build checks against §2b rather than against a digest.

**This version commits exactly 30 file pins, and the sorted pinned names hash to 968b5635c5e00e030a6f12da305fdae3b977327e5adfa484331cd48888f3926e.**

The membership digest is computed from the names this version INTENDS to commit -- v28's set,
unchanged, because this version moves one digest and no name.

Every digest below was written from the bytes on disk by `prepare_anchor.py --repin`, never typed.

```
PUBKEY.asc                         88f9a69659c87a898c6a4408d28e69520306b6916744642f60519469cbb24273
anchor_status.py                   580ac38e95b4d41d215944e9f2cc7a0b5aaa95db821f055d4273d10cf706a736
build_review_packet.py             6ae679a3f70416029ee8050f42c162c0d076fd112a36910586cffbb70d28c620
check_commitments.py               9223d48bf77df1bd90c68d393873877f877b73cfaa128ba46c3b1083bf63c045
check_signature.py                 46bed0e0d35f1c192ad984f7be470a5acefe624e33d5f3ea5e11f2259728fff3
ots_verify.py                      2c5676b0518aca1b36af6899b71a326c73a5253e6593a7cc1f1ea266ea7290ee
pin_anchors.py                     1e1692b22a9f334b5d95504543782496d2c74ee95eff8e871d38493f30f54fdf
prepare_anchor.py                  77308afe5adfe36099bd4bf42413b53e809aa9b22ab7ff970049f6d739730f14
test_controls.py                   0796993a13156f24f59324f181a7fd3a32c0358f031bf60321c5d59d68fdf7c9
DISTRIBUTION-PLAN.md               6a1851278f20a89328cd5ffccb0359ee97d0ebbfc6e39147feea3b734fb2cb89
HOW-TO-RECHECK-THE-ANCHORS.md      403526de7aeaa22a73ddcc0df24350898a43a455beb97357c63e1f1d21d04233
REPRODUCTION-CALL.md               803e1047c9fcb186be4b4c5f8d16966db4ee4a9a00e252e42a8f01eb1d38ac83
attempts.py                        1edee542a8ecfa974694a8dbc807b706bb0b0aaf767cf3213f002ffed70f36ab
build_package.py                   164e596868b97a3bfe29e33c81e25e5dab9550f2de44fdffd79bdd423ac55e2f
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

Everything v28 committed that is not named above is committed here at the same bytes. No claim v28
made is withdrawn.

## 5. ⛔ What this version does NOT do

It does not move the close date, and it does not extend the window to make up for the time the
package could not be checked. The report states that period instead.

It does not publish the target.

It does not change `REPRODUCTION-CALL.md`, `train.py`, the corpus or the reference run.

It does not build the synthetic draft of v28 §2i, and does not add the control v28 §5 left for later.

It does not resolve blocks 964878 and 964881 (§2e).

It does not re-pin the deposit, the manuscript, or anything outside this study folder.

It makes no claim about what any of these controls would find on a tree other than this one.
