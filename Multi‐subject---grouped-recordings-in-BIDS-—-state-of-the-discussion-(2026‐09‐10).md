Claude session: https://claude.ai/code/session_01AJnzbvXRJk2xtQerZZcuCv .

*A review of BIDS issues, PRs, BEPs, docs and neighbouring standards (NWB `ndx-multisubjects`, `ndx-pose`) on how to structure and annotate recordings that involve **more than one subject at a time**: hyperscanning, dyads, social/collective animal behaviour, group-housed cages, and cohort-level aggregates.*

Compiled 2026-09-10. All links are to the primary discussion so they can be followed up directly.

---

## 0. TL;DR

* BIDS has **no standardised way to say "this file belongs to these N subjects"**. The path grammar hardwires one subject per file: *"For a data file that was collected in a given session from a given subject, the filename MUST begin with the string `sub-<label>_ses-<label>`"* (`src/common-principles.md`). Everything else is a workaround.
* The community has converged, informally, on **two workarounds**, both documented in the [BIDS FAQ](https://bids.neuroimaging.io/faq/general.html#how-should-i-organize-data-for-hyperscanning-data): a **shared `ses-` label** as the join key (`sub-01/ses-dyadic1/`, `sub-02/ses-dyadic1/`) or a **shared `acq-` label** (`acq-dyad001`) when `ses-` is already spent on longitudinal structure. Neither is machine-checkable, and neither answers *where the one shared artefact (the joint video, the joint annotation, the interbrain derivative) lives*.
* The problem decomposes into **five separate sub-problems** that are usually conflated in the threads: (a) **grouping** — which subjects form the unit; (b) **placement** — where a genuinely shared file lives; (c) **referencing** — how per-subject files point at it; (d) **synchronisation** — clock alignment; (e) **attribution inside a shared file** — which track/channel/ROI is which subject. Only (d) has a live, concrete proposal ([#2362](https://github.com/bids-standard/bids-specification/issues/2362) → [PR #2441](https://github.com/bids-standard/bids-specification/pull/2441)).
* **BIDS already has three precedents for "a directory of data that is not under `sub-`"**: `stimuli/` (opaque today, being formalised by BEP044), `phenotype/` (now a *datatype without a subject/session parent*, [#1828](https://github.com/bids-standard/bids-specification/issues/1828) → merged [PR #2050](https://github.com/bids-standard/bids-specification/pull/2050)), and `tpl-<label>/cohort-<label>/` in derivatives ([atlas.md](https://bids-specification.readthedocs.io/en/stable/derivatives/atlas.html), [PR #2287](https://github.com/bids-standard/bids-specification/pull/2287)). **The `phenotype/` precedent is the strongest argument for the "top-level `beh/`" idea** — the mechanism is already in the schema.
* **BEP047** ([PR #2231](https://github.com/bids-standard/bids-specification/pull/2231)) is entirely `sub-`-scoped as written: entities are `task`/`acq`/`run`/`recording`/`split`, files live in `sub-*/[ses-*/]beh/`, and the [example dataset](https://github.com/bids-standard/bids-examples/pull/523) has no multi-subject case. A single camera filming two animals has **no legal home** today. This is the concrete forcing function.
* **NWB has just hit the same wall and answered it with a table**: [`ndx-multisubjects`](https://github.com/nehatk17/ndx-multisubjects) adds a `SubjectsTable` (a `DynamicTable` of subjects, incl. an `individual_subj_link` column pointing to per-subject NWB files) plus a `SelectSubjectsContainer` that attaches data to a *subset* of rows via `DynamicTableRegion`. Translated into BIDS idiom this is: **a root-level `<unit>s.tsv` join table + a per-file metadata field naming the participating subjects** — which is cheap, additive, and BIDS-1.x-compatible.
* **BIDS 2.0 already has the general fix on the table**: [bids-2-devel#54](https://github.com/bids-standard/bids-2-devel/issues/54) (declare the folder layout instead of hardcoding `sub-/ses-`) with a draft implementation in [PR #1809](https://github.com/bids-standard/bids-specification/pull/1809). That is what would make `ses-` (or `cohort-`, or `group-`) a *leading* directory level legally, rather than by convention.

---

## 1. What BIDS can express today

### 1.1 The hard constraint

`src/common-principles.md` (Filenames):

> For a data file that was collected in a given session from a given subject, the filename MUST begin with the string `sub-<label>_ses-<label>`.

and the directory schema (`src/schema/rules/directories.yaml`) only allows these non-`sub-` top-level directories: `code/`, `derivatives/`, `docs/`, `logs/`, `phenotype/`, `rawbids/`, `sourcedata/`, `stimuli/`, plus `tpl-<label>/` (with `cohort-<label>/` beneath it) in derivatives. Of these, `phenotype/` is the only one whose *contents are BIDS-validated files that span subjects*.

### 1.2 The two accepted workarounds (FAQ)

From [BIDS FAQ → "How should I organize data for hyperscanning data?"](https://bids.neuroimaging.io/faq/general.html#how-should-i-organize-data-for-hyperscanning-data), which is the codification of [#402](https://github.com/bids-standard/bids-specification/issues/402):

```
sub-01/ses-dyadic1/func/sub-01_ses-dyadic1_*
sub-02/ses-dyadic1/func/sub-02_ses-dyadic1_*
sub-03/ses-dyadic2/func/sub-03_ses-dyadic2_*
```

and, for longitudinal designs where `ses-` is already taken ([Neurostars](https://neurostars.org/t/bids-structure-for-longitudinal-dyadic-data/26173)):

```
sub-S001/ses-1/func/sub-S001_ses-1_task-video_acq-dyad001_bold.nii.gz
sub-S002/ses-1/func/sub-S002_ses-1_task-video_acq-dyad001_bold.nii.gz
```

Both overload an entity whose definition says nothing about grouping. Neither is validated. The FAQ also links the original mailing-list threads: [2017 hyperscanning proposal](https://groups.google.com/d/msg/bids-discussion/53i7ZKSo8eo/i3bTw96TCAAJ) and [the thread Robert Oostenveld cites](https://groups.google.com/g/bids-discussion/c/v660DuzOf3w/m/q-0PLHt5BgAJ).

### 1.3 Mechanisms that already exist and are being (ab)used

| Mechanism | Where | What it buys | What it does not do |
|---|---|---|---|
| `participants.tsv` custom columns (`dyad_id`, `group`, `role`) | root | grouping, validator-clean today | no placement, no typing, no schema |
| `samples.tsv` (`sample_id`, `participant_id`, `sample_type`, `derived_from`) | root | **precedent for a root-level join table with a FK to `participant_id`** | is *within*-subject (subject → samples), the inverse of what is needed |
| `scans.tsv` `acq_time` | per subject/session | de-facto synchronisation channel | no `duration`/`end_time` ⇒ concurrency not computable ([#86](https://github.com/bids-standard/bids-specification/issues/86), [#2362](https://github.com/bids-standard/bids-specification/issues/2362)) |
| Inheritance principle | root/`sub-`/`ses-` | one shared `task-X_events.tsv` at root serves all subjects (Taylor Salo's suggestion in [#402](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-678264470)) | only for sidecar-like TSV/JSON, not for a 40 GB video |
| `stimuli/` | root | subject-agnostic shared media, referenced from `events.tsv` | opaque today; only for *what was shown*, not *what was recorded* |
| `phenotype/` | root | **a datatype directory with no subject/session parent** — [#1828](https://github.com/bids-standard/bids-specification/issues/1828), merged in [PR #2050](https://github.com/bids-standard/bids-specification/pull/2050) | tabular only |
| `tpl-<label>/cohort-<label>/` | derivatives | a *subject-set* entity that is a real directory level | defined only for templates/atlases |
| BIDS URIs (`bids::…`), `Sources`, `IntendedFor` | sidecars | cross-file references without symlinks ([#526](https://github.com/bids-standard/bids-specification/issues/526) rejected symlinks: "not generally available across file systems") | no discoverability; no "these subjects" semantics |
| `DatasetType: "study"` + `rawbids/` | root | study-level container above the raw dataset | not a within-dataset grouping mechanism |

### 1.4 `cohort-` today — and why it is tempting

`src/schema/objects/entities.yaml`:

> **cohort** — *A set of subjects sharing one or more common characteristics.* In the context of a template, the `cohort-<label>` entity identifies a subset of subjects or sessions that were used to construct template variations.

So the *generic* definition is already "a set of subjects"; only the *elaboration* is template-specific. [PR #2287](https://github.com/bids-standard/bids-specification/pull/2287) (BEP038, milestone 1.11.2) adds `templates.tsv` at the derivative root and `cohorts.tsv` inside `tpl-<label>/`, with `template_id`/`cohort_id` columns — i.e. **the entity-table pattern (`participants.tsv` ↔ `sub-`, `sessions.tsv` ↔ `ses-`) is being extended to `cohort-`**. That is exactly the shape a raw-data grouping table would need. (The 2287 thread itself is mostly about licences; the structural argument is in the description and in the umbrella [PR #2286](https://github.com/bids-standard/bids-specification/pull/2286), see also [#2283](https://github.com/bids-standard/bids-specification/issues/2283), [#2285](https://github.com/bids-standard/bids-specification/issues/2285).)

Caveat raised implicitly across the threads: `cohort-` currently means *"subjects who contributed to this template"*, a derivative-only, aggregation-flavoured meaning. Reusing it for *"subjects co-present in this recording"* overloads it in the same way `ses-dyadic1` overloads `ses-`. A distinct label (`group-`, `dyad-`, `unit-`) avoids that, at the cost of one more entity.

---

## 2. The five sub-problems (why the threads keep talking past each other)

| # | Sub-problem | Concrete question | Live proposals |
|---|---|---|---|
| **a** | **Grouping** | Which subjects constitute the recording unit? | `dyad_id` column in `participants.tsv` ([anna-monnier proposal](https://github.com/anna-monnier/hyperscanning-bids-proposal), [#402 comment](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-4682070109)); shared `ses-`/`acq-` label (FAQ); `cohorts.tsv` ([#2287](https://github.com/bids-standard/bids-specification/pull/2287), [#402 comment](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-4025600332)) |
| **b** | **Placement** | Where does the *one* joint video / joint events file live? | `sourcedata/` (status quo, [#402](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-678264470)); `derivatives/<x>/dyad-001/` (anna-monnier); top-level datatype à la `phenotype/` ([#1828](https://github.com/bids-standard/bids-specification/issues/1828)/[#2050](https://github.com/bids-standard/bids-specification/pull/2050)); flexible layout ([bids-2-devel#54](https://github.com/bids-standard/bids-2-devel/issues/54), [#1809](https://github.com/bids-standard/bids-specification/pull/1809)) |
| **c** | **Referencing** | How does `sub-01`'s tree point at it (and vice versa)? | BIDS URIs / `Sources`; `stim_id` column pattern from BEP044; inheritance |
| **d** | **Synchronisation** | Were these actually simultaneous, and how do I align them? | [#86](https://github.com/bids-standard/bids-specification/issues/86); **[#2362](https://github.com/bids-standard/bids-specification/issues/2362) → [PR #2441](https://github.com/bids-standard/bids-specification/pull/2441)** (`scans.tsv` RECOMMENDED→REQUIRED for concurrency, add `duration`); XDF/LSL, [OpenSync](https://github.com/moeinrazavi/OpenSync) as prior art ([#86 comment](https://github.com/bids-standard/bids-specification/issues/86#issuecomment-1343222293)) |
| **e** | **Attribution inside a file** | Which track / channel / bounding box / ROI is `sub-02`? | nothing in BIDS; `channels.tsv` is the nearest analogue; NWB solves it with `DynamicTableRegion` (`ndx-multisubjects`) |

A proposal that solves (a) but not (b) — e.g. `dyad_id` alone — leaves the joint video in `sourcedata/`, which is what people do today and why the topic keeps reopening after 6 years.

---

## 3. Issue-by-issue review — `bids-specification`

### 3.1 The hyperscanning thread

**[#402 — hyperscanning data storage](https://github.com/bids-standard/bids-specification/issues/402)** (open since 2020-01-31, 17 comments, still active as of 2026-06). The canonical thread. Arc:

1. *"the unit of hyperscanning design is dyadic … most BIDS specifications' unit are individual"* — the framing that has never been resolved.
2. [yarikoptic](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-581059136): put all participants of one hyperscanning session under the same session, "and have minimally sufficient way to group them properly".
3. [effigies](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-581477927): *"You can't invert the `sub-*/ses-*` directory structure"* → `ses-dyadic1`. **This is the single most-cited answer in BIDS on the topic** (3 reactions, quoted in the FAQ and in BEP030/fNIRS discussions).
4. Original poster raises the real blocker: the shared naturalistic **video** is large; storing it twice is a waste → proposes a parallel `dyadicdata/` tree.
5. [tsalo](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-678264470): video isn't in the spec → `sourcedata/`; use inheritance for shared `events.tsv` at root. **BEP047 is precisely what removes premise "video isn't in the spec".**
6. [rob-luke](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-797821843) (BEP030/fNIRS, 2021): hyperscanning is cross-modality; *"I think we will avoid putting an explicit definition of hyperscanning into BEP30 as this would lock us into a specific scheme and may complicate a common hyperscanning BEP in the future."* → deliberately deferred to a future cross-cutting BEP that never materialised.
7. 2023: [Remi-Gau](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-1627846869) adds the FAQ entry — the de-facto standard.
8. 2026-03: [yarikoptic](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-4025600332) connects it to the `cohort-` entity and `cohorts.tsv` ([#2287](https://github.com/bids-standard/bids-specification/pull/2287)).
9. 2026-04: [cross-links](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-4193291443) to [#1771](https://github.com/bids-standard/bids-specification/issues/1771) (videos of groups) and [ndx-multisubjects](https://github.com/bids-standard/bids-specification/issues/2057#issuecomment-3307788332).
10. 2026-06: [anna-monnier](https://github.com/bids-standard/bids-specification/issues/402#issuecomment-4682070109) (mother–child EEG+video dyads, autism) posts a **worked minimal implementation**: [`anna-monnier/hyperscanning-bids-proposal`](https://github.com/anna-monnier/hyperscanning-bids-proposal) — `dyad_id` column in `participants.tsv`; raw dyad video in `sourcedata/`; segmented video in `derivatives/video-segmented/dyad-001/`; per-subject pose in `derivatives/openpose/sub-001/motion/`; dyad annotations in `derivatives/video-annotation/dyad-001/`. Explicitly rejects `ses-dyadic1` ("conflicts with longitudinal") and `acq-dyad001`. Its own "open questions" table lists *behavioural video organisation* and *behavioural annotations* as **pending** — i.e. the raw-data placement problem is acknowledged as unsolved even by the people shipping a workaround.

**[#86 — SimultaneousRecording and SimultaneousRecordingWith](https://github.com/bids-standard/bids-specification/issues/86)** (open since 2018, 18 comments). Proposed dataset-level and file-level fields to declare simultaneity. Outcome: mostly rejected as redundant (`channels.tsv`, `*ChannelCount`), with Robert Oostenveld's decisive [hand-drawn timeline argument](https://github.com/bids-standard/bids-specification/issues/86#issuecomment-558603340) that a flat list can't represent partially-overlapping streams from 4 devices, and Dora Hermes' point that simultaneity is a *within-session* property, not a dataset property. Yarik's [comment](https://github.com/bids-standard/bids-specification/issues/86#issuecomment-557923527) — *add `end_time`/`duration` to `scans.tsv` and you can compute overlap* — is the seed of #2362. Also collects XDF/LSL and OpenSync as prior art, and the observation that a notion of **clocks with (linear) offset+slope** is unavoidable.

**[#2362 — Explicitly support concurrently-acquired data with `scans.tsv`](https://github.com/bids-standard/bids-specification/issues/2362)** (open 2026-03, from the BEP045/physio group; implemented in **[PR #2441](https://github.com/bids-standard/bids-specification/pull/2441)**). Three asks: document concurrency in `scans.tsv`; raise `scans.tsv` to RECOMMENDED (REQUIRED with `acq_time` + `duration` when data are concurrent); add a `duration` column. Crucially it names hyperscanning explicitly: *"we further note that this could be useful for cases where documenting **cross-participant concurrency** may be relevant, i.e. hyperscanning."* And it draws the right line: *"`scans.tsv` is better used to **find** concurrent files than to **align** concurrent files"*. **This is the one live PR that directly advances sub-problem (d), and it should be the anchor for any multi-subject proposal** — but note `scans.tsv` is per-subject, so cross-subject concurrency still requires joining N subjects' `scans.tsv` files on wall-clock time (fine for "find", and it is the only mechanism that works without any new entity).

### 3.2 Video / behaviour — where the pressure actually comes from

**[#1771 — BEP for audio/video capture of behaving subjects](https://github.com/bids-standard/bids-specification/issues/1771)** (open, 84 comments; the BEP047 origin issue, filed by bendichter). Scope as filed: `<matches>_behcapture.<ext>` under `<datatype>/`, `recording-` for multiple angles, `split-` for long recordings, start times in `scans.tsv`, and explicitly **excludes** pose/eye-tracking/segmentation as derived. Multi-subject is not in the original scope; it arrives via the animal-behaviour use cases.

**[PR #2231 — BEP047](https://github.com/bids-standard/bids-specification/pull/2231)** ([rendered](https://bids-specification--2231.org.readthedocs.build/en/2231/modality-specific-files/behavioral-experiments.html), [examples PR #523](https://github.com/bids-standard/bids-examples/pull/523)). Now the single canonical PR (it absorbed [#2367](https://github.com/bids-standard/bids-specification/pull/2367) and superseded [#2230](https://github.com/bids-standard/bids-specification/pull/2230)); adds `src/appendices/media-files.md` shared with BEP044 plus `_audio`/`_video`/`_audiovideo`/`_image` in `beh/`. Relevant findings:

* Layout is strictly `sub-<label>/[ses-<label>/]beh/…`; allowed entities `task`, `acq`, `run`, `recording`, `split`. **There is no entity or metadata field that admits a second subject.** A `recording-room` camera that sees two animals is currently mislabelled as `sub-01`'s data.
* The use cases piling up in the thread are exactly the multi-subject ones: [epilepsy monitoring video alongside iEEG](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-4633300759), [rodent face/whisker cameras](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-4633360812), [Balinese performance recordings with subtitles](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-4694273286), pose-estimation training frames.
* [CodyCBakerPhD, 2026-09-03](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-5530073431) asks the multi-camera alignment question; [answer](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-5531282676): `scans.tsv` `acq_time` — again converging on #2362.
* The **organisational-principle fight** that this PR triggered — satra: *"if `beh` contains different types of acquisitions about subject behavior then `func` should not just be BOLD and ASL"*; oesteban: *"BIDS seems to be choosing to define differences between modalities so data type folders and suffixes end up encoding the same thing"* — was moved to **[#2296](https://github.com/bids-standard/bids-specification/issues/2296)** (*Provide clarification on current ambiguity in data_type folder names (`beh/` and `func/` in particular)*). satra's framing is directly relevant to a top-level `beh/`: *"people coming to this will see **two conflicting grouping mechanisms**"*. Any "shared `beh/` at the top" proposal must answer #2296 first, or it will be relitigated there.
* Yarik's redirect in that thread is the procedural precedent: folder-organisation questions belong in [bids-2-devel `label:folder-structure`](https://github.com/bids-standard/bids-2-devel/issues?q=is%3Aissue+label%3Afolder-structure), and BEPs should stay aligned with the current state.

**[#2057 — Motion trajectories & pose extracted data for animal beh research](https://github.com/bids-standard/bids-specification/issues/2057)** (open, 15 comments) — **the most substantive multi-subject discussion in the repo after #402**, because the tooling people showed up:

* [niksirbi (movement)](https://github.com/bids-standard/bids-specification/issues/2057#issuecomment-2863059031) names it as the **Major** limitation of Motion-BIDS: *"The spec currently supports only single-subject data, which reflects a broader limitation in BIDS and NWB (where the subject is the primary organising unit). This becomes a real challenge for … social interaction (e.g. animal pairs) or collective behaviour (e.g. groups of tens or hundreds)"* — citing [TRex](https://elifesciences.org/articles/64000) and [idtracker.ai](https://idtracker.ai/latest/) where one video contains many individuals. Earlier he notes *"it's not uncommon to track tens or hundreds of individuals at once … it's hard to imagine how that data would fit into ndx-pose or BIDS."*
* [rly (NWB)](https://github.com/bids-standard/bids-specification/issues/2057#issuecomment-2669972178): *"`ndx-pose` (and NWB) does not support handling multiple subjects in a nice way … But I think BIDS also does not currently support handling multiple subjects in a session nicely, **though BIDS 2.0 might change that (`ses-X/sub-Y` organization instead of `sub-Y/ses-X`)**."* — i.e. the NWB side is explicitly waiting on the same layout change the user proposes for BEP047. He also asks whether symlinks are allowed so one NWB file can appear in multiple places; answer: [no, use BIDS URIs](https://github.com/bids-standard/bids-specification/issues/2057#issuecomment-2672585797).
* [robertoostenveld](https://github.com/bids-standard/bids-specification/issues/2057#issuecomment-2863308955) connects multi-animal tracking to hyperscanning and empty-room MEG: *"storing the data is not hard, but **documenting which specific recordings go together and how they are synchronized is not completely resolved in a standard manner**"*, and notes the easy case (one camera array ⇒ frame-synchronous) vs the hard case (two EEG systems with drifting clocks).
* [yarikoptic's 2025-09-18 comment](https://github.com/bids-standard/bids-specification/issues/2057#issuecomment-3307788332) is where **`ndx-multisubjects` enters BIDS discussion**.

**[#2358 — Deprecate `recording-` in favour of `acq-`](https://github.com/bids-standard/bids-specification/issues/2358)** — worth tracking because BEP047 leans on `recording-` for multi-camera setups; if `recording-` goes, the camera/angle dimension needs a home, and that is the same slot a `group-`/`subject-set` entity would compete for.

### 3.3 Shared, non-subject data — the placement precedents

**[#751 — stimuli BEP](https://github.com/bids-standard/bids-specification/issues/751)** (open since 2021, 20 comments) — the thread where the *general* problem was first articulated. Highlights:

* Yarik's argument for `stim-<label>` as a directory-forming entity: *"Having `stim-<label>` directory and `stim-<label>_` filename prefix allows to generalize BIDS dataset layout to cover 'stimuli BIDS datasets', where `stim` entity serves **analog to `sub` entity** we have now."*
* The [subject-specific stimulus problem](https://github.com/bids-standard/bids-specification/issues/751#issuecomment-819421217) (HRTF-individualised sounds) — the mirror image of our problem: a file that belongs to *one* subject but lives in a shared tree. Consensus ([tyarkoni](https://github.com/bids-standard/bids-specification/issues/751#issuecomment-819543357)): **don't put `sub-` in the shared tree's filenames — map with a TSV.** That argument transfers directly: a joint video should *not* be named `sub-01+sub-02_…`; it should carry a table/metadata mapping.
* Yarik's [layout generalisation comment](https://github.com/bids-standard/bids-specification/issues/751#issuecomment-820800800) — declare the hierarchy in `dataset_description.json` as a list of entities, e.g. `["subject","[session]"]`, `["stimulus"]`, `["tissue","cell"]` — is the direct ancestor of [bids-2-devel#54](https://github.com/bids-standard/bids-2-devel/issues/54) and [PR #1809](https://github.com/bids-standard/bids-specification/pull/1809), and of the `<entity:plural>.tsv` summary-table pattern (`participants.tsv` → `stimuli.tsv` → `cohorts.tsv`).

**[PR #2022 — BEP044 Stim-BIDS](https://github.com/bids-standard/bids-specification/pull/2022)** ([rendered](https://bids-specification--2022.org.readthedocs.build/en/2022/modality-agnostic-files/stimuli.html), milestone 1.12.0, [examples PR #433](https://github.com/bids-standard/bids-examples/pull/433)). What it establishes that is reusable for multi-subject data:

* A **top-level, subject-free tree with its own entity and its own root table**: `stimuli/` + `stimuli.tsv` (`stimulus_id` first column) + `annotations.tsv` (`annot_id`), with scoped sub-tables in subdirectories and inheritance-style override.
* **Reference-by-id from subject-scoped files**: a `stim_id` column in `events.tsv`. This is the pattern to copy for "this event refers to that shared recording".
* A dedicated annotation entity `annot-<label>` for multiple annotation sets over the same media (`stim-tone01_annot-pitch_events.tsv`) — directly applicable to multiple annotators / multiple animals annotated on one video.
* Known issue noted in the PR: *"the validator fails because extensions in `/src/schema/rules/files/raw` require `datatype`. Stimuli might be a special data type that can only be present at the root of the dataset."* — **exactly the schema obstacle a top-level `beh/` would hit**, and exactly the obstacle `phenotype/` already cleared.
* BEP044 ↔ BEP047 convergence is already happening: shared `src/appendices/media-files.md`, aligned extensions/codecs, [side-by-side comparison](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-3715196413). Open divergence: `split-` (BEP047, temporal) vs `part-` (BEP044, semantic).

**[#1828 → PR #2050 — `phenotype/` as a datatype with no subject/session parent](https://github.com/bids-standard/bids-specification/issues/1828)** (closed/merged 2025-05). effigies: *"I would suggest classifying `phenotype` as a datatype, **distinct from other datatypes only in that it spans multiple subjects, and so the subject and session entities do not apply**. … The alternative is to consider phenotype a completely unique category of thing, and all implementations will need special code for handling it."* In the current schema this shows up as `datatype == 'phenotype'` rules in `rules/checks/phenotype.yaml`, `rules/sidecars/phenotype.yaml`, `rules/tabular_data/modality_agnostic.yaml` and a `phenotype` entry in `directories.yaml` at three levels. **This is the mechanism the "top-level `beh/`" idea needs, already merged and in production.**

**[PR #2123 — BEP036 Phenotypic data](https://github.com/bids-standard/bids-specification/pull/2123)** ([rendered](https://bids-specification--2123.org.readthedocs.build/en/2123/), milestone 1.12.0, [examples PR #465](https://github.com/bids-standard/bids-examples/pull/465)). The relevant design content for us:

* `phenotype/tool-<ToolName>_phenotype.tsv|.json` — a **root-level, cross-subject, per-instrument table**, with `participant_id` (+ `session_id` for multi-session) as REQUIRED columns and an explicit **`IndexColumns`** declaration in the sidecar (typically `["participant_id","session_id"]`).
* Multi-session data are aggregated into one long-format table rather than split per session, with `n/a` for missing cells.
* `AdditionalValidation` key in `dataset_description.json`.

`IndexColumns` is quietly the most transferable idea here: **it is a generic, declarative way to say "the identity of a row in this table is this tuple of columns"**. A `groups.tsv`/`cohorts.tsv` with `IndexColumns: ["group_id","participant_id"]` would be a natural sibling, and the phenotype rules show the validator can already be taught such tables.

**Other placement threads**: [#1284 What directories can be at the top level](https://github.com/bids-standard/bids-specification/issues/1284) (closed), [#1882 `rawdata` & root dataset](https://github.com/bids-standard/bids-specification/issues/1882) (closed; resolved by the `DatasetType: "study"` + `rawbids/` convention now in `common-principles.md`), [#935 How to split large datasets](https://github.com/bids-standard/bids-specification/issues/935) (open), [#526 Symbolic linking within datasets](https://github.com/bids-standard/bids-specification/issues/526) (closed — symlinks are out, so **duplication vs. reference-by-URI is the only axis**).

### 3.4 Aggregate / group-level outputs (the other meaning of "multi-subject")

* [#1604 — BEP017 relationship matrices](https://github.com/bids-standard/bids-specification/issues/1604) — group-level connectivity/relationship matrices; the natural home for interbrain connectivity (PLV/wPLI across a dyad), which anna-monnier currently keeps local as "future BEP".
* [#880 — BEP for participant-level "mega-analysis"](https://github.com/bids-standard/bids-specification/issues/880) / [BEP035](https://bids.neuroimaging.io/extensions/beps/bep_035.html) (mega-analyses, leads Gallitto/Kincses/Spisak) — cross-*dataset* aggregation; per [bids-2-devel#54](https://github.com/bids-standard/bids-2-devel/issues/54) it proposed a **`study-` entity at top level with a `studies.tsv`**, i.e. yet another instance of "new top-level entity + its plural table".
* `tpl-`/`cohort-` in [atlas.md](https://bids-specification.readthedocs.io/en/stable/derivatives/atlas.html) — the merged example of an aggregate entity with its own directory level, explicitly designed *"substituting `tpl` for `sub` and `cohort` for `ses`"*.

---

## 4. `bids-2-devel` review

*Caveat: the repo has ~83 issues; the enumeration below covers the topic-relevant ones found via the `folder-structure`, `modularity` and `entities` labels plus keyword sweeps. A handful of numbers in the 22–25 / 50–53 / 82–87 ranges were not individually inspected.*

### 4.1 The core cluster — [`label:folder-structure`](https://github.com/bids-standard/bids-2-devel/issues?q=is%3Aissue+label%3Afolder-structure)

| Issue | Title | Relevance |
|---|---|---|
| **[#54](https://github.com/bids-standard/bids-2-devel/issues/54)** | Make it possible to specify folders layout to be other than `sub-{label}/[ses-{label}/]` | **The key issue.** Labels: folder-structure, impact: high, modularity. Draft impl: [PR #1809](https://github.com/bids-standard/bids-specification/pull/1809) (`BIDSEntitiesLayout` in `dataset_description.json`, e.g. `{".": ["subject","[session]","datatype"], "atlases": ["atlas"]}`). Use cases already collected there: multi-site `site-<label>/` (#11), DANDI's session-less layout, BEP038 `atlas-<label>/`, BEP035 `study-`, dataset composition (#59), large stimuli collections, `sample-<label>/` levels with `samples.tsv`. **Adding "multi-subject sessions / `ses-` as leading level" to that list is a one-comment action with high leverage.** |
| **[#43](https://github.com/bids-standard/bids-2-devel/issues/43)** | Restructuring organization for participant level grouping | satra, 2020, impact: high. Proposes reframing the top-level split as **participant vs. aggregate non-individual** rather than raw vs. derivative (templates, group maps, correlations = aggregate). This is the conceptual home for "data that belongs to a set of subjects". |
| [#45](https://github.com/bids-standard/bids-2-devel/issues/45) | Treat associated modalities as independent | affects whether a joint video is "associated with" the EEG or standalone |
| [#11](https://github.com/bids-standard/bids-2-devel/issues/11) | Multi-site/center studies | same shape: a grouping level currently smuggled into `ses-`/`sub-` labels |
| [#93](https://github.com/bids-standard/bids-2-devel/issues/93) | Dissolve (remove) `{datatype}/` level/folder | interacts with a top-level `beh/`: if datatype folders go away, "top-level `beh/`" must be re-expressed as a suffix/entity rule |
| [#72](https://github.com/bids-standard/bids-2-devel/issues/72) / [#55](https://github.com/bids-standard/bids-2-devel/issues/55) / [#28](https://github.com/bids-standard/bids-2-devel/issues/28) / [#37](https://github.com/bids-standard/bids-2-devel/issues/37) | datatype≡modality; modality dirs as entities; one dir per modality; one dir per scan | the same "what is a folder level" question as #2296 |
| [#16](https://github.com/bids-standard/bids-2-devel/issues/16) | Alternative location for raw data (closed) | resolved into `rawbids/` + `DatasetType: study` |

### 4.2 Modularity / composition

* **[#59 — Allow composition of a BIDS dataset from smaller (subj or subj/ses) level](https://github.com/bids-standard/bids-2-devel/issues/59)** — explicitly flags *"how subdatasets reference shared resources (e.g. `stimuli/`) located at top-level datasets"*. A dyad-level video is exactly such a shared resource; whatever answer #59 gets (BIDS URI up the tree, or duplication) applies verbatim.
* [#62 — Use-case(s): BIDS-inspired/like standards](https://github.com/bids-standard/bids-2-devel/issues/62), [#60 — Use-case: AIND schema](https://github.com/bids-standard/bids-2-devel/issues/60), [#74 — Formalize "BIDS Extensions"](https://github.com/bids-standard/bids-2-devel/issues/74) — the "how much can layout vary and still be BIDS" envelope.
* [#65 — Replace "inheritance" with "summarization" principle](https://github.com/bids-standard/bids-2-devel/issues/65) — matters because today the *only* zero-duplication way to share a file across subjects is inheritance.

### 4.3 Tables, entities and naming

* **[#94 — Formalize "summaries" over BIDS concepts on top level](https://github.com/bids-standard/bids-2-devel/issues/94)** — proposes `bids+entities.tsv` / `bids+suffixes.tsv` / `bids+datatypes.tsv`; the `bids+` prefix is chosen precisely to distinguish *summaries* from *entity tables* (`participants.tsv`, `sessions.tsv`). A `groups.tsv`/`cohorts.tsv` would be an **entity table**, not a summary — useful vocabulary when writing the proposal.
* [#69 — Uniformize `.json` for `.tsv`'s first column to be `<entity>_id`](https://github.com/bids-standard/bids-2-devel/issues/69) — a grouping table should follow this (`group_id`, `cohort_id`, `dyad_id`).
* [#14 — Homogenize "Subject" nomenclature](https://github.com/bids-standard/bids-2-devel/issues/14) — `sub-` vs `participants.tsv` vs `participant_id`; any new grouping table inherits this inconsistency.
* [#13 — Phenotypes](https://github.com/bids-standard/bids-2-devel/issues/13) — the 2.0 view of BEP036.
* [#68 — Dissolve `_beh.tsv` datatype in favor of `_events.tsv`](https://github.com/bids-standard/bids-2-devel/issues/68) — directly touches BEP047's `beh/`.
* [#90 — On "entity-linked file collections"](https://github.com/bids-standard/bids-2-devel/issues/90) — the existing formalism for "these files form a logical unit distinguished by one entity". A dyad's two EEG files are arguably an entity-linked collection where the varying entity is `subject` — but the current definition (`common-principles.md`) is about *acquisition parameters*, not subjects. Worth testing whether it stretches.
* [#97 — Formalization of "entities" flow / new function for `_mod-`](https://github.com/bids-standard/bids-2-devel/issues/97), [#91 — On redundancy as validation: entities vs. metadata](https://github.com/bids-standard/bids-2-devel/issues/91) — the "should grouping live in the filename or in metadata" question in general form. #91 is the right place to argue that a `group-` entity *plus* a `Subjects` metadata field is acceptable redundancy (as `dir-` ↔ `PhaseEncodingDirection` already is).
* [#29 — Replace `_scans.tsv` with `_recordings.tsv`](https://github.com/bids-standard/bids-2-devel/issues/29) — cited from the BEP047 thread; relevant if `scans.tsv` becomes the concurrency backbone (#2362).
* [#88 — Compose with personas and their user stories for BIDS 2.0](https://github.com/bids-standard/bids-2-devel/issues/88) — **the hyperscanning researcher and the multi-animal ethologist are exactly the missing personas**; contributing them there is cheap and makes the case concrete rather than architectural.
* [#38 — Extended BIDS for animals](https://github.com/bids-standard/bids-2-devel/issues/38) (closed/punted) — proposed `rat-`/`mouse-` in place of `sub-`; punted, but shows the recurring pressure on the subject entity from animal work.

---

## 5. `ndx-multisubjects` and the NWB side

### 5.1 What it actually is

[`nehatk17/ndx-multisubjects`](https://github.com/nehatk17/ndx-multisubjects) (staged for the NWB extension catalog in [nwb-extensions/staged-extensions#54](https://github.com/nwb-extensions/staged-extensions/pull/54), Sept 2025, reviewed by rly). Spec (`spec/ndx-multisubjects.extensions.yaml`), three types:

```yaml
SubjectsTable            (DynamicTable)      # one ROW per subject
  columns: subject_id, species, sex, [age | date_of_birth], [genotype], [strain],
           [weight], [subject_description], [individual_subj_link]
NdxMultiSubjectsNWBFile  (NWBFile)           # /general/SubjectsTable
  doc: "After integration of ndx-multisubjects with the core schema,
        the NWBFile schema should be updated to this type."
SelectSubjectsContainer  (NWBDataInterface)  # data belonging to a SUBSET of subjects
  subjects: DynamicTableRegion -> SubjectsTable
  groups:   NWBDataInterface*, DynamicTable*  # the actual data objects
```

Three design decisions worth importing:

1. **The set of subjects is a first-class table**, not a filename convention. Row order/index is the identity.
2. **`individual_subj_link`** — *"Link to individual subject nwb file, if any. Should be relative file paths or URI."* NWB explicitly keeps the per-subject files and adds a **link** from the shared object to them. The BIDS analogue is a BIDS URI column: the multi-subject artefact points *down* at per-subject trees rather than being duplicated into them.
3. **`SelectSubjectsContainer`** — data are attached to an arbitrary *subset* of the subjects, not to all of them. That is sub-problem (e) solved structurally: a video with 6 mice can carry per-track data each scoped to one row.

Note the intent in the spec doc: this is a **candidate for core NWB**, not a fringe extension.

### 5.2 Context: `ndx-pose` and the tracking ecosystem

[`rly/ndx-pose`](https://github.com/rly/ndx-pose): *"NWB files are designed to store data from a single subject and have only one root-level `Subject` object. As a result, ndx-pose was designed to store pose estimates from a single subject … Pose estimates data from different subjects should be stored in separate NWB files."* Training images (which may contain several skeletons) are the exception and are **duplicated between files**. `Skeleton.subject` optionally links a skeleton to a `Subject`.

Converters and libraries in the loop, all of which would consume a BIDS answer: [movement](https://github.com/neuroinformatics-unit/movement) (DLC, SLEAP, LightningPose, Anipose; [now reads/writes ndx-pose](https://movement.neuroinformatics.dev/api/movement.io.save_poses.to_nwb_file.html); Motion-BIDS support "hoped for"), [animovement](https://github.com/roaldarbol/animovement) (R, tidy dataframes), [neuroconv](https://neuroconv.readthedocs.io/), [SLEAP](https://sleap.ai/)/[sleap-io](https://io.sleap.ai), [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut)/[DLC2NWB](https://github.com/DeepLabCut/DLC2NWB), [TRex](https://elifesciences.org/articles/64000), [idtracker.ai](https://idtracker.ai/latest/).

Two warnings from that community, both in [#2057](https://github.com/bids-standard/bids-specification/issues/2057):

* niksirbi: motion tracking spans ethology, conservation biology, biomechanics, sports science — *"Some of these fields do not follow the 'subject-session' paradigm that's prominent in neuroscience"*, and *"ndx-pose probably won't be it"* as a universal format.
* talmo: don't forget **training data** — random labelled frames that don't belong to a video/time axis or to any one subject. In BIDS terms these are neither `sub-`-scoped nor session-scoped, and BEP047's `_image` suffix is the current placeholder ([discussion](https://github.com/bids-standard/bids-specification/pull/2231#issuecomment-5410027135), [clip-extractor](https://clip-extractor.brain-bbqs.org/), [croppy](https://roald-arboel.com/croppy/)).

### 5.3 BIDS vs NWB, side by side

| Concern | NWB today | BIDS today |
|---|---|---|
| Unit of a file | one subject (`/general/subject`) | one subject (path grammar) |
| Multi-subject support | **`ndx-multisubjects`**: `SubjectsTable` + `SelectSubjectsContainer` | none |
| Link to per-subject records | `individual_subj_link` (path or URI) | BIDS URIs (`bids::`), `Sources` — not used for this |
| Subset attribution within one object | `DynamicTableRegion` | none (nearest: `channels.tsv`) |
| Shared media | duplicated between files (training images) | `stimuli/` (shown-to) — nothing for captured-from |
| Cross-subject grouping metadata | table rows | ad-hoc `participants.tsv` columns |

**The convergence point is obvious**: NWB answered "how do we describe a set of subjects" with a *table plus links*; BIDS's native equivalent is `<entity:plural>.tsv` + BIDS URIs, and it already ships that pattern three times (`participants.tsv`, `samples.tsv`, `sessions.tsv`; soon `stimuli.tsv`, `cohorts.tsv`, `templates.tsv`). Aligning column semantics with `SubjectsTable` would make `nwb2bids`-style round-tripping (and DANDI ↔ OpenNeuro flows) tractable.

---

## 6. Design options

### Option A — Status quo: overload `ses-` (or `acq-`)
`sub-01/ses-dyad001/…`, `sub-02/ses-dyad001/…`
**+** zero spec change; already in the FAQ; works today; validator-clean.
**−** collides with longitudinal designs (the explicit reason anna-monnier rejected it); `ses-` label equality is a *convention*, not a declared relation; says nothing about where the joint video goes; doesn't survive N>2 with partial overlap (subject in two groups).

### Option B — A grouping table (`dyad_id` column, or a root `groups.tsv`/`cohorts.tsv`)
**+** additive, validator-clean today (custom columns), scales to N, orthogonal to `ses-`; matches `samples.tsv`/`cohorts.tsv`/`SubjectsTable` precedent; long format handles a subject in several groups.
**−** solves (a) only. Still no home for the shared artefact. If done as a bare custom column it stays unstandardised — the fix is to spec `groups.tsv` with `IndexColumns` semantics borrowed from BEP036.

### Option C — A top-level shared datatype directory (the "`beh/` on top" idea)
```
stimuli/                         # BEP044: what was shown       (exists)
phenotype/                       # BEP036: tabular, cross-subject (exists, datatype w/o sub parent)
beh/                             # NEW: what was captured, jointly
    ses-<label>/                 #   or group-<label>/
        ses-<label>_task-play_video.mp4
        ses-<label>_task-play_video.json
        ses-<label>_task-play_annot-behavior_events.tsv
sub-01/ses-<label>/beh/…         # per-subject files reference the shared one by BIDS URI
```
**+** The precedent exists and is merged: `phenotype/` is *"a datatype … distinct from other datatypes only in that it spans multiple subjects, and so the subject and session entities do not apply"* ([#1828](https://github.com/bids-standard/bids-specification/issues/1828)/[#2050](https://github.com/bids-standard/bids-specification/pull/2050)) — schema machinery, validator rules and `directories.yaml` entries all already exist for exactly this shape. Single copy of a huge file. Mirrors `stimuli/` so the "captured-from" tree is the sibling of the "shown-to" tree — pleasing symmetry, and BEP044/BEP047 already share `media-files.md`.
**−** Walks straight into [#2296](https://github.com/bids-standard/bids-specification/issues/2296): a `beh/` at the root and a `beh/` under `sub-*/` would mean two different things, and satra's *"two conflicting grouping mechanisms"* objection lands hardest here. Needs a story for how a top-level `ses-<label>/` relates to `sub-*/ses-<label>/` (are those the same session? MUST they be?). Interacts with [bids-2-devel#93](https://github.com/bids-standard/bids-2-devel/issues/93) (dissolving datatype folders).
*Mitigation*: give the shared tree a different name than the per-subject datatype (`recordings/`, `shared/`, `group/`) or key it on a grouping entity (`group-<label>/`) rather than on `ses-`, so no name means two things.

### Option D — Flexible layout (BIDS 2.0)
Declare the hierarchy per dataset: `{".": ["session","subject","datatype"]}` — [bids-2-devel#54](https://github.com/bids-standard/bids-2-devel/issues/54), [PR #1809](https://github.com/bids-standard/bids-specification/pull/1809).
**+** Makes `ses-` (or `cohort-`, `site-`, `group-`) a legal *leading* level, which is precisely the user's instinct for BEP047 and precisely what rly is waiting for on the NWB side. Solves multi-site (#11), atlases, DANDI, composition (#59) in one stroke.
**−** BIDS 2.0 timeline; tooling (`bidsschematools`, `bids-validator`, pybids) must learn it; #1809 is still draft with open TODOs; does not by itself define *what a session containing several subjects means* — a `ses-X/sub-01`, `ses-X/sub-02` layout is a *filesystem* statement, not a semantic one. You still want Option B's table to say the two are a dyad rather than merely co-located.

### Option E — A new entity for the recording unit (`group-` / `dyad-` / `unit-`) + `groups.tsv`
Usable both as a directory level and as a filename entity: `group-d001/group-d001_task-play_video.mp4`, and optionally `sub-01/ses-1/beh/sub-01_ses-1_group-d001_task-play_events.tsv`.
**+** Most explicit; makes grouping machine-checkable in filenames *and* tables; follows the established `tpl-`/`cohort-`, `stim-`/`stimuli.tsv`, `sample-`/`samples.tsv` pattern exactly; naturally covers N>2, group-housed cages, teams, families.
**−** A new top-level entity is the most expensive change politically; needs an answer to [bids-2-devel#91](https://github.com/bids-standard/bids-2-devel/issues/91) (entity vs metadata redundancy); risks a third overlapping concept next to `cohort-` and `ses-`. Arguably this *is* `cohort-` generalised out of the template context — reusing `cohort-` costs one definition edit instead of one new entity, at the price of overloading.

### Option F — Reference-only: metadata field naming the subjects
`{"Subjects": ["bids::sub-01", "bids::sub-02"]}` in the sidecar of any file (plus, for multi-track data, a per-track column referencing them).
**+** Purely additive, no layout change, works in BIDS 1.x today, mirrors `individual_subj_link` in `ndx-multisubjects` and `IntendedFor`/`Sources` practice. Immediately usable by BEP047 without reopening #2296.
**−** Discoverability: you must open every sidecar to find dyads (unless paired with Option B's table). Doesn't tell you where to *put* the file, so in practice it still lands in `sourcedata/` or in one arbitrary subject's folder.

### Fit by use case

| Use case | Minimum viable | Best |
|---|---|---|
| fMRI/EEG/fNIRS hyperscanning, one recording per subject, no shared raw file | A + B | B + D |
| Mother–child EEG + one joint video ([anna-monnier](https://github.com/anna-monnier/hyperscanning-bids-proposal)) | B + F, video in `sourcedata/` | B + C/E + F |
| BEP047: one camera, several animals in a cage | **nothing legal today** | C or E + F, with per-track attribution in `events.tsv` |
| Collective behaviour, 100 individuals (TRex/idtracker.ai) | B + F | E + a `track_id`↔`participant_id` table |
| Interbrain derivatives (PLV across a dyad) | `derivatives/…/dyad-001/` | BEP017 ([#1604](https://github.com/bids-standard/bids-specification/issues/1604)) + E |
| Cohort/template aggregates | `tpl-`/`cohort-` (exists) | + `cohorts.tsv` ([#2287](https://github.com/bids-standard/bids-specification/pull/2287)) |

---

## 7. A strawman worth proposing

Sequenced so that each step is independently useful and none blocks BEP047.

**Step 0 — land the synchronisation piece.** Support [PR #2441](https://github.com/bids-standard/bids-specification/pull/2441) (`scans.tsv` `duration`, concurrency guidance) and ask its authors to keep the explicit cross-participant sentence from [#2362](https://github.com/bids-standard/bids-specification/issues/2362). Without a `duration`/`end_time`, "were these simultaneous?" is not computable for *any* multi-subject dataset.

**Step 1 — a metadata field for participating subjects (BIDS 1.x, additive).** In `media-files.md` (already shared by BEP044/BEP047), define e.g.

```json
{
  "Subjects": ["bids::sub-01", "bids::sub-02"],
  "SubjectsDescription": {"sub-01": "mother, left of frame", "sub-02": "child, right of frame"}
}
```
Cheap, unblocks BEP047's two-animal camera today, and is the direct analogue of `individual_subj_link`.

**Step 2 — a root grouping table.** `groups.tsv` (or reuse `cohorts.tsv` if the community prefers extending `cohort-`), long format, following [bids-2-devel#69](https://github.com/bids-standard/bids-2-devel/issues/69) and BEP036's `IndexColumns`:

```tsv
group_id	participant_id	role	group_type	session_id
group-d001	sub-01	mother	dyad	ses-1
group-d001	sub-02	child	dyad	ses-1
```
with `groups.json` carrying `"IndexColumns": ["group_id","participant_id"]`. This subsumes the `dyad_id` custom column people already use and makes it schema-checkable.

**Step 3 — placement.** Pick C or E and prototype it in [bids-examples](https://github.com/bids-standard/bids-examples), *not* in the BEP047 PR. Precondition: settle [#2296](https://github.com/bids-standard/bids-specification/issues/2296) so that "a `beh/` at the root" has a defensible meaning. The schema work is a near-copy of the `phenotype` datatype rules ([PR #2050](https://github.com/bids-standard/bids-specification/pull/2050)).

**Step 4 — attribution inside multi-subject files.** Standardise a `participant_id` (and/or `track_id`) column in `_events.tsv`/annotation tables so a per-frame annotation can name which individual it refers to — the missing piece for SLEAP/DeepLabCut/idtracker.ai outputs and the natural BIDS spelling of `DynamicTableRegion`. Ties into [#2057](https://github.com/bids-standard/bids-specification/issues/2057) and BEP044's `annot-<label>`.

**Step 5 — BIDS 2.0.** Add the multi-subject-session use case to [bids-2-devel#54](https://github.com/bids-standard/bids-2-devel/issues/54) and the hyperscanning/ethology personas to [#88](https://github.com/bids-standard/bids-2-devel/issues/88), so `ses-`-leading layouts arrive with a motivating story rather than as an aesthetic preference.

**Process note.** Six years of [#402](https://github.com/bids-standard/bids-specification/issues/402) suggests the failure mode is *no owner*: rob-luke declined to lead in 2021 ("I don't do hyperscanning"), and every BEP since has deferred. Steps 1+2 are small enough to be a single PR against the current spec; a dedicated cross-modality "multi-subject/grouping" BEP is probably the wrong instrument, but a named owner for that PR is not optional.

---

## 8. Open questions for the community

1. Is a group of subjects an **entity** (directory-forming, filename-visible) or purely **metadata** (a table + sidecar field)? — cf. [bids-2-devel#91](https://github.com/bids-standard/bids-2-devel/issues/91).
2. Extend `cohort-` (already defined as "a set of subjects sharing one or more common characteristics") to raw data, or mint `group-`/`dyad-`? Overloading risk vs. entity proliferation.
3. If a session can contain several subjects, **is `ses-01` of `sub-01` the same event as `ses-01` of `sub-02`?** Today: undefined. Requiring globally-scoped session labels would be a breaking semantic change; keeping them subject-scoped means the join must live in a table.
4. Where does the joint raw recording live, and does the answer differ for a 40 GB video vs. a 4 KB joint `events.tsv`? (Inheritance already solves the small case.)
5. Does a subject-set file need `sub-` in its name at all? [#751](https://github.com/bids-standard/bids-specification/issues/751#issuecomment-819543357) argues no — map with a TSV.
6. How does this interact with dataset composition ([bids-2-devel#59](https://github.com/bids-standard/bids-2-devel/issues/59)) — if `sub-01/` must stand alone as a dataset, a shared parent-level video must be either duplicated or referenced by URI across a dataset boundary.
7. Do we align column names with NWB's `SubjectsTable` to make `nwb2bids` round-tripping feasible?
8. Human-subject privacy: joint videos are the least de-identifiable data BIDS would ever host. BEP047 already carries a PII warning; a shared tree makes accidental publication easier. Should multi-subject media default to `sourcedata/`-like handling with an explicit opt-in?

---

## Appendix — link index

**bids-specification — issues**
[#86](https://github.com/bids-standard/bids-specification/issues/86) SimultaneousRecording ·
[#153](https://github.com/bids-standard/bids-specification/issues/153) BEP044: Within-stimuli conditions ·
[#402](https://github.com/bids-standard/bids-specification/issues/402) hyperscanning data storage ·
[#526](https://github.com/bids-standard/bids-specification/issues/526) symlinks (closed) ·
[#751](https://github.com/bids-standard/bids-specification/issues/751) stimuli BEP ·
[#880](https://github.com/bids-standard/bids-specification/issues/880) mega-analysis BEP ·
[#935](https://github.com/bids-standard/bids-specification/issues/935) splitting large datasets ·
[#1284](https://github.com/bids-standard/bids-specification/issues/1284) top-level directories (closed) ·
[#1604](https://github.com/bids-standard/bids-specification/issues/1604) BEP017 relationship matrices ·
[#1771](https://github.com/bids-standard/bids-specification/issues/1771) BEP for audio/video capture ·
[#1828](https://github.com/bids-standard/bids-specification/issues/1828) phenotype as datatype (closed) ·
[#1882](https://github.com/bids-standard/bids-specification/issues/1882) rawdata & root (closed) ·
[#2057](https://github.com/bids-standard/bids-specification/issues/2057) motion/pose for animal behaviour ·
[#2283](https://github.com/bids-standard/bids-specification/issues/2283) · [#2285](https://github.com/bids-standard/bids-specification/issues/2285) BEP038 metadata ·
[#2296](https://github.com/bids-standard/bids-specification/issues/2296) `beh/` vs `func/` datatype ambiguity ·
[#2358](https://github.com/bids-standard/bids-specification/issues/2358) deprecate `recording-` ·
[#2362](https://github.com/bids-standard/bids-specification/issues/2362) concurrently-acquired data

**bids-specification — PRs**
[#1809](https://github.com/bids-standard/bids-specification/pull/1809) flex BIDS layout ·
[#2022](https://github.com/bids-standard/bids-specification/pull/2022) BEP044 Stim-BIDS ·
[#2050](https://github.com/bids-standard/bids-specification/pull/2050) phenotype datatype (merged) ·
[#2123](https://github.com/bids-standard/bids-specification/pull/2123) BEP036 phenotypic data ·
[#2231](https://github.com/bids-standard/bids-specification/pull/2231) BEP047 audio/video ·
[#2286](https://github.com/bids-standard/bids-specification/pull/2286) BEP038 umbrella ·
[#2287](https://github.com/bids-standard/bids-specification/pull/2287) templates.tsv/cohorts.tsv ·
[#2441](https://github.com/bids-standard/bids-specification/pull/2441) concurrency in scans.tsv

**bids-2-devel**
[#11](https://github.com/bids-standard/bids-2-devel/issues/11) multi-site ·
[#13](https://github.com/bids-standard/bids-2-devel/issues/13) phenotypes ·
[#14](https://github.com/bids-standard/bids-2-devel/issues/14) subject nomenclature ·
[#16](https://github.com/bids-standard/bids-2-devel/issues/16) alternative raw location ·
[#28](https://github.com/bids-standard/bids-2-devel/issues/28) · [#37](https://github.com/bids-standard/bids-2-devel/issues/37) · [#55](https://github.com/bids-standard/bids-2-devel/issues/55) · [#72](https://github.com/bids-standard/bids-2-devel/issues/72) · [#93](https://github.com/bids-standard/bids-2-devel/issues/93) folder/datatype levels ·
[#29](https://github.com/bids-standard/bids-2-devel/issues/29) scans→recordings ·
[#38](https://github.com/bids-standard/bids-2-devel/issues/38) BIDS for animals (punted) ·
[#43](https://github.com/bids-standard/bids-2-devel/issues/43) participant-level grouping ·
[#45](https://github.com/bids-standard/bids-2-devel/issues/45) associated modalities ·
[#54](https://github.com/bids-standard/bids-2-devel/issues/54) flexible folder layout ·
[#59](https://github.com/bids-standard/bids-2-devel/issues/59) dataset composition ·
[#60](https://github.com/bids-standard/bids-2-devel/issues/60) AIND · [#62](https://github.com/bids-standard/bids-2-devel/issues/62) BIDS-like standards ·
[#65](https://github.com/bids-standard/bids-2-devel/issues/65) summarization vs inheritance ·
[#68](https://github.com/bids-standard/bids-2-devel/issues/68) dissolve `_beh.tsv` ·
[#69](https://github.com/bids-standard/bids-2-devel/issues/69) `<entity>_id` columns ·
[#88](https://github.com/bids-standard/bids-2-devel/issues/88) personas ·
[#90](https://github.com/bids-standard/bids-2-devel/issues/90) entity-linked file collections ·
[#91](https://github.com/bids-standard/bids-2-devel/issues/91) entities vs metadata ·
[#94](https://github.com/bids-standard/bids-2-devel/issues/94) top-level summaries ·
[#97](https://github.com/bids-standard/bids-2-devel/issues/97) entities flow

**Outside BIDS**
[ndx-multisubjects](https://github.com/nehatk17/ndx-multisubjects) · [staged-extensions#54](https://github.com/nwb-extensions/staged-extensions/pull/54) · [ndx-pose](https://github.com/rly/ndx-pose) · [movement](https://github.com/neuroinformatics-unit/movement) · [animovement](https://github.com/roaldarbol/animovement) · [SLEAP](https://sleap.ai/) · [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) · [idtracker.ai](https://idtracker.ai/latest/) · [TRex](https://elifesciences.org/articles/64000) · [Psych-DS](https://psych-ds.github.io/) · [OpenSync](https://github.com/moeinrazavi/OpenSync) · [XDF](https://github.com/sccn/xdf/wiki/Specifications)/[LSL](https://github.com/labstreaminglayer/App-LabRecorder)

**BIDS docs / examples**
[FAQ: hyperscanning](https://bids.neuroimaging.io/faq/general.html#how-should-i-organize-data-for-hyperscanning-data) ·
[atlas.md (`tpl-`/`cohort-`)](https://bids-specification.readthedocs.io/en/stable/derivatives/atlas.html) ·
[Motion-BIDS](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/motion.html) ([paper](https://www.nature.com/articles/s41597-024-03559-8)) ·
[NIRS-BIDS paper](https://www.nature.com/articles/s41597-024-04136-9) ·
[BEP list](https://bids.neuroimaging.io/extensions/beps.html) ·
bids-examples [#433](https://github.com/bids-standard/bids-examples/pull/433) (BEP044), [#465](https://github.com/bids-standard/bids-examples/pull/465) (BEP036), [#523](https://github.com/bids-standard/bids-examples/pull/523) (BEP047) ·
[anna-monnier/hyperscanning-bids-proposal](https://github.com/anna-monnier/hyperscanning-bids-proposal) ·
mailing list: [2017 hyperscanning proposal](https://groups.google.com/d/msg/bids-discussion/53i7ZKSo8eo/i3bTw96TCAAJ), [thread on grouping recordings](https://groups.google.com/g/bids-discussion/c/v660DuzOf3w/m/q-0PLHt5BgAJ) ·
[Neurostars: longitudinal dyadic data](https://neurostars.org/t/bids-structure-for-longitudinal-dyadic-data/26173)
