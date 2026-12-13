# Finkeissen Research Program

This repository constitutes the **public reference layer** of the *Finkeissen Research Program*.

It is intentionally **not** a software project, not a document dump, and not a marketing surface.  
Instead, it exposes the *structural, conceptual, and relational backbone* of a long-term, multi-domain research program in a form that is readable by humans **and** machines.

The guiding design principle of this repository is **epistemic legibility**:  
clarity of concepts, explicit roles, transparent boundaries, and stable relations.

---

## What this repository is

This repository provides a **stable structural layer** for the research program, including:

- stable identifiers for books, concepts, and domains  
- explicit roles of each book within the overall program  
- relations between domains (dependencies, derivations, contrasts)  
- machine-readable manifests describing structure instead of content  
- canonical pointers to external artifacts (PDFs, print editions, notes)

The repository does **not** attempt to summarize or replace the books.  
It exists to make their *structure, scope, and interdependence* explicit.

---

## What this repository is not

To avoid ambiguity, this repository is **not**:

- a publication platform for current editions of the books (older editions are published machine-readably under `books/md/`, see below)  
- a substitute for reading the books themselves  
- a blog, wiki, or popular explanation  
- a software library or API  

Any appearance of similarity to those formats is incidental.  
The primary purpose here is *orientation*, not consumption.

---

## Books and artifacts

The research program consists of multiple long-form books  
(typically 200–400 pages), each addressing a specific domain while  
sharing a common epistemic foundation.

Books remain **independent artifacts** (print, PDF, or other formats).  
This repository only links to **preview or reference PDFs** where appropriate.

Where PDFs are linked, they are:

- partial previews or reference editions  
- provided for structural inspection and machine indexing  
- explicitly **not** intended as complete replacements for the books

### Teaser rule (binding)

Preview PDFs in `german/` and `english/` cover **page 1 through the table of
contents and the preface, plus the opening of Chapter 1 (a few pages into it)** —
enough to give a real impression of the book. Apart from the legacy
editions in `books/md/`, no book content is published here. Current editions remain
with the author's print/PDF editions only.

All PDFs in this folder are **not** covered by the repository's AGPL licence:
they remain all rights reserved by the author. Teasers are provided for
personal reading only — no redistribution, modification or commercial use.

Two exceptions exist because those works were never published as books and this
repository is their only source:

- `english/08_bootloader_en.pdf` — complete by design (150 pages)
- `english/26_dentistry_en.pdf` — complete by design (22 pages)

Volumes available in English only: `bootloader`, `dentistry`. The draft volume
`language` (announced, not finished) has no preview by definition. Volumes not
yet finished are not manifested here at all.

Some older previews end with the **preface** rather than a few pages into
Chapter 1, because that is where the author's own teaser edition stopped (`ego`,
`physics-effect`) or fell short inside the preface block (e.g. `spacetime`).
This is permitted: a teaser may be shorter than the rule's upper bound, never
longer. No preview beyond the four re-cut teasers (`legal-law`, `medicine`,
`ai-3-0`, `revolution`) contains Chapter 1 body text.

---

## Book index (direct links)

Each row: manifest (YAML) and preview PDFs. Previews cover the front matter
and Chapter 1 only (see teaser rule above); current editions are print editions; older (legacy) editions are available as Markdown in `md/` (see below).

| Book | Manifest | German preview | English preview | Full text (legacy EN) |
|---|---|---|---|---|
| Bootloader | [bootloader.yaml](bootloader.yaml) | — | [PDF](english/08_bootloader_en.pdf) | — |
| Dentistry | [dentistry.yaml](dentistry.yaml) | — | [PDF](english/26_dentistry_en.pdf) | — |
| Chemistry | [chemistry.yaml](chemistry.yaml) | [PDF](german/34_chemistry_de.pdf) | [PDF](english/34_chemistry_en.pdf) | [MD](md/39_chemistry_en_legacy.md) |
| Economics | [economics.yaml](economics.yaml) | [PDF](german/36_economics_de.pdf) | [PDF](english/36_economics_en.pdf) | [MD](md/46_economics_en_legacy.md) |
| Politics | [politics.yaml](politics.yaml) | [PDF](german/42_politics_de.pdf) | [PDF](english/42_politics_en.pdf) | [MD](md/44_politics_en_legacy.md) |
| Physics | [physics.yaml](physics.yaml) | [PDF](german/44_physics_de.pdf) | [PDF](english/44_physics_en.pdf) | [MD](md/52_physics_en_legacy.md) |
| Psychology | [psychology.yaml](psychology.yaml) | [PDF](german/45_phychology_de.pdf) | [PDF](english/45_phychology_en.pdf) | [MD](md/52_psychology_en_legacy.md) |
| AI 3.0 | [ai-3-0.yaml](ai-3-0.yaml) | [PDF](german/49_ai-3-0_de.pdf) | [PDF](english/49_ai-3-0_en.pdf) | [MD](md/49_ai-3-0_en_legacy.md) |
| God | [god.yaml](god.yaml) | [PDF](german/74_god_de.pdf) | [PDF](english/74_god_en.pdf) | [MD](md/74_god_en_legacy.md) |
| Life-Lies | [life-lies.yaml](life-lies.yaml) | [PDF](german/79_life-lies_de.pdf) | [PDF](english/79_life-lies_en.pdf) | [MD](md/94_life-lies_en_legacy.md) |
| 7 Layers of Thinking | [seven-layers-thinking.yaml](seven-layers-thinking.yaml) | [PDF](german/80_7-levels-of-thinking_de.pdf) | [PDF](english/80_7-levels-of-thinking_en.pdf) | [MD](md/88_seven-layers-thinking_en_legacy.md) |
| State | [staat.yaml](staat.yaml) | [PDF](german/86_state_de.pdf) | [PDF](english/86_state_en.pdf) | [MD](md/59_staat_en_legacy.md) |
| Spacetime | [raumzeit.yaml](raumzeit.yaml) | [PDF](german/90_spacetime_de.pdf) | [PDF](english/90_spacetime_en.pdf) | [MD](md/95_raumzeit_en_legacy.md) |
| Revolution | [revolution.yaml](revolution.yaml) | [PDF](german/91_revolution_de.pdf) | [PDF](english/91_revolution_en.pdf) | [MD](md/95_revolution_en_legacy.md) |
| Legal Law | [legal-law.yaml](legal-law.yaml) | [PDF](german/b9_legal-law_de.pdf) | [PDF](english/b9_legal-law_en.pdf) | — |
| Applied Ontology | [ontology.yaml](ontology.yaml) | [PDF](german/C2_ontology_de.pdf) | [PDF](english/C2_ontology_en.pdf) | [MD](md/F4_ontology_en_legacy.md) |
| Physics Effect | [physics-effect.yaml](physics-effect.yaml) | [PDF](german/d8_physics-effect_de.pdf) | [PDF](english/d8_physics-effect_en.pdf) | [MD](md/E6_physics-effect_en_legacy.md) |
| Family | [family.yaml](family.yaml) | [PDF](german/g0_familie_de.pdf) | [PDF](english/g0_family_en.pdf) | [MD](md/I0_family_en_legacy.md) |
| Ego | [ego.yaml](ego.yaml) | [PDF](german/J1_ego_de.pdf) | [PDF](english/j1_ego_en.pdf) | [MD](md/J7_ego_en_legacy.md) |
| Medicine | [medicine.yaml](medicine.yaml) | [PDF](german/u2_medicine_de.pdf) | [PDF](english/u3_medicine_en.pdf) | — |
| History (no manifest yet) | — | — | — | [MD](md/48_history_en_legacy.md) |

---

## Machine-readable manifests

The manifests live in the `books/` directory, one YAML file per book or core
artifact. The filename is always the manifest's `id`, written in English.

Each manifest file:

- represents **one book or core artifact**  
- defines its *role* within the program  
- specifies its *conceptual focus*  
- declares relations to other books  
- references external artifacts (PDFs, repositories, print editions)

The manifests are **not content representations**.  
They intentionally avoid summaries, abstracts, or tables of contents.

Their function is **structural**, not descriptive.

### Field conventions

- `id` — English slug, identical to the filename  
- `title` — English book title as printed on the title page  
- `title-de` — German original title, where one exists  
- `status` — one of:
  - `planned` — announced, no finished volume yet
  - `draft` — a working manuscript exists, not a final edition
  - `stable` — finished and published in at least one language
- `artifacts.references.preview-de` / `-en` — teaser PDFs tracked in this repository  
- `artifacts.source` — location of the full volume with the author (current editions are never committed here)

---

## Full-text Markdown editions (`books/md/`)

Besides manifests and teasers, this repository holds machine-readable
full-text editions of finished volumes in `books/md/`. This section takes
precedence over the teaser rule for that directory only; the teaser rule
continues to govern all PDFs in `german/` and `english/`.

Rules (binding):

- **Markdown only, English, one file per volume** (no extra
  artifacts). No tex and no pdf sources of the full volumes are
  published here. Typeset editions stay with the author; print editions are
  sold via Amazon KDP.
- **One paragraph per line**, heading anchors `kap-NNN-slug`, filename
  `<volume>_<id>_<lang>.md`. Index and conventions: `books/md/README.md`.
- **Frontmatter carries the audit data:** id, language, volume, basis,
  revision, md-body sha256, structure metrics, term register, role,
  assumptions, relations, changelog, purchase link, and `pruefvermerke`
  marked S (Setzung), B (Beleg), H (Hypothese), L (Lücke).
- **Older edition on purpose.** The published md may be an earlier edition
  than the current print edition. It is then marked openly, never hidden:
  `status: superseded`, `superseded_by: <volume>`, `lag` (rounds behind),
  `changes_since` (what the newer edition adds), and a visible banner
  directly below the frontmatter linking to the current print edition.
  Text is never shortened, masked, or altered to create the gap.
- **Distance:** at least 5 edition numbers behind the print edition (e.g.
  print 59, md 49 as the nearest built edition), file suffix `_legacy`.
  The file name carries the edition actually contained.
- **Critical audit block:** `critical_audit` states falsification condition,
  self-audit, counter-case, settings, open questions and the critique channel;
  what the older edition lacks is flagged L and listed in `changes_since`.
- **Audit rule B/L:** B = the element is present in this edition's text
  (evidence: paragraph ids); L = not present in this edition, the entry says
  what is missing. The `pruefvermerk` for protocol-derived data is H where the
  derivation was delegated and only spot-checked.
- **Paragraph types:** `t:list`, `t:table`, `t:thead`, `t:fragment` (short
  heading-like line set as a paragraph in the source), `t:artifact` (residue
  kept verbatim and flagged). Annotation lines `> [ANNOTATION gap: ...]` mark
  later changes at marker level only, never with later wording.
- **Updates:** the md moves up when the print edition is again at least 5
  edition numbers ahead (the rule is fixed by the author and stays constant).
- **Rights:** all rights reserved; indexing and citation are permitted,
  redistribution of full texts is not.

## Why structure instead of summaries

Summaries compress meaning.  
Structure preserves it.

This repository assumes that:

- meaning emerges from relations, not slogans  
- long-form reasoning cannot be reduced without distortion  
- machines and humans benefit more from *explicit structure* than from interpretation

As a result, this repository favors:

- explicit roles over promotional descriptions  
- relations over narratives  
- boundaries over claims of completeness

---

## How to use this repository

You can use this repository to:

- navigate the research program without relying on implicit authority  
- understand how individual books relate to one another  
- inspect dependencies and boundary assumptions  
- reference the program structure from code, notes, or analysis  
- provide stable links for discussion, citation, or machine retrieval

The recommended entry point is **structural**, not chronological.

---

## Start here

If you want a concrete starting point, open a single manifest directly  
and follow its relations:

- `physics-effect.yaml` — foundational epistemic stance:  
  admissibility via measurable interaction (the *Physik-Effekt*)

From there, traverse the program by following the declared relations  
between manifests.

---

## Relation to AI and search systems

This repository is deliberately designed to be:

- indexable by search engines  
- interpretable by retrieval-based AI systems  
- usable as a canonical reference layer for structured knowledge

Unlike commercial platforms, all structural information here is:

- explicit  
- versioned  
- text-based  
- stable over time  

This makes the repository suitable as a **primary reference**,  
not a derivative source.

---

## Language and versions

Unless explicitly stated otherwise:

- manifests are language-neutral  
- linked PDFs specify their language and edition explicitly  
- changes to structure are versioned through Git history

The repository favors *structural stability over rapid iteration*.

---

## Intellectual status

All books and texts referenced remain fully protected by copyright.

This repository:

- does not grant usage rights beyond what is explicitly stated  
- does not imply permission for redistribution or commercial use  
- exists independently of publishing or licensing arrangements  

Its purpose is **orientation, inspection, and reference**.

---

## Design principle (summary)

> The books carry meaning.  
>  
> This repository carries structure.

Both are necessary.  
Neither replaces the other.

---

## Contact and continuity

The Finkeissen Research Program is a long-term effort.  
Structure, not activity, is the measure of continuity.

This repository serves as its **persistent structural spine**.

