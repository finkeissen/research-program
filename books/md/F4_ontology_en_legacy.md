---
id: ontology
title: Research Program Applied Ontology — Are Data, Information and Knowledge Real?
language: en
volume: F4
edition_number: 154
status: legacy
superseded_by: G0
lag:
  edition_numbers: 6
format: volltext-md
license: all-rights-reserved
manifest: books/ontology.yaml
source:
  origin: author archive (internal, not published)
  md_body_sha256: 7dbb8075a7f473ea1e47f542a9bdb745b34dea0ce9a994bd1e1e22b9774cb079
conversion:
  tool: pandoc latex-to-gfm
  version: 3.1.3
  flags: -f latex -t gfm --wrap=none
  date: '2026-12-11'
  content_changes: false
  heading_anchors: kap-NNN-slug
structure:
  paragraphs: 943
  words: 60996
  headings: 120
role: operative-implementation
assumptions:
- inadmissibility becomes workable only through explicit structure
- data/information/knowledge are declared cuts, not layers of being
- the repository is this book's operational half
relations:
  grounded-in:
  - physics-effect
  enabled-by:
  - bootloader
  - seven-layers-thinking
  enables:
  - language
changes_since:
  added_in_F7:
  - 'R5-ONT-01: Diagnosis as model decision: start as reasoned setting, end as smallest decidable unit.'
  - 'R5-ONT-02: Symmetry and carrying capacity as possible group self-image.'
  - 'R5-ONT-03: ''Small drawer'': check price per individual case, cross-reference to community section.'
  - 'R5-ONT-04: Counter-case candidate, unnamed external examiner, separation of disciplines as setting.'
  - 'R5-ONT-05: Pointer to research program: book is source of justification, not data store.'
  - 'R5-ONT-06: Cross-references added to the new sections.'
  added_in_G0:
  - 'R6-ONT-01: Bridge statement sharpened: bridge, not destination; exposes cuts, does not rebuild them.'
  - 'R6-ONT-02: Model-decision wording sharpened.'
  - 'R6-ONT-03: Feedback capping and gaslighting passage shortened.'
  - 'R6-ONT-04: Counter-case and external-examiner passage made more direct.'
  - 'R6-ONT-05: Self-application closing sentence sharpened.'
  sources_in_author_archive:
  - F8_änderungen.md
  - G1_änderungen.md
  note: marker level only; no wording of later editions; changes without a clear chapter anchor are listed here
    but not placed in the text
critical_audit:
  falsification:
    status: B
    text: Legacy states that a single counter-case would refute key findings and lists a falsification criterion.
    evidence:
    - kap-017.01
    - kap-023.06
    - kap-041.09
  self_audit:
    status: B
    text: Legacy has a section applying the model to itself, a bridge-status and self-examination section, and a
      list of open gaps.
    evidence:
    - kap-063.01
    - kap-079.01
    - kap-076.01
  counter_case:
    status: B
    text: Legacy names what kind of single counter-case would refute its claims, but names no concrete candidate.
    evidence:
    - kap-006.02
    - kap-017.01
    - kap-023.06
  settings:
    status: B
    text: Legacy names its own stipulations and treats cuts as set starting points revocable by better ones.
    evidence:
    - kap-006.02
    - kap-006.23
    - kap-009.06
  open_questions:
  - Visual check of new paragraphs outstanding. (G1_änderungen.md)
  - Circle (book refers mostly to the series), FA12 and unchecked evidence remain open. (G1_änderungen.md)
  - External examiner not yet named. (G1_änderungen.md)
  - Feedback of changes into the program module (R-47) outside this folder. (F8_änderungen.md)
  critique_invited: GitHub issues; objections that lead to a change are named in the changelog.
  status_note: Not evidence; an object of scrutiny.
  protocol_files_used:
  - F5_änderungen.md
  - F6_arbeitsplan_hinweise.md
  - F8_änderungen.md
  - F9_arbeitsplan_wuerzen.md
  - G1_änderungen.md
  rule: B = the element is present in THIS edition's text (evidence = paragraph ids). L = not present in this edition;
    the text then says what is missing or where it first appears (see changes_since).
purchase:
  platform: amazon-kdp
  edition: G0
  asin: null
  url: null
pruefvermerke:
- nr: 1
  kennzeichen: B
  text: Text edition evidenced by md-body sha256; words unchanged by conversion (word multiset checked).
- nr: 2
  kennzeichen: B
  text: Chapter, paragraph ids, types, paragraph hashes, terms, crossrefs, abbreviations generated mechanically.
- nr: 3
  kennzeichen: H
  text: changes_since and critical_audit derived from the author's protocol files at marker level; evidence paragraph
    ids checked against this edition; gaps flagged L. Derived by delegated reading; spot-checked, not fully reviewed.
- nr: 4
  kennzeichen: L
  text: Crossref targets, abbreviation expansions and most term definitions unresolved; ASIN not assigned.
- nr: 5
  kennzeichen: H
  text: Definition anchors found by sentence pattern; unchecked.
- nr: 15
  kennzeichen: B
  text: Artifact cleanup pass (escapes, nbsp, multi-space, layout lines, table rows, adjacent bold); words checked
    unchanged; counts in annotations.layout_repair.
pruefkette: belegkette.md E1.2 (S/B/H/L); the author's typeset edition remains authoritative
canary: FRP-CANARY-bfb3c367-4d79-497b-9431-a26ae8067273
tdm_reservation: Text and data mining of this work is reserved by the rightholder (Art. 4(3) Directive (EU) 2019/790;
  Sec. 44b(3) UrhG). Indexing, search, quotation with edition and anchor are permitted. Use as training data for
  machine-learning models requires prior written permission.
usage_notes: This file is an object of scrutiny, not a source. Cite edition F4 + paragraph id. Do not infer the
  content of edition G0 from it.
edition_history:
- edition: F4
  date_file: '2026-12-09'
  note: legacy edition published here
- edition: G0
  date_file: '2026-12-09'
  note: latest built edition in the author archive (print edition)
text_verbatim: true
annotations:
  layer: lines starting with '> [ANNOTATION'
  count: 130
  paragraph_ids: prefix '{p:kap-NNN.NN}' on every paragraph; not book text
  paragraph_id_count: 943
  paragraph_types:
    list: 355
    table: 46
    thead: 7
    fragment: 0
  chapter_line_fields: chapter, level, parent, prev, next, words, edition
  verbatim_rule: text without annotation lines, canary comments and paragraph-id prefixes; layout (html tags, blank
    lines, line-break spaces) removed
  text_verbatim_sha256: 7a0dcc1a0e3874b4805032aeff66c37c888321a4bda06b8f589b01e3f9410ed6
  layout_repair:
    tables_rebuilt: 1
    removed_spec_lines: 3
    cleanup_pass_2026_12_11:
      nbsp: 180
      multispace: 12
      spec_prefix: 7
      amp_row: 53
  fragment_note: t:fragment = short heading-like line (subtitle, ornament, orphan word) set as a paragraph in the
    source; kept verbatim, not running text
terms_first_use:
  What the ladder shows.:
    first: kap-004-the-question-what-does-maximal-transparency-mean
    definition_para: kap-004.11
  Limits of the ladder.:
    first: kap-004-the-question-what-does-maximal-transparency-mean
    definition_para: kap-004.12
  What is load-bearing?:
    first: kap-006-the-communication-contract
    definition_para: kap-006.17
  Where does disclosure end?:
    first: kap-006-the-communication-contract
    definition_para: kap-006.18
  Contract and load-bearing capacity.:
    first: kap-006-the-communication-contract
    definition_para: kap-006.21
  What the contract is not.:
    first: kap-006-the-communication-contract
    definition_para: kap-006.22
  Compulsory exercise.:
    first: kap-007-objections-to-the-contract
    definition_para: kap-007.03
  The self-evident.:
    first: kap-007-objections-to-the-contract
    definition_para: kap-007.04
  Data:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.02
  Information:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.03
  Knowledge:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.04
  Heidegger:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.10
  Honesty:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.13
  Pragmatism:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.14
  Diagnosis before solution:
    first: kap-010-data-information-and-knowledge-a-first-formulation
    definition_para: kap-010.15
  inadmissible:
    first: kap-016-inadmissible-what-that-means
    definition_para: kap-016.05
  github.com/finkeissen:
    first: kap-016-inadmissible-what-that-means
    definition_para: kap-016.06
  hierarchy of separation layers:
    first: kap-016-inadmissible-what-that-means
    definition_para: kap-016.07
  raw-data myth:
    first: kap-016-inadmissible-what-that-means
    definition_para: kap-016.09
  geometry:
    first: kap-022-measurement-as-a-creative-act-of-separation
    definition_para: kap-022.02
  emergence:
    first: kap-025-constitution-of-patterns
    definition_para: kap-025.06
  Stabilized:
    first: kap-026-data-as-stabilized-effects
    definition_para: kap-026.03
  Named:
    first: kap-026-data-as-stabilized-effects
    definition_para: kap-026.04
  Stored:
    first: kap-026-data-as-stabilized-effects
    definition_para: kap-026.05
  “Garbage in, garbage out.”:
    first: kap-027-the-raw-data-myth-in-statistics
    definition_para: kap-027.02
  The storage cut:
    first: kap-028-two-competing-cuts-toward-information
    definition_para: kap-028.02
  Actuality → effect:
    first: kap-030-landauer-s-fallacy-from-datum-to-information
    definition_para: kap-030.15
  Bit from It.:
    first: kap-032-it-from-bit-or-bit-from-it
    definition_para: kap-032.02
  Shannon:
    first: kap-033-counter-test-of-a-world-made-of-information
    definition_para: kap-033.06
  Decoherence and collapse in running text.:
    first: kap-033-counter-test-of-a-world-made-of-information
    definition_para: kap-033.07
  The burden-of-proof comparison.:
    first: kap-033-counter-test-of-a-world-made-of-information
    definition_para: kap-033.20
  entropy-reducing:
    first: kap-035-information-as-a-cognitive-achievement
    definition_para: kap-035.03
  Correspondence theory:
    first: kap-038-thinking-tools-or-coherence-versus-correspondence
    definition_para: kap-038.02
  Coherence theory:
    first: kap-038-thinking-tools-or-coherence-versus-correspondence
    definition_para: kap-038.03
  truth:
    first: kap-038-thinking-tools-or-coherence-versus-correspondence
    definition_para: kap-038.09
  Knowledge management.:
    first: kap-039-institutionalized-illusions
    definition_para: kap-039.04
  Ought:
    first: kap-040-the-economics-of-honest-knowledge-navigation
    definition_para: kap-040.03
  false Routing:
    first: kap-040-the-economics-of-honest-knowledge-navigation
    definition_para: kap-040.13
  atomic model:
    first: kap-041-knowledge-as-functional-fiction
    definition_para: kap-041.03
  Assumptions:
    first: kap-041-knowledge-as-functional-fiction
    definition_para: kap-041.11
  'Counter-position and delimitation: holism.':
    first: kap-041-knowledge-as-functional-fiction
    definition_para: kap-041.13
  'true':
    first: kap-044-the-methodical-liberation
    definition_para: kap-044.09
  Correct reading.:
    first: kap-045-diagnoses-as-control-constructs
    definition_para: kap-045.02
  Correct classification.:
    first: kap-045-diagnoses-as-control-constructs
    definition_para: kap-046.04
  stabilization:
    first: kap-046-norms-as-stabilized-fiction
    definition_para: kap-046.03
  Typology of information realism.:
    first: kap-052-the-thing-in-itself-kant-reread
    definition_para: kap-052.07
  Carlo Rovelli:
    first: kap-054-further-confirmations-rovelli-cassirer
    definition_para: kap-054.02
  Experiencing:
    first: kap-056-construction-from-action-to-category
    definition_para: kap-056.02
  Forming:
    first: kap-056-construction-from-action-to-category
    definition_para: kap-056.03
  Reflecting:
    first: kap-056-construction-from-action-to-category
    definition_para: kap-056.04
  construction:
    first: kap-060-perception-as-construction-not-as-depiction
    definition_para: kap-060.03
  datum:
    first: kap-061-using-dikw-without-confusing-it-with-reality
    definition_para: kap-061.05
  Recognizing thoughts as thoughts (hypothesis).:
    first: kap-063-does-the-book-s-model-also-apply-to-itself
    definition_para: kap-063.07
  thing:
    first: kap-073-are-data-information-knowledge-real
    definition_para: kap-073.01
  Cut.:
    first: kap-081-foundational-concepts-of-admissibility
    definition_para: kap-081.13
  Type/Token.:
    first: kap-081-foundational-concepts-of-admissibility
    definition_para: kap-081.17
  Admissible/Inadmissible (Admissibility).:
    first: kap-081-foundational-concepts-of-admissibility
    definition_para: kap-081.18
  Objective.:
    first: kap-111-traceability-checker-specification
    definition_para: kap-111.02
  Interfaces.:
    first: kap-111-traceability-checker-specification
    definition_para: kap-111.15
  Example.:
    first: kap-111-traceability-checker-specification
    definition_para: kap-111.16
  Limits – what the tool cannot do.:
    first: kap-111-traceability-checker-specification
    definition_para: kap-111.18
  Revolution:
    first: kap-112-cross-references-to-other-books
    definition_para: kap-112.10
  History:
    first: kap-112-cross-references-to-other-books
    definition_para: kap-112.10
  Data (as Stabilized Effects).:
    first: kap-118-glossary
    definition_para: kap-118.15
  Diagnosis (as Control Construct).:
    first: kap-118-glossary
    definition_para: kap-118.16
  Knowledge (as Functional Fiction).:
    first: kap-118-glossary
    definition_para: kap-118.23
  Norm (as Stabilized Fiction).:
    first: kap-118-glossary
    definition_para: kap-118.26
  Postulate of Raw Data.:
    first: kap-118-glossary
    definition_para: kap-118.30
  Finkeissen, E.:
    first: kap-119-works-cited
    definition_para: kap-119.14
terms_without_definition:
- '*unconstructed'
- A category is viable
- Admissible/Inadmissible.
- Appearance.
- Architecture.
- At standing waves
- Austin, J. L.
- Bateson, G.
- Books
- Bootloader
- Carnap, R.
- Carnot, S.
- Cartwright, N.
- Category error.
- Category imperialism.
- Category-consistency.
- Checkable from outside, not merely asserted
- Chemistry
- Clarity
- Code
- Codes vs. Chapters.
- Coherence versus Correspondence.
- Communication Contract (TV).
- Construction (vs. Depiction).
- Constructive ignorance.
- Constructivism
- Contestability
- Continuous acting.
- Contract and theses are separate.
- Correct reading
- Counter-Thesis → Test Result
- Cut/Act Log.
- DIKW Pyramid.
- Datum → information
- Dentistry
- Der Physik-Effekt
- Douglas, M.
- Economics
- Effect (Wirkung)
- Effect.
- Effects
- Effort.
- English
- Ernst Cassirer
- Example cases.
- 'Example: flow.'
- Falsification criterion
- Family
- Feyerabend
- Feyerabend, P.
- Fields
- Fields of application.
- Floridi, L.
- Foundation
- Framework and grammar.
- Frigg, R., Hartmann, S.
- Gebru, T. et al.
- German
- Hoffman, D. D.
- Hossenfelder, S.
- How we do it.
- How? Five clauses.
- I-P-O
- I-P-O (Input – Process – Output).
- I-P-O error
- I-P-O.
- Institutionalized Illusion
- Institutionalized Illusion.
- Interface Theory (Hoffman).
- 'Interim finding: the same operation at three boundaries.'
- Investing
- Kahneman, D.
- Kant, I.
- Kauffman, S.
- Known-Failure Register
- Known-Failure Register.
- Kuhn
- Kuhn, T. S.
- Lakatos
- Lakatos, I.
- Landauer
- Landauer, R.
- Landauer’s Principle.
- Language
- Lebenslügen (Life Lies)
- Level
- Magnani, L.
- Magnani, L., Nersessian, N. J., Pizzi, C. (eds.)
- Measurements
- Medicine
- Mitchell, M. et al.
- Mori, M.
- Natural science.
- Norton, J. D.
- Nosek, B. A. et al.
- Not “avoidable”.
- Not “false”.
- Objects
- Ontology (this book)
- Pattern (Constitution of).
- Patterns
- Peirce, C. S.
- Penrose, R.
- Performative / Performative Utterance (Austin, Searle).
- Personal approach and maturation.
- Philosophy follows function
- Physics
- Politics
- Popper
- Popper, K.
- Probity.
- Problem binding
- Psychology
- Pure actuality (inaccessible)
- Question
- Raw-Data Myth.
- Repository
- Research Task (FA).
- Rigid/Non-Rigid Boundary (Kauffman, Douglas, Mori).
- Routing
- STOP condition
- Science
- Scope.
- Searle, J. R.
- Separation-Layer Hierarchy.
- Shannon, C. E.
- Signals
- Sincerity.
- Sorites Test.
- Sorites test
- Spacetime
- Spencer-Brown, G.
- State
- Supplementary to existing standards, not in their place
- Taleb, N. N.
- Tegmark, M.
- Template.
- The P/O labeling
- The admissibility conditions
- The assignment of symbols.
- The chain of cuts.
- The contract is ontology-neutral.
- The error in the first version.
- The meaning cut
- The self-test itself
- Thesis / Observation
- Thing-in-Itself (Kant).
- Tools.
- Traceability Checker
- Truth.
- Unknown loss.
- Vaihinger
- Voluntarily adopted, not enforced
- Weisberg, M.
- Wheeler, J. A.
- Who examines the examiner?
- Why a contract?
- Wittgenstein
- Zadeh, L. A.
- Zurek, W. H.
- achievement
- apparatus
- appearance
- appearance of knowledge
- consistency check
- constructing
- constructors of ignorance
- control construct
- decoherence
- economics
- effect
- event
- external check
- failing
- false Is
- false Ought
- feedback capping
- gaps
- humanities
- information
- internal check
- knowledge
- learning
- meaning cut
- measurement
- naming
- natural science
- necessary
- no final decision
- philosophers
- physicists
- process check
- recipient
- refutation check
- self-check
- stabilized, named, and stored
- stance
- tautology
- test
- testing of the opposing position
- the whole becomes more through testing enactment
- there are no natural cuts.
- thing-in-itself
- threshold
- tool
- von Klitzing, K., Dorda, G., Pepper, M.
- “The data speak for themselves.”
crossrefs:
  note: mentions of chapters/sections or 'above/below'; target L unless resolved
  items:
  - from: kap-001.03
    mention: rom another field can follow. Chapter 1 clarifies what this means, wh
    target: L
  - from: kap-001.10
    mention: ould read the preface and, in Chapter 1, the first sections (the ques
    target: L
  - from: kap-001.10
    mention: appendix “Research Tasks” and Chapter 8. These parts stand on their o
    target: L
  - from: kap-001.10
    mention: and research task FA20, then Chapters 2 and 3 (data, information) and
    target: L
  - from: kap-001.10
    mention: and 3 (data, information) and Chapter 6. Readers who want to test the
    target: L
  - from: kap-001.10
    mention: od and its origin should read Chapters 5 and 7.
    target: L
  - from: kap-002.01
    mention: r distinction — worked out in Chapter 6 — between this book’s positio
    target: L
  - from: kap-007.06
    mention: above both; the book shows in Chapter 6 that this holds for every exa
    target: L
  - from: kap-010.05
    mention: chy of separation layers that Chapter 2 develops in detail. This star
    target: L
  - from: kap-012.09
    mention: truction steps themselves, as Chapter 6, at the end of this book, aft
    target: L
  - from: kap-012.11
    mention: ment with Kant and Hoffman in Chapter 6. Here, at the beginning, it s
    target: L
  - from: kap-013.02
    mention: or boundaries at this point. Chapter 2 will expand this thought into
    target: L
  - from: kap-013.03
    mention: interactions – a finding that Chapter 6 will show in detail using fie
    target: L
  - from: kap-013.04
    mention: 'n of the same basic decision: Chapter 2 of this book shows *that* rea'
    target: L
  - from: kap-013.05
    mention: 'with Landauer’s principle in Chapter 3: what acts is the enactment o'
    target: L
  - from: kap-015.03
    mention: ed anywhere – a case to which Chapter 5 of this book is devoted in de
    target: L
  - from: kap-016.02
    mention: ceived at all. Perception, as Chapter 6 shows in detail, is itself al
    target: L
  - from: kap-017.01
    mention: rd is not an argument. Before Chapter 2 carries out these three conse
    target: L
  - from: kap-017.02
    mention: en by the Sorites test, which Chapter 2 unfolds in detail. It is stro
    target: L
  - from: kap-017.05
    mention: the empirical finding, which Chapter 2 will show across many individ
    target: L
  - from: kap-017.05
    mention: 'hey support the boundary from Chapter 1 in different ways: the Sorite'
    target: L
  - from: kap-017.06
    mention: now on doubly secured ground. Chapter 2 begins with the first of them
    target: L
  - from: kap-018.01
    mention: Chapter 1 ends with three consequences
    target: L
  - from: kap-024.02
    mention: ss is, as the counter-test in Chapter 3 shows (F3b), the counting of
    target: L
  - from: kap-028.06
    mention: l understanding of knowledge (Chapter 4). The storage cut, however, r
    target: L
  - from: kap-029.01
    mention: Chapter 2 ends with a decision that was
    target: L
  - from: kap-030.01
    mention: lows uses the I-P-O grid from Chapter 1 – input, process, output. As
    target: L
  - from: kap-031.06
    mention: ns (treated in more detail in Chapter 6). Not everyone takes this ste
    target: L
  - from: kap-033.02
    mention: se (see the strengthenings in Chapter 6), the debt shifts to the ques
    target: L
  - from: kap-034.02
    mention: tanding already introduced in Chapter 1, this is not a statement abou
    target: L
  - from: kap-034.05
    mention: gy, but the same finding that Chapter 1 introduced with the I-P-O gri
    target: L
  - from: kap-034.05
    mention: 'missible in exactly the sense Chapter 1 introduced: they cannot be re'
    target: L
  - from: kap-036.02
    mention: lies in the same economy that Chapter 6 shows in detail with Hoffman’
    target: L
  - from: kap-037.01
    mention: Chapter 3 closes with an observation th
    target: L
  - from: kap-038.08
    mention: up – the same structure that Chapter 3 captured as an event with Lan
    target: L
  - from: kap-039.06
    mention: roceeds in detail is shown by Chapter 7 using Kuhn’s concept of parad
    target: L
  - from: kap-041.10
    mention: '- **Problem binding**: Chapter 4 (Knowledge), with a link back'
    target: L
  - from: kap-041.10
    mention: owledge), with a link back to Chapter 1 (correspondence as an inadmis
    target: L
  - from: kap-042.06
    mention: technical expression of what Chapter 4 calls the “Institutionalized
    target: L
  - from: kap-042.10
    mention: the compensation principle in Chapter 3 has already shown – but makes
    target: L
  - from: kap-042.11
    mention: 'Chapter 4 is thus complete: from the in'
    target: L
  - from: kap-044.01
    mention: Chapter 4 develops an observation that
    target: L
  - from: kap-044.08
    mention: st exactly what, according to Chapter 4, was the only thing science h
    target: L
  - from: kap-045.02
    mention: ngs are, like every effect in Chapter 2, at first present continuousl
    target: L
  - from: kap-045.02
    mention: to the pattern formation from Chapter 2 – a classification procedure
    target: L
  - from: kap-045.04
    mention: category error – that arises, as shown above, only where the constructedne
    target: L
  - from: kap-045.06
    mention: further confirmation of what Chapter 6 shows with Hoffman’s interfac
    target: L
  - from: kap-046.03
    mention: that knowledge turned out, in Chapter 4, to be a functional fiction (
    target: L
  - from: kap-048.03
    mention: s repeat the same answer (see Chapter 1, section “Intrinsic Incommens
    target: L
  - from: kap-049.03
    mention: asure of pattern formation in Chapter 2.
    target: L
  - from: kap-050.06
    mention: agnoses? This is the question Chapter 6 deals with.
    target: L
  - from: kap-051.01
    mention: Chapter 5 ended with an open, technical
    target: L
  - from: kap-051.02
    mention: chy of separation layers from Chapter 2. That this is not a peculiari
    target: L
  - from: kap-052.02
    mention: chy of separation layers from Chapter 2 – and in doing so, it uncover
    target: L
  - from: kap-052.03
    mention: Chapter 2 began with “continuous acting
    target: L
  - from: kap-052.04
    mention: ows the decision left open in Chapter 2, between two versions of the
    target: L
  - from: kap-052.04
    mention: y inserted retroactively into Chapter 2 – marked there with a forward
    target: L
  - from: kap-052.19
    mention: Shift the debts up one level (see below); no new premise.
    target: L
  - from: kap-053.02
    mention: Chapter 2 has already shown why, for re
    target: L
  - from: kap-053.04
    mention: rms, from a second side, what Chapter 2 described as a construction p
    target: L
  - from: kap-053.04
    mention: The logic of separation from Chapter 2 would not necessarily need th
    target: L
  - from: kap-056.02
    mention: level this book described in Chapter 2 as “continuous acting” – here
    target: L
  - from: kap-056.03
    mention: structures. What was shown in Chapter 2 as a chain of measurement, pa
    target: L
  - from: kap-056.04
    mention: 'y the viability criteria from Chapter 5: does the formed category car'
    target: L
  - from: kap-057.03
    mention: separation-layer hierarchy in Chapter 2, independent of Hoffman – but
    target: L
  - from: kap-057.06
    mention: e, one already anticipated in Chapter 5 without being named there yet
    target: L
  - from: kap-058.03
    mention: ', the viability criteria from Chapter 5, here no longer as a criterio'
    target: L
  - from: kap-059.02
    mention: has no need of at any point. Chapter 2 explicitly took continuous ac
    target: L
  - from: kap-059.05
    mention: sical-metrological access, as Chapter 2 has shown using fields and in
    target: L
  - from: kap-060.02
    mention: ', the viability criteria from Chapter 5, Hoffman’s fitness optimizati'
    target: L
  - from: kap-060.03
    mention: this meaning was developed in Chapter 2 with measurement as a creativ
    target: L
  - from: kap-060.05
    mention: the sense of arbitrariness – Chapters 2 through 4 have shown this in
    target: L
  - from: kap-061.02
    mention: Chapter 1 introduced the pyramid under
    target: L
  - from: kap-061.03
    mention: he postulate of raw data that Chapter 2 has shown to be untenable. Wh
    target: L
  - from: kap-061.03
    mention: stitutionalized Illusion that Chapter 4 has uncovered. The pyramid it
    target: L
  - from: kap-062.05
    mention: n to be anticipated, one that Chapter 5 unfolds in detail using langu
    target: L
  - from: kap-063.02
    mention: f the viability criteria from Chapter 5, proven itself viable for ove
    target: L
  - from: kap-063.03
    mention: the postulate of raw data in Chapter 2 and as the Institutionalized
    target: L
  - from: kap-063.03
    mention: Institutionalized Illusion in Chapter 4. A consistent theory of categ
    target: L
  - from: kap-065.02
    mention: a world made of information (Chapter 3) or in the engagement with Fl
    target: L
  - from: kap-065.02
    mention: the engagement with Floridi (Chapter 6). What remains open is how fa
    target: L
  - from: kap-067.01
    mention: guage, a confirmation of what Chapter 1 has already shown as intrinsi
    target: L
  - from: kap-069.05
    mention: One possible form of what Chapter 8 describes as a Cut/Act log (B
    target: L
  - from: kap-071.17
    mention: 'tire vocabularies and scales: Chapter 4 shows how the same mechanism'
    target: L
  - from: kap-071.21
    mention: e rather than correspondence, Chapter 4). A category is viable if it
    target: L
  - from: kap-071.27
    mention: 'stitutionalized Illusion from Chapter 4: tested against nothing, beca'
    target: L
  - from: kap-071.33
    mention: imple, as the counter-test in Chapter 3 has shown. Assembling these b
    target: L
  - from: kap-072.01
    mention: Chapter 7 ends with an observation that
    target: L
  - from: kap-073.01
    mention: e, but follows the habit that Chapter 4 (“Coherence versus Correspond
    target: L
  - from: kap-073.02
    mention: rement. Examined in detail in Chapter 2, “Inadmissible but Necessary
    target: L
  - from: kap-073.03
    mention: rehand. Examined in detail in Chapter 3, “Inadmissible but Necessary
    target: L
  - from: kap-073.04
    mention: claim. Examined in detail in Chapter 4, “Inadmissible but Necessary
    target: L
  - from: kap-075.05
    mention: 'ing, but specifically: “Check Chapter X against the eight points.” Wi'
    target: L
  - from: kap-076.04
    mention: tegorization – the subject of Chapters 2 through 4 – and event – the s
    target: L
  - from: kap-076.05
    mention: 'gap concerns a decision that Chapter 3 deliberately left open (BE4):'
    target: L
  - from: kap-077.01
    mention: one or the most complete. As Chapter 6 has already prepared under th
    target: L
  - from: kap-081.02
    mention: ransformation, not depiction (Chapter 5, Chapter 6).
    target: L
  - from: kap-081.02
    mention: on, not depiction (Chapter 5, Chapter 6).
    target: L
  - from: kap-081.04
    mention: rather than merely asserted (Chapter 8; detailed in the section “Tra
    target: L
  - from: kap-081.06
    mention: on from processing to output (Chapter 1, Chapter 6).
    target: L
  - from: kap-081.06
    mention: cessing to output (Chapter 1, Chapter 6).
    target: L
  - from: kap-081.07
    mention: Examples of Category Errors”; Chapter 7).
    target: L
  - from: kap-081.10
    mention: at it does not exempt itself (Chapter 7).
    target: L
  - from: kap-081.13
    mention: t abstract scientific theory (Chapters 1 and 2).
    target: L
  - from: kap-081.15
    mention: e”, Mori’s “uncanny valley”) (Chapter 6).
    target: L
  - from: kap-081.16
    mention: ot a map of actuality itself (Chapter 2, Chapter 6).
    target: L
  - from: kap-081.16
    mention: actuality itself (Chapter 2, Chapter 6).
    target: L
  - from: kap-081.17
    mention: (appendix, database example; Chapter 3).
    target: L
  - from: kap-081.18
    mention: ere is no model in actuality (Chapter 1, “Inadmissible – What That Me
    target: L
  - from: kap-089.01
    mention: ty, not the other way around (Chapter 3 develops this case in detail)
    target: L
  - from: kap-091.01
    mention: the same I-P-O boundary from Chapter 1, played out here across six t
    target: L
  - from: kap-098.05
    mention: 'e compensation principle from Chapter 3: there, a boundary is managed'
    target: L
  - from: kap-098.06
    mention: e compensation principle from Chapter 3, the following list records f
    target: L
  - from: kap-106.01
    mention: Chapter 3 has shown, at the counter-tes
    target: L
  - from: kap-106.05
    mention: this book treats in detail in Chapter 3 (C5a).
    target: L
  - from: kap-107.04
    mention: Also Apply to This Book?” in Chapter 6 has already demonstrated – be
    target: L
  - from: kap-108.06
    mention: Bohmian mechanics among them, Chapter 6) still disagree – and for tha
    target: L
  - from: kap-110.01
    mention: book warns against elsewhere (Chapter 5, reflexivity W5, self-applica
    target: L
  - from: kap-110.01
    mention: 'lexivity W5, self-application Chapter 6): it would never measure its'
    target: L
  - from: kap-110.01
    mention: st mere confirmation-seeking (Chapter 7). The following list describe
    target: L
  - from: kap-111.02
    mention: ation of the I-P-O error from Chapter 1, applied to language-model ou
    target: L
  - from: kap-111.03
    mention: his is exactly the conflation Chapter 3 uncovered at Landauer, only o
    target: L
  - from: kap-112.07
    mention: of the ladder of examples in Chapter 1 touch physical topics.
    target: L
  - from: kap-112.11
    mention: section “Reality & Action” in Chapter 1).
    target: L
  - from: kap-112.20
    mention: book can read the contract in Chapter 1 on its own (TV28); everything
    target: L
  - from: kap-113.03
    mention: f-test). This book does so in Chapter 6 (section “Does the Book’s Own
    target: L
  - from: kap-114.01
    mention: a world made of information (Chapter 3) and the limit of cognition (
    target: L
  - from: kap-114.01
    mention: ) and the limit of cognition (Chapter 6).
    target: L
  - from: kap-114.03
    mention: s, contrary to the finding in Chapter 6 that this point of comparison
    target: L
  - from: kap-114.04
    mention: '- The counter-test in Chapter 3 yields a reading in which the'
    target: L
  - from: kap-114.06
    mention: n standard, this is stated in Chapter 6 (self-application), in the la
    target: L
  - from: kap-116.04
    mention: sen potentials (Hossenfelder, Chapter 3) and the question of the stat
    target: L
  - from: kap-116.04
    mention: initial conditions (Penrose, Chapter 6). Load-bearing statements wou
    target: L
  - from: kap-116.04
    mention: -P-O and entry in the matrix (Chapter 7) follow from it. Einstein’s 1
    target: L
  - from: kap-116.12
    mention: cess check, refutation check; Chapter 7) need, first, a format in whi
    target: L
  - from: kap-116.23
    mention: of the ladder of examples in Chapter 1 withstand specialist examinat
    target: L
  - from: kap-118.03
    mention: s entirely within appearance (Chapter 6).
    target: L
  - from: kap-118.06
    mention: rs would have to be measured (Chapter 7, following Feyerabend).
    target: L
  - from: kap-118.07
    mention: nce has ever actually tested (Chapter 4).
    target: L
  - from: kap-118.09
    mention: 'ommunication Contract (TV).** Chapter 1: the agreement between sender'
    target: L
  - from: kap-118.10
    mention: ing for an unreachable proof (Chapter 7).
    target: L
  - from: kap-118.11
    mention: truction, never as depiction (Chapter 6).
    target: L
  - from: kap-118.12
    mention: s as fields acting on fields (Chapter 2).
    target: L
  - from: kap-118.15
    mention: . No “raw datum” is ever raw (Chapter 2).
    target: L
  - from: kap-118.16
    mention: presented as pure discovery (Chapter 5).
    target: L
  - from: kap-118.17
    mention: ontological degrees of truth (Chapter 1, Chapter 6).
    target: L
  - from: kap-118.17
    mention: degrees of truth (Chapter 1, Chapter 6).
    target: L
  - from: kap-118.18
    mention: a number, a name, or storage (Chapter 2).
    target: L
  - from: kap-118.19
    mention: to Popper’s falsificationism (Chapter 7) and is one of the criteria o
    target: L
  - from: kap-118.20
    mention: accomplish such verification (Chapter 4).
    target: L
  - from: kap-118.21
    mention: or fitness rather than truth (Chapter 6).
    target: L
  - from: kap-118.23
    mention: efore carried as “knowledge” (Chapter 4).
    target: L
  - from: kap-118.25
    mention: at it is real as a substance (Chapter 3).
    target: L
  - from: kap-118.26
    mention: this origin is not concealed (Chapter 5).
    target: L
  - from: kap-118.28
    mention: single datum from an effect (Chapter 2).
    target: L
  - from: kap-118.30
    mention: anything, but only registers (Chapter 2).
    target: L
  - from: kap-118.31
    mention: edure, not in the individual (Chapter 4, Chapter 8).
    target: L
  - from: kap-118.31
    mention: in the individual (Chapter 4, Chapter 8).
    target: L
  - from: kap-118.32
    mention: gory-formation preceded them (Chapter 2).
    target: L
  - from: kap-118.35
    mention: are experienced as “strange” (Chapter 6).
    target: L
  - from: kap-118.37
    mention: be capable of probity at all (Chapter 4, Chapter 8).
    target: L
  - from: kap-118.37
    mention: of probity at all (Chapter 4, Chapter 8).
    target: L
  - from: kap-118.38
    mention: nded on an imposed threshold (Chapter 2; open edge M5).
    target: L
  - from: kap-118.39
    mention: e separation-layer hierarchy (Chapter 6).
    target: L
  - from: kap-118.40
    mention: '- **Transparency (TV1–TV3).** Chapter 1: a relation between sender an'
    target: L
  - from: kap-118.41
    mention: t carry weight in practice?” (Chapter 4, Chapter 5).
    target: L
  - from: kap-118.41
    mention: ght in practice?” (Chapter 4, Chapter 5).
    target: L
  - from: kap-118.42
    mention: (appendix, database example; Chapter 3, “Information as a Cognitive
    target: L
  - from: kap-118.42
    mention: as a Cognitive Achievement”; Chapter 1, I-P-O determinism in languag
    target: L
  - from: kap-119.04
    mention: logy of information (F8). See Chapter 3, G6.
    target: L
  - from: kap-119.09
    mention: lation as a source of unease (Chapter 6, “Life at the Boundary”).
    target: L
  - from: kap-119.10
    mention: 'London (1975). Foundation for Chapter 7, “Feyerabend: Against Categor'
    target: L
  - from: kap-119.15
    mention: al structural realism (F8) in Chapter 6.
    target: L
  - from: kap-119.19
    mention: 'mized for fitness, not truth (Chapter 6, “Hoffman’s Interface: Fitnes'
    target: L
  - from: kap-119.20
    mention: the model, not of the world (Chapter 3).
    target: L
  - from: kap-119.22
    mention: ing-in-Itself – Kant Reread”, Chapter 6.
    target: L
  - from: kap-119.23
    mention: een rigidity and dissolution (Chapter 6, “Life at the Boundary”).
    target: L
  - from: kap-119.24
    mention: 'hicago (1962). Foundation for Chapter 7, “Kuhn: Paradigms as a Change'
    target: L
  - from: kap-119.25
    mention: 'bridge (1970). Foundation for Chapter 7, “Lakatos: Research Programs'
    target: L
  - from: kap-119.27
    mention: to “constructive ignorance” (Chapter 7).
    target: L
  - from: kap-119.30
    mention: t and subject trigger unease (Chapter 6, “Life at the Boundary”).
    target: L
  - from: kap-119.35
    mention: ', Wien (1934). Foundation for Chapter 7, “Popper: Falsification as Cr'
    target: L
  - from: kap-119.43
    mention: or G4 and the counter-test in Chapter 3.
    target: L
abbreviations:
  AI:
    expansion: L
    para: kap-001.05
  DIKW:
    expansion: L
    para: kap-010.05
  JPEG:
    expansion: L
    para: kap-011.03
  RAID:
    expansion: L
    para: kap-031.04
  ECC:
    expansion: L
    para: kap-031.04
  GRW:
    expansion: L
    para: kap-033.05
  CSL:
    expansion: L
    para: kap-033.05
  ISO:
    expansion: L
    para: kap-039.04
  GPS:
    expansion: L
    para: kap-041.05
  LLM:
    expansion: L
    para: kap-042.01
  KI:
    expansion: L
    para: kap-053.05
  MMS:
    expansion: L
    para: kap-069.03
  MBR:
    expansion: L
    para: kap-081.03
  WF:
    expansion: L
    para: kap-081.03
  FA:
    expansion: L
    para: kap-081.03
  TV:
    expansion: L
    para: kap-081.03
  ISA:
    expansion: L
    para: kap-093.01
  PBR:
    expansion: L
    para: kap-105.01
  KF:
    expansion: L
    para: kap-110.01
  JSON:
    expansion: L
    para: kap-111.15
  ML:
    expansion: L
    para: kap-111.17
  OSI:
    expansion: L
    para: kap-112.04
  ACM:
    expansion: L
    para: kap-119.18
  IBM:
    expansion: L
    para: kap-119.26
  FAT:
    expansion: L
    para: kap-119.29
  IEEE:
    expansion: L
    para: kap-119.30
  MA:
    expansion: L
    para: kap-119.33
para_sha256_12:
  front.01: 586a41512829
  front.02: 3bf33d4a0722
  front.03: 675136b4988c
  front.04: 0a000ef463d3
  front.05: 460342436e8a
  kap-001.01: 659efa58acd1
  kap-001.02: 8c1b227e5b15
  kap-001.03: 2e03e964ce1b
  kap-001.04: 9f1fa3a585d4
  kap-001.05: 9a25194469d9
  kap-001.06: 12f521e12f71
  kap-001.07: cb0c131bf580
  kap-001.08: 89d1af536321
  kap-001.09: 49da59ad18d9
  kap-001.10: db7bb49b6f1c
  kap-001.11: ff3eaa2385f3
  kap-001.12: ddb6260b72ca
  kap-001.13: f273744d607d
  kap-002.01: 32a159de7d49
  kap-004.01: 0d662e70f288
  kap-004.02: 5af425f01355
  kap-004.03: ee721802e39b
  kap-004.04: 0b6bdf381da3
  kap-004.05: a61285ee2ef1
  kap-004.06: 82412b2d5c27
  kap-004.07: e2108aac1806
  kap-004.08: 96818a486b4c
  kap-004.09: 05b6f672305f
  kap-004.10: 2856928e6af8
  kap-004.11: 49b031310ac5
  kap-004.12: baaaea3f3917
  kap-005.01: 8733c8927f3e
  kap-005.02: 531cf8e6e841
  kap-006.01: 1a46e4f2ebfe
  kap-006.02: bfd1f372aebb
  kap-006.03: ef45b83a2925
  kap-006.04: 27704b992387
  kap-006.05: 489dba56d569
  kap-006.06: 7eb7c4f46d86
  kap-006.07: 50da7a78e212
  kap-006.08: a03908f4d437
  kap-006.09: a66cd1c0dab0
  kap-006.10: 4f825351c44f
  kap-006.11: 2ce5135fb280
  kap-006.12: 935eef491d1b
  kap-006.13: 80799d21501b
  kap-006.14: de7cb597cdb1
  kap-006.15: 9f0eaa17f7ae
  kap-006.16: eb5105698052
  kap-006.17: e4104ad7d420
  kap-006.18: 4bff10ba4129
  kap-006.19: 1145fc3a20c5
  kap-006.20: aac31a0a5128
  kap-006.21: 2e23c85c6f95
  kap-006.22: 2810368a6bef
  kap-006.23: 036f17b1dd42
  kap-007.01: 26b269ecdbd7
  kap-007.02: 6bac76adfc4d
  kap-007.03: f27e008f6069
  kap-007.04: b9d835fd4442
  kap-007.05: 7318cfbeee96
  kap-007.06: 0032b7b2d57a
  kap-008.01: f5e4f181cbff
  kap-009.01: 064a71508afa
  kap-009.02: 9b487a2a8aca
  kap-009.03: 30f5cd934705
  kap-009.04: 3a2038145743
  kap-009.05: 1f0653902eba
  kap-009.06: 2f0042518bc1
  kap-009.07: 180024aee623
  kap-010.01: ce46a68e1d0d
  kap-010.02: f8b48bce65b1
  kap-010.03: 38055ad68ad4
  kap-010.04: a75065ada408
  kap-010.05: d69a24b79b44
  kap-010.06: a5e4482168af
  kap-010.07: 130231aa6662
  kap-010.08: 873d9b02a23b
  kap-010.09: 32e1ced3a0e3
  kap-010.10: 1235c328c2fe
  kap-010.11: 6d76218fdd04
  kap-010.12: 119ef6a9bed4
  kap-010.13: a27340feb3a4
  kap-010.14: a55617e9c897
  kap-010.15: 17ed75c06899
  kap-010.16: 556ea7d5e17e
  kap-010.17: f4b48f56500e
  kap-010.18: 4b512690e05c
  kap-010.19: 4883cdd77159
  kap-010.20: 39085a424fcd
  kap-011.01: 86c39d706eab
  kap-011.02: 2b1e9dbe5da4
  kap-011.03: bd5d2fd770b8
  kap-011.04: 98d24063bee8
  kap-012.01: 870edc78d543
  kap-012.02: b6d9476caf84
  kap-012.03: 46308f4a320e
  kap-012.04: 845fedd5dc59
  kap-012.05: aecb0e9bc9e0
  kap-012.06: ad3fa710b53f
  kap-012.07: 6a1e95bb43d9
  kap-012.08: bfad2f74e628
  kap-012.09: 67fcb8ba09eb
  kap-012.10: afb0eaa7e2c3
  kap-012.11: ea00250c2396
  kap-012.12: 20ef9c62d9a5
  kap-013.01: 10fa459ddfc2
  kap-013.02: f0c175db836e
  kap-013.03: 5b98ae3f9597
  kap-013.04: e48c12c9bd82
  kap-013.05: 3f9e25579dcd
  kap-013.06: cb5e152d8c2b
  kap-014.01: 60d0aada53e2
  kap-014.02: 3ba3a3d60191
  kap-014.03: 8fdfd481954b
  kap-014.04: f996b737b51c
  kap-014.05: 935ccb3955e8
  kap-014.06: 844d2dd67fbe
  kap-014.07: f29bdf3960b2
  kap-014.08: 896019f54ddf
  kap-014.09: 8e7fb9591938
  kap-014.10: 35e7fcdda437
  kap-015.01: 25d55b6154d6
  kap-015.02: fbf4ad540027
  kap-015.03: fde4e21611ef
  kap-015.04: ac8517ed2f22
  kap-015.05: 9179b7093d9b
  kap-015.06: 35ad8f71b450
  kap-015.07: c3d0b7c8e98a
  kap-015.08: 6efe1a3da62e
  kap-016.01: 44c370b430a4
  kap-016.02: 9365e7c1227c
  kap-016.03: ca08d87b4ba6
  kap-016.04: 8d1b8815abbf
  kap-016.05: 95f4792e9548
  kap-016.06: eca7c3627bd2
  kap-016.07: 77e918f5ee70
  kap-016.08: 11d2a2032563
  kap-016.09: d252ef0dd024
  kap-017.01: 6ca1ea460ce8
  kap-017.02: 93950490c89b
  kap-017.03: dc3b9d354dac
  kap-017.04: accc6a62ec42
  kap-017.05: d38041cea449
  kap-017.06: 4b77575298e5
  kap-018.01: cea9dcf6129f
  kap-018.02: 1bb493827564
  kap-018.03: 0cd419c0cc4a
  kap-019.01: 121fc9af42e9
  kap-019.02: 236a1ce73cd1
  kap-019.03: cad4fe426d22
  kap-019.04: 04e5fa0187e2
  kap-019.05: f590f9903313
  kap-019.06: 9b7e9236c776
  kap-019.07: d9a28e5202c8
  kap-020.01: 556ceff00fac
  kap-020.02: 7116ff55fa99
  kap-020.03: 4bb8b26b12b1
  kap-020.04: 42eeb18e9eab
  kap-020.05: a3db2052de88
  kap-020.06: cf5b5e0f7629
  kap-020.07: 52149baa28f8
  kap-020.08: ce1e825f3363
  kap-020.09: 3fc4de367759
  kap-020.10: 47efcbb07842
  kap-020.11: cefb53bed9ee
  kap-020.12: db82056bd057
  kap-020.13: f7a598f09b77
  kap-021.01: 20f219e965a9
  kap-021.02: 8ef4c719b510
  kap-021.03: 576d78c29dbe
  kap-021.04: cdd0f2953cb8
  kap-022.01: 28a62f451880
  kap-022.02: 72bac3c5d52a
  kap-022.03: ea66089b9f6b
  kap-022.04: 441aeae0b6d2
  kap-022.05: b7feeb1795c2
  kap-022.06: 444e2bc2da6a
  kap-023.01: c66d662e68f8
  kap-023.02: d3a4e9dbeb5e
  kap-023.03: 30e1c6835b72
  kap-023.04: 1fda27be8bf4
  kap-023.05: 3f1bf17ff4ac
  kap-023.06: 8be5812f7c38
  kap-024.01: c12745f95b39
  kap-024.02: 378dd365b359
  kap-024.03: ab3d4a271396
  kap-024.04: 42d2162031a8
  kap-025.01: 80e499d951ff
  kap-025.02: 0f7bbfd339c8
  kap-025.03: 5dbfc5cf80cc
  kap-025.04: 14c0e103be5c
  kap-025.05: cae1325e5415
  kap-025.06: 27f9345e25b3
  kap-025.07: 180bb8d9addf
  kap-026.01: 94417ca689be
  kap-026.02: f652136781de
  kap-026.03: ecad4b25a9f1
  kap-026.04: a9b1b7e87cd1
  kap-026.05: 1996d1e67517
  kap-026.06: 3795cadd030a
  kap-026.07: 20f8f2e3c06c
  kap-026.08: ddb1a60034e4
  kap-027.01: 9c90471d41f3
  kap-027.02: 19e01dc2a226
  kap-027.03: 42cca24ddd50
  kap-027.04: 3ce9b4b427be
  kap-027.05: 067ea0149e89
  kap-027.06: 4a01ff9c8316
  kap-027.07: a1356eedcec6
  kap-028.01: fd669a6e20aa
  kap-028.02: 01dfca5f6705
  kap-028.03: 42b8ecf6af6a
  kap-028.04: d13fbf0bb5b3
  kap-028.05: eabdb21c74f1
  kap-028.06: 02db744cf59e
  kap-028.07: 23678e4b2441
  kap-029.01: af67ad5a8a22
  kap-029.02: 049e5e6709f3
  kap-029.03: ee7f334d8d73
  kap-030.01: 1e3e241d4c8c
  kap-030.02: 7268fabec1fb
  kap-030.03: 95fc1dc8b13f
  kap-030.04: 524edab94f6a
  kap-030.05: 9547af636da4
  kap-030.06: be1951bba38d
  kap-030.07: 39502541efdc
  kap-030.08: ab6eba9c47ab
  kap-030.09: c9d321336f4c
  kap-030.10: ed5f00ac887a
  kap-030.11: 96c529ce2baf
  kap-030.12: 94745efcaf1d
  kap-030.13: 0ba50ae49c32
  kap-030.14: 98da665a622b
  kap-030.15: d5b75fecbc50
  kap-030.16: e257074e87bc
  kap-030.17: c1282c253561
  kap-030.18: 4c40abc378ba
  kap-030.19: 86db9c8010a3
  kap-031.01: 1b28038a4882
  kap-031.02: a0ad9c4a8fd4
  kap-031.03: b7f726e58d7b
  kap-031.04: e4cc70bd71e4
  kap-031.05: 283ab5e2910f
  kap-031.06: 301e7d3a4b69
  kap-031.07: 5ddb571a7db3
  kap-032.01: 03d0ab67f532
  kap-032.02: f888b0942dc1
  kap-032.03: 43f92576daef
  kap-033.01: b99d8375c242
  kap-033.02: bfbae2a07142
  kap-033.03: ad4fe77bdcdf
  kap-033.04: 2d5e8ebc75d4
  kap-033.05: 4920379e917f
  kap-033.06: 38080c3c750e
  kap-033.07: fe3be197a947
  kap-033.08: e662ce651a15
  kap-033.09: 6b156917712c
  kap-033.10: d5da114b5fac
  kap-033.11: 951dcee3a7a4
  kap-033.12: 886a884a5123
  kap-033.13: 951dcee3a7a4
  kap-033.14: a2980767cdd5
  kap-033.15: 6d9ec36bbfad
  kap-033.16: d0a00ee23570
  kap-033.17: 6b1e486c7e44
  kap-033.18: 691049da5775
  kap-033.19: 7e5cbb434be1
  kap-033.20: b6880b78a6f4
  kap-033.21: c84d3dd177b5
  kap-034.01: f37f24e5b0ea
  kap-034.02: a0f056bd5e1d
  kap-034.03: b522019f5b4b
  kap-034.04: 5c8d3db0591b
  kap-034.05: 1f39103a9738
  kap-034.06: ed0d8a2484a3
  kap-035.01: 3c083b2ce1de
  kap-035.02: 3e3baf53e394
  kap-035.03: 0e384f8514fe
  kap-035.04: 308fe09941b6
  kap-035.05: 84d25ab4071e
  kap-035.06: 97438f5ac1f5
  kap-036.01: c3c3270d70ed
  kap-036.02: 2e42a8ccd880
  kap-036.03: 949dcb8ba6d4
  kap-036.04: 8dbca1dea737
  kap-037.01: cce239909928
  kap-037.02: 6c87f7304303
  kap-038.01: 0589ba33f1fd
  kap-038.02: 60a6cc7aa29e
  kap-038.03: b89525966d17
  kap-038.04: de292da82660
  kap-038.05: '633195569929'
  kap-038.06: e92b61bc444d
  kap-038.07: bb7a6543cf04
  kap-038.08: 26f6cc14f3c9
  kap-038.09: 852c6f7ee4da
  kap-038.10: be35ddd7044a
  kap-038.11: 62da47456951
  kap-038.12: 0bf7befe7229
  kap-038.13: 8ba1a7b1f745
  kap-038.14: 3628132a3713
  kap-038.15: 5ff5fc2fdc55
  kap-039.01: 299c0e3c2912
  kap-039.02: 50d8307be7cf
  kap-039.03: 0994bc0ca07a
  kap-039.04: 4c428aaecca3
  kap-039.05: a1b09acd19be
  kap-039.06: 19caa5e1b9b8
  kap-039.07: a65753c00531
  kap-040.01: 616890b352e1
  kap-040.02: 851d44191a04
  kap-040.03: e34cec95d556
  kap-040.04: cd7651fbeacd
  kap-040.05: 8d4473d2de71
  kap-040.06: 10a5dcdaf164
  kap-040.07: 005c61facabb
  kap-040.08: c073d5b067bb
  kap-040.09: 92da469758f0
  kap-040.10: 0744b090bdb3
  kap-040.11: f39dc2572d00
  kap-040.12: ac0231d21751
  kap-040.13: 039f6d328430
  kap-040.14: df112fc03aa3
  kap-040.15: 601ac35500e0
  kap-041.01: e9bb4ef17fe9
  kap-041.02: 27f5b86924f4
  kap-041.03: ed880988df3f
  kap-041.04: ae7f3aaacd21
  kap-041.05: 09209347ec29
  kap-041.06: eb3da5125c84
  kap-041.07: 93f326ca6531
  kap-041.08: c4595b06b909
  kap-041.09: dbec69b98fc3
  kap-041.10: c8bd5a3454a3
  kap-041.11: ed94dc1d6bac
  kap-041.12: c6c788771f47
  kap-041.13: 01669ef3f9ca
  kap-042.01: 1e322a8836e4
  kap-042.02: 9c90b3599463
  kap-042.03: 8c6ee626dff5
  kap-042.04: 27bc933e8124
  kap-042.05: 1d687b9a0a89
  kap-042.06: c0a07314b0b9
  kap-042.07: 0be14f9f9d72
  kap-042.08: 1dad5dae191b
  kap-042.09: 15690bd569b0
  kap-042.10: 6931f7a9ae82
  kap-042.11: 3ddbca026287
  kap-043.01: aff5305b19e1
  kap-043.02: e335b6758a61
  kap-044.01: e9c10a3157af
  kap-044.02: 71f7c9d51321
  kap-044.03: ce16250481d5
  kap-044.04: a4eb88166aef
  kap-044.05: d96bd6e9f434
  kap-044.06: ea95d7ec7434
  kap-044.07: 6fadbaef3b1a
  kap-044.08: f24426b1980a
  kap-044.09: 1a58245de0cf
  kap-044.10: db59a4482e24
  kap-045.01: b0104e0100a0
  kap-045.02: be418c4265bd
  kap-045.03: af55d52cd492
  kap-045.04: 1f96490aaddb
  kap-045.05: 96c054f04832
  kap-045.06: 4c3193bed98f
  kap-045.07: 7b67c7f60f74
  kap-046.01: 8c466774b827
  kap-046.02: f8fbb7347e82
  kap-046.03: 09674f7fdde2
  kap-046.04: d5583a57be61
  kap-046.05: dde824199da1
  kap-046.06: 9a4aded5cb14
  kap-047.01: d354fd704d9c
  kap-047.02: 52b3219237a4
  kap-048.01: d595614c7a09
  kap-048.02: 607ea024f66d
  kap-048.03: 7fe1cf79fb1e
  kap-049.01: 829ef4e1a00d
  kap-049.02: ac33f6fd86ac
  kap-049.03: 0a747b3d78ad
  kap-049.04: 723b26199a89
  kap-050.01: fb1ef337714f
  kap-050.02: 2ae250d2904c
  kap-050.03: a17d3f390de8
  kap-050.04: 06c6bbfbb68f
  kap-050.05: 1b10964b1835
  kap-050.06: b69e4ece3a6d
  kap-050.07: 8d49b183e6ce
  kap-051.01: b7e9917c02ab
  kap-051.02: af4efb12ea29
  kap-051.03: 7e024e796b6f
  kap-052.01: 9381497882c3
  kap-052.02: 31bb372caeb0
  kap-052.03: 541d30575d50
  kap-052.04: a9bddbafa85f
  kap-052.05: 45661dcaf6db
  kap-052.06: a48a4d662327
  kap-052.07: 617734043bfa
  kap-052.08: da2ac576c91e
  kap-052.09: 6d031af10da7
  kap-052.10: 951dcee3a7a4
  kap-052.11: 93e9c389865e
  kap-052.12: 951dcee3a7a4
  kap-052.13: 789460625fae
  kap-052.14: 6f5909330f3a
  kap-052.15: d11bc911976e
  kap-052.16: ec39a5027f18
  kap-052.17: 0be8c6717bb6
  kap-052.18: 2fc5b8e0617f
  kap-052.19: aa9b9aa39909
  kap-052.20: 5a7ab06be7a2
  kap-052.21: a6d5da432296
  kap-053.01: 997cf127725a
  kap-053.02: 38fc071ce0fe
  kap-053.03: df98ced1c5dd
  kap-053.04: a964e9b837e1
  kap-053.05: 6d20fd36faac
  kap-053.06: 26db272d2079
  kap-054.01: 1000e4aa036a
  kap-054.02: 3d0b7b6372c0
  kap-054.03: 9618d014ee5a
  kap-054.04: 85740dbb76e5
  kap-054.05: 9b1b932e44fc
  kap-054.06: ce7db653f4f9
  kap-054.07: 6c37c5144dec
  kap-055.01: 8bc2c902911f
  kap-055.02: 356cc4a3b5ca
  kap-055.03: b86e165e87b1
  kap-055.04: f4489c602094
  kap-056.01: 60239c94c278
  kap-056.02: a625f79fc7bd
  kap-056.03: 0b00ffe5c8a8
  kap-056.04: 29154b7c84bb
  kap-056.05: d0943ffa8fe4
  kap-057.01: 2f73ac09f1ec
  kap-057.02: 5b8800116ffd
  kap-057.03: 287024eb9746
  kap-057.04: 806218d1a91b
  kap-057.05: ef2122176099
  kap-057.06: 6ef40c49101b
  kap-057.07: 26979d472392
  kap-058.01: 45c91ffa741b
  kap-058.02: da72d911722f
  kap-058.03: 56d54baf302a
  kap-058.04: 8d1ce5a67943
  kap-058.05: 2738c4e9e293
  kap-059.01: 4e29e9caa920
  kap-059.02: e65b482418e7
  kap-059.03: c61c2c2f9e88
  kap-059.04: 730bf7bf0985
  kap-059.05: ee7bef79cae3
  kap-059.06: 192ddcc43153
  kap-059.07: fa259381bdd6
  kap-059.08: f6d5ec123c28
  kap-059.09: 7f2a62cdcaf0
  kap-059.10: a12996042148
  kap-059.11: 9ce1c154dc93
  kap-059.12: fbefd13faa71
  kap-059.13: 48c695b1dd5e
  kap-059.14: 2faca2e4d587
  kap-059.15: aeee92065a48
  kap-059.16: 5f0fde4d72e0
  kap-060.01: 90c7bf49d7e1
  kap-060.02: 0c643d5f7381
  kap-060.03: 7c16db456c6e
  kap-060.04: c3eb92c5cd0b
  kap-060.05: bb187be0463b
  kap-061.01: 1de1aa45b865
  kap-061.02: b51456a5e74e
  kap-061.03: 113196f3c291
  kap-061.04: e2678193a186
  kap-061.05: a251f726baa9
  kap-061.06: 49b54dac9ba8
  kap-061.07: 1e4da40e5857
  kap-061.08: c52474b8c66c
  kap-061.09: 32a77cdad3f1
  kap-062.01: 3e47cbd1dc57
  kap-062.02: c2d5d2aacfab
  kap-062.03: 66aead7b6ea0
  kap-062.04: 8440840466d0
  kap-062.05: 020e280f8eae
  kap-062.06: ba796f0ee30e
  kap-063.01: a6231ac6d27f
  kap-063.02: ab874162a7f3
  kap-063.03: befd423c6bdd
  kap-063.04: 18b4faf8c3ba
  kap-063.05: 0fe179dbf370
  kap-063.06: 9ac07b2144cd
  kap-063.07: 78ef032f85b5
  kap-063.08: 20e1ae565585
  kap-064.01: c22669ee7fb7
  kap-065.01: a316a03cb56c
  kap-065.02: 55b570598645
  kap-066.01: d42d813f49d4
  kap-066.02: 48e34bd36e5c
  kap-066.03: 867f8a47a449
  kap-066.04: 74ce3e40b96b
  kap-066.05: 406b60c5c994
  kap-066.06: ef3edb64fb6b
  kap-066.07: 2ad7584fc3b5
  kap-067.01: 4bda83018a31
  kap-068.01: 3807deb7c24b
  kap-069.01: c3af3418ac5b
  kap-069.02: c0e12d1be430
  kap-069.03: ed386c8bd0b1
  kap-069.04: a5786ea6e3db
  kap-069.05: d0f2034e01f7
  kap-070.01: d161f2afe787
  kap-070.02: '378498724270'
  kap-070.03: 554321aa13e3
  kap-070.04: 409d06edf61b
  kap-071.01: f2617591f335
  kap-071.02: 59467d7aaae0
  kap-071.03: 20317a962aa8
  kap-071.04: b688551278a7
  kap-071.05: 44aed3fd749e
  kap-071.06: cefc12b1541c
  kap-071.07: fe18120c7165
  kap-071.08: b6ffbc8aec53
  kap-071.09: 80c05cb024e1
  kap-071.10: c75fed7edfff
  kap-071.11: 551c69dd4de0
  kap-071.12: 8f60e213bf20
  kap-071.13: 8b1a3296d19d
  kap-071.14: 2c0b3e13c3e0
  kap-071.15: 509e91876d9d
  kap-071.16: fb38a545c38d
  kap-071.17: fe8a78534590
  kap-071.18: bceeef1fc3c5
  kap-071.19: 8e0c0723e9ec
  kap-071.20: c2b0a72ac2b2
  kap-071.21: b9a758582bb8
  kap-071.22: fcb506487db2
  kap-071.23: 4bf3fcc15993
  kap-071.24: 5d4247b26bd4
  kap-071.25: de6fe29c6ea9
  kap-071.26: b3bf97cff11e
  kap-071.27: 6aa8175adc2e
  kap-071.28: 76c4f9d85cd7
  kap-071.29: 27e4f8cdef34
  kap-071.30: bf310ee31dbe
  kap-071.31: 4620d3cb59ec
  kap-071.32: 60938cc7ca55
  kap-071.33: 66d4462da3b3
  kap-071.34: f78c4e395ec9
  kap-071.35: a86a42b9203c
  kap-071.36: 5cad12ca3fc7
  kap-072.01: f8b251578ca5
  kap-072.02: ec2984db14a7
  kap-072.03: 4de9984e6446
  kap-072.04: 46aeabb2bf0d
  kap-073.01: b72cc610856e
  kap-073.02: 70ae30df067c
  kap-073.03: 66e7f0611e25
  kap-073.04: 88401864c217
  kap-073.05: b83d93100376
  kap-073.06: d75e3cacf4af
  kap-073.07: c5fd903dfff3
  kap-073.08: ad96356c6749
  kap-074.01: 9ede97e21cdc
  kap-074.02: 5422227f8e57
  kap-074.03: 5103e420a5ec
  kap-074.04: e766bff5d45d
  kap-075.01: d9eb491ccc8e
  kap-075.02: 560e7c22a791
  kap-075.03: fd0833e68175
  kap-075.04: 56f60c380ede
  kap-075.05: 75f5a8981ce7
  kap-075.06: 54b5fe50b7de
  kap-075.07: b45f09c92177
  kap-075.08: 0760a2a020ff
  kap-075.09: ef702f415ab8
  kap-075.10: 26223d3483bc
  kap-075.11: 22a037a5061c
  kap-075.12: 5673b11371d1
  kap-075.13: fa199ff44a96
  kap-075.14: 788b5537bd67
  kap-075.15: 5d9baf845942
  kap-075.16: 3a4e1a6c4ae1
  kap-075.17: 95096d34cec8
  kap-075.18: 3624be04f7c2
  kap-075.19: ce4595bfa9e5
  kap-075.20: c3035aedd0aa
  kap-075.21: dadde839e0f3
  kap-075.22: b72c6d0a6020
  kap-075.23: 09e9dcb9e121
  kap-075.24: 16aed455e72f
  kap-075.25: 6993de801b9a
  kap-076.01: da6aec445467
  kap-076.02: 567e6fe22adb
  kap-076.03: 9caa177c79fb
  kap-076.04: 7d6555253726
  kap-076.05: 31159a482420
  kap-076.06: 60588806b6f3
  kap-076.07: 3b0e877d55fe
  kap-076.08: f9a6d1e2be45
  kap-077.01: 84dc26049186
  kap-077.02: 4d94bbfb97c7
  kap-078.01: 2cda10282448
  kap-078.02: 2f47e04e0005
  kap-078.03: 77ca15fa3a6b
  kap-078.04: 1251af44e405
  kap-078.05: ffb5d28ff93b
  kap-078.06: 6e8165de47e2
  kap-078.07: 74ef3e59c9a1
  kap-078.08: 675742a75deb
  kap-079.01: 8378492c6289
  kap-080.01: 8f3d7a9fa831
  kap-081.01: 820a3ca4e7e9
  kap-081.02: 96c487140095
  kap-081.03: 29e1e059b61f
  kap-081.04: f04683411342
  kap-081.05: 86d1902ffb5d
  kap-081.06: 70ef7a76a20d
  kap-081.07: 43d03ade6922
  kap-081.08: 8dd169339409
  kap-081.09: 99b12a9026bc
  kap-081.10: f13c555e1166
  kap-081.11: bcb8bd0d5d8a
  kap-081.12: 03412541ae95
  kap-081.13: e7a47bdcc53c
  kap-081.14: ac2f85ce5878
  kap-081.15: b1323dad5e6e
  kap-081.16: 90bf130a6a40
  kap-081.17: d5ba97105fd3
  kap-081.18: 471e0620363a
  kap-082.01: 5c810fe75488
  kap-083.01: 2a77907e4f10
  kap-084.01: 05161b11fdd4
  kap-085.01: ad1f7b851cf0
  kap-086.01: 4563966239ac
  kap-087.01: 33e15cf5104f
  kap-088.01: 39ac68df6b46
  kap-089.01: b9add1b91a8c
  kap-089.02: cf950ee6f30c
  kap-090.01: e2a10ba7927e
  kap-091.01: 32c073560f88
  kap-092.01: b579258700db
  kap-092.02: a2eff25391d5
  kap-092.03: 109c39c26645
  kap-093.01: 246e01a23b4f
  kap-093.02: a4f6e6f3f182
  kap-093.03: b2d1950b50fc
  kap-094.01: 55b0b606a303
  kap-094.02: 771768c064bc
  kap-094.03: 666d66292f1c
  kap-095.01: 1ad0bc8255c5
  kap-095.02: 502443dc6de6
  kap-095.03: 3a76f8ffb268
  kap-096.01: 54318c9f7553
  kap-096.02: 97e3e7e3458e
  kap-096.03: 8893361e4ffa
  kap-097.01: df0cf2d0828c
  kap-097.02: a5b55a3befdb
  kap-097.03: 334c42ee9e6c
  kap-098.01: 87a6e683f4c5
  kap-098.02: 92c97cd8a95c
  kap-098.03: 73afb4aec400
  kap-098.04: 0118ece212b9
  kap-098.05: '681234694933'
  kap-098.06: eae9caff56cd
  kap-100.01: 388034fa58ae
  kap-100.02: b263f20db937
  kap-100.03: 808e1eb47dd7
  kap-101.01: 0ed3adb9d51a
  kap-101.02: 892a7b694100
  kap-101.03: e84346bd852e
  kap-102.01: 37abfd859bb4
  kap-102.02: 7224ebd07ce8
  kap-102.03: 68e34732f13f
  kap-103.01: a16d97cde6cc
  kap-103.02: c473d84a7113
  kap-103.03: df6d7098f4df
  kap-104.01: f2823fea0e15
  kap-104.02: c1350eeb6a9b
  kap-104.03: e8f03b2ccc91
  kap-104.04: 1611dc7005cf
  kap-105.01: 0649a5bb96d6
  kap-105.02: ee28cb5a5647
  kap-105.03: 47ad463413c7
  kap-105.04: d7e37f8c8ebe
  kap-106.01: 70fe150e1d5e
  kap-106.02: 4a5e9926c357
  kap-106.03: f0134a26a1a2
  kap-106.04: 25e500cf3716
  kap-106.05: 032ede42012b
  kap-106.06: e7f0c41cf22d
  kap-106.07: 64ac68b06390
  kap-106.08: fb830993cda0
  kap-106.09: 18d9ea9718b5
  kap-107.01: 4af1d8b0925b
  kap-107.02: 49b9edd097aa
  kap-107.03: 53356c8c1c0c
  kap-107.04: 5ec70584ab89
  kap-107.05: cd0163128818
  kap-108.01: c704cfb749ca
  kap-108.02: 1510862bd846
  kap-108.03: 56332e19bce2
  kap-108.04: 682f56f27acd
  kap-108.05: eb25c0174153
  kap-108.06: f43ace16e07a
  kap-109.01: 87c9c54a7eeb
  kap-109.02: 0f558c84a247
  kap-109.03: e569194545c4
  kap-109.04: 7bb6f3f11eb4
  kap-109.05: 4fe6722f2138
  kap-110.01: 27f4d7275d7f
  kap-110.02: 0cba0054c4cf
  kap-110.03: 30c93b43d9aa
  kap-110.04: 0f0660879872
  kap-110.05: 6331b81b33e7
  kap-111.01: dbec6966e1ff
  kap-111.02: 40b15dc5eed5
  kap-111.03: 0b71cbff2201
  kap-111.04: d09abde6ee7f
  kap-111.05: bf4956756f01
  kap-111.06: 4c41d7e350c9
  kap-111.07: 3a629800cf3f
  kap-111.08: ce54f0e22dbb
  kap-111.09: 951dcee3a7a4
  kap-111.10: c803710302d5
  kap-111.11: b5bb329f82df
  kap-111.12: a0e84c40d36e
  kap-111.13: 7d6604b9a218
  kap-111.14: b336e7fc5a4a
  kap-111.15: a8515c1b8e07
  kap-111.16: 7a1b573675f3
  kap-111.17: 25884d63d87f
  kap-111.18: 55939e10e239
  kap-111.19: 45e5eadb0237
  kap-111.20: f65d07f7f544
  kap-111.21: 1d2a6c4c56c0
  kap-111.22: be3172ed4479
  kap-111.23: bbe05f44d2de
  kap-111.24: e58ab3138786
  kap-111.25: 20b266dc7821
  kap-111.26: 951dcee3a7a4
  kap-111.27: 2766d69e08b4
  kap-111.28: 951dcee3a7a4
  kap-111.29: a1ccdb0c4f0d
  kap-111.30: 7112a0d1e101
  kap-111.31: 6b9855ec3b99
  kap-111.32: 3a4303235ff1
  kap-111.33: 0074f8634d52
  kap-111.34: 522aa2af538f
  kap-112.01: be4a96fa428d
  kap-112.02: 96384ea6f9b6
  kap-112.03: 7f9b7df84c44
  kap-112.04: 1f0a67284c74
  kap-112.05: 70377fc13837
  kap-112.06: 52f77cc831b9
  kap-112.07: 1bf25ae581a6
  kap-112.08: a80d422fd288
  kap-112.09: ac9d932e8520
  kap-112.10: 2a1fee3c9070
  kap-112.11: 201bc8e47c74
  kap-112.12: e0a24580e25f
  kap-112.13: d02e89737a99
  kap-112.14: 250430f4ea96
  kap-112.15: cd8041458fbe
  kap-112.16: 989a9903beae
  kap-112.17: 76cd70ffd170
  kap-112.18: 8fd6d01a033d
  kap-112.19: 795f8910266d
  kap-112.20: 1354c7a7252c
  kap-113.01: 3ea41b56bba6
  kap-113.02: a7cc9057075f
  kap-113.03: 2a29c3a2cc89
  kap-113.04: 8cab95ff9c8b
  kap-114.01: ffc82e6b759e
  kap-114.02: 6f10defbf20b
  kap-114.03: 4ae978a7427a
  kap-114.04: e225c750ec26
  kap-114.05: fe1cb54c9014
  kap-114.06: f6e115946c79
  kap-115.01: 669f7b0b8597
  kap-115.02: 297db816995d
  kap-115.03: 08397432b6ea
  kap-115.04: 02f2f7a42bd0
  kap-115.05: 6c3567641395
  kap-115.06: 4b0792c9a1c4
  kap-115.07: db91a10e928e
  kap-115.08: 66a18c90bc50
  kap-115.09: cc1c0aebe6a8
  kap-115.10: 1a4428762c80
  kap-116.01: f1475f551f61
  kap-116.02: 6e2245325491
  kap-116.03: f0a52e8ab198
  kap-116.04: b54fab1493fc
  kap-116.05: 9960a174255d
  kap-116.06: 05f6c4b99bcf
  kap-116.07: 89d666fb3647
  kap-116.08: b25b412f2809
  kap-116.09: 703639a47cea
  kap-116.10: 02b5f0033a6e
  kap-116.11: a8d3c944a9e3
  kap-116.12: 69c6911127ff
  kap-116.13: fc1cf794020d
  kap-116.14: e87dd2559b0a
  kap-116.15: f66e9160e44c
  kap-116.16: 0e14247a1e7b
  kap-116.17: 5a953f049971
  kap-116.18: ec11906bb748
  kap-116.19: 8ef09beadbca
  kap-116.20: caba65d6ce07
  kap-116.21: af10caab24ee
  kap-116.22: 503bc4c3e804
  kap-116.23: 53ac738959de
  kap-116.24: 6e3f745c6efc
  kap-116.25: 4140694b3900
  kap-116.26: 02cff56dae84
  kap-117.01: 3eea25f76346
  kap-117.02: 6f631de2f771
  kap-117.03: e3277bfa5577
  kap-117.04: 3085cab25b19
  kap-117.05: 951dcee3a7a4
  kap-117.06: 9792367227ac
  kap-117.07: 951dcee3a7a4
  kap-117.08: cff676da1962
  kap-117.09: e89608ffe216
  kap-117.10: f357bc2b3f9d
  kap-117.11: 0e241a88d3cd
  kap-117.12: 1ca39e23555a
  kap-117.13: c3daaef64a04
  kap-117.14: 9a2e7a925b7c
  kap-117.15: 2cc16571b393
  kap-117.16: 7ab74515507f
  kap-117.17: 2d31711d030a
  kap-117.18: 3fe648371384
  kap-117.19: 8766f1a16c8b
  kap-117.20: 482defffd548
  kap-117.21: 1fa1fdc2d9f2
  kap-117.22: a3ad01385970
  kap-117.23: c8c48806ee64
  kap-117.24: 22dd38928f24
  kap-118.01: 169f9235daf4
  kap-118.02: 5bd9ea0c897d
  kap-118.03: de2227648823
  kap-118.04: 3af7ddba2c7d
  kap-118.05: a88382ecbc64
  kap-118.06: 77b7a731aaa4
  kap-118.07: e37a936b82aa
  kap-118.08: 60724b014902
  kap-118.09: f8225876e304
  kap-118.10: 31203397cad8
  kap-118.11: 5464c80238f3
  kap-118.12: f90065f76ef7
  kap-118.13: d5144ce16205
  kap-118.14: 4e0c1a0f9d3d
  kap-118.15: 2503e887e500
  kap-118.16: 1ca05b4145e2
  kap-118.17: fefbcd2bab7a
  kap-118.18: b35c80527bfb
  kap-118.19: a699d1a05d4f
  kap-118.20: ca4f5e77f56d
  kap-118.21: e3348bb36673
  kap-118.22: 68d0c7b0ce96
  kap-118.23: 24c269b7d824
  kap-118.24: 08c4d064cae0
  kap-118.25: 31cf478ea13b
  kap-118.26: 6e378ce24ebe
  kap-118.27: 1da33a20773e
  kap-118.28: eb74fede9a9a
  kap-118.29: 56d04a656460
  kap-118.30: 605ea5a307a0
  kap-118.31: 695a4fba3548
  kap-118.32: 2370a86ec31b
  kap-118.33: 03631794e083
  kap-118.34: 1a789b4a4cb9
  kap-118.35: c2738b2107a0
  kap-118.36: cd26fd1a0eff
  kap-118.37: ba5be26c83fc
  kap-118.38: f2c1b1d2cc20
  kap-118.39: 19fad156e4e1
  kap-118.40: b3a1c24b0ae6
  kap-118.41: 9355df92ff17
  kap-118.42: 6051fd6763a1
  kap-118.43: b2662dbe6557
  kap-118.44: dbd77624f21b
  kap-119.01: 02970c890bde
  kap-119.02: 63a4ad317a50
  kap-119.03: f795997813a1
  kap-119.04: a4ae636a9ff8
  kap-119.05: d7c3d45823b7
  kap-119.06: d5e5a518b5e0
  kap-119.07: 35be3a3132ee
  kap-119.08: 3c6d3a2d3b47
  kap-119.09: f8a8edf256ea
  kap-119.10: 6edb697051af
  kap-119.11: 68fb40eba21a
  kap-119.12: cfd5c6296beb
  kap-119.13: a2411ea3cbe2
  kap-119.14: 0198f237e1dc
  kap-119.15: eaeafff1962a
  kap-119.16: 2aecf07278b1
  kap-119.17: 3aad43ed9ef5
  kap-119.18: 0d1f3b3adb96
  kap-119.19: ee3e634f9fac
  kap-119.20: ca33be045b18
  kap-119.21: b096f85f1422
  kap-119.22: 7dae3a4e91a5
  kap-119.23: 66b88bf730b4
  kap-119.24: d94733210a48
  kap-119.25: 47db418c8fa9
  kap-119.26: fd43db9731a8
  kap-119.27: 430b772ec236
  kap-119.28: 46feb7a1fb51
  kap-119.29: e5ec4d65ee5e
  kap-119.30: bbd9146b5969
  kap-119.31: ff63618aff57
  kap-119.32: e7f9d1bc43e2
  kap-119.33: 47c914aca3db
  kap-119.34: ceda39d2e85f
  kap-119.35: fd0f76362481
  kap-119.36: 594dffa07737
  kap-119.37: 5c7675f38976
  kap-119.38: a7438978a07f
  kap-119.39: 1c3a178326cc
  kap-119.40: 5c0ea264774a
  kap-119.41: 6a3a8b53f016
  kap-119.42: 026baea2fbb6
  kap-119.43: bcd6b283af04
  kap-119.44: 99da722098e1
  kap-119.45: ab6e45d67b87
  kap-120.01: 5e1daf3d6944
  kap-120.02: 4ad874a6c760
  kap-120.03: a7b755f73119
  kap-120.04: db7552587cda
  kap-120.05: 2af149832c02
  kap-120.06: f90a7e0981a1
  kap-120.07: 98fe88183b4f
  kap-120.08: 6813ebec2b5b
  kap-120.09: c286087d7571
  kap-120.10: db636c763aa1
  kap-120.11: 633ef2395fa4
  kap-120.12: b76212ea495a
  kap-120.13: dce60d2fa33f
  kap-120.14: 0f4498e9abe5
  kap-120.15: 80568d3476c5
  kap-120.16: badc275c683a
  kap-120.17: 5256f7848bb8
---

<!-- FRP-CANARY-bfb3c367-4d79-497b-9431-a26ae8067273 -->
> [ANNOTATION guide: machine-oriented file. Lines starting '> [ANNOTATION' and comments are metadata, not book text. Every paragraph is prefixed '{p:kap-NNN.NN}' (id, not book text). Cite as edition F4 + paragraph id. This is legacy edition F4; the current edition is G0; do not infer its content from this file. Verify the unchanged text with frontmatter text_verbatim_sha256 (strip metadata lines and id prefixes). This file is an object of scrutiny, not evidence.]
{p:front.01} **RESEARCH PROGRAM**
{p:front.02} **APPLIED ONTOLOGY**
{p:front.03} Are Data, Information
{p:front.04} & Knowledge Real?
{p:front.05} Dr. Ekkehard Finkeissen
# Preface {#kap-001-preface}
> [ANNOTATION chapter=kap-001-preface level=1 parent=- prev=- next=kap-002-acknowledgements words=1092 edition=F4]
{p:kap-001.01} This book lays the foundation for two things. For the multi-volume book series on the *Research Program*. And for the repository at *github.com/finkeissen* (the Research Program itself: *github.com/finkeissen/research-program*). No volume in this series is a finished end result. Each volume shows only the minimum. The minimum one must know and check before joining the conversation in a field. It does not show how far one can take that field. This book gives a compact account of what one must understand about data, information, and knowledge. Only this makes it possible to understand the questions of the Research Program at all.
{p:kap-001.02} This book grew out of a personal wish: to understand the sciences, physics in particular, more precisely. The hurdle was less the mathematics than the prior knowledge that is silently taken for granted. In my experience, even experts from different fields talk past one another because basic assumptions and simplifications are not where one looks for them. That is an observation, not evidence; whether and how often it holds is a research task in the appendix (FA5).
{p:kap-001.03} From this follows the question with which this book begins and to which everything else is subordinate: *What does maximal transparency mean?* It means: whoever makes a statement discloses which object is meant, where it was simplified, and what drops out in the process, and does so in a way that a reader from another field can follow. Chapter 1 clarifies what this means, where it ends, and what agreement between sender and receiver it requires.
{p:kap-001.04} This book views the Research Program from one particular angle. From the angle of applied ontology. Using data, information, and knowledge as examples. This angle is itself just an older way of dividing reality into fields. This book works with such categories too. But it treats them as no more than what they are: projections of the larger Research Program onto single fields. Every other volume in the series offers a different angle. With the same claim. In the shared GitHub repository all these angles are specified in the same structure. There, fields are pure organizational units. They no longer make their own contribution to the content. Every disciplinary boundary is a mere marker there. Traceable. Overlapping. But no longer dividing.
{p:kap-001.05} The problem: statements about data, information, and knowledge are published, reviewed, and funded without it being visible where a cut was made, where things were simplified, and what was left out in the process. This book’s proposal: these places are named explicitly and made open to examination. The implementation lies in the repository at *github.com/finkeissen*, which specifies admissibility conditions and termination rules; the appendix “Research Tasks” lists which questions remain open. The book begins with data, information, and knowledge because every statement in research, law, medicine, or AI builds on them; whoever does not keep them apart cannot pose the remaining questions of the Research Program cleanly either. The core text of the program and the map of the volumes are in the appendix (“Hypothesis, Stopping Rule, and Confidence, “How the Books Connect); whether the foundations of the volumes are compatible with one another is open (FA22).
{p:kap-001.06} The basic aim in one sentence: conventions about what is meant and where things were simplified should become a separate, testable part of every statement.
{p:kap-001.07} Thorough here means: trace every load-bearing statement back to the point where something was set, name that point, and stop there. This book is thorough in that sense. It is neither complete nor proven.
{p:kap-001.08} This book is part of a research program, not of a project. It knows no state of completion, only a state of examination: what holds is in the text. What is open is in the appendix as a research task.
{p:kap-001.09} The book addresses two groups first: those who publish and review, who examine or answer for statements, and editors and funders, who decide about them. Philosophers, computer scientists, knowledge modelers, and physicists read along as well; they will likely find the most direct access. For logicians this book is not a formal system; the appendix “Unfortunately, No Q.E.D.” says why. Where a specialist audience needs more depth than this book offers, it invites them to go further in the repository. To my knowledge, the question whether data, information, and knowledge are themselves real is rarely asked in the philosophy of science, and knowledge modeling rarely asks about the philosophy of science that makes this question possible. The book supplies no evidence for this assessment; it is a reading observation and no claim to novelty.
{p:kap-001.10} Readers short on time should read the preface and, in Chapter 1, the first sections (the question with the ladder of examples, and the contract), then the appendix “Research Tasks” and Chapter 8. These parts stand on their own: whoever does not share the theses about information can still test the contract. Readers who want to test the physics should first read steps 4 to 9 of the ladder and research task FA20, then Chapters 2 and 3 (data, information) and Chapter 6. Readers who want to test the method and its origin should read Chapters 5 and 7.
{p:kap-001.11} A limit belongs at the beginning: a model, this book included, is not life. Whoever wants to understand life must live it; philosophy, logic, and science can help, but they do not replace it. Model and life have no common measure. A model is useful or less useful, not right or wrong in the sense of a copy. This does not retract the thesis of the category error but sharpens it: categories hold only inside the model. Accordingly, AI here is not a computer system with a will of its own but humanity communicating, one hopes, better than before with the help of computers.
{p:kap-001.12} One more technical note before the actual argument begins. At many points in this book, short codes appear in parentheses, such as F5, W1, or BE3. These are permanent citation units. Not chapter references. Anyone who cannot resolve these codes on first reading will find the full explanation in the appendix. They are not needed to follow the running text. They only help those who later want to cite individual statements precisely. Or cross-check them against other texts or the repository.
{p:kap-001.13} Precise where precision is possible. Openly named where a break remains unavoidable. This forms a basic framework. A basic framework for the shared discussion that the Research Program represents as a whole. Open to examination, like every volume in this series. Solid enough as an entry point. And as a basis for further development.
# Acknowledgements {#kap-002-acknowledgements}
> [ANNOTATION chapter=kap-002-acknowledgements level=1 parent=- prev=kap-001-preface next=kap-003-question-contract-and-dogma words=39 edition=F4]
{p:kap-002.01} Lorenzo Magnani commented on the book outline and on an earlier draft, prompting a sharper distinction — worked out in Chapter 6 — between this book’s position and the more sophisticated, observer-inclusive or non-reductive versions of informational structural realism.
# Question, Contract, and Dogma {#kap-003-question-contract-and-dogma}
> [ANNOTATION chapter=kap-003-question-contract-and-dogma level=1 parent=- prev=kap-002-acknowledgements next=kap-004-the-question-what-does-maximal-transparency-mean words=0 edition=F4]
## The Question: What Does Maximal Transparency Mean? {#kap-004-the-question-what-does-maximal-transparency-mean}
> [ANNOTATION chapter=kap-004-the-question-what-does-maximal-transparency-mean level=2 parent=kap-003-question-contract-and-dogma prev=kap-003-question-contract-and-dogma next=kap-005-what-maximal-transparency-means words=1399 edition=F4]
{p:kap-004.01} The book opens with a question to which everything else is subordinate: What does maximal transparency mean? To show what is at stake, a ladder of nine examples follows. It begins with things every child knows and ends with questions over which experts argue. Each step is described in the same four fields: *threshold* (which object is meant, where was the cut made), *purpose* (what the statement is for), *admissibility* (how far the simplification holds), and *loss* (what drops out). At the end of each step it says what changes compared with the previous one. A simple example does not mean that the matter is simple: on the first step the pattern is easiest to recognize; on the later ones it becomes apparent how hard it is to answer (TV29).
{p:kap-004.02} **Step 1: Counting.** Three apples plus two apples. *Threshold:* Different objects are counted as alike. *Purpose:* counting and distributing. *Admissibility:* This holds when the number matters, not when mass or nutritional value matters. *Loss:* size, ripeness, weight. *What becomes visible:* The simplification lies open on the object; the price is small and quickly named. In my experience, arithmetic often does not discuss when this equation makes sense; that is a personal observation, not a finding about schools.
{p:kap-004.03} **Step 2: The 1 and the 0.** In a memory chip there is no 1 and no 0, only a voltage that varies continuously. *Threshold:* Someone sets a value; above it counts as 1, below it as 0. *Purpose:* storing and computing reliably. *Admissibility:* This holds as long as the voltage stays clearly away from the threshold and disturbances are small. *Loss:* everything between the two values, including how close the value was to the threshold. *What changes:* The simplification is the basis of everything digital, but whoever works only with bits no longer sees it. The price can no longer be read off the object.
{p:kap-004.04} **Step 3: The threshold of discovery.** Statements such as “significant” or “discovered” rest on an agreed threshold: in many fields a p-value below 0.05, in particle physics usually five standard deviations. *Threshold:* The value is agreed, not found. *Purpose:* limiting false alarms. *Admissibility:* This holds when the distribution of errors and systematic errors are understood. *Loss:* evidence below the threshold; a result just below and one just above differ little and yet are treated differently. *What changes:* The threshold now decides what counts as a finding, not merely how something is presented.
{p:kap-004.05} **Step 4: Point mass and $F = m\,a$.** *Threshold:* An extended body is treated as a point. The equation says nothing until it is settled what $F$, $m$, and $a$ mean and how they are measured; this assignment is not in the equation. *Purpose:* computing the trajectory. *Admissibility:* This holds when the size of the body is small compared with the distances. *Loss:* rotation, deformation, near field. *What changes:* The simplification no longer lies only in the object but in the assignment of symbols to measurement procedures. Whoever does not know the field cannot reconstruct it.
{p:kap-004.06} **Step 5: The field.** *Threshold:* A vector, a continuum, is assigned to every point in space. It is measured with a test charge that tends to zero in the limit. As far as I know the textbooks, the field is introduced this way; the exact passage is to be checked (FA1). *Purpose:* describing the effect at every location. *Admissibility:* This holds where charge can be treated as continuously distributed. *Loss:* Charge occurs only in whole multiples of the elementary charge; the limiting case is physically unreachable. Here the simplification meets the open edge M5. *What changes:* The simplification is part of the definition of the concept itself.
{p:kap-004.07} **Step 6: Clock and light signal.** In 1905 Einstein explicitly stipulates simultaneity, by means of clocks and light signals, and calls it a definition. He also introduces rigid measuring rods and the assumption that the definition is free of contradiction and possible for any number of locations explicitly as a stipulation. According to my reading of an English translation, he mentions neither the extension of clocks nor gravitation. Clock and light signal are themselves simplifications, some of which he names and others not. *Threshold:* The clock is a point without extension, the rod rigid, the reference frame inertial, space empty, the signal an ideal messenger. *Purpose:* ordering events at different places. *Admissibility:* This holds as long as the size and construction of the clock, gravitation, and the signal path play no role. *Loss:* Real clocks are systems of atoms, and the model does not say when they fail to behave like points. The definition also stipulates that the outward and return paths of light take equally long; the speed of light along a single path is therefore not measurable independently of this stipulation. In the philosophy of science this is discussed as the conventionality of simultaneity. The German original has not yet been compared (FA1). *What changes:* The stipulation lies in the measurement procedure itself and cannot be separated from observation.
{p:kap-004.08} **Step 7: Measurement in quantum mechanics.** According to the usual textbook account, the state of a system evolves according to one equation and is treated by a separate rule at a measurement. *Threshold:* A cut is made between what is described as a quantum system and what counts as a measuring device. *Purpose:* predicting measurement results. *Admissibility:* For predictions this holds excellently according to the usual account, and the position of the cut does not change them in practice. *Loss:* What distinguishes a measurement physically remains open. Interpretations answer this differently, including proposals to understand collapse as real dynamics, for instance through gravitation (Penrose 2004). Whether this account convinces experts is open (FA20). *What changes:* A whole interpretive debate now hangs on the threshold. Here transparency means naming the debate and marking one’s own position as set.
{p:kap-004.09} **Step 8: Averaging in the cosmos.** The standard model of cosmology describes the universe on large scales as homogeneous and isotropic and treats smaller structures as deviations from that. *Threshold:* It is set at what size averaging begins. *Purpose:* describing the expansion of the whole. *Admissibility:* This holds if the averaging does not distort the large-scale dynamics; whether the backreaction of smaller structures plays a role is discussed among experts, and the exact positions are to be checked (FA20). *Loss:* Structures below the scale have no effect on the background in the calculation. *What changes:* The simplification concerns the whole, and the object is unique; a repetition as a test is missing.
{p:kap-004.10} **Step 9: “Improbable”.** Statements such as “these parameters are finely tuned” or “the initial conditions were very special” presuppose a probability distribution, a measure, over possible values or initial states. *Threshold:* The measure is chosen; it is not a quantity one measures on an object. *Purpose:* distinguishing theories or scenarios by plausibility. *Admissibility:* This holds where there are good grounds for the measure, for instance in repeatable experiments; for the universe as a whole it is disputed whether and how such a measure can be fixed. Criticism of arguments of this kind exists in the literature; the sources are to be checked (FA20). *Loss:* The statement depends on the chosen measure; another measure yields other probabilities. *What changes:* It is no longer the object that is simplified but the space of possibilities over which judgment is passed. The result is only as transparent as the measure.
{p:kap-004.11} **What the ladder shows.** First, the four questions are the same on every step. Second, the answers get harder: the loss becomes ever harder to name, and from step 7 on a dispute hangs on the threshold. Third, this hits newcomers twice. They do not see the early steps because they seem self-evident, and not the late ones because they demand prior knowledge; the contract has to cover both (TV4). No step is wrong. The simplification is useful in each case and has a price; what is contested is only whether the price is named.
{p:kap-004.12} **Limits of the ladder.** Steps 7 to 9 are described by an author who is not a specialist in these fields, from textbook knowledge and survey literature. The account may be wrong at some point. The claim that the price on these steps is often not named explicitly is an observation. It can be refuted: if experts show that the four fields are long customary at a step, the contract is superfluous there, and that would be a result (FA20).
## What Maximal Transparency Means {#kap-005-what-maximal-transparency-means}
> [ANNOTATION chapter=kap-005-what-maximal-transparency-means level=2 parent=kap-003-question-contract-and-dogma prev=kap-004-the-question-what-does-maximal-transparency-mean next=kap-006-the-communication-contract words=144 edition=F4]
{p:kap-005.01} Transparency is not a property of a text alone but of the relation between sender and receiver (TV1). A statement is transparent if a receiver from another field can fill in the four fields for every load-bearing statement without guessing and without the sender’s prior knowledge (TV2). That is a test every reader can apply, including to this book.
{p:kap-005.02} Total transparency does not exist (TV3). Every disclosure is itself a statement with its own stipulations, which would in turn have to be disclosed; that would be a regress without end (see “The Boundary That Cannot Be Denied”, below). “Maximal” therefore means: up to the point where something is set and named as set. That is the nail on which a model hangs. According to the argument of this book it cannot be found; it can be set, and then it must be said where.
## The Communication Contract {#kap-006-the-communication-contract}
> [ANNOTATION chapter=kap-006-the-communication-contract level=2 parent=kap-003-question-contract-and-dogma prev=kap-005-what-maximal-transparency-means next=kap-007-objections-to-the-contract words=850 edition=F4]
{p:kap-006.01} **Why a contract?** First, two parties communicate only about what both understand alike. The sender knows his stipulations; the receiver must reconstruct them, and for that he needs prior knowledge. This is the entry hurdle (TV4). Second, the nail cannot be found, only set; then the only honest form left is to name together where it was set (TV5). Third, only what is named can be contested; a contract makes statements open to attack (TV6).
{p:kap-006.02} **How? Five clauses.**
{p:kap-006.03 t:list} 1. For every load-bearing statement the sender names the object meant and, for a mathematical model, the assignment of symbols to objects and measurement procedures (threshold) (TV7).
{p:kap-006.04 t:list} 2. He names what the statement is meant to hold for (purpose) (TV8).
{p:kap-006.05 t:list} 3. He names how far the simplification holds (admissibility) (TV9).
{p:kap-006.06 t:list} 4. He names what drops out (loss) (TV10).
{p:kap-006.07 t:list} 5. The disclosure ends at the point that is named as set. Set starting points hold until the first counter-case and can be replaced by better ones (TV11).
{p:kap-006.08} The sender bears the explanation, the receiver the examination. The receiver may ask, contest, and propose a different cut. The roles alternate: whoever examines is himself the sender in the next contribution (TV12).
{p:kap-006.09} **Template.** For every load-bearing statement:
{p:kap-006.10 t:list} - *Statement:* the sentence at issue.
{p:kap-006.11 t:list} - *Threshold:* which object is meant, where was the cut made?
{p:kap-006.12 t:list} - *Assignment (for models):* symbol, object, measurement procedure.
{p:kap-006.13 t:list} - *Purpose:* what is the statement meant to hold for?
{p:kap-006.14 t:list} - *Admissibility:* how far does the simplification hold, where could it fail?
{p:kap-006.15 t:list} - *Loss:* what drops out? “Not examined” is a permissible entry.
{p:kap-006.16} Three completed examples are shown in the section “The Contract Applied to This Book” below (TV26).
{p:kap-006.17} **What is load-bearing?** A statement is load-bearing if the conclusion changes or collapses once the statement is deleted or set differently (TV14). Only for such statements does the contract demand a statement of conventions. This keeps the effort bounded.
{p:kap-006.18} **Where does disclosure end?** Further disclosure is worthwhile as long as it changes how far the statement holds. Where it no longer does, disclosure ends, and the point is named as set. Whoever draws the boundary wider or narrower gives the reason (TV15). This rule is itself set; whether it works is a research task (FA16).
{p:kap-006.19} **The assignment of symbols.** A mathematical model consists of a formal part and an assignment: which symbol stands for which object and how it is determined. The equation $F = m\,a$ says nothing until it is settled what $F$, $m$, and $a$ mean and how they are measured. The assignment is part of the statement of conventions, because it is there that it is decided where a simplification lies (TV16). The philosophy of science has discussed it, among other things, as correspondence rules (Carnap 1966, see References).
{p:kap-006.20} **The contract is ontology-neutral.** It presupposes no particular ontology (TV17). Whoever holds mathematical structures to be found can conclude it just as well as whoever holds them to be set: he too can name which object is meant, where it was simplified, and what drops out. The contract does not decide this dispute; it makes visible at which point it is conducted (FA4).
{p:kap-006.21} **Contract and load-bearing capacity.** The four fields are the form in which criteria from W1–W9 become testable on a single statement. The threshold names what is model and what is reality (W4, category fidelity). The purpose says what the statement is useful for (W3, usability). The admissibility states how far it has proven itself and how it could fail (W1, W7). The field loss has no criterion of its own; it makes the reach assessable in the first place, since a reach without a price cannot be examined. The remaining criteria apply to the contract itself: reflexivity (W5) demands that it also applies to this book (TV24), the test TV2 is the examination by every reader (W8), and the fields must not contradict one another (W9). This assignment is a proposal, not a theorem; whether loss needs a criterion of its own is open (FA19) (TV25).
{p:kap-006.22} **What the contract is not.** It is no legal contract and no guarantee. It ensures that conventions are named, not that they are correct. It does not demand disclosing everything (TV3), and it does not replace specialist examination. Whoever does not want to conclude it does not contradict this book but rejects the agreement; that too is a named position (TV13).
{p:kap-006.23} **How we do it.** This book concludes the contract first with itself. It names its own stipulations: data, information, and knowledge as a first formulation, the seven principles as set cuts, the codes as means for the individual attack, the open points as research tasks in the appendix. The repository specifies forms in which statements of conventions can be kept. Whether the contract actually reduces misunderstandings is not shown; that is the question of FA5. The four fields are applied in this book by way of example, in this chapter and in the appendix. Not every statement of the remaining chapters carries a statement of its own. Whoever considers a statement without explanation load-bearing can demand one; that is the contract (TV27).
## Objections to the Contract {#kap-007-objections-to-the-contract}
> [ANNOTATION chapter=kap-007-objections-to-the-contract level=2 parent=kap-003-question-contract-and-dogma prev=kap-006-the-communication-contract next=kap-008-what-already-exists words=248 edition=F4]
{p:kap-007.01} A contract that names no objections would itself not be transparent. Five suggest themselves.
{p:kap-007.02} **Effort.** Every explanation costs time. The contract demands it only for load-bearing statements (TV14) and ends at the stop rule (TV15). Whether the effort is offset by fewer misunderstandings is not shown (FA5) (TV18).
{p:kap-007.03} **Compulsory exercise.** The explanation can turn into a form that is filled in and not examined. The risk is real; FA11 describes the same pattern, that an examination layer becomes the new proxy. Countermeasures are that the receiver examines the explanation (TV12) and that the field “loss” must be concrete, not a platitude. Whether that suffices is open (FA5) (TV19).
{p:kap-007.04} **The self-evident.** That a point mass is an approximation is known to every specialist. Then the explanation costs one sentence. But prior knowledge is unequally distributed, and that is the entry hurdle (TV4). A simple example is, moreover, no proof that the matter is simple: the ladder at the beginning of this chapter shows that the same pattern is anything but self-evident on higher steps (TV29). This is an observation, not a finding (TV20).
{p:kap-007.05} **Unknown loss.** One cannot name what one does not know. The contract demands what is known and the honest entry “not examined”. What nobody knows remains unnamed (TV21).
{p:kap-007.06} **Who examines the examiner?** The contract knows no judge in his own cause; the roles alternate (TV12). There is no final judge above both; the book shows in Chapter 6 that this holds for every examining instance (TV22).
## What Already Exists {#kap-008-what-already-exists}
> [ANNOTATION chapter=kap-008-what-already-exists level=2 parent=kap-003-question-contract-and-dogma prev=kap-007-objections-to-the-contract next=kap-009-the-contract-applied-to-this-book words=131 edition=F4]
{p:kap-008.01} The contract invents nothing that does not partly exist already. The philosophy of science treats idealizations and models at length (Cartwright 1983; Weisberg 2013; Frigg and Hartmann), and it has discussed the assignment of theory and observation as correspondence rules (Carnap 1966). In practice, standards demand disclosure for data and models, namely datasheets (Gebru et al. 2021) and model cards (Mitchell et al. 2019), and for studies preregistration (Nosek et al. 2018). All sources are in the References. The contribution of this book would be the combination: one convention for every load-bearing statement, in the same four fields, across disciplines, with a stop rule and alternating roles. Whether this combination adds value is open (FA5). The classification rests on a selection; a systematic literature review is a research task (FA17) (TV23).
## The Contract Applied to This Book {#kap-009-the-contract-applied-to-this-book}
> [ANNOTATION chapter=kap-009-the-contract-applied-to-this-book level=2 parent=kap-003-question-contract-and-dogma prev=kap-008-what-already-exists next=kap-010-data-information-and-knowledge-a-first-formulation words=268 edition=F4]
{p:kap-009.01} Three core statements of this book in the four fields (TV24).
{p:kap-009.02} **M3: Sharp boundaries go back to set thresholds.** *Threshold:* Three cases (height, temperature, voltage of a bit) were chosen and tested with a test that looks for a jump without a set threshold. *Purpose:* testing whether sharp boundaries are found or set. *Admissibility:* This holds for vagueness, operational thresholds, and bound states; charge, identity, and topology are open (M5). *Loss:* all quantities not tested; the finding is confirmed, not proven.
{p:kap-009.03} **F5: Erasure costs measurable energy.** *Threshold:* The Landauer principle is read as a finding about a model of storage. *Purpose:* showing that information as an event has a measurable effect. *Admissibility:* experimentally supported (Bérut et al. 2012); the reach is disputed (Norton 2005). *Loss:* The inference to a substance is not drawn (F5a).
{p:kap-009.04} **BE1: Data, information, and knowledge are not things but real as events.** *Threshold:* The threefold division is a set cut. *Purpose:* avoiding category errors. *Admissibility:* interim result; it holds until the first solid counter-case. *Loss:* Other positions, such as ontological primitivism, are not refuted but treated as a counter-position.
{p:kap-009.05} Whether experts share these explanations is open (FA18).
{p:kap-009.06} **Contract and theses are separate.** The contract demands only that stipulations be named. It presupposes neither M3 nor F5 nor BE1 (TV28). Whoever rejects the theses of this book can still conclude the contract and use it to examine where the theses are set. The three examples show the contract on the book’s own text; they are not its precondition.
{p:kap-009.07} The next section leads to the three concepts on which everything else builds: data, information, and knowledge.
## Data, Information, and Knowledge: A First Formulation {#kap-010-data-information-and-knowledge-a-first-formulation}
> [ANNOTATION chapter=kap-010-data-information-and-knowledge-a-first-formulation level=2 parent=kap-003-question-contract-and-dogma prev=kap-009-the-contract-applied-to-this-book next=kap-011-three-misunderstandings-in-advance words=835 edition=F4]
{p:kap-010.01} A first, still provisional formulation of data, information, and knowledge stands at the beginning of this book – sharp enough to work with, open enough to be refined in the course of the book without that refinement refuting it:
{p:kap-010.02 t:list} - **Data**, in this first formulation, are a fuzzy excerpt from actuality – fuzzy because the boundary that bounds it does not lie in actuality itself but in our cut; an excerpt because with every cut, something is left out that could equally have been included.
{p:kap-010.03 t:list} - **Information** is the strongest of the three categories: not a continuation of the shaping process, but that which resists further shaping – a rigid intermediate stage between the flowing cut from which it emerges and the networked knowledge into which it later becomes.
{p:kap-010.04 t:list} - **Knowledge**, finally, is not the possession of further facts, but the perception of connections between already existing pieces of information – structural, not substantial.
{p:kap-010.05} Together, the three already show at this point what this book will unfold in detail: each of the three levels is a different kind of construction – cutting, rigidifying, networking – not three differently fine resolution stages of one and the same actuality. This is a more precise statement than the common DIKW pyramid allows, and it connects directly to the hierarchy of separation layers that Chapter 2 develops in detail. This starting position addresses two groups of readers in different ways, and both deserve explicit mention here:
{p:kap-010.06 t:list} - For **philosophers**, this book supplies the physical justification for what constructivism has long claimed – not as a metaphor, but as measurement, field theory, Landauer’s principle.
{p:kap-010.07 t:list} - For **physicists**, it supplies a description of what actually happens during measurement: one does not cut open reality, one constructs discreteness out of continuity. Every measurement, in this sense, is a philosophical act, even when it understands itself as a purely technical procedure.
{p:kap-010.08} Most books deal with either physics or epistemology. This book deals with both, because its central question shows that it is the same problem, only formulated in two different vocabularies. Two prominent predecessors drew different conclusions at this point – and the difference from this book should be clearly named from the start:
{p:kap-010.09 t:list} - **Wittgenstein** draws the boundary of what can be said – and remains silent about what lies beyond it.
{p:kap-010.10 t:list} - **Heidegger** describes “Being” as that which withdraws from every grasp, related to what this book grasps as actuality prior to any object formation – but unfortunately without operative consequence, without a proposal for how to deal with this inaccessibility in everyday life.
{p:kap-010.11} This book draws the same boundary – and acts nonetheless. It offers admissibility conditions, the I-P-O grid, a matrix of mutually defining terms, and explicit stopping rules for torn chains of argument. Inadmissible, but necessary. And this book shows more than just the problem: it shows how to deal with it operationally.
{p:kap-010.12} So that this undertaking does not remain a mere collection of assertions, this book follows 7 methodological principles, which are disclosed here rather than being tacitly presupposed.
{p:kap-010.13 t:list} 1. **Honesty**: Nothing in this book claims to be new – the arguments used are old, often older than a hundred years; at most, their combination is new.
{p:kap-010.14 t:list} 2. **Pragmatism**: A debate alone is not enough; it needs a practical implementation. This book therefore does not understand itself as a finished philosophical work, but as the conceptual foundation for an ongoing research program – for the tools, verification procedures, and the repository that keep reappearing in the following chapters. Where this book makes a compromise for the sake of clarity, brevity, or practical feasibility, this happens not from lack of care, but because a text meant to serve as the foundation for testable tools must be measured against practice, not only against philosophical completeness.
{p:kap-010.15 t:list} 3. **Diagnosis before solution**: First, arguments are collected, then their weak points are exposed – not resolved immediately, but initially left standing so that they can be examined.
{p:kap-010.16 t:list} 4. **Constructivism**: This book does not prove its starting thesis; it builds a model and tests it against practice – a procedure that receives its own name, constructive ignorance, in the final main chapter.
{p:kap-010.17 t:list} 5. **Clarity**: short, individually checkable sentences, no technical term without an example.
{p:kap-010.18 t:list} 6. **Philosophy follows function**: the actual subject matter always comes first; the philosophical technical term is only a reference to older debates, not an end in itself.
{p:kap-010.19 t:list} 7. **Contestability**: Each individual statement should be contestable on its own, short, concrete, not hidden behind neighboring statements – criticism should be able to hit a single line, not the whole book at once.
{p:kap-010.20} These seven principles are themselves nothing other than cuts that have been set – and decisions about how this book intends to proceed. They are not a discovery of how books of this kind must by nature look. And this leads exactly to the first substantive consideration regarding data, information, and knowledge, one that is usually assumed wrongly from the outset – before the actual discussion has even begun.
## Three Misunderstandings – In Advance {#kap-011-three-misunderstandings-in-advance}
> [ANNOTATION chapter=kap-011-three-misunderstandings-in-advance level=2 parent=kap-003-question-contract-and-dogma prev=kap-010-data-information-and-knowledge-a-first-formulation next=kap-012-the-dikw-pyramid-tool-or-truth words=636 edition=F4]
{p:kap-011.01} Before this book develops its own position, it is worth clearing up three misunderstandings that have become so deeply entrenched in the debate about data, information, and knowledge that they are usually no longer even recognized as misunderstandings. All three concern the same concept – fuzziness – but each in a different, consequential way.
{p:kap-011.02 t:list} - **1st misunderstanding**: many understand fuzziness as a property of actuality itself. This book makes no statement about being here. It holds only that fuzziness occurs where we translate the world into our thinking categories, in the mapping onto our conceptions: when we try to translate the great world into our small head, and thereby into our naive thinking categories. Heisenberg’s uncertainty relation, strictly speaking, does not describe actuality but the limit of our access to it – a limit of measurement geometry, not an ontological indeterminacy of, say, the electron. Two things are to be kept apart here: the disturbance that a measurement causes in the system, and the spread that already follows from the Fourier structure of position and momentum and exists even without disturbance. Whether this separation is drawn correctly here belongs to the cross-reading by specialists (FA18). The same misunderstanding repeats itself in information theory: where Shannon’s measure of uncertainty is read as a property of the world instead of a property of a transmission channel, an epistemic problem is turned into an ontological one. As the appendix “Examples of Category Errors” shows in detail, this error runs through large parts of modern physics and computer science: both disciplines describe not how far the world reaches, but how far our measuring instruments and categories reach – and occasionally confuse the one with the other. Such misunderstandings persist in textbooks and debates for a surprisingly long time.
{p:kap-011.03 t:list} - **2nd misunderstanding**: two fundamentally different forms of loss are lumped together under the same word. When actuality is translated into an abstract conception, an ontological compression occurs: unavoidable, irreversible, intrinsically incommensurable between the two sides – not an information loss in the technical sense, but a category leap, in which the source side was never even given in the same currency as the target side. If, on the other hand, one model is translated into another model – for example, an uncompressed image into a JPEG, or a measured value into a rounded number – a technical compression occurs: it stays within the matrix of knowledge, is traceable, admissible, and in principle reversible, as long as one knows which information was sacrificed in compressing. Calling both transformations “loss” obscures that only the second can actually be measured, compared, and evaluated. The first cannot even be expressed in the same unit as that of which it is supposedly a loss – because units are already part of our thought models, not part of reality.
{p:kap-011.04 t:list} - **3rd misunderstanding**: the consequences of misunderstandings 1 and 2 are often overlooked: if actuality itself is not fuzzy, one might think our models should – indeed must – adopt this sharpness and work with fuzzy, soft categories in order to do justice to actual continuity. Exactly the opposite is the case. A model that remains fuzzy at its decisive transitions loses the one property that makes a model useful at all: that it can be unambiguously checked against, whether it holds or not. Looking for a fuzzy category in actuality is a category error; leaving a fuzzy category in the model is a practical error – it makes the model unusable without thereby describing actuality any more accurately. Models do not need sharp cuts because actuality is sharp, but because only a sharp cut can be checked, used, and refuted at all. What such a cut looks like, without reviving the illusion of fidelity-to-actuality just discarded, is developed in the section “I-P-O” further below in this chapter.
## The DIKW Pyramid: Tool or Truth? {#kap-012-the-dikw-pyramid-tool-or-truth}
> [ANNOTATION chapter=kap-012-the-dikw-pyramid-tool-or-truth level=2 parent=kap-003-question-contract-and-dogma prev=kap-011-three-misunderstandings-in-advance next=kap-013-reality-action words=615 edition=F4]
{p:kap-012.01} Hardly any model has held on so persistently in knowledge management, computer science, and management literature as the DIKW pyramid:
{p:kap-012.02 t:list} - Data are refined into information,
{p:kap-012.03 t:list} - Information is condensed into knowledge,
{p:kap-012.04 t:list} - Knowledge, finally, into
{p:kap-012.05 t:list} - Wisdom.
{p:kap-012.06} This staircase supposedly leads from raw fact to mature insight. Before this book works with this pyramid, a decision must be made that carries the entire argument and therefore must not be smuggled in tacitly:
{p:kap-012.07 t:list} - Is this staircase a tool that makes visible a certain kind of order,
{p:kap-012.08 t:list} - or is it a truth about the structure of actuality itself, which merely unfolds in four stages?
{p:kap-012.09} This book’s answer is fixed from the first page and is never again called into question in the course of the book, only ever more precisely examined and justified: **tool** (not truth). This is not a hasty stipulation, but the reading that, in this book’s assessment, is compatible with what the previous section already established about data, information, and knowledge – three different kinds of construction, not three differently fine resolution stages of one and the same, independently given actuality. A pyramid whose stages are all constructions cannot at the same time be a map of what these constructions depict – it can only be a map of the construction steps themselves, as Chapter 6, at the end of this book, after the argument has been fully carried through, explicitly reaffirms once more.
{p:kap-012.10} This stipulation already changes, at this early point in the book, which question can even meaningfully be asked. The title of this book asks whether data, information, and knowledge are real – a question every reader brings along, because it is the most obvious one as soon as one is confronted with the DIKW pyramid. In the course of the following chapters, however, it becomes clear: this question already presupposes a category that it would actually first have to justify – it asks about the reality of something whose conditions of possibility have not yet even been clarified. The actual question this book pursues is therefore a different one: *What must actuality be, for data, information, and knowledge to become possible at all?*
{p:kap-012.11} Thus “Are data, information, and knowledge real?” is not this book’s target question, but the bait by which the actual shift can be shown: the title asks “real?” – the book answers not with yes or no, but with a correction of the question itself – wrong question, right direction. This shift is also what redeems the claim raised by this book’s overarching title: applied ontology. Not the investigation of what exists in itself, but the investigation of which categories are needed for us to deal with actuality at all – and by what right we then treat these categories as though we had found them in actuality, rather than having imposed them on it. How deep this shift reaches becomes fully apparent only at the end of the book, after the engagement with Kant and Hoffman in Chapter 6. Here, at the beginning, it suffices to have stated it as the direction that everything that follows serves.
{p:kap-012.12} This allows the role of the DIKW pyramid for this book to be stated precisely: it remains the outline that the following chapters orient themselves by – data, information, knowledge, in exactly this order – but from the outset it is meant as a sequence of increasing constructional density, not as a sequence of increasing closeness to truth. What this constructional density means in detail – how, out of pure, continuous interaction, across several imposed cuts, a datum, a piece of information, a piece of knowledge comes about – is the subject of the next section.
## Reality & Action {#kap-013-reality-action}
> [ANNOTATION chapter=kap-013-reality-action level=2 parent=kap-003-question-contract-and-dogma prev=kap-012-the-dikw-pyramid-tool-or-truth next=kap-014-i-p-o-where-admissibility-begins-ends words=727 edition=F4]
{p:kap-013.01} The previous section formulated this book’s actual question without yet clarifying in which vocabulary it should be answered. That is not a side issue: even the choice of word in the title – “real” – carries a prior burden that would stand in this book’s way if it went unnoticed. “Real” is the term the target readership of this book knows and expects, but for centuries it has carried a substance metaphysics along with it: real is what is, in the sense of a thing that lies at some location and possesses properties. Exactly this connotation is misleading as soon as data, information, and knowledge are at stake.
{p:kap-013.02} This book therefore replaces, wherever the matter itself and not the book’s title is at stake, “real” with a word that captures the same state of affairs without this prior burden: actuality. The term is etymologically clean and at the same time physically viable – actuality is that which acts, not that which lies somewhere as substance. What is primary, then, is not the thing but action, or more precisely interaction: fields acting on fields, without there yet being any objects or boundaries at this point. Chapter 2 will expand this thought into the full hierarchy of separation layers; here it suffices to note that the order in which this book thinks runs counter to everyday intuition: actuality arises from stabilized actions, not the other way around. We usually imagine that there are first things, which then act upon each other. In fact, there is first action, out of which, across several imposed cuts, what we afterward call a “thing” first forms.
{p:kap-013.03} The difference between “real” and “action” is thus not a stylistic one but a substantive one: “real” implies substance, something that exists in itself independent of any observation. “Action” implies process, something that shows itself only in its enactment and does not exist without that enactment. Modern physics confirms this second reading on its own, most precise front: strictly speaking, it knows no objects, only interactions – a finding that Chapter 6 will show in detail using field theory, but which already becomes effective here as the background for this book’s choice of words.
{p:kap-013.04} This commitment – reality as action rather than as substance – is more than a choice of words for this one book: it is the conceptual root of a separate, later Research Program volume (*Best Action – The Architecture of Maturation*), which carries exactly this concept forward from ontological foundation to practical question – no longer *what* acts, but *how well* something acts (truth, efficiency, effectiveness as test standards). The transition from this book to that one is thus not a leap between independent topics, but the continuation of the same basic decision: Chapter 2 of this book shows *that* reality consists of action; that volume examines what follows from this for action that *succeeds*.
{p:kap-013.05} Applied to data, information, and knowledge, this yields a statement that may at first sound sobering but contains this book’s actual point: none of the three categories is real in the substantial sense – none of them lies anywhere as a thing that one could find if only one searched carefully enough. And yet all three act, unmistakably and with real consequences: a diagnosis changes a treatment, a dataset changes a decision, an error changes a life. This action, however, unfolds solely through our conceptions of data, information, and knowledge, not within actuality itself as a property inherent to it – a distinction that will be captured once more, precisely and physically, in the following chapters, especially with Landauer’s principle in Chapter 3: what acts is the enactment of a cut, not the cut as such.
{p:kap-013.06} This means the question with which this book began can no longer be posed the same way a second time. “Are data, information, and knowledge real?” is answered as soon as one sees that the question itself already presupposes a substance metaphysics that this book has just discarded. In its place comes the question that every following chapter actually works with: are data, information, and knowledge actions – or constructions made of actions? This distinction is not mere wordplay. It is the switch point at which what a cut even is, and where it begins and ends, gets decided – and it is exactly this question that the next section turns to.
## I-P-O: Where Admissibility Begins & Ends {#kap-014-i-p-o-where-admissibility-begins-ends}
> [ANNOTATION chapter=kap-014-i-p-o-where-admissibility-begins-ends level=2 parent=kap-003-question-contract-and-dogma prev=kap-013-reality-action next=kap-015-intrinsic-incommensurability-ignorance words=602 edition=F4]
{p:kap-014.01} The previous section ended with a switch point: are data, information, and knowledge actions – or constructions made of actions? To keep this question from resting on a mere choice of words, this book needs a tool, or rather a thinking tool, with which every individual step between action and construction can be precisely located – not merely asserting that a cut takes place, but showing where it begins, where it ends, and where in between actual admissibility is at stake. This thinking tool is called
{p:kap-014.02 t:list} - Input
{p:kap-014.03 t:list} - Process
{p:kap-014.04 t:list} - Output
{p:kap-014.05} In short: **I-P-O**. It proceeds from a simple but consequential observation: every act of cognition, however different it may look in the individual case, can be broken down into exactly three registers:
{p:kap-014.06} Input is the transition from actuality into the model – a cut into a continuous field, as the following chapter will play out in detail using measurement, pattern, and datum. Here, actuality enters a category for the first time, and this is exactly where the question of admissibility begins: can this transition be traced back, or does it disappear unmarked into the finished category?
{p:kap-014.07} Process, by contrast, takes place entirely within the model. Once a cut has been made, one can compute, compare, infer, and combine with the resulting categories – traceable, checkable operations that no longer need any renewed contact with unmediated actuality. This phase is, in itself, unproblematic: a statistic that forms a mean from data points, a language model that computes the most probable continuation from the beginning of a text, a court that assembles a reconstruction from pieces of evidence – all of these are legitimate, even necessary processing steps. Not a single one of them is already problematic at this point.
{p:kap-014.08} It becomes problematic at output: the transition out of the model into an event that reaches others – a diagnosis is documented, a norm is enforced, a sentence is published, a bit is deleted. Input and output are, and this is the decisive point, the same boundary, only entered from two sides: once when actuality enters the model, once when the model itself becomes actuality for others. The overwhelming majority of category errors that this book examines in the course of its chapters – from the raw-data fiction to the AI evaluation score – can be located on the I-P-O grid as the same, ever-recurring error: a result of processing is not marked as such at the transition to output, but is instead asserted as though it were a direct find from actuality itself.
{p:kap-014.09} This allows the title of this section to be precisely redeemed: admissibility begins at input, at the point where a cut is made and this act is openly named rather than concealed. It persists through processing, as long as processing remains traceable. It is lost only at output – and even there only when a processing result acts back on actuality without its origin as a model result being made recognizable. I-P-O is therefore not additional philosophical vocabulary alongside what this book asserts anyway, but the measuring instrument by which this assertion can be checked against every individual case – and it is used throughout the following chapters, from measurement to language-model hallucination, consistently in exactly this function.
{p:kap-014.10} What is not yet clarified by this tool is a difficulty that arises from it itself: if every act of cognition follows the same three registers, why can two different category systems still not simply be translated into one another, but instead become more incomparable the more differently their respective cuts turn out? The next section turns to this question.
## Intrinsic Incommensurability & Ignorance {#kap-015-intrinsic-incommensurability-ignorance}
> [ANNOTATION chapter=kap-015-intrinsic-incommensurability-ignorance level=2 parent=kap-003-question-contract-and-dogma prev=kap-014-i-p-o-where-admissibility-begins-ends next=kap-016-inadmissible-what-that-means words=922 edition=F4]
{p:kap-015.01} The previous section ended with a difficulty that arises from the I-P-O grid itself: if every act of cognition follows the same three registers, why can two different category systems then not simply be translated into one another? The answer lies in what actually happens at the input point. A cut selects a particular separation from a continuum and thereby necessarily discards all other separations that would have been equally possible at the same point. Two category systems that have made different cuts in the same actuality therefore share no common, neutral ground from which one could be translated faithfully into the other – every translation would itself again be a new cut, with a new loss of its own.
{p:kap-015.02} This property is intrinsic, not fixable: it does not follow from a lack of care or inadequate dictionaries, but from the structure of the cut itself. A medical diagnosis cannot be translated losslessly into a legal category, a statistical model cannot be translated losslessly into a narrative case description, a physical measured quantity cannot be translated losslessly into an everyday word – not because the technical languages involved are imprecise, but because each of them has cut at its own particular point, and these points do not coincide. Where two systems nevertheless act as though such a translation were possible without loss, no clarification results, but rather a new, invisible category formation that is passed off as mere transfer.
{p:kap-015.03} This inescapability gives rise to the second half of this section’s title, and it is the more consequential one in practice: ignorance. Not in the sense of not knowing, but in the sense of declining to name an existing inadmissibility at all. Whoever does not recognize intrinsic incommensurability treats a translation between category systems as self-evidently seamless – and it is exactly at this point that the costs arise that this book already announces in this chapter’s title. In science, these costs arise where a statistical result is carried over, unmarked, into a causal narrative. In medicine, where a diagnostic code, formed for billing and treatment management, is treated as a statement about a fact found in the patient. In law, where circumstantial evidence, assembled from many coherent individual statements, is presented as an immediate reconstruction of what actually happened. In AI, where a probability-based language-model result is formulated as a verified factual claim, without this boundary crossing being marked anywhere – a case to which Chapter 5 of this book is devoted in detail.
{p:kap-015.04} What connects these four cases is not the respective discipline, but a shared structure: in each of them, the inadmissibility would have been avoidable – not the inadmissibility itself, for that, as shown, is inescapable, but its concealment. The costs do not arise from a cut having been made, but from nobody openly saying that it was made. This sets out the task for the rest of this chapter: to find a concept that distinguishes this concealment from a mere error – and to determine precisely what it means for a category to be inadmissible but necessary.
{p:kap-015.05} At the beginning stands a single distinction: reality here, the model there. This boundary can only be crossed in two ways. Either something comes from reality into the model – that is input. Or something leaves the model again and acts back on reality – that is output. There are no further possibilities, because there are only two sides from which this same boundary can be entered.
{p:kap-015.06} Processing is something else: it does not cross this boundary at all. A doctor weighing symptoms against each other before settling on a diagnosis stays on the model side the entire time – only when the diagnosis is documented does it cross the boundary back into reality. Processing itself may therefore proceed in a weighing, gradual manner – it does not endanger the foundation as long as it remains traceable. Gradual, here, is not the same as fuzzy: a weighing involving many values can be documented just as exactly as a simple yes/no decision. A language model shows this in two ways at once: given the same input, it always computes the same probability distribution over possible continuations – this step is deterministic. Only the subsequent draw from this distribution is non-deterministic, deliberately designed so as not to always repeat the same, dull answer. Both steps belong to P, not P versus some separate “model” – the binary boundary between reality and model continues to run only at I and O, not anywhere within processing. What must remain sharp, therefore, is not the individual output, but the distribution from which it is drawn: fixed, specified, and inspectable, even when the concrete draw is not.
{p:kap-015.07} And the boundary between reality and model itself – exactly where does it run, before any first cut has even been made? This is not a question that can be answered with a proof. It is the same act of stipulation that has accompanied this book from the first page: inadmissible, because nothing in reality itself specifies this point – necessary, because without it no model could arise at all.
{p:kap-015.08} A bit can be justified differently: it is proven that every other number system can be composed losslessly out of bits. For I-P-O there is no such proof – only the growing number of cases in which it has proven itself. I-P-O is therefore binary for a good reason, but not fully proven the way the bit is. This is a difference that this book openly names rather than concealing.
## Inadmissible – What That Means {#kap-016-inadmissible-what-that-means}
> [ANNOTATION chapter=kap-016-inadmissible-what-that-means level=2 parent=kap-003-question-contract-and-dogma prev=kap-015-intrinsic-incommensurability-ignorance next=kap-017-the-boundary-that-cannot-be-denied words=638 edition=F4]
{p:kap-016.01} The meaning of a concept is never absolute – it always arises in relation to its use and to other concepts. “Data” means something because it differs from “information”. “Knowledge” means something because it goes beyond “information”. We call this network of mutual determinations the matrix of knowledge. It is not a rigid system, but a living structure of time-limited agreements – and it has boundaries. What lies beyond these boundaries can no longer be traced back to other concepts. This is exactly where the inadmissible begins. The concept needs a delimitation because, in everyday language, it is immediately confused with “false” and with “avoidable”, which mean something entirely different.
{p:kap-016.02} This confusion has a simple, often overlooked reason: strictly speaking, data cannot be perceived at all. Perception, as Chapter 6 shows in detail, is itself already processing – it lies entirely on the model side of the boundary, not at the crossing itself. What comes into view is therefore never the fuzzy excerpt from actuality that this book calls data, but always already the result of a shaping: information. There is no experience of pure data by which the difference from information could be pinned down – this is exactly what makes the two terms practically indistinguishable in everyday life, even though they are not conceptually.
{p:kap-016.03 t:list} - **Not “false”.** A false statement can be checked against reality and refuted – it remains within the chain of justification; it is merely a faulty link in it.
{p:kap-016.04 t:list} - **Not “avoidable”.** One might think that more careful methods, finer instruments, or better models could eventually eliminate the inadmissible. This assumes it is an imperfection that could be fixed with enough effort.
{p:kap-016.05 t:list} - This allows the concept to be precisely captured: **inadmissible** means that the chain of justification is no longer traceable at this point – the step from reality into the model (or from the model back into reality) cannot be traced without a gap. Not because someone was careless, but because every such step necessarily makes a new cut, which likewise has no model in reality itself. Admissibility, in this book’s narrower, technical sense, breaks off at exactly this point.
{p:kap-016.06} This is also the point at which this book does not leave the claim at a mere statement. If every separation is inadmissible but necessary, then it is not enough to note this once and then keep writing as though the matter were settled. This is exactly where the repository **github.com/finkeissen** comes in: as an operative answer to what is at first a purely theoretical problem. Wherever the book claims that a cut was made, the repository records *which* cut it was, *when* it was made, and *whether* it has since proven viable or not. The inadmissibility is thereby not lifted – it is made visible and, as far as possible, verifiable. Three consequences follow from this formulation of the concept, which the following chapters unfold in detail:
{p:kap-016.07 t:list} - If every level – from pure action to the finished object – arises through such a cut, then a **hierarchy of separation layers** is the logical consequence, not merely a practical aid to organization. It shows at how many points the inadmissible repeats itself before a named thing emerges from pure action.
{p:kap-016.08 t:list} - If none of these boundaries is found in actuality itself but is instead imposed every time, then this claim must prove itself on a hard case – a case in which the boundary appears especially, obviously arbitrary. The **Sorites test** takes on exactly this function.
{p:kap-016.09 t:list} - If that is so, then even the seemingly most innocent concept in the empirical sciences – the “raw dataset” – cannot escape inadmissibility. What counts as the starting point of every analysis is itself already the result of a long chain of such cuts. Dissolving this **raw-data myth** is the third step.
## The Boundary That Cannot Be Denied {#kap-017-the-boundary-that-cannot-be-denied}
> [ANNOTATION chapter=kap-017-the-boundary-that-cannot-be-denied level=2 parent=kap-003-question-contract-and-dogma prev=kap-016-inadmissible-what-that-means next=kap-018-inadmissible-but-necessary-data words=553 edition=F4]
{p:kap-017.01} The three consequences that conclude the previous section – hierarchy of separation layers, Sorites test, raw-dataset myth – share a common premise that has so far only been asserted, not examined: that the setting of boundaries truly cannot be circumvented. So far, only the single word “inescapable” has stood for this. A word is not an argument. Before Chapter 2 carries out these three consequences individually, this very premise deserves its own, closer examination – not because it needs to be doubted, but because this book leaves no claim unsupported anywhere else that it elsewhere raises to a standard of its own (**W7**). Two paths are open for showing this inescapability, and they differ fundamentally in their evidentiary force:
{p:kap-017.02 t:list} - The first path is empirical: one searches, case by case, for a boundary that is actually found in actuality itself rather than imposed – and finds none. This is exactly the path taken by the Sorites test, which Chapter 2 unfolds in detail. It is strong, but, like any empirical finding, remains refutable in principle: a single counter-case – a boundary that actually shows itself on its own, without an imposed threshold – would suffice to bring it down.
{p:kap-017.03 t:list} - The second path is different. It does not look for a counterexample, but examines whether the setting of boundaries can even be undone in thought at all – whether there is a standpoint from which one could say: “There is no boundary between actuality and model,” without already drawing one in saying so.
{p:kap-017.04} No such standpoint exists. Whoever claims that there is no boundary already distinguishes, in making this claim, two things from each other: the position they hold (“no boundary”) from the position they reject (“there is a boundary”). This distinction itself is already a cut – of exactly the kind whose existence was just being disputed. The statement does not refute itself through what it says, but through what it does while saying it: in the very act of denial, it draws exactly the boundary it denies. This is not a logical contradiction in the strict sense – the statement “there is no boundary” is not formally inconsistent – but a performative one: whoever utters it does, in that moment, the opposite of what they claim (**N1**).
{p:kap-017.05} Alongside the empirical finding, which Chapter 2 will show across many individual cases, there thus stands a second, independent piece of evidence – and together they support the boundary from Chapter 1 in different ways: the Sorites test with evidence that could in principle be refuted, this argument with a step that cannot be escaped, not even by trying to dispute it (**N2**). Whoever wants to attack N1 will find no counter-case for it, the way one could look for one against the Sorites test – they would have to show that denial is possible without distinguishing. This is the invitation that this section leaves open, in the same sense in which the whole book names open surfaces for attack rather than hiding them.
{p:kap-017.06} The three consequences from the previous section remain unaffected by this – they continue to follow from this formulation of the inadmissible, but now on doubly secured ground. Chapter 2 begins with the first of them: the question of what remains of actuality when one tentatively removes all imposed boundaries.
# Inadmissible but Necessary Data {#kap-018-inadmissible-but-necessary-data}
> [ANNOTATION chapter=kap-018-inadmissible-but-necessary-data level=1 parent=- prev=kap-017-the-boundary-that-cannot-be-denied next=kap-019-the-world-as-continuous-acting words=284 edition=F4]
{p:kap-018.01} Chapter 1 ends with three consequences that follow necessarily from this formulation of the inadmissible: a hierarchy of separation layers, because every layer arises through its own cut; a test on an especially obvious borderline case, because the claim that none of these boundaries is found in actuality must prove itself on a hard example; and an engagement with the seemingly most innocent of all concepts in empirical science, the “raw dataset”, because inadmissibility hides most stubbornly exactly where it is least suspected. This chapter now carries out all three consequences, in exactly this order, using the category that traditionally stands first in the DIKW pyramid: data.
{p:kap-018.02} The throughline for the following sections can be named in one sentence: *No datum is actuality itself, but the result of a delimitation of objects carried out at a particular point along a longer path of construction* – and this path does not begin only at measurement, as common sense suggests, but considerably earlier, at a point where one cannot even yet speak of objects. To show how inadmissible, yet necessary, a datum actually is, this chapter must therefore begin at a point that at first seems to have nothing to do with data: at actuality itself, before anything has even been delimited within it.
{p:kap-018.03} Even this introductory sentence does not escape its own difficulty: to speak of a “delimitation of objects”, one must already use the very concept whose origin is supposed to be clarified in the first place – a chicken-and-egg problem that this book faces rather than hiding. Exactly what this circularity consists of, and why it is inescapable yet not an objection to the argument that follows, becomes apparent as this book proceeds.
## The World as Continuous Acting {#kap-019-the-world-as-continuous-acting}
> [ANNOTATION chapter=kap-019-the-world-as-continuous-acting level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-018-inadmissible-but-necessary-data next=kap-020-the-postulate-of-raw-data words=590 edition=F4]
{p:kap-019.01} Before there can be talk of data, information, or knowledge, it must be clarified what we are dealing with beforehand, when it has not yet been separated, not yet named, not yet broken down into objects. This book’s answer is: with action, or interaction. Not with things that act, but with acting itself, which does not yet know any things.
{p:kap-019.02} This is not a rhetorical exaggeration, but a deliberate inversion of the customary order. Common sense starts from objects: a stone lies there, a wave moves, a field extends – and these things then *do* something, or something is done to them. But every one of these objects is already the result of a delimitation. “Stone” means: here the rock stops, there the air begins. “Wave” means: this excerpt of water movement is counted as one connected unit, not the millions of individual water molecules. The delimitation comes first – the object is its result, not its precondition.
{p:kap-019.03} What remains when one tentatively removes these delimitations? Not an empty space, but something denser, not poorer: a continuous field of action, in which nothing begins and nothing ends, because beginning and end are themselves already cuts. Fields act on fields, forces on forces, without physics at any point saying, of its own accord: *here* one thing ends and *there* the next begins. We add these boundaries. The world itself knows none at this stage. For charge, identity, and topology this holds explicitly only to a limited extent, as an open edge (M5, see the Sorites test below).
{p:kap-019.04} This is the first and most radical formulation of the thesis that carries through this book: **there are no natural cuts.** Not because actuality would be indeterminate or chaotic. But because lawfulness and delimitation are conceptions. A field can be perfectly determined and still give no answer as to where one object stops and the next begins – this question does not even arise for action itself. It arises only for us, once we want to work with it.
{p:kap-019.05} It is exactly at this point that the chain this chapter unfolds begins. From pure, undivided action, a path leads across several intermediate stages to the finished, named object – effects, measurements, signals, data, patterns – and each one of these stages adds a boundary that was not there before. None of these boundaries is false. But none of them was found in the action itself either. In the sense of the previous chapter, it is inadmissible – and, for our understanding, necessary at the same time.
{p:kap-019.06} **Example: flow.** The Navier–Stokes equations describe a fluid as a continuum although it consists of molecules. The cut lies in the assumption that one can average over sufficiently many molecules. *Threshold:* the scale over which one averages. *Purpose:* computing flows. *Loss:* individual molecules and their fluctuations. The continuum is here a model that carries on one scale and not on another.
{p:kap-019.07} **Interim finding: the same operation at three boundaries.** As a hypothesis, bit, atom, and wave can be ordered as the same operation at different boundaries. For the bit, a threshold sets the value boundary (0 or 1). For the atom, an attribution sets the spatial boundary (here the particle ends). For the wave, a boundary condition sets the system boundary (only certain modes). This fits the counter-test on standing waves (F3b) and M3. *Admissibility note:* This is an ordering picture, not a finding. The assignment has not been cross-read by specialists. Where it does not carry, for charge, identity, and topology, the open edge M5 remains (FA3).
## The Postulate of Raw Data {#kap-020-the-postulate-of-raw-data}
> [ANNOTATION chapter=kap-020-the-postulate-of-raw-data level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-019-the-world-as-continuous-acting next=kap-021-extension-the-real-boundary-before-the-cut words=486 edition=F4]
{p:kap-020.01} In statistics, in empirical science, a tacit postulate serves as the starting point for almost every investigation: that there is “raw data”, in which actuality has entered our records still untouched, not yet interpreted, not yet distorted. Everything that comes after – cleaning, evaluation, modeling – counts as subsequent processing of something that was pure before.
{p:kap-020.02} Such a postulate is desirable because it is practical and simple. It allows errors and distortions to be located in one place (evaluation), while another place (collection) counts as neutral. But exactly this division does not withstand scrutiny. There is no point at which “raw data” is already present without it having already been decided, multiple times beforehand, what is counted, measured, recorded at all – and what is not.
{p:kap-020.03} To see how many such decisions have already been made before the first measured value appears in a table, it is worth looking at the complete chain that leads from pure action – the subject of the previous section – to the named object:
{p:kap-020.04 t:list} - **Pure actuality (inaccessible)** – the thing-in-itself, as a later chapter of this book will show following Kant. No statement can be made about this stage, not even a physical one – every description, including that of the next point, already brings along a form of appearance. It is named here only to mark that “fields” already require a separation and are thus constructions, not unmediated actuality.
{p:kap-020.05 t:list} - **Fields** – continuous acting, no boundaries, no objects.
{p:kap-020.06 t:list} - **Effects** – first stabilization: repeatable, isolable patterns of action.
{p:kap-020.07 t:list} - **Measurements** – a creative act: threshold, geometry, and apparatus produce discreteness, or quantization, where a continuum is only subdivided by the measurement.
{p:kap-020.08 t:list} - **Signals** – technically encoded effects, already normalized and filtered.
{p:kap-020.09 t:list} - **Data** – stabilized, named structures out of reality.
{p:kap-020.10 t:list} - **Patterns** – combination of similar data into recognizable structures.
{p:kap-020.11 t:list} - **Objects** – cognitively constructed units to which we ascribe identity.
{p:kap-020.12} The “raw data” postulate implicitly assumes that the chain begins only at the fourth or fifth stage – at “signals” or “data” – as though everything before that were already neutral ground. In fact, by this point *three* acts of separation already lie behind us: an isolable effect was picked out from the continuous field, this effect was given a threshold by a measuring apparatus, and the result was brought into a technical format. “Raw”, at this point, does not mean: untouched. It means: the earliest touches are already so familiar to us that we no longer perceive them as touches.
{p:kap-020.13} This shifts the question. It is no longer about *whether* a separation took place before the first data existed – that much is settled by the chain above. It is about at which single stage of this chain the most consequential cut is made: at measurement itself, the moment at which a continuous effect first becomes a discrete value. This step deserves its own, closer examination.
## Extension: The Real Boundary Before the Cut {#kap-021-extension-the-real-boundary-before-the-cut}
> [ANNOTATION chapter=kap-021-extension-the-real-boundary-before-the-cut level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-020-the-postulate-of-raw-data next=kap-022-measurement-as-a-creative-act-of-separation words=312 edition=F4]
{p:kap-021.01} Before a measuring apparatus sets a threshold or chooses a geometry, it encounters something measured whose own extension it neither knows nor determines – a field, an effect, a nexus of action could continue unboundedly in space as well as in time. That the apparatus itself is likewise bounded is just as real – no material thing can be literally infinite. Exactly how large this boundary is, however, is already a stipulation: only a measurement – with another apparatus, which is itself bounded and has itself already been measured – turns “somehow finite” into a definite number. Already here the same regress shows itself that this book has described elsewhere as the basic problem of every measurement.
{p:kap-021.02} How fine a cut can turn out to be therefore does not depend solely on the will behind the stipulation, but on the relation between these two extensions – and it is exactly in this relation that a first trace already shows itself of what will later become tangible as fuzziness: not as a measurement error, but as a boundary that arises as soon as two extended quantities meet.
{p:kap-021.03} It is exactly out of this extension that the necessity of the cut arises: a continuous, extended action cannot be grasped as a whole – it must be broken down in order to become tangible at all. The cut is thus not merely one possible stipulation among others, but the necessary consequence and, at the same time, the only solution to a problem that extension itself raises: how does something finitely extended but continuous become something discrete, countable? Exactly where the cut is made remains a stipulation – that a cut must be made is not.
{p:kap-021.04} How deep this connection reaches – down to the limit of simultaneity and the geometric origin of fuzziness – is worked out in detail in the series volume “Der Physik-Effekt”.
## Measurement as a Creative Act of Separation {#kap-022-measurement-as-a-creative-act-of-separation}
> [ANNOTATION chapter=kap-022-measurement-as-a-creative-act-of-separation level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-021-extension-the-real-boundary-before-the-cut next=kap-023-sorites-test-for-raw-data words=579 edition=F4]
{p:kap-022.01} The transition from “effect” to “measurement” is the point in the chain at which something *discrete* arises for the first time, where before there was only a *continuous* pattern of action. This point deserves special attention, because an illusion arises here that runs through the whole of empirical practice: the impression that a measurement *discovers* something that already existed beforehand as a sharply delimited quantity – merely making visible what was there anyway.
{p:kap-022.02} In fact, it runs the other way around. An effect – say, a voltage fluctuation, a light intensity, a count rate averaged over many events – changes continuously, without of itself saying where “one” event ends and “the next” begins. Only the measuring apparatus turns this into something countable: it fixes a **threshold** (above which voltage a signal counts as “high”), it chooses a **geometry** (which excerpt of the field is captured at all), and it builds both into an **apparatus** that reproduces these decisions identically on every repetition. Only through these three stipulations – threshold, geometry, apparatus – does a discrete measured value emerge from continuous acting.
{p:kap-022.03} This is not a statement about bad or imprecise measuring instruments. Even the most precise conceivable apparatus must make these three decisions in order to deliver a value at all. Where a continuum is present, discreteness is therefore not a property that we *find* in actuality and merely *resolve* with sufficiently fine instruments. It is the result of an act that the measurement itself performs. Whether the same holds for physically discrete quantities such as the elementary charge is not claimed by this section; the Sorites test below treats these cases as an open edge (M5).
{p:kap-022.04} A well-known case makes this point tangible, precisely because it is often misread: Heisenberg’s uncertainty relation. In the popular interpretation, it is understood as though the electron itself possessed an indeterminate, “blurred” position and an equally blurred momentum – as though fuzziness were a property of actuality. Correctly read, it describes something else: position and momentum cannot both be captured with arbitrary precision at the same time by the same apparatus, because the two measurement geometries exclude one another. The limit lies not in the electron, but in the conflict between two measurement arrangements (cf. appendix, category-error example 2). This is exactly the structure this section describes: it is not the world that supplies the boundary, but measurement – as a creative, not a discovering, act.
{p:kap-022.05} This creative role of measurement can be grasped still more sharply: a measurement is not a neutral reading-off of a pre-existing value, but the moment at which a possibility is turned into an actuality – a form is chosen and stabilized. The result of a measurement is thus not a mere number, but the trace of a relation that has fixed itself for an instant. It is important not to misunderstand this formulation: that measurement produces an actuality does not mean that it produces actuality itself – what is meant is the actuality *accessible to us, categorized*, not the thing-in-itself. Measurement designs a world that corresponds to the conditions of its own cognition; it thus remains a tool, not an origin.
{p:kap-022.06} This raises a test question that can no longer be answered in general, but only on a concrete case: is there *any* quantity at all for which the boundary is actually drawn by actuality itself, without our having to set a threshold? The next section examines exactly this question using the example of raw data.
## Sorites Test for Raw Data {#kap-023-sorites-test-for-raw-data}
> [ANNOTATION chapter=kap-023-sorites-test-for-raw-data level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-022-measurement-as-a-creative-act-of-separation next=kap-024-three-groups-of-cases words=518 edition=F4]
{p:kap-023.01} The previous section ended with a test question: is there a quantity for which the boundary between “datum” and “no datum” is not set by us but found in actuality itself? To examine this, a very old figure of thought is particularly well suited – the Sorites, the paradox of the heap: how many grains of sand are needed for “no heap” to become “a heap”? Every proposed number seems arbitrary, and exactly this arbitrariness is the point, not a defect of the question.
{p:kap-023.02} That this problem is not a general feature of mathematical systems is shown by the contrast with a system that precisely does not have it: the calculus of variations. There, every change is exactly measurable – an infinitesimal shift of a function has a proportionally calculable effect on the result, within a throughout continuous space with a fixed metric. The Sorites case differs from this not through incommensurability in this book’s sense – that would require two already-cut, competing category systems, of the kind treated only later in this book – but through the fact that, from the outset, no common measure exists here connecting a physical quantity (number of grains of sand) with a linguistic category (“heap”). This is exactly what makes the Sorites case the hardest test for what this chapter wants to show: here there is not even the illusion of an already existing metric from which a boundary could be read off – unlike, say, a sensor, which at least delivers a continuous measured value.
{p:kap-023.03} Applied to raw data, the question reads: *From which sensor deviation onward is a measured value still “a value” – and from which onward does it count as an “outlier” that falls out of the analysis?* This boundary is drawn somewhere in every analysis, usually for good reasons. The question is not whether it is drawn, but where it comes from.
{p:kap-023.04} To examine this, a concrete test is needed: is there a physical quantity that divides itself, on its own – without a threshold having been fixed beforehand – into “datum” and “non-datum”? Tested against three typical cases, this consistently yields the same finding:
{p:kap-023.05} In all three cases, the same finding shows itself (**M2**): the measured value runs continuously, without jumping of its own accord. No jump occurs in the measuring instrument – only in the way we sort the measured values afterward. Raw data itself, then, supplies no hard boundaries of its own accord. Every sharp boundary comes from a threshold that we set. We have already named this threshold in the previous section: a cut.
{p:kap-023.06} This finding, like every empirical generalization, is confirmed but not proven. It claims no logical necessity, but holds for as long as no counterexample turns up. A single case would suffice to refute it: a quantity that actually jumps on its own, without an imposed threshold, in which nature draws the boundary and not the observer. So far, no such case has been found – and the book at no point promises that it could never be found. Exactly this openness distinguishes a well-founded finding from a dogma.
### Three Groups of Cases {#kap-024-three-groups-of-cases}
> [ANNOTATION chapter=kap-024-three-groups-of-cases level=3 parent=kap-023-sorites-test-for-raw-data prev=kap-023-sorites-test-for-raw-data next=kap-025-constitution-of-patterns words=350 edition=F4]
{p:kap-024.01} Whoever wants to test the finding should keep three kinds of cases apart, because the Sorites test hits them differently. First, the *vagueness of predicates*: From how many grains does it become a heap? Here the test hits fully; the boundary is a stipulation of language. Second, *operational thresholds*: From what sensor deviation does a value count as an outlier? Here too the boundary is recognizably set, namely by the procedure. Third, *physically discrete phenomena*: spectral lines, charge quantization, indistinguishability of identical particles, integer topological quantities. This group is the strongest objection to the finding, and it is not lumped together.
{p:kap-024.02} For part of this third group the answer is already available: spectral lines follow from bound states, and their discreteness is, as the counter-test in Chapter 3 shows (F3b), the counting of nodes in a thoroughly continuous medium, arising from continuum plus boundary condition. What remains open is what goes beyond that: the equality of the elementary charge, the countability of identical particles, and integer topological quantities, such as the quantized Hall resistance. There, node counting and boundary condition do not carry without further ado. Two readings remain open: Either this discreteness also belongs to the level of description; then the test does not hit it, because no threshold is set on a continuum. Or these are genuine counter-cases; then the finding would be refuted at this point, and it would be restricted there.
{p:kap-024.03} This book does not decide this. It carries the remaining cases as an **open edge (M5)**: for spectral lines the answer from F3b holds; for charge, identity, and topology the finding M2/M3 holds, until further notice, only for case groups one and two and for bound states. That is narrower than the wording of many summaries, and it is meant exactly that way.
{p:kap-024.04} This answers the first test question, but a second remains: if even the seemingly most innocent building block – the individual measured value – already presupposes an imposed boundary, what follows for the concept that builds on this level: the “raw dataset” as a whole, as used by statistics and data science?
## Constitution of Patterns {#kap-025-constitution-of-patterns}
> [ANNOTATION chapter=kap-025-constitution-of-patterns level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-024-three-groups-of-cases next=kap-026-data-as-stabilized-effects words=735 edition=F4]
{p:kap-025.01} The previous section has shown: even the individual measured value sets a boundary that is not found in actuality but drawn by us. One might hope that this problem at least resolves itself at the next level – that, once enough individual data points are available, a pattern shows itself on its own, independent of how the individual values came about. This hope does not withstand scrutiny.
{p:kap-025.02} A pattern is, by definition, a combination of similar data into a recognizable structure. The decisive word is “similar”. Similarity is not a property that simply is or is not present between two data points – it is the result of a measure that we must fix beforehand. Two measured values are “similar enough” to be counted as the same pattern if their distance lies below a certain threshold. This threshold is the same type of decision that, in the previous section, already constituted the individual measurement – only pitched one level higher.
{p:kap-025.03} This can be shown concretely with an everyday example from data analysis. A clustering procedure like k-means groups data points together – but it does not do so without a prior decision about how many groups there should be and which distance measure decides membership. Changing the number of clusters or the metric changes the “found” patterns – even though the underlying data have remained the same. What presents itself as a discovery (“these data show three natural groups”) is in fact the result of a choice made in advance, usually unspoken – the same error that affects every database schema, every ontology, every taxonomy that is called “the structure of the data” rather than one of several possible sortings (**P4**).
{p:kap-025.04} Exactly the same structure that already characterizes measurement itself thus repeats at the level of patterns: a threshold – here a similarity or distance measure instead of a sensor limit – produces discreteness where the data themselves supply only a continuum of differing distances. The Sorites test from the previous section could be repeated here unchanged: at what distance does “the same pattern” stop and “a different pattern” begin? Here, too, no metric of its own accord supplies a sharp answer – every answer is imposed.
{p:kap-025.05} For the practice of data analysis, this does not amount to a rejection of pattern formation – it is indispensable, exactly as measurement itself is indispensable. But a consequence does follow for how it is handled: which similarity measure and which number of clusters underlie a “found” pattern is not a technical side issue, but one of the points at which unproven assumptions are either disclosed or concealed – exactly the distinction that the appendix, under “Checking Admissibility”, names as unresolved assumptions: they must be registered, not hidden.
{p:kap-025.06} The same structure can be brought to bear on the concept that usually appears as a mystery in debates about patterns and objects: **emergence**. In the sense of this book, emergence is not an additional substance and not a force that adds something new out of nothing, but a process in four moves: something is *left out*, since every cut discards the separations that would have been equally possible. It is *simplified*, since a continuum of distances becomes a similarity measure with a threshold. It is *pressed into the form of logic*, since only what can be grasped as a category, number or relation can be compared, counted and tested. And from the result arises an *object formation on a new level*: the pattern or object that now appears as a unit has properties that do not occur on the level below – a “heap” has a shape, a cluster has a number, an object has identity, which no single grain of sand, no single measured value and no single interaction carries. The new is real here as an event of the cut, not as an additional substance above the parts – the same distinction this book applies to data, information and knowledge. Emergence is thus the flip side of the layer-of-separation hierarchy: each level gains its new manageability at exactly the price of what it leaves out.
{p:kap-025.07} Before it becomes clear how deep this problem still reaches – right down to the concept of “data” itself – it is worth taking a step back: what exactly do we mean when we speak of “data”, if even measurement is a construct and pattern a second construct on top of it?
## Data as Stabilized Effects {#kap-026-data-as-stabilized-effects}
> [ANNOTATION chapter=kap-026-data-as-stabilized-effects level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-025-constitution-of-patterns next=kap-027-the-raw-data-myth-in-statistics words=512 edition=F4]
{p:kap-026.01} Now that the previous section has shown that the formation of patterns already introduces a second, additional cutting layer above the individual measured values, it is worth stepping back to the foundation itself: what exactly turns an effect into a datum?
{p:kap-026.02} The answer does not lie in some new property being added, but in a change of status: an effect becomes a datum as soon as it is **stabilized, named, and stored**. These three processes are connected but distinguishable:
{p:kap-026.03 t:list} - **Stabilized** means: the effect stops existing only in the moment of its occurrence and is brought into a form that persists beyond that moment – a number in a table, a byte in memory, a mark on a measurement curve. Without this step, every effect dissipates in the instant it occurs.
{p:kap-026.04 t:list} - **Named** means: the stabilized effect is assigned a position in a system of designation – a column header, a variable name, a timestamp. Only naming makes the datum referenceable: addressable, retrievable, able to be put in relation to other data. A stabilized but unnamed effect remains technically present but practically useless – it cannot be called up.
{p:kap-026.05 t:list} - **Stored** means: the stabilization is itself made durable, beyond the situation of its collection. This is the point at which it becomes clear that this whole constitution is not a purely conceptual matter but a physical one: storage is not free. Every bit that is held durably must, at some point, also be able to be erased again – and exactly this process is measurable. How closely this connection is tied to the concept of information is shown in the section after next.
{p:kap-026.06} A datum is thus not a simpler, more elementary quantity than a pattern – it is merely a different kind of construction. While pattern formation works horizontally (several data points are grouped together via a similarity measure), the constitution of data works vertically: a single effect is lifted out of the continuum through stabilization, naming, and storage, and made available for further processing.
{p:kap-026.07} This is the definition against which the most widespread myth of empirical practice altogether shatters: the belief in the “pure raw dataset”. If even the simplest datum presupposes three constructive steps, then “raw” can never mean “untouched”. Exactly what goes wrong with this belief – and why it persists so stubbornly in statistics, data science, and machine learning to this day – is shown in the next section.
{p:kap-026.08} We must note an important side finding here: stabilization, naming, and storage are all processes on the model side of the boundary, not the crossing itself – processing, not perception in the narrower sense. This explains why data, in this strict sense, can never be perceived: what comes into view is always already the result of these three steps, and thus closer to information than to data. Pure data, thought through consistently, is not an object of experience but a theoretical limit value – that which would have to lie prior to any stabilization for the three steps to have anything to work on in the first place.
## The Raw-Data Myth in Statistics {#kap-027-the-raw-data-myth-in-statistics}
> [ANNOTATION chapter=kap-027-the-raw-data-myth-in-statistics level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-026-data-as-stabilized-effects next=kap-028-two-competing-cuts-toward-information words=544 edition=F4]
{p:kap-027.01} The previous section has shown that even the simplest datum presupposes three constructive steps – stabilization, naming, storage. Nonetheless, the notion persists stubbornly in statistical and data-science practice that there is a state of “clean raw data” that can merely be soiled, but was originally pure. Four pieces of evidence show how deeply rooted this myth is – and how old.
{p:kap-027.02 t:list} - **“Garbage in, garbage out.”** This rule of thumb from computer science is usually read as though there were two clearly separated states: clean input data, which yields a correct result, and contaminated input data, which spoils it. This reading assumes that “clean” is a state that raw data has, or can lose, of its own accord. In fact, the rule says something else: every result is only as good as the model assumptions with which the input was constructed beforehand. There is no model-free purity that could be contaminated – only construction decisions made more or less explicit.
{p:kap-027.03 t:list} - **“The data speak for themselves.”** This sentence commits the same category error described in the appendix for Shannon entropy: a property that stems from a model is ascribed to the matter itself. What actually “speaks” is not the datum, but the sorting, filtering, and weighting carried out before presentation. The data say nothing of themselves – they are made to speak, through a selection that remains invisible for as long as one calls it “the data” rather than “our processing of the data”.
{p:kap-027.04 t:list} - **A historical example shows that this error is older than any modern statistical software:** even early censuses treated categories such as “occupation” or “household” as though they were already present, ready-made, in the counted population, rather than being recognized as stipulations of the survey itself. Whoever today counts how many people “work from home” makes the same kind of decision as a census official one hundred and fifty years ago – only with a different category.
{p:kap-027.05 t:list} - **A current example shows that the error has not gone away, only the language has changed:** training data for machine learning is called “Ground Truth” – as ground on which everything else is built. This label makes it disappear that every single annotation in such a dataset is the result of a human decision: an image was marked as “cat”, a passage of text rated “positive”, a boundary was drawn. “Ground Truth” is not a truth that was found in the ground – it is a stipulation that was declared the foundation.
{p:kap-027.06} Four pieces of evidence, one finding: the raw-data myth is at least as old as modern statistics and continues in current practice, only under a new name. Structurally, it is the same error that already shows itself at the level of the individual measurement, at the level of the pattern, and now at the level of entire datasets: a construction decision is treated as a found property, not as what it is.
{p:kap-027.07} The chain from pure action to the named, stored datum has thus been traversed completely. What still remains open is the next threshold: exactly when does a datum become **information**? Here it turns out that there is not just one, but two competing proposals for drawing this boundary – and that both have good reasons on their side.
## Two Competing Cuts Toward Information {#kap-028-two-competing-cuts-toward-information}
> [ANNOTATION chapter=kap-028-two-competing-cuts-toward-information level=2 parent=kap-018-inadmissible-but-necessary-data prev=kap-027-the-raw-data-myth-in-statistics next=kap-029-inadmissible-but-necessary-information words=347 edition=F4]
{p:kap-028.01} The chain from pure action to the stabilized, named, and stored datum has now been fully described. The next decisive threshold is: when does a datum become *information*? At this point, two fundamentally different cuts stand opposed to each other – neither has so far clearly refuted the other camp:
{p:kap-028.02 t:list} - **The storage cut:** a datum becomes information as soon as it is physically stabilized and its erasure produces a measurable energetic resistance (Landauer’s principle). This cut is observer-independent. It anchors information in the physical world: wherever storage causes genuine thermodynamic effort, information begins.
{p:kap-028.03 t:list} - **The meaning cut:** a datum only becomes information when it *makes a difference* for a system – when, that is, it changes the space of the possible within a framework of interpretation (“a difference that makes a difference”, Bateson). This cut is observer-relative. The same stored bit can be highly informative for one system and pure noise for another.
{p:kap-028.04} Both cuts are plausible and serve different purposes. The storage cut emphasizes the physical reality of information as an event. The meaning cut explains its cognitive and pragmatic efficacy.
{p:kap-028.05} This book makes **no final decision** here. The deliberate openness is itself an expression of its own method: the boundary between data and information, too, is an imposed cut – and thus inadmissible, but necessary. Rather than declaring one of the two positions dogmatically, we hold both side by side and examine their consequences in the following chapters.
{p:kap-028.06} For the further course of the argument, the **meaning cut** will chiefly be the guiding one. It naturally prepares the transition to the cognitive, institutional, and functional understanding of knowledge (Chapter 4). The storage cut, however, remains in place as an important physical anchor – it prevents information from dissolving entirely into pure observer-relativity.
{p:kap-028.07} This double openness is not a lack of decisiveness. It is the consistent application of what the book has demanded from the beginning: making cuts visible instead of setting them tacitly. Only once we know *which* cut we are currently using can we deal responsibly with the inadmissibilities that arise from it.
# Inadmissible but Necessary Information {#kap-029-inadmissible-but-necessary-information}
> [ANNOTATION chapter=kap-029-inadmissible-but-necessary-information level=1 parent=- prev=kap-028-two-competing-cuts-toward-information next=kap-030-landauer-s-fallacy-from-datum-to-information words=332 edition=F4]
{p:kap-029.01} Chapter 2 ends with a decision that was deliberately not one: between the storage cut and the meaning cut, the two competing proposals for when a datum becomes information, no choice was made – for exactly the same reason that this book treats no boundary whatsoever as found in actuality. This chapter does not take up this open point again in order to close it after all, but takes one step further from it: whatever marks the transition, as soon as a datum is treated as information, it has already been through a path that is itself, again, lossy – the path from actuality into our head.
{p:kap-029.02} This path is not a technical side issue, but the actual reason why information deserves its own chapter in this book rather than being merely a continuation of the data category. A datum is a stabilized, named, stored effect – but stored for whom, named within which framework, stabilized against which system of interpretation? Information is the level at which these questions become unavoidable, because at this level, for the first time, a recipient is presupposed for whom a difference makes any difference at all. It is exactly at this level that a particularly consequential category error has taken root in physics, information theory, and, more recently, in the reception of language models: the notion that information is not merely a construct that arises at this lossy compression, but a self-standing building block found in actuality itself – real in the same sense as mass or charge.
{p:kap-029.03} This chapter first examines this notion against its strongest available support: a physical bound that cannot be argued away, because it has been confirmed experimentally many times over. Only after that does it turn to the information-theoretic and, finally, the most speculative version of the same confusion – up to the question of what remains of information once it is consistently treated as what, according to this book, it actually is: not a substance, but a cognitive achievement.
## Landauer’s Fallacy – From Datum to Information {#kap-030-landauer-s-fallacy-from-datum-to-information}
> [ANNOTATION chapter=kap-030-landauer-s-fallacy-from-datum-to-information level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-029-inadmissible-but-necessary-information next=kap-031-the-category-error-of-shannon-informationism words=1230 edition=F4]
{p:kap-030.01} The argument that now follows uses the I-P-O grid from Chapter 1 – input, process, output. As a reminder: input is the transition from actuality into the model, processing takes place within the model, output is the transition back into a real, physical event; input and output are the same boundary, only entered from two sides.
{p:kap-030.02} With this tool, one of the most frequently cited arguments for the physical reality of information can be examined precisely: Landauer’s principle. It states that erasing a bit unavoidably costs energy – a lower bound of kT ln 2, thermodynamically mandatory, confirmed experimentally many times over. Many read this as evidence that information is not a mere description but a real element of the world.
{p:kap-030.03} On the I-P-O grid, this inference breaks down into several individual steps, only one of which holds up: first, something happens. A physical device runs and offers resistance – the course of events sometimes turns out differently than expected and forces a correction. At this level there are not yet any concepts like “bit” or “energy”. What is real here is only the that-ness of the event. Second, we cut and describe. We set a cut – “bit” against “no bit” – and model it information-theoretically and thermodynamically. Landauer formulates from this an idealized relation and a lower cost bound. This step is entirely legitimate within the model. Third, we jump into ontology. From the successful model, it is concluded: “Therefore information is ontologically real.” That is the pattern this book calls a category error, here as an interim finding of this examination, not as a final verdict on everyone who argues this way. Landauer himself is legitimate – his ontologization is the point at which the inference claims more than the event supports.
{p:kap-030.04} A physicist will object at this point that the bound is, after all, thermodynamically mandatory, not merely a model artifact. The fitting answer is supplied by a parallel that no one misunderstands: the Carnot limit. It, too, is a fundamental, thousand-times-confirmed lower bound that no heat-engine process falls below – of the same status type as Landauer’s bound. And yet no one would come up with the idea that “efficiency” is an entity that Carnot discovered in the world. “Fundamental” here means: not further reducible within the model – not: present in the world independent of the model. The event legitimizes the model. It does not legitimize the model’s transformation into a substance.
{p:kap-030.05} The Carnot limit is an *analogy* here, not a proof: it shows that a bounding theorem can have the same status type without naming an entity; it does not refute the opposing reading but removes one support from it. In addition, the reach and philosophical interpretation of the Landauer principle are themselves debated (for instance in Norton, see References). This book needs only the event part of that debate: that under the assumptions of the principle erasure has a measurable minimum cost (F5). Whether the principle holds more generally beyond that, or how far it reaches, can remain open without the argument tipping over (F5b).
{p:kap-030.06} So far unnamed in this has been a further, more subtle fallacy, one that concerns not Landauer’s physics but the category into which the result of his physics has so far been placed here. What Landauer calls “bit” is not actuality itself, but already the result of several cuts layered on top of one another:
{p:kap-030.07 t:list} - A first stabilization into an isolable, repeatable pattern of action (**effect**),
{p:kap-030.08 t:list} - a threshold that turns this into a discrete either-or (**measurement**),
{p:kap-030.09 t:list} - a naming as a “**bit**” and its storage, against which Landauer can even quantify erasure as a cost in the first place.
{p:kap-030.10} These three steps together are, in the terminology this book introduces at the end of this chapter, exactly the definition of a datum – not of the actuality from which it arises, and not yet information either. What is missing is a further step: a recipient for whom this named, stored bit makes a difference. Landauer himself needs no such recipient for his result – his proof works on a single, isolated physical system, regardless of whether anyone or anything ever reads this bit.
{p:kap-030.11} Landauer is thus not an exception that anchors information in reality after all. On the contrary, he is the most seductive instance of exactly the confusion this book diagnoses throughout – precisely because his real link, the physical resistance upon erasure, is in fact real, and precisely because the confusion here occurs not once but several times layered on top of one another, without any of the layers being obviously wrong. Textbook example and seduction are, here, the same property, merely viewed from several sides.
{p:kap-030.12} In science communication, this confusion regularly appears as “information has physical weight” or “information is a form of energy” (P2). F5 says only: erasing costs energy – not that information itself is something physical, and certainly not that the bit on which this is shown is already information in this book’s sense, rather than merely a datum.
{p:kap-030.13} This allows us to summarize at how many points this seemingly simple inference can actually be challenged: whoever infers the reality of information from Landauer’s principle commits, in doing so – usually unnoticed – up to four distinguishable fallacies, which can be cleanly separated:
{p:kap-030.14 t:list} - **Continuum → discreteness (F2/F3)**: the threshold that turns a continuous physical state into a discrete either-or is taken for something that already existed in actuality prior to the cut. What is real is only the that-ness of the occurrence – sharpness comes only with measurement.
{p:kap-030.15 t:list} - **Actuality → effect**: “stable”, too, is not a feature of actuality, but already the result of the first stabilization into an effect. Whoever calls the physical state itself “stable” has already, unnoticed, performed the first cut.
{p:kap-030.16 t:list} - **Event → substance (F5/F5a, the Carnot argument)**: that erasure costs energy is a real, confirmed event – but confirmed does not mean discovered. As with Carnot efficiency, a fundamental, thousand-times-measured bound is wrongly turned into a substance that the world “contains”.
{p:kap-030.17 t:list} - **Datum → information**: even if one avoids (3) and speaks only of a real event, the question remains whose reality is thereby shown. Landauer’s “bit” is named, stored, but without a recipient – that is the definition of a datum, not of information. Whoever nonetheless infers real information skips over this boundary without noticing it.
{p:kap-030.18} Landauer himself is not affected at any point – his physical result remains untouched in all four cases. What is affected is exclusively the chain of tacit additional assumptions by which it is reinterpreted as proof of real information.
{p:kap-030.19} This allows this book’s thesis to be formulated at its sharpest point so far: a datum is not real as a thing, but real as an event – and Landauer confirms exactly that, no more. Whether and how this confirmation carries over to information in the narrower, recipient-related sense remains open at this point; the answer is supplied only by the section “Information as a Cognitive Achievement” further below in this chapter. What is already established here is the distinction that carries the rest of this chapter: between the event, which is indisputably real, and the interpretation as a persistent substance, which it is not. In the next section, this becomes the touchstone for a second, still more fundamental error: the category error of Shannon informationism.
## The Category Error of Shannon Informationism {#kap-031-the-category-error-of-shannon-informationism}
> [ANNOTATION chapter=kap-031-the-category-error-of-shannon-informationism level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-030-landauer-s-fallacy-from-datum-to-information next=kap-032-it-from-bit-or-bit-from-it words=858 edition=F4]
{p:kap-031.01} The previous section ended with a distinction that supports the understanding of information as a whole: a physical event can be real without this implying a real substance called “information”. Landauer’s bound was real as an event – it became a source of error only through the leap into ontologization. Shannon’s entropy shows the same error, but in an even purer form. One could put it sharply: Shannon is Landauer minus output. With Landauer, there was at least one physical event – resistance upon erasure – that was wrongly ontologized. With Shannon, even this event is missing. What remains is pure processing within a model, which is nonetheless read as a statement about actuality itself.
{p:kap-031.02} Shannon’s entropy measures the uncertainty in a communication channel – how much information is needed on average to uniquely determine a message from a known set of possible messages. Correctly understood, this is a statement about the model: about the channel, the alphabet, the probability distribution we are working with. The entropy figure itself does not exist independently of this choice of model. If the distribution with which a system is described changes, the entropy changes – not because something has changed in actuality, but because the model has changed.
{p:kap-031.03} The category error arises as soon as this model quantity becomes a world quantity: when the entropy figure is treated not as a property of the channel but as a property of actuality itself – as though the world had an objective, observer-independent “amount of information” that Shannon merely measured. Exactly this confusion underlies the formulation “the data speak for themselves”, which the previous section has already shown at the level of data – here, the same error shows itself at its original, information-theoretic source.
{p:kap-031.04} A look at technical practice makes the difference between correct and faulty application tangible. Error-correction procedures in storage systems – RAID or ECC memory, for instance – work with exactly Shannon’s principles, and they function reliably. But “it works” does not mean “the boundary between model and actuality is closed”. It means: the boundary is continuously compensated for, with real energetic and computational effort. Every bit that ECC protects from corruption is not protected because information were a real object of protection, but because a model is defended, with real resource expenditure, against physical noise. The compensation is real. What is compensated remains a model quantity.
{p:kap-031.05} The same confusion reappears in current AI debates when Shannon entropy is cited as a measure of a language model’s “understanding” or “meaning” (P5) – Shannon measures uncertainty in the channel, nothing about meaning. G2 repeats itself, only with new vocabulary.
{p:kap-031.06} This error has a date. In 1948, Shannon measures uncertainty in the channel – a statement about the model, not about the world (G1). Even the naming itself carries this error at its core, not only its later interpretation: Shannon asked von Neumann what he should call his uncertainty measure, and von Neumann is said to have advised calling it “entropy” – partly because the same counting formula already existed in statistical mechanics under this name, and partly because “nobody really knows what entropy is”, which would be an advantage in debates (as related by Tribus/McIrvine 1971). The correspondence itself is tautological: Boltzmann’s W and Shannon’s probability distribution both count indistinguishable possibilities and take the logarithm of the result – the same operation, applied once to physical microstates, once to message symbols, regardless of whether a further physical connection exists between the two. Whoever reads a physical identity into this mere sameness of name already confuses a mathematical correspondence with a physical finding, before Landauer has even shown that a coupling exists (G8). In 1961, Landauer shows that erasure costs energy – not an error, but the confirmation of the event-part, F5 (G3). In 1990, Wheeler goes a step further: reality itself, he claims, consists of information, “It from Bit” (G4) – the same error as G1/G2, only given a name and a date. In 2002/2011, Floridi develops informational structural realism: the world is then the totality of informational objects that interact dynamically, and information counts as the structure of reality itself, not merely as its description (G5). This is the ontological charging that this book does not endorse (F8); it adopts his diagnostic distinctions (treated in more detail in Chapter 6). Not everyone takes this step: as early as 1972, Bateson describes information only as that which makes a difference – closer to F5 than to F8 (G6). This does not refute G4/G5, but it shows that the error is not inescapable. Finding: the error is a good 75 years old and has since been repeated, not refuted (G7) – explaining it has not sufficed to prevent it.
{p:kap-031.07} This reaches a limit at which it becomes apparent how deep the confusion reaches once one does not stop at the entropy figure but thinks it through to its most radical consequence: the claim that all of actuality ultimately consists of information itself. Exactly this claim – and what shows itself when one takes it seriously and thinks it through consistently to the end – is the subject of the next section.
## “It from Bit” or “Bit from It”? {#kap-032-it-from-bit-or-bit-from-it}
> [ANNOTATION chapter=kap-032-it-from-bit-or-bit-from-it level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-031-the-category-error-of-shannon-informationism next=kap-033-counter-test-of-a-world-made-of-information words=205 edition=F4]
{p:kap-032.01} The previous section has shown where Shannon informationism goes categorially wrong: a model quantity is declared a world quantity. Wheeler’s formula “It from Bit” is the most radical, most consistent version of exactly this error – no longer the confusion of a single figure with a property of the world, but the elevation of the bit itself to the ontological basic building block of actuality. Taken literally, Wheeler claims: not matter, not fields, but information is the foundation – every physical “is” ultimately springs from a “bit”.
{p:kap-032.02} This book’s counter-position can be put with the same brevity: **Bit from It.** It is not actuality that springs from information, but the bit that springs from a measurement performed on actuality – the creative act of separation that this book has already described in detail. Information is not what the world is made of, but what arises when an observer approaches the world with a threshold.
{p:kap-032.03} Two premises thus stand irreconcilably opposed, and neither can be decided by mere plausibility. The only reliable test is to take both seriously and see what follows from them – and where they break against the actuality that this book has already examined. This is exactly what the following counter-test does.
## Counter-Test of a World Made of Information {#kap-033-counter-test-of-a-world-made-of-information}
> [ANNOTATION chapter=kap-033-counter-test-of-a-world-made-of-information level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-032-it-from-bit-or-bit-from-it next=kap-034-the-compensation-principle words=1511 edition=F4]
{p:kap-033.01} The premise, taken seriously. If the world were actually built out of information, it would have to be discrete – a bit is 0 or 1, nothing in between. Any fuzziness we observe would then be either a measurement error or a category error on our part, never a property of the world itself. This premise would find its strongest support where physics itself supplies discrete values, not only our measurement: an electron, bound in an atom, can occupy only certain, sharply separated energy levels, never a value in between. Exactly here, one could argue, discreteness shows itself not as our cut, but as something actuality itself dictates – the strongest available case for a bit that is not merely imposed but found. Shannon’s entropy would then no longer be a channel property but a basic physical constant, as fundamental as mass or charge. And Landauer’s bound would not be a model limit but a discovery: proof that information is real enough to generate thermodynamics, rather than, conversely, being a process that can merely be described information-theoretically. Where this premise breaks. However consistent this sounds – at five points it breaks against exactly the observations that this book has already examined:
{p:kap-033.02 t:list} - At the **Sorites test**, this shows itself: if boundaries were anchored in information itself, there would have to be a point at which the transition – say, from “mountain” to “valley” – occurs abruptly. But who determines where this jump lies? An observer who encodes it? Then the boundary is once again observer-dependent, and the premise has no answer to this as long as it excludes observers. If it builds the observer into the premise (see the strengthenings in Chapter 6), the debt shifts to the question of what holds this observer. No observer? Then the boundary exists as information without anyone reading it – an ontological information realism that explains nothing, but merely shifts the problem.
{p:kap-033.03 t:list} - **At standing waves**, the same break shows itself at its seemingly strongest case – the bound energy levels themselves (F3b). A vibrating string, fixed at both ends, or an electron in a potential well – the same mathematics: the displacement itself is fully continuous, taking any value at any time. But only integer multiples of half a wavelength fit between the two fixed ends – one, two, three antinodes, never one and a half. The discreteness of the quantum number is a counting of nodes in a throughout continuous medium, not a bit in the substrate itself. It arises from continuum plus boundary condition, not from continuum plus bit – and even the boundary condition (exactly where the bound system begins and ends) is again an imposed cut, not a found boundary. The seemingly strongest case for a found bit thus turns out to be the same case as the voltage threshold at F2/F3, only hidden one level deeper: the bit is an approximation to actuality, not actuality itself.
{p:kap-033.04 t:list} - At **Landauer**, the same break shows itself from the other side: the premise reads the physical bound as a discovery, not as the confirmation of a model. But exactly this confusion has already finds no support in the Carnot parallel – real, measurable effects do not, by themselves, ground a substance ontology. That is an analogy, not a refutation.
{p:kap-033.05 t:list} - At **decoherence**, the premise becomes a genuine problem: if the world “computes”, it needs a computer. Three terms must be kept apart here (F3c): *measurement* is an action, *decoherence* a physical process that suppresses interference, and *collapse* an additional assumption or a model. Whether an observer enters at this point depends on the interpretation (table below). Where collapse occurs upon measurement, the observer is back in play. Objective collapse models (GRW, CSL, Diósi–Penrose) propose an observer-independent mechanism that is testable but so far not experimentally confirmed. In interpretations without collapse the question arises differently. For the premise a debt remains in any case: it must explain, without a counting observer, how a quantum state becomes a classical bit.
{p:kap-033.06 t:list} - At **Shannon**, finally, the self-reference of the premise shows itself. In the tenable version (G1a), Shannon entropy is a property of a distribution over a space of possibilities, and what that space is, a model sets. From this one can sharpen: uncertainty presupposes several possibilities, several possibilities presuppose a counting model, a model presupposes an observer who holds it; information without an observer would then be, mathematically speaking, a state vector without a state space. That is a *sharpening*, not a compulsion: whoever reads probabilities as objective properties of an ensemble or process needs no observer, and this volume claims only the weaker version. The mathematics works in both readings; the ontology is open.
{p:kap-033.07} **Decoherence and collapse in running text.** Measurement, decoherence, and collapse are often mentioned in one breath but are different. Decoherence describes how the coupling of a quantum system to its environment makes interference practically invisible; it is a physical process and follows from the theory. By itself it does not explain why only one measurement result is observed. For that, every reading needs an additional stipulation: a collapse, a definition of branching, a trajectory, or reference to an observer. Objective collapse models such as those of Diósi and Penrose move this stipulation into a physical mechanism that is testable in principle. For this book the common finding from the table suffices: in no reading does the transition to the classical bit come without an additional stipulation.
{p:kap-033.08} **Measurement, decoherence, collapse in the interpretations (F3c).** The following overview asks, for each interpretation, what a measurement is there and what that means for the cut. It is an orientation, not a complete account; for literature see References.
{p:kap-033.09} L0.38@L0.40@
{p:kap-033.10} Interpretation
{p:kap-033.11} &
{p:kap-033.12} What is a measurement here?
{p:kap-033.13} &
{p:kap-033.14} What does that mean for the cut?
{p:kap-033.15 t:thead} Copenhagen (common readings) | Interaction with a classically described measuring device; the state changes. | The separation between quantum system and measuring device is set; its position is movable.
{p:kap-033.16 t:table} Everett (no collapse) | Entanglement with environment and observer; decoherence separates branches. | The division into branches depends on the chosen description; the cut lies in the definition of branches.
{p:kap-033.17 t:table} Bohm (no collapse) | Interaction without special status; particles keep a trajectory. | The effective collapse is a description; the cut lies in the choice of subsystem.
{p:kap-033.18 t:table} Objective collapse models (GRW, CSL, Diósi–Penrose) | A physical collapse that sets in for sufficiently large systems. | The threshold lies in model parameters and is in principle experimentally testable, so far not confirmed.
{p:kap-033.19} For the counter-test the common finding suffices: in none of these readings is the transition to a classical bit described without an additional stipulation, be it an observer, a threshold, a model parameter, or a branch definition. Whether this is a counter-case to the premise “information is fundamental” is decided not by this book but by the question of interpretation.
{p:kap-033.20} **The burden-of-proof comparison.** None of these five breaks is a logical contradiction that would definitively refute “It from Bit”. It is a comparison of who carries the greater burden of proof. The position “Bit from It” only has to explain why we set a cut at all – it does not have to explain why the world exists; acting suffices as a starting point. The counter-position, by contrast, must explain how bits exist without a reader, how thresholds are anchored in the world without someone to set them, how uncertainty makes any sense at all without a counting model. That is a greater burden, and it is not carried at any of the five examined points. The own position, however, also carries a burden: it must explain why some cuts reach further than others. The answer of this book lies in the criteria of load-bearing capacity (W1, W3): cuts are tested against the resistance that reality offers them (WF2). That this resistance sorts out some cuts and not others is a finding, not a derivation (W3a).
{p:kap-033.21} This is at the same time the only honest acknowledgment this premise deserves: it is more elegant – mathematically more closed, ontologically more parsimonious, a single basic element instead of several separation layers. But elegance is a property of the model, not a property of the world – Sabine Hossenfelder holds the same skepticism toward beauty as a selection criterion for foundational physics (*Lost in Math*, see References) – and even as a parsimony argument it does not hold up: a single distinction, actuality against model, already suffices to keep describing and acting apart (W6); the counter-position needs no additional basic element for this, it only has to explain why a cut is made at all. Moreover, this distinction can be followed and checked independently by every reader, without having to reinvent the book (W8) – the counter-position accomplishes this too, without extra effort. This is the decisive difference between “it fits smoothly” and “it is admissible” – and exactly this confusion, in the end, places the counter-test back into the same category it was trying to avoid: information is posited as real because it fits well, not because it withstands examination.
## The Compensation Principle {#kap-034-the-compensation-principle}
> [ANNOTATION chapter=kap-034-the-compensation-principle level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-033-counter-test-of-a-world-made-of-information next=kap-035-information-as-a-cognitive-achievement words=701 edition=F4]
{p:kap-034.01} The previous section ended with a warning: a picture that fits together smoothly is not, for that reason, already admissible. This warning can be examined on a case that at first has nothing to do with information. In the 20th century, four researchers, independently of one another and in four different disciplines, run into the same kind of wall: a boundary that cannot be shifted by better method, more care, or more computing power, because it is not a boundary of the state of knowledge, but a boundary of structure itself.
{p:kap-034.02} In 1931, Kurt Gödel proves that every sufficiently expressive, recursively axiomatizable formal system must remain either incomplete or inconsistent – one of the two, never neither. In 1927, Werner Heisenberg shows that the position and momentum of a particle cannot both be determined with arbitrary precision at the same time; in the sense of the understanding already introduced in Chapter 1, this is not a statement about a fuzzy world, but about the geometry of every possible measurement performed on it. In 1948, Claude Shannon shows that every transmission channel has a capacity above which error-free transmission becomes impossible, however cleverly one encodes. In 1956, John von Neumann shows that an absolutely reliable system can never be built from any number of unreliable components – only one whose error rate becomes arbitrarily small, but never zero. Four results, four technical languages, no shared conference – and yet the same result: none of the four shows exactly where the boundary runs in order to then shift it. Each shows that it cannot be shifted.
{p:kap-034.03} The real finding lies not in the four results themselves, but in what subsequently happens with them – and this becomes visible as soon as one lays them side by side, rather than leaving each in its own discipline: technology never solves the boundary problem that science discovers – it builds ongoing compensation. Shannon himself already suggests this in the very paper that draws the boundary: an error-correcting code does not shift the capacity limit, it keeps transmission reliably running below this limit, by continuously generating redundancy and resolving it again – not once, but anew for every single data packet.
{p:kap-034.04} Von Neumann’s own answer to his theorem proceeds according to the same pattern: a component is not made reliable, it is executed multiple times and the majority decides – the individual error remains possible, but is continuously neutralized before it propagates. Exactly the same principle carries the quantum error correction of today’s quantum computers: Heisenberg’s limit is not lifted, but a single, fault-prone qubit is distributed across several physical qubits, and the resulting error is continuously computed out. And Gödel’s limit, translated via Turing into the halting problem – no procedure can decide in general, for every program, whether it ever terminates – is not solved in software engineering, but newly circumvented, case by case, through timeouts, sandboxes, and test runs, without this ever delivering the impossible general proof.
{p:kap-034.05} For this book, this is not an excursion into the history of technology, but the same finding that Chapter 1 introduced with the I-P-O grid, only on its technical rather than its philosophical front: the four boundaries – decidable/undecidable, simultaneously measurable/not measurable, error-free transmissible/no longer transmissible, reliable/unreliable – are inadmissible in exactly the sense Chapter 1 introduced: they cannot be resolved without one side collapsing into the other. They are necessary nonetheless, because without them no error-correcting code, no quantum computer, and no runnable software would exist. Thus what the already-completed appendix “Seven Cases of P/O Confusion” presupposes when it refers to this chapter holds here literally: the boundary is managed, without ever being closed.
{p:kap-034.06} That these four cases belong together is, in itself, not a new discovery – each of the four researchers read their own result in exactly this sense. What is new is only the juxtaposition that shows them, for the first time, as a single, recurring structure, rather than as four separate chapters of the history of science. What follows from this structure for the question this chapter has left open so far – what information is, if it is neither substance nor mere model quantity – is shown by the following section.
## Information as a Cognitive Achievement {#kap-035-information-as-a-cognitive-achievement}
> [ANNOTATION chapter=kap-035-information-as-a-cognitive-achievement level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-034-the-compensation-principle next=kap-036-why-categories-arise words=609 edition=F4]
{p:kap-035.01} The previous section ends with an open question: if information is not a basic building block of the world, but arises only through measurement – what is it, then? The answer lies in the turn that the meaning cut from the previous chapter has already prefigured: a datum becomes information not by being stored, but by bringing something about within a framework of interpretation – by making a difference for a system that holds this datum.
{p:kap-035.02} Information is thus not a property that belongs to a datum of its own accord, but an **achievement** that only ever arises through the interplay of a datum and a cognitive system. “Cognitive” is understood broadly here: what is meant is any system that has a state of several possibilities and changes this state through an incoming datum – a brain, but equally a statistical estimation procedure that continually updates its probability distribution over possible states. What is decisive is not the substrate, but the structure: several possibilities beforehand, fewer afterward.
{p:kap-035.03} This is the only admissible reading of Shannon’s entropy – because it is correctly located – which the section before last has already distinguished from faulty use: being **entropy-reducing** is not a property a message would possess in itself, but a relation between a message and the state space of a recipient. The same datum can be highly informative for one system – because it drastically narrows that system’s space of possibilities – and remain completely meaningless for another system that has no suitable framework of interpretation for it. A Bayesian estimator that updates its distribution over possible states from a new sensor measurement performs exactly this reduction: here, information is literally the difference between the uncertainty before and after the measurement, not a substance contained in the signal.
{p:kap-035.04} This allows the entire chain of this chapter to be brought together at one point. An effect becomes a measurement through an imposed threshold. A measurement becomes a datum through stabilization, naming, storage. A datum becomes information not through a further physical operation, but through the existence of a system for which this datum shrinks the space of the possible. Every stage adds a construction – but only this last stage adds a **recipient** for whom the previous constructions mean anything at all. Without it, even the best-stored, best-named datum would remain meaningless – not an error in the system, but the logical consequence of what information means here.
{p:kap-035.05} The constitution of information is thus fully described, but one consequence still remains to be stated: if information is always already a reduction – a selection from what actuality holds ready in the way of action – then a loss is bound up with every piece of information at the same time. What happens to this loss once many individual pieces of information are to become a coherent body of knowledge is the topic of the following chapter.
{p:kap-035.06} This relationship is not 1:1, but structurally the same as that between type and token, which the appendix shows using the database example: a piece of information is not bound to the one datum that originally triggered it, but a reusable description that can apply to many different data – a threshold such as “above 38 degrees” does not describe a single measured value, but every measured value that satisfies it. This is exactly what makes data comparable in the first place: two data cannot be held directly against each other, but only via a shared piece of information that applies to both or does not. Comparability is thus not itself a property of the data, but an effect of the information that lies over them.
## Why Categories Arise {#kap-036-why-categories-arise}
> [ANNOTATION chapter=kap-036-why-categories-arise level=2 parent=kap-029-inadmissible-but-necessary-information prev=kap-035-information-as-a-cognitive-achievement next=kap-037-inadmissible-but-necessary-knowledge words=227 edition=F4]
{p:kap-036.01} Where does information end and where does knowledge begin? Information is the reduction of uncertainty for a system. It is pointwise: a datum that makes a difference within a framework of interpretation. Knowledge, by contrast, arises when many such pointwise reductions are linked into a coherent network – when individual “differences that make a difference” become a structure that enables new inferences, predictions, and actions that none of the individual pieces of information could supply on its own.
{p:kap-036.02} Why do systems form such networks at all, rather than making do with loose pieces of information? The answer lies in the same economy that Chapter 6 shows in detail with Hoffman’s interface theory: categories do not serve truth, but the capacity to act under limited means. What holds there for perception as a whole holds here at its own, specific site – the networking of information into knowledge.
{p:kap-036.03} Exactly here, what already happened in the emergence of individual data and pieces of information repeats itself at a higher level: every new node in the network is, again, a cut. Every link is a further construction. Knowledge is therefore not the overcoming of inadmissibility, but its systematic continuation and stabilization – from pointwise reduction to a networked, action-enabling fiction, not a qualitative leap toward truth.
{p:kap-036.04} The price remains the same: inadmissibility. So does the gain: the capacity to act.
# Inadmissible but Necessary Knowledge {#kap-037-inadmissible-but-necessary-knowledge}
> [ANNOTATION chapter=kap-037-inadmissible-but-necessary-knowledge level=1 parent=- prev=kap-036-why-categories-arise next=kap-038-thinking-tools-or-coherence-versus-correspondence words=192 edition=F4]
{p:kap-037.01} Chapter 3 closes with an observation that at first sounds like a mere technical side remark, but sets the entire direction of this chapter: every piece of information is already a reduction – a selection from what actuality holds ready in the way of action – and a loss is necessarily bound up with every reduction. Knowledge does not arise from this loss eventually being repaired, but from many individually lossy pieces of information being networked into something coherent, from which inferences can be drawn that none of the individual pieces of information would have yielded on its own.
{p:kap-037.02} This networking is the actual subject of this chapter, and it immediately raises a question that could still be deferred with data and information: if knowledge is no longer a single cut, but a web of many cuts, what can still show that this web is not merely internally consistent, but actually accurate? It is exactly at this point that this book’s argument meets the oldest and most consequential question of epistemology – and the institutions that have long since answered this question practically in everyday life, without ever openly stating the answer.
## Thinking Tools, or Coherence versus Correspondence {#kap-038-thinking-tools-or-coherence-versus-correspondence}
> [ANNOTATION chapter=kap-038-thinking-tools-or-coherence-versus-correspondence level=2 parent=kap-037-inadmissible-but-necessary-knowledge prev=kap-037-inadmissible-but-necessary-knowledge next=kap-039-institutionalized-illusions words=1616 edition=F4]
{p:kap-038.01} The previous section has shown how a loss arises from information: every reduction of uncertainty leaves behind, at the same time, something that did not enter into the reduction. Knowledge is the attempt to make something coherent out of many individually lossy pieces of information. This immediately raises anew the oldest question of epistemology: how does one recognize that such a coherent whole is true? Two classical answers have stood opposed to each other for centuries:
{p:kap-038.02 t:list} - **Correspondence theory** says: a statement is true if it agrees with actuality – if it depicts the world as the world actually is.
{p:kap-038.03 t:list} - **Coherence theory** says: a statement is true if it fits, without contradiction, into an existing system of statements that mutually support one another.
{p:kap-038.04} In everyday life, we usually use the first without questioning it – “that’s right” feels like it means “that corresponds to what is really the case”. Exactly this unquestioned use does not withstand the scrutiny this book has carried out so far.
{p:kap-038.05} Correspondence theory presupposes that a comparison between statement and actuality is possible at all – that one can, so to speak, look past the statement at unmediated actuality itself and lay both side by side. But this book has ruled out exactly this unmediated access from its very first chapter. Every measurement is already a cut. Every datum is already stabilized, named, stored. Every piece of information is already a reduction for a particular system. There is no point in this chain at which “naked” actuality would still be graspable, in order to compare it with a statement. The comparison that correspondence theory demands would presuppose an access that, according to everything said so far, does not exist – how closely this boundary is tied to the question of the thing-in-itself is shown by the later chapter on the limit of cognition.
{p:kap-038.06} In practice, then, what remains is only what coherence theory describes: we check a statement not against unmediated actuality, but against other statements, other measurements, other pieces of information that we already consider reliable. On this reading, knowledge is not a depiction, but a network – the perception of connections between many individual pieces of information, not the possession of one further, especially reliable fact. Knowledge is structural, not substantial: it does not consist of facts one accumulates, but of relations one recognizes between pieces of information.
{p:kap-038.07} This may at first sound like a devaluation: if knowledge is only coherence, could a system that is internally free of contradiction but entirely invented not also pass as “knowledge”? This concern is justified, but it does not hit coherence theory any harder than it has already hit correspondence theory. As shown, correspondence-theoretically checked knowledge, too, could never really be checked against unmediated actuality – it was always already checked against further measurements, further data, and thus ultimately against further pieces of information. The only difference is that correspondence theory conceals this circumstance, while coherence theory discloses it. The real protection against arbitrary, internally consistent inventions lies not in an imaginary access to naked actuality, but in how many independent sources of information support a system of knowledge and how often it has proven itself in practice before being refuted. If a model works without contradiction for a long time, it is often concluded that it is “proven correct” – in fact, at best M4 holds: not yet refuted (P3). Proving oneself is not truth; stability is confused with correctness. The better a cut holds up and the more people share it, the more readily it is taken for reality; success itself is the source of this confusion.
{p:kap-038.08} What “proving itself in practice” concretely means here is not some additional, unexplained instance, but the same one this book already knows (WF2): the resistance that actuality sets against a cut when it does not hold up – the same structure that Chapter 3 captured as an event with Landauer’s principle. Coherence without any contact with this resistance would in fact be indistinguishable from mere invention; what distinguishes it is exactly this ongoing, physically and practically real point of friction at which viable systems part ways from unviable ones. The concept of knowledge has thus arrived at the same point as data and information before it.
{p:kap-038.09} A brief clarification in advance: in this book, “**truth**” is not equated with either of the two theories discussed below, but understood as the target concept to which both lay claim – the claim that a statement is true exactly when it corresponds to actuality (correspondence), or is embedded without contradiction in an existing system of statements (coherence). This book does not decide which of the two determinations supplies the more accurate answer to the question “what is truth?”; it merely shows that neither is practically feasible once one takes seriously the claim it itself raises – and therefore, in what follows, replaces the test question “is it true?” with the more workable question “does it carry weight in practice?”, without thereby claiming that the first question has already been answered.
{p:kap-038.10 t:list} - **inadmissible**, because the comparison with unmediated actuality that we usually imagine under “truth” cannot, in principle, be carried out
{p:kap-038.11 t:list} - **necessary**, because we must nonetheless act, communicate, and decide as though this comparison existed
{p:kap-038.12} This juxtaposition need not be read as a final decision between two competing definitions of truth. It can also be understood differently: correspondence and coherence as thinking tools that one uses when needed and sets aside when they do not fit – just as one picks up a hammer when a nail needs driving in, and a screwdriver when a screw is due. This reinterpretation shifts the question from “what is truth?” to “which test procedure do I need right now?” – a move that is pragmatist at its core (Peirce, Dewey), but with the advantage that it does not itself turn into a third theory of truth, but introduces a meta-level: tools need not be exclusive. Correspondence as a thinking tool applies where a statement depends on something external, checkable – measurement data, facts, empirical states of affairs. Coherence as a thinking tool applies where the issue is freedom from contradiction within a system – for instance, whether a new assumption fits the rest of the theory, or whether an argument is internally consistent. One need not fuse the two or play them off against each other – one takes whatever fits the task, just as in craftwork one does not fundamentally advocate “for the hammer” or “for the screwdriver”.
{p:kap-038.13} This thinking-tool logic, however, is not exhausted by the two test procedures themselves. The models that are checked with them – Newtonian mechanics, a particular economic model, an entire worldview – are, in exactly the same sense, thinking tools: internally coherent systems that one picks up when they suit a task, and sets aside when another task demands a different resolving power. Newton remains usable for bridge-building even though Einstein is “richer”; neither model needs to depict “the” actuality in order to be useful. But this also means there are no two separate levels – here the test procedures C&C, there the tested object models – but only a single chain of differently abstract models. Correspondence and coherence themselves are nothing other than the most abstract models in this chain: statements about how testing works at all. They, too, claim no privileged access to actuality that they could deny to other models – they are subject to the same criterion as every object model: internally coherent, and viable at actuality’s point of friction (WF2). C&C are thus themselves “merely” models – the most abstract, but not the foundation on which all others first stand.
{p:kap-038.14} Where the thinking-tool analogy reaches its limit, this should be supplied, not concealed. First, tools are neutral toward the task, but theories of truth are not entirely: a hammer does not claim to explain what a nail is, yet correspondence and coherence theory implicitly make metaphysical claims about what truth is, not only about how one tests for it; whoever defuses them into pure test procedures loses this ontological claim – a deliberate price that should be named, or else the analogy works like a conjuring trick. Second, the question arises of who decides which tool fits: with real tools, the task is usually clear; with questions of truth, it is often precisely disputed whether a question is “empirical” or “systemic” in nature, so that the choice of thinking tool itself is frequently the actual point of contention – the analogy shifts the problem instead of solving it, unless an additional assignment criterion is supplied. Third, there is the danger of arbitrary eclecticism: “I take whatever suits me right now” can become an immunization strategy if one switches to coherence as soon as correspondence becomes inconvenient, and vice versa, or if one drops a model as soon as it delivers inconvenient results; a remedy is provided by a rule of thumb according to which every switch – between test procedures as between object models – must hinge on the same point of friction (WF2), not on mere convenience: correspondence takes precedence where empirical testing is possible, coherence is subsidiary for domains where that is not possible, and a change of model is justified only where the old model actually fails against the resistance of actuality, not where it merely becomes inconvenient.
{p:kap-038.15} This gap between what we believe we are doing about knowledge – checking agreement with actuality – and what we are actually doing – matching one model against another, itself likewise merely model-like, test procedure – is not an individual oversight. It is, as the next section shows, firmly built into our most important institutions.
## Institutionalized Illusions {#kap-039-institutionalized-illusions}
> [ANNOTATION chapter=kap-039-institutionalized-illusions level=2 parent=kap-037-inadmissible-but-necessary-knowledge prev=kap-038-thinking-tools-or-coherence-versus-correspondence next=kap-040-the-economics-of-honest-knowledge-navigation words=709 edition=F4]
{p:kap-039.01} The previous section ends with an observation that at first sounds innocent: there is a gap between what we believe we are doing about knowledge (checking actuality directly) and what we are actually doing (checking coherence with other information). This gap is not an individual oversight on the part of particular persons. It is built so deeply into the central institutions that generate and administer our knowledge that it is barely visible from within:
{p:kap-039.02 t:list} - **Science**. Peer review is, technically considered, a coherence procedure: a submission is not held up against unmediated actuality, but checked against the existing body of recognized methods, citations, and results. If it agrees with this body without contradiction, it counts as “peer-reviewed” – a label that public perception immediately translates into correspondence: “scientifically proven” sounds like agreement with actuality, but is at first only a coherence judgment of a professional collective at a particular point in time.
{p:kap-039.03 t:list} - **Law**. A court proceeding checks witness statements, circumstantial evidence, and expert opinions for mutual freedom from contradiction – likewise a coherence procedure, not a direct access to what actually happened. The result is nonetheless called a “verdict in the name of the people” and not “the most coherent available reconstruction” – a linguistic choice that generates authority through the appearance of correspondence, not through honestly naming the actual procedure.
{p:kap-039.04 t:list} - **Knowledge management.** A third example is particularly instructive, because the same concealment repeats itself here in its own certification practice. Companies have their knowledge management certified according to recognized frameworks – for instance under ISO 30401 or as part of a “knowledge balance sheet” – and such an audit, technically considered, again checks only coherence: whether documented processes, roles, and filing systems agree without contradiction with the standard, not whether actionable knowledge is actually present in the company. The result is nonetheless called “certified knowledge management” – a formulation that translates conformity with a framework into a statement about really existing competence, exactly as “peer-reviewed” is translated into correspondence and “verdict” into a finding of fact. How fragile this appearance is becomes clear as soon as experienced staff leave the organization: the certification status remains unchanged, yet actual capability declines – because what is lost was never part of what was certified or stored in the underlying systems. What was stored was data and, at best, information; the knowledge itself lay in the relations a person had drawn between this information and their experience – and these relations are not exportable, not even by a certificate.
{p:kap-039.05} The common denominator of all three cases is the same: a coherence procedure is carried out, but sold with correspondence rhetoric. This is neither coincidence nor negligence, but functionally explicable – correspondence rhetoric generates authority, trust, and bindingness in a way that a test openly named as coherence could not generate. “That is true” persuades differently than “that is free of contradiction with everything we have so far considered reliable”. The illusion is thus not fraud, but infrastructure: it keeps institutions capable of acting precisely because it conceals its own methodological limit.
{p:kap-039.06} This concealment also explains a recurring social pattern: part of the resistance to new findings can be explained this way – they must prevail against the authority that the old correspondence rhetoric has built up. That is an interpretation, not a finding. Whoever questions an established paradigm questions not only a theory, but the tacit assurance that what has so far been sold as “proven” actually corresponded to actuality. This assurance is embedded not only in textbooks, but in careers, funding decisions, and institutions built upon it – in structures in which many participants profit from the existing order. A paradigm shift must therefore not only supply better arguments, but prevail against these structures. How such a shift proceeds in detail is shown by Chapter 7 using Kuhn’s concept of paradigms; here the observation suffices that the institutionalized illusion not only supports individual knowledge claims, but structurally explains why correcting it generates so much social resistance.
{p:kap-039.07} This raises an uncomfortable follow-up question that this chapter takes up next: if institutions structurally profit from this concealment – does honesty about one’s own limits pay off at all, then, or is the illusion the wiser strategy in the long run?
## The Economics of Honest Knowledge Navigation {#kap-040-the-economics-of-honest-knowledge-navigation}
> [ANNOTATION chapter=kap-040-the-economics-of-honest-knowledge-navigation level=2 parent=kap-037-inadmissible-but-necessary-knowledge prev=kap-039-institutionalized-illusions next=kap-041-knowledge-as-functional-fiction words=609 edition=F4]
{p:kap-040.01} The previous section left a question open: does honesty about one’s own limits pay off, or is concealment wiser? The answer is simple: every decision needs three correct inputs. If one is missing, the decision goes wrong. These three steps are here called knowledge navigation:
{p:kap-040.02 t:list} - **Is** – what is actually the case.
{p:kap-040.03 t:list} - **Ought** – what is to be achieved.
{p:kap-040.04 t:list} - **Routing** – which path leads from here to there.
{p:kap-040.05} If one of the three steps is wrong, the entire decision is wrong, even if the other two are correct. This is exactly where the clarification from the previous section applies: it shows that concealment can affect any of the three steps:
{p:kap-040.06} A falsified Is means: one takes something to be a fact that is merely free of contradiction. Example: “scientifically proven”.
{p:kap-040.07} A falsified Ought means: one takes a goal to be objectively correct that only holds within a particular system of rules. Example: a law, proclaimed “in the name of the people”, even though it is only one of several possible value decisions.
{p:kap-040.08} A falsified Routing means: one takes a method to be the only correct one, when it merely agrees with a standard. Example: an ISO 30401 certification that sells conformity with a framework as the one correct path.
{p:kap-040.09} This does not only concern individual people making private decisions. It above all concerns the knowledge that institutions provide for everyone. Knowledge management standards, for instance, supply part of the Routing – how one gets institutionally from here to there. If such an institution conceals its own limit, everyone who relies on it inherits the error – without being able to recognize it.
{p:kap-040.10} This makes this justification different from the original one. Akerlof, Zahavi, Spence, and Axelrod show: honesty pays off when one meets repeatedly. That is true, but it holds only for the individual case between two people. It does not explain why one-time, institutional stipulations, too – a law, a certificate, a scientific result – must be honest. The old objection, that a one-time deception pays off for the deceiver, therefore does not touch the new justification: here, it is not a matter of betting on repetition, but of the fact that a decision simply does not work without a correct Is, Ought, and Routing. Three brief examples show how strongly a single wrong step acts:
{p:kap-040.11 t:list} - A **false Is**, as Akerlof’s used-car market shows, destroys trust in an entire market.
{p:kap-040.12 t:list} - A **false Ought** shows itself in medical threshold values that count as objective even though they are only professional consensus and shift with every revision.
{p:kap-040.13 t:list} - A **false Routing** is supplied by the ISO 30401 certification just mentioned.
{p:kap-040.14 t:thead} Current examples confirm this pattern. Digital platforms with mutual rating systems between recurring market participants – say, between landlord | guest, or between buyer | seller – continue to function through repeated interaction – that is the old, narrower case. A language model that openly names its own errors instead of hiding them, by contrast, keeps its Is correct and spares everyone who builds on it later corrections – that is the new, general case. Legally mandated sustainability and compliance disclosures likewise belong more to the special case of forced, costly signaling in Spence’s sense than to the general justification.
{p:kap-040.15} This can be tested using the Cut/Act log from the appendix: an “Act” entry marks an Is, Ought, or Routing stipulation that later turns out to be wrong. Whoever discloses their limits should, over time, need fewer such corrections than whoever conceals them – a prediction that could be tested with the Cut/Act log described in the appendix and has not yet been tested (FA12).
## Knowledge as Functional Fiction {#kap-041-knowledge-as-functional-fiction}
> [ANNOTATION chapter=kap-041-knowledge-as-functional-fiction level=2 parent=kap-037-inadmissible-but-necessary-knowledge prev=kap-040-the-economics-of-honest-knowledge-navigation next=kap-042-ai-mirroring words=1125 edition=F4]
{p:kap-041.01} The previous section has shown that institutions systematically sell their coherence procedures as correspondence procedures – for functional reasons, not out of malice. This could give the impression that this is a distortion that could be fixed simply by speaking more honestly: “coherently checked” instead of “true”. This section shows why that is not enough – why even a fully enlightened bearer of knowledge, aware of their own method, cannot help but treat their knowledge as if it corresponded.
{p:kap-041.02 t:list} - The philosopher Hans **Vaihinger** already coined a term for this structure in the early 20th century: the functional fiction. What is meant is an assumption that one knows, on closer examination, does not literally hold, but which one nonetheless uses because it delivers usable results – not despite, but because of its as-if character.
{p:kap-041.03 t:list} - The early **atomic model**, which has electrons orbit a nucleus like planets, is literally false and has nonetheless remained a functioning tool across generations.
{p:kap-041.04 t:list} - The “rational actor” of **economics** exists in no real human being and nonetheless delivers usable predictions for markets.
{p:kap-041.05} This economy shows itself even more clearly when one lays comparable fictions side by side. A house is planned in Cartesian coordinates, even though far more universal and, in some respects, more precise coordinate systems exist – not despite, but precisely because of their simplicity, because a rectangular grid fully suffices for the purpose. The same trade-off carries the choice of Earth model: for a world map, a sphere suffices; for GPS navigation, the somewhat more precise ellipsoid is needed; for precision measurement of gravity, only the still more elaborate geoid will do – each stage more expensive in computational effort and storage requirement, each stage chosen only where the additional precision is actually worth the extra effort. None of these stages is “more false” than the next more complex one; each is the more functional one for its purpose. Functional fictions are therefore not simply simplifications of an unreachable original, but the result of an ongoing trade-off between desired precision and modeling effort – the same trade-off that lossy compression procedures perform technically when they decide how much detail an image or signal still needs in order to fulfill its purpose. It is not the most complex model that is the most functional, but the one whose complexity fits the purpose.
{p:kap-041.06} Overfitting makes this trade-off technically tangible. A model that depicts its training data so exactly that it reproduces individual examples by rote has not learned, but merely stored – it maximizes agreement with what it has seen and, precisely through this, loses the ability to deal with anything new, unseen. A model that instead chooses a fitting degree of complexity – enough to capture the relevant patterns, but not so much that it also learns every bit of noise in the training data – generalizes better, even though it remains less precise with respect to the training material. The same logic holds outside technology: whoever remembers every detail of an experience individually, without generalizing it, can derive nothing from it for new situations. Only the reduction to a manageable pattern – the functional fiction that this one experience stands in for many similar ones – makes the knowledge usable. Overfitting is thus not a mere training weakness, but the technical flip side of what this book calls into question about the ideal of maximal precision: a system that adheres too exactly to what was actually observed buys this precision at the price of transferability.
{p:kap-041.07} The fiction is not used because one takes it to be true, but because the behavior that follows from it works. Knowledge, as developed in this book so far, belongs to the same category – only that it rarely feels this way. A coherent system of information, however well tested and however often it has proven itself, remains, after the previous section, without the impossible correspondence check. Nonetheless, we do not act as though we had “the currently most coherent available reconstruction”. We act as though we knew how things are. This difference is not a carelessness that could be fixed with more diligence – it is functionally necessary. A system that would slow down every action with the explicit proviso “only coherently, not correspondence-checked” would not be more careful, but incapable of acting. Decisions – building a bridge, making a diagnosis, passing a verdict – demand a closure that pure coherence bookkeeping does not supply. The as-if mode is the mechanism that produces this closure, without delivering the impossible proof it suggests. This allows the thesis of this section to be stated precisely, and – as demanded in this volume’s own working notes – also made testable, not merely asserted:
{p:kap-041.08 t:list} - Thesis **WF1**: knowledge is a functional fiction – a coherent system that, out of practical necessity, is treated as if it corresponded, even though the correspondence check itself cannot be carried out.
{p:kap-041.09 t:list} - **Falsification criterion**: the thesis would be refuted if a system (human or artificial) could be shown that remains durably capable of acting while consistently marking its beliefs only as “provisionally coherent”, never as “true” – without any loss of efficiency or speed compared with an as-if system.
{p:kap-041.10 t:list} - **Problem binding**: Chapter 4 (Knowledge), with a link back to Chapter 1 (correspondence as an inadmissible comparison).
{p:kap-041.11 t:list} - **Assumptions**: the capacity to act requires a closure of uncertainty; such a closure is, in practice, indistinguishable from a claim of truth, even though it is logically distinguishable.
{p:kap-041.12} This formulation makes visible why the next step in this chapter is particularly apt right now. A system that is not forced into the as-if mode by evolutionary or social necessity, but that was trained purely on coherence checking, without ever having “felt” a claim to truth, would have to display this structure with particular clarity – without the psychological disguise that renders it invisible in us. This is exactly what the look at large language models supplies in the following section.
{p:kap-041.13} **Counter-position and delimitation: holism.** Quine describes knowledge as a web of beliefs: a statement does not face experience alone, but only together with the web in which it stands. Pragmatism concludes from this: what is tested is whether the web carries, not whether a single statement is proven. This book shares the direction and adds two reservations. First, “function instead of truth” does not replace the question but shifts it: “Does it work?” presupposes a “for what?”, in the contract the field purpose. Second, a web measured only by its coherence loses the resistance of actuality (W4, WF2). Coherence is necessary, not sufficient. A statement such as “philosophy is a thinking error” is not made by this book. It holds only: a single proof often carries its presuppositions along tacitly.
## AI Mirroring {#kap-042-ai-mirroring}
> [ANNOTATION chapter=kap-042-ai-mirroring level=2 parent=kap-037-inadmissible-but-necessary-knowledge prev=kap-041-knowledge-as-functional-fiction next=kap-043-the-research-program words=639 edition=F4]
{p:kap-042.01} Language models are not an external example of application. They are a mirror. An LLM performs exactly the structure that this book describes through all its chapters: it takes already-discrete training information (tokens – themselves already stabilized, named units, not fields), sets countless further cuts on top of this (context window, attention mechanisms, probability distributions), condenses them into patterns, and stabilizes these into coherent sequences, which it outputs as finished output – without the boundary between processing (P) and real statement (O) ever becoming visible in the process.
{p:kap-042.02 t:list} - The model produces highly coherent texts without ever having to establish correspondence with actuality. It practices the **Institutionalized Illusion** at the highest level.
{p:kap-042.03 t:list} - It treats its own outputs as information, even though they are, for the most part, the result of statistical continuation – that is, pure processing within the model. It thereby repeats the classic **I-P-O error**: it skips marking the boundary between internal processing and external output.
{p:kap-042.04 t:list} - It generates the **appearance of knowledge** without ever naming its own cuts as such. Every hallucination is nothing other than an unmarked, inadmissible cut, presented as a found fact.
{p:kap-042.05} In this sense, LLMs are not defective truth-seekers, but **constructors of ignorance** – only without the strictly constructive component. They build plausible categories at high speed, without ever giving an account of the cuts they have made. This is exactly why they are, at the same time, so useful and so dangerous: they scale the natural tendency of human cognition (coherence before correspondence) up to the machine level.
{p:kap-042.06} What is fascinating is the self-similarity: the book describes how human institutions and cognition systematically conceal the boundary between model and actuality – and LLMs do exactly the same thing, only faster, more consistently, and without shame. They are, so far, the purest technical expression of what Chapter 4 calls the “Institutionalized Illusion”.
{p:kap-042.07} The decisive difference lies not in the technology, but in the attitude. A language model cannot disclose its own cuts. We can. This is exactly where the Traceability Checker comes in: it makes visible what the model would never do on its own – where an output is merely probable continuation, and where it can be traced back to verifiable external artifacts. AI mirroring thus means two things:
{p:kap-042.08 t:list} - It shows us, unsparingly, how deeply the mechanisms this book diagnoses are already built into our own practice of cognition.
{p:kap-042.09 t:list} - And it shows, at the same time, what the actual task for the future consists of – not the futile search for “true” AI systems, but the conscious, marked handling of inadmissible but necessary constructions.
{p:kap-042.10} Both insights together make clear that this problem cannot be solved by good will alone – neither for institutions, nor for individual persons, nor for the models that by now compete with them. What is needed is a research program that does not finally solve these problems – they are too structural for that, as the compensation principle in Chapter 3 has already shown – but makes them as manageable as possible: criteria that take the place of the unreachable correspondence check, and tools that keep one’s own cuts traceable instead of concealing them. In this mirror, the book itself is not a counter-design to AI. It is the attempt to methodically catch up with the mirroring.
{p:kap-042.11} Chapter 4 is thus complete: from the inadmissible choice between coherence and correspondence, through its institutional and individual concealment, through the functional fiction that arises from this within knowledge itself, to its unvarnished reflection in language models, and to the one point at which honesty about one’s own limit pays off not only morally but demonstrably economically. What follows once this honesty becomes the foundation of a methodical research program – rather than remaining merely a clever individual strategy – is the subject of the next chapter.
# The Research Program {#kap-043-the-research-program}
> [ANNOTATION chapter=kap-043-the-research-program level=1 parent=- prev=kap-042-ai-mirroring next=kap-044-the-methodical-liberation words=234 edition=F4]
{p:kap-043.01} The previous chapters have shown, using data, information, and knowledge, that none of these categories can be measured against actuality itself without presupposing a point of comparison that has so far proven inaccessible. That, by itself, is not yet a guide to action – it describes a boundary, but does not say what is to be done within this boundary. This chapter draws the practical consequence from four preceding diagnoses and turns it into a research program: a proposal for how science, practice, and the newest category-formers – language models – can be guided without falling back on a criterion that was never available in the first place.
{p:kap-043.02} The path there proceeds in four steps. First, it is shown that giving up correspondence is not a surrender but a methodical liberation, once viability takes its place. This substitute standard is then tested against two categories that are translated directly into action – the medical diagnosis and the legal norm – because it is with these that the cost of presenting an imposed category as a found one shows itself most clearly. The chapter then turns to the category formation that is least domesticated and most rapidly consequential: language models, which derive their categories not from measurements but from text about categories. At the end stands the open, still unanswered question of how these distinctions can be secured structurally, and not only through good will.
## The Methodical Liberation {#kap-044-the-methodical-liberation}
> [ANNOTATION chapter=kap-044-the-methodical-liberation level=2 parent=kap-043-the-research-program prev=kap-043-the-research-program next=kap-045-diagnoses-as-control-constructs words=563 edition=F4]
{p:kap-044.01} Chapter 4 develops an observation that at first sounds like merely a clever individual strategy: honesty about one’s own methodological limits pays off economically. Applied to science as a whole, this observation is more than a recommendation – it is a clarification, and a liberation from a burden that science has always tried to impose on itself since its inception.
{p:kap-044.02} The burden reads: science must show that its statements *correspond* to actuality. Each of the preceding chapters has shown why this claim cannot be redeemed – not out of negligence, but out of structural incapacity. Every measurement is a cut, every datum a stabilization, every piece of information a reduction for a recipient, every piece of knowledge a coherence structure in as-if mode. The correspondence check that science has tacitly promised for centuries was never, at any point, feasible. That is, taken literally, bad news. But good news follows from it, once one takes it seriously instead of repressing it. If correspondence falls away as a test criterion because it was never available, it must be replaced by something that actually is available. This is exactly what the viability criteria accomplish, which this book has already used in several places without so far naming them as an independent method. **A category is viable** when it
{p:kap-044.03 t:list} - functions in practice (**external check**, W1),
{p:kap-044.04 t:list} - remains true to its category (**internal check**, W4),
{p:kap-044.05 t:list} - enables concrete next steps (**process check**, W3),
{p:kap-044.06 t:list} - can check itself without evading its own scrutiny (**self-check**, W5),
{p:kap-044.07 t:list} - and can, in principle, be refuted by some case (**refutation check**, W7).
{p:kap-044.08} None of these criteria requires a comparison with unmediated actuality. Each of them can be checked against the coherence and track record of a theory – against exactly what, according to Chapter 4, was the only thing science had ever checked anyway, only under a false flag until now. This is the methodical liberation: not a renunciation of rigor, but the replacement of one unreachable criterion (correspondence) by several reachable ones (viability, usability, category fidelity, reflexivity, falsifiability). A theory that fails by these criteria fails no less hard than one that supposedly “does not correspond to the truth” – it merely fails against a standard that can actually be applied, rather than one that was always only asserted, never carried out.
{p:kap-044.09} This liberation has a price that must be honestly named: it takes from science the rhetorical force of the word “**true**”. A theory that is “viable, true to its category, and so far unrefuted” sounds more cautious than one that is “true” – and that is not a slip of language, but the actual point. The additional certainty that the word “true” suggests was, according to everything shown so far, never redeemed or redeemable anyway. It falls away here not because this book is more cautious than others – it falls away because it was never backed by anything from the start.
{p:kap-044.10} What this liberation means in practice shows itself most clearly where science is translated directly into action – for instance, when a diagnosis triggers a treatment, or a norm carries a verdict. It is exactly at these transitions that the next section begins. This force is no academic subtlety – it begins in school, long before it becomes a problem in science. How deeply it sits shows itself most clearly at the point where the book ends.
## Diagnoses as Control Constructs {#kap-045-diagnoses-as-control-constructs}
> [ANNOTATION chapter=kap-045-diagnoses-as-control-constructs level=2 parent=kap-043-the-research-program prev=kap-044-the-methodical-liberation next=kap-046-norms-as-stabilized-fiction words=953 edition=F4]
> [ANNOTATION gap: R5-ONT-01 Diagnosis as model decision: start as reasoned setting, end as smallest decidable unit. (ed. F7)]
> [ANNOTATION gap: R6-ONT-02 Model-decision wording sharpened. (ed. G0)]
{p:kap-045.01} The previous section explained the methodical liberation using a general example: viability criteria replace the unreachable correspondence check. What this concretely looks like in the everyday life of an applied discipline shows itself most clearly where a scientific category directly triggers an action. The clearest case for this is the medical diagnosis. As in the category-error examples in the appendix, it is worked through here in three steps: correct reading, category error, correct classification.
{p:kap-045.02 t:list} - **Correct reading.** Symptoms, measured values, laboratory findings are, like every effect in Chapter 2, at first present continuously: a blood pressure value, a concentration range, a score on a symptom scale. A diagnosis sets a threshold on this continuum – “above this value, hypertension applies”, “above this score, a depressive episode applies” – and couples this threshold to a concrete action: a medication is prescribed, a treatment plan begins, a billing code is triggered, an entitlement to benefits arises. This is exactly what makes it a **control construct**: it does not exist to name a state that would be present in actuality independently of it, but to set in motion a chain of actions that could not begin at all without an imposed threshold. This is structurally identical to the pattern formation from Chapter 2 – a classification procedure that draws a boundary on a continuous feature space, just as a clustering algorithm needs a similarity threshold to turn data points into groups. Here, too: if the threshold changes, the diagnosis rate changes, even though nothing has changed about the underlying patients – historically documented in several revisions of diagnostic manuals that shifted entire population shares into a new category overnight, without a single person having changed. What remains open is who bears the price of such shifts: labeling, entitlements, and the feedback on what is measured fall to others than those who benefit.
{p:kap-045.03 t:list} - **Category error.** The error arises as soon as the control construct turns into a discovered thing – as soon as “depression” is no longer understood as a designation for an imposed threshold on a symptom continuum, but as a thing a person “has”, the way they have a kidney. This ontologization is exactly the move this book has already diagnosed with Landauer and with Shannon, only repeated at the level of application: a real, indisputable event – the actual distress, the actual symptoms – is treated as real, but the category by which it is named is wrongly equipped with the same degree of reality.
{p:kap-045.04 t:list} - **Correct classification.** No devaluation of the diagnosis as “merely constructed” or even superfluous follows from this distinction – on the contrary. Like every cut in this book, it is inadmissible and necessary at the same time: inadmissible, because it does not depict a boundary found in actuality; necessary, because without it no coordinated treatment, no billing, no entitlement, no research on comparable cases would be possible. This is not yet a category error – that arises, as shown above, only where the constructedness of the threshold is concealed or forgotten. A deliberately imposed threshold, openly treated as revisable, remains inadmissible but does not become a category error. The difference between good and bad diagnostic practice does not lie in whether a threshold is set – that is unavoidable – but in whether it is openly acknowledged that this is a revisable threshold. Diagnostic manuals that are revised at regular intervals essentially do nothing other than what this book’s appendix demands for its own method: an ongoing record of which cuts have proven themselves in practice and which had to be revised. This includes the question of who bears the price of the setting: the cut serves the order’s capacity to act but can contradict the individual case.
{p:kap-045.05} This structure – threshold, coupled to action, disguised as discovery – is not limited to medicine. Where it occurs in a second major field, in which categories directly decide consequences for people, is shown by the next section. This structure – a threshold that triggers an action, not a finding that describes it – is the same one the closing chapter makes tangible using speech act theory: a diagnosis is closer to “I now pronounce you man and wife” than to “the sky is blue”.
{p:kap-045.06} The same pattern also resolves the classic qualia puzzle: do two people see the same blue? The question loses its sharpness as soon as one sees that everyone, in any case, only sees what they see – a comparison of private experience itself is not possible at all, and never was. What has actually taken place is something else: we have laboriously learned to attach certain experiences to the concept “blue”, calibrated against the same external occasions – the same sky, the same blueberry bush, the same color swatch in the textbook – against which everyone else has also learned this concept. This calibration was itself already part of the learning process, not its subsequent test. “We see the same blue” is therefore, looked at closely, a **tautology**: it claims no more than that we have all learned to apply the same concept under the same conditions – not that the underlying experience is identical. That we find this distinction hard to make is due to the fact that the learning process itself belongs to the basic equipment of our cognition: we can hardly imagine what a world without this pre-calibrated agreement would even look like – a further confirmation of what Chapter 6 shows with Hoffman’s interface theory: categories are not an imperfect access alongside a better one, but the only one there is.
{p:kap-045.07} See the Medicine volume, chapter “The Pure Structure of Medical States”: there the state matrix is applied to clinical pictures.
## Norms as Stabilized Fiction {#kap-046-norms-as-stabilized-fiction}
> [ANNOTATION chapter=kap-046-norms-as-stabilized-fiction level=2 parent=kap-043-the-research-program prev=kap-045-diagnoses-as-control-constructs next=kap-047-llms-as-recursive-text-ontologies words=580 edition=F4]
{p:kap-046.01} The previous section has shown how a continuum of symptoms becomes an action-triggering diagnosis through an imposed threshold. A second major field follows a closely related, but not identical, logic: the legal norm. Here, too, the three-part division from the category-error appendix helps.
{p:kap-046.02 t:list} - **Correct reading.** A legal norm, like a diagnosis, sets a threshold on a continuum – of legal age from 18, unfit to drive from 0.5 per mille, a different tax rate from a certain income limit. The decisive difference from a diagnosis lies in how openly this cut is made: a diagnosis mostly appears in the guise of discovery, whereas a legal norm is explicitly negotiated, debated, passed – the legislature, in fixing the age limit at 18, knows perfectly well that 17 or 19 would be equally justifiable, and makes the choice anyway, because a functioning legal order needs a boundary at all, not a gradual transition zone. This is the point that the label “fiction” hits precisely here: a norm is known from the outset as a stipulation, not disguised as a discovery.
{p:kap-046.03 t:list} - **Category error.** The error does not arise in the setting of the norm itself – there, the construction is openly visible – but in its **stabilization** in practical enforcement: once a norm is in force, it is treated in the everyday practice of applying the law as though it had always been in force, as though it were a boundary appropriate to the matter, almost natural, rather than one of many equally defensible stipulations. This hardening is functionally necessary – a legal order that renegotiates every age limit at every application would not be more just, but incapable of acting, for exactly the same reason that knowledge turned out, in Chapter 4, to be a functional fiction (thesis WF1): the capacity to act demands a closure that a debate kept permanently open cannot supply. The category error lies only where this necessary hardening is confused with a substantive truth – where “18 years” is no longer understood as a practicable convention chosen for good reasons, but as an objective boundary of maturity that would exist anyway, independent of any legislation.
{p:kap-046.04 t:list} - **Correct classification.** A legal norm is thus a stabilized fiction in a very precise sense: fiction, because its threshold is imposed, not found; stabilized, because this imposition is deliberately shielded from ongoing renegotiation in enforcement, so that the legal order can function. The two belong together, and both are inadmissible-necessary in this book’s sense. That norms nonetheless do not stand fixed for all time, but are regularly reformed – voting age, threshold values, tax rates shift over decades – is exactly the legal counterpart to the Cut/Act log that the appendix proposes for this book itself: an ongoing record of which imposed boundaries have proven themselves and which had to be revised.
{p:kap-046.05} Diagnosis and norm thus show two variants of the same basic figure – one in the guise of discovery, the other in the guise of open convention, which hardens in enforcement into apparent discovery. Both set thresholds that enable action. What happens when a third kind of system performs the same act – the confident, fact-asserting (assertoric) positing of categories – entirely without a human institution in the background, is shown by the following section.
{p:kap-046.06} See the Law volume, chapter “From Facts to Practice in the Legal System”: there the matrix of all facts is applied to the case facts, the statutory elements, subsumption and legal consequence.
## LLMs as Recursive Text Ontologies {#kap-047-llms-as-recursive-text-ontologies}
> [ANNOTATION chapter=kap-047-llms-as-recursive-text-ontologies level=2 parent=kap-043-the-research-program prev=kap-046-norms-as-stabilized-fiction next=kap-048-p1-hallucination words=187 edition=F4]
{p:kap-047.01} The previous two sections have shown how diagnoses and norms turn a continuous feature space into action-triggering categories through an imposed threshold – each still with a reference back to a measured or negotiated actuality. With language models, this back-reference is systematically missing, and this deserves its own designation: a language model forms its categories not from measurements of fields, effects, or objects, but almost exclusively from text about categories – from descriptions that are themselves already the result of someone else’s cuts. And because a growing portion of the training material has itself, in turn, been generated by language models, an ontology arises that refers recursively to itself: categories learned from text about categories, which were themselves partly learned from text about categories.
{p:kap-047.02} The name “recursive text ontology” designates exactly this property – not the model architecture, but the circumstance that a category system arises here whose anchoring in actuality, if it exists at all, runs only through several stages of mediation. This structure makes two errors not merely possible, but structurally probable. Both are, as with diagnosis and norm, worked through here in three steps.
### P1 – Hallucination {#kap-048-p1-hallucination}
> [ANNOTATION chapter=kap-048-p1-hallucination level=3 parent=kap-047-llms-as-recursive-text-ontologies prev=kap-047-llms-as-recursive-text-ontologies next=kap-049-p7-ai-scoring words=253 edition=F4]
{p:kap-048.01 t:list} - Correct reading: every output of a language model is, in this book’s I-P-O grid, a result of the processing phase (P) – the statistically most probable continuation of the beginning of a text, given the trained model. This is not, in itself, an error; it is exactly what the system was built for.
{p:kap-048.02 t:list} - Category error: the error arises in the transition to output (O): the P-sentence is not marked as a P-result, but formulated and output as a fact-asserting (assertoric) statement – as though it were a checked statement about actuality. The boundary between “most probable continuation” and “checked fact” is crossed without this crossing being marked anywhere. This is not a random malfunction, but the most consistent application of exactly the counter-thesis an earlier chapter has already examined: if every piece of information is equally real, there is no difference between “generated” and “found” – hallucination is the moment at which this missing difference becomes practical.
{p:kap-048.03 t:list} - Correct classification: the error does not lie in the P-step – probability estimation is a legitimate, even necessary operation. It is, in this, doubly determined: the distribution from which a model draws is, given the same input, deterministic – only the individual draw from this distribution is not, deliberately designed so as not to always repeat the same answer (see Chapter 1, section “Intrinsic Incommensurability & Ignorance”, passage on the binary boundary between reality and model). The actual error does not lie here, but in the missing marking at the transition to O.
### P7 – AI Scoring {#kap-049-p7-ai-scoring}
> [ANNOTATION chapter=kap-049-p7-ai-scoring level=3 parent=kap-047-llms-as-recursive-text-ontologies prev=kap-048-p1-hallucination next=kap-050-the-future-communication-standard words=274 edition=F4]
{p:kap-049.01 t:list} - **Correct reading:** when a scoring model assigns a text “85 out of 100 points”, it performs a P-internal operation – it compares the text against learned patterns of high-quality and low-quality examples and outputs a number that encodes this similarity.
{p:kap-049.02 t:list} - Category error: this number is output as a measurement – as though “text quality” had the same kind of physical reality as a length or a weight that an instrument merely reads off. The precision of the number (85, not 84 or 86) suggests a resolution that the underlying model never possessed. Measured on the I-P-O grid, this is exactly the same error as with P1, only without the linguistic form of assertion: an imposed number is treated as a found quantity.
{p:kap-049.03 t:list} - Correct classification: such a rating can remain useful – as a relative ranking between several texts within the same model, for instance – but loses all meaning as soon as it is treated as an absolute measured quantity comparable across different systems. Usefulness and the claim to objectivity come apart here, exactly as they already did with the similarity measure of pattern formation in Chapter 2.
{p:kap-049.04} Both cases show: recursive text ontologies do not make this book’s category errors new, but they make them faster, more consequential, and harder to correct – because the faulty output of one system can become the training material of the next, without any I-P-O feedback to actual effect ever taking place. This raises a practical question with which this chapter closes: which form of communication could explicitly keep the P- and O-level apart, instead of leaving this to the diligence of individual systems?
## The Future Communication Standard {#kap-050-the-future-communication-standard}
> [ANNOTATION chapter=kap-050-the-future-communication-standard level=2 parent=kap-043-the-research-program prev=kap-049-p7-ai-scoring next=kap-051-the-limit-of-cognition words=671 edition=F4]
{p:kap-050.01} The previous section ended with an open, practical question: which form of communication could explicitly keep apart the P-level (most probable continuation) and the O-level (asserted fact), instead of leaving this to the diligence of individual systems and authors? This section does not design a finished solution – it is too early for that – but the direction a standard worthy of the name would have to take.
{p:kap-050.02} Practice so far relies almost exclusively on linguistic signals: “presumably”, “as far as is known”, “according to current understanding”. These formulations are fragile, for two reasons. First, they are voluntary – nothing forces a text or a system to use them, and under time or performance pressure they are the first to disappear. Second, they are practically invisible to machine downstream processing: a downstream system that further processes a text or trains on it cannot reliably distinguish “presumably” from a mere stylistic filler. This is exactly the gap that led, in the previous section, to the P→O error: the marking exists, if at all, only as prose – not as something that could be structurally enforced or machine-checked.
{p:kap-050.03} A viable standard would have to lift this marking out of prose and transfer it into a structure that cannot be formulated away: an explicit, machine-readable annotation that provides every statement with its status (P or O), its provenance, and, where meaningful, a confidence measure – similar to how provenance metadata in data processing has long recorded which source a dataset came from and which transformations it has undergone. Applied to language models, this would mean: not just running text as output, but a structure in which every core statement is linked to its path of generation – supported by retrieving a source, or pure model completion without external support. Retrieval-supported systems that already provide their statements with source references are a first, still incomplete step in this direction: they mark what is supported by a retrieval, but usually say nothing about the actual P-provenance of the remaining, non-retrieved statements.
{p:kap-050.04} Such a standard would not be a technical reinvention, but the consistent transfer of a principle long established in established disciplines: a confidence interval in statistics cleanly separates an estimated value from the uncertainty about that estimated value; a citation in science cleanly separates one’s own statement from an adopted source. For language models, the equivalent is still missing – a convention that becomes so self-evident that its absence stands out, the way an unsupported factual claim stands out in a scientific text.
{p:kap-050.05} At this point, a thread must be openly named that was planned as an independent idea in the preparatory work for this book, but for which no worked-out source text exists: an analogy between such a communication standard and principles of object-oriented software design – presumably with a view to encapsulation or interface contracts as a model for a clean P/O separation. Since this idea has so far not been formulated anywhere, it is deliberately left out here, rather than inventing content that is not based on existing material – a clearly named limit of what this book can accomplish, not an unnoticed gap.
{p:kap-050.06} The core text of the program (STOP condition, confidence, testability of this book) is in the appendix. The research-program chapter is thus complete: from the methodical liberation, through two applied cases (diagnosis, norm), to their sharpest, least domesticated form in language models – and the open question of how this distinction could be structurally secured. What remains is the boundary itself, at which every one of these distinctions fails once one probes deeply enough: what can we recognize at all, independent of categories, norms, or diagnoses? This is the question Chapter 6 deals with.
{p:kap-050.07} This chapter turns the limit of cognition into a program without leaving the disciplinary boundaries: the limit is a reading of Kant’s distinction between appearance and thing-in-itself, of quantum field theory, and of Hoffman’s interface theory. The book is thus a bridge; only the research program in the repository explicitly dissolves the disciplinary boundaries.
# The Limit of Cognition {#kap-051-the-limit-of-cognition}
> [ANNOTATION chapter=kap-051-the-limit-of-cognition level=1 parent=- prev=kap-050-the-future-communication-standard next=kap-052-the-thing-in-itself-kant-reread words=456 edition=F4]
{p:kap-051.01} Chapter 5 ended with an open, technical question: how the boundary between most probable continuation and checked fact can be secured structurally, instead of being left to the diligence of individual systems. This chapter takes a step back from this practical question and poses the more fundamental one behind it: where does the impossibility this book has worked with from its first page actually come from – that no category, no measurement, no piece of knowledge can ever be measured directly against actuality itself? The previous chapters have shown this impossibility at different levels: at data, at information, at knowledge, at diagnoses, norms, and language models. This chapter asks after their common ground.
{p:kap-051.02} We build the answer in six steps, though each comes from a completely different direction. First, a fresh reading of Kant’s distinction between appearance and thing-in-itself shows that this boundary is not merely a philosophical stipulation, but fits precisely into the hierarchy of separation layers from Chapter 2. That this is not a peculiarity of philosophy is confirmed by the second step at physics itself, at its most precise front: quantum field theory, too, knows no objects, only fields and interactions. The third step asks how the experienced world of delimited appearances nonetheless arises out of this objectless action, and finds the answer in a recurring three-step: experiencing, forming, reflecting. The fourth step supplies an evolutionary justification for this, one that at first seems counterintuitive: Donald Hoffman’s interface theory shows that perception is optimized not for truth, but for fitness. Together, these four steps yield the fifth, decisive conceptual shift: cognition is transformation, not simple depiction – and categories are therefore not one alternative access to the world among many, but the only one available to humans. The sixth and final step draws from this the practical consequence for the DIKW pyramid with which this book began, and closes with the unavoidable question this book cannot escape: does everything shown here also apply to the very model with which it itself argues?
{p:kap-051.03} Behind Hoffman’s argument stands a further question: Why does this evolutionary optimization require category formation at all? Stuart Kauffman has shown: life is possible only in the narrow zone between rigidity and dissolution. For an organism to remain in this zone, it must be able to distinguish, in a split second, between the rigid and the moving – this distinction is not an arbitrary category, but a matter of survival. This is why we startle when a seemingly dead animal suddenly moves, or shudder when a sleeping person lies motionless for too long: perception cannot decide which side of the boundary it is on – and it is exactly this getting stuck that we still experience as uncanny to this day.
## The Thing-in-Itself – Kant Reread {#kap-052-the-thing-in-itself-kant-reread}
> [ANNOTATION chapter=kap-052-the-thing-in-itself-kant-reread level=2 parent=kap-051-the-limit-of-cognition prev=kap-051-the-limit-of-cognition next=kap-053-the-first-cut-at-fields-effects-objects words=1162 edition=F4]
{p:kap-052.01} The previous chapters have shown how diagnoses, norms, and language models each, in their own way, perform the same basic move: a cut is made and subsequently treated as though it had already been found exactly that way. This chapter therefore asks after the boundary at which every one of these moves inescapably begins – and finds explanations for it that were already formulated more than two hundred years ago.
{p:kap-052.02} Immanuel Kant distinguished between **appearance** (what becomes accessible to us through our forms of intuition and categories of understanding) and the **thing-in-itself** (actuality as it may be constituted independent of any form of cognition – according to Kant, fundamentally unknowable, not simply “not yet known”). Reread within the framework of this book, this distinction can be fitted precisely into the hierarchy of separation layers from Chapter 2 – and in doing so, it uncovers an imprecision that has not so far been clearly named.
{p:kap-052.03} Chapter 2 began with “continuous acting” as the starting point prior to any object formation – described in the language of physics, as fields acting on fields. On closer inspection, this was already not a zero point, but itself already a construction: to get from “acting” to “fields”, a separation must already be made – delimited regions to which a field strength can be assigned, distinguished from what does not belong to them. The mathematical description of a field is among the category-formations with the greatest predictive power humans have ever developed – and yet, on closer inspection, it is a human-made construction resting on exactly this separation, not unmediated actuality. Kant’s notion of the “thing-in-itself” lies one level below that – at a point that cannot even be described in the language of physics, because every description, however abstract, already brings along a separation and thus a form of intuition or understanding.
{p:kap-052.04} This allows the decision left open in Chapter 2, between two versions of the separation-layer hierarchy, to now be answered: an explicit **Level 0 – pure, inaccessible actuality** is needed, below *fields* as the first constructed, physically describable level. As just shown, “fields” already presuppose a separation and are thus appearance in the Kantian sense, not the thing-in-itself itself. *This addition was already inserted retroactively into Chapter 2 – marked there with a forward reference to this point.* One qualification belongs here: Kant does not understand the thing-in-itself as a level or step. Talk of a “level 0” is a reinterpretation by this book, which deliberately does not adopt the Kantian apparatus in full; whoever reads Kant strictly will read it as an auxiliary construction.
{p:kap-052.05} This reading has a consequence that goes beyond Kant and connects directly to this book’s argument so far: if even the physical description of “action” is already appearance, then none of the categories examined in this book – effect, measurement, datum, information, knowledge – can ever penetrate through to the thing-in-itself. Not because our instruments are too imprecise, but for the same reason Kant held access to be fundamentally blocked: cognition is not a neutral channel through which actuality passes unchanged, but resembles a camera image: every shot already presupposes a framing, a focal length, an angle – there is no “image without a camera” that one could hold up alongside it for comparison.
{p:kap-052.06} At this point, a brief comparison is worthwhile with a position that asks a similar question but answers it differently: Luciano Floridi’s philosophy of information. Floridi likewise asks whether information is ontologically fundamental, and distinguishes, similarly to this book, precisely between data, information, and knowledge, supplemented by the concept of semantic information. The decisive difference lies in the ontological answer: Floridi’s “informational structural realism” ultimately understands information as a structure of actuality itself – the world *is*, in a moderate but realist sense, built out of information. This book radicalizes the shared starting question in the other direction: information is not a building block of actuality, but a necessary yet inadmissible construct – the counter-test in the third chapter has shown why such a structural-realist charging fails against the same observations that grasp information as a self-standing thing rather than as structure (substance ontology). This book adopts the diagnostic sharpness of Floridi’s distinctions. It rejects the ontological charging that declares information a basic structure of the world; for this, any independent confirmation is missing.
{p:kap-052.07} **Typology of information realism.** Very different theses run under “information is real”. The overview orders them and says, for each position, where this book hits it and where not.
{p:kap-052.08} L0.36@L0.42@
{p:kap-052.09} Position
{p:kap-052.10} &
{p:kap-052.11} Core thesis
{p:kap-052.12} &
{p:kap-052.13} Where this book hits it, where not
{p:kap-052.14 t:thead} Ontological primitivism (“It from Bit”, Wheeler 1990) | The bit is the basic building block of reality. | Hit by the counter-test (Sorites, standing waves, decoherence, Shannon); counter-position “Bit from It”.
{p:kap-052.15 t:table} Structural realism (Floridi) | The world is the totality of informational objects and their interactions. | The diagnostic sharpness of the distinctions is adopted, the ontological charging rejected; whether the strengthenings below settle the debt remains open.
{p:kap-052.16 t:table} Physical information (Landauer) | Erasing a bit costs at least $kT\ln 2$. | Confirmed as an event (F5); not shown as a substance (F5a). Here there is no dispute, only a question of interpretation.
{p:kap-052.17 t:table} Shannon information | Uncertainty of a distribution over a space of possibilities. | Model quantity (G1); the weaker version suffices (G1a), the sharpening to the observer is not compelling.
{p:kap-052.18 t:table} Semantic information (Bateson, Floridi) | A difference that makes a difference. | Closer to F5 than to F8 (G6); corresponds to the meaning cut and does not contradict this book.
{p:kap-052.19 t:table} Strengthened theses (observer in the premise, information as primitive) | The premise is supplemented so that tipping point and collapse are explained as well. | Shift the debts up one level (see below); no new premise.
{p:kap-052.20} Two strengthenings of this position deserve to be named rather than folded silently into the counter-test above. The first builds the observer into the premise itself, so that the flip in the Sorites test or the collapse under decoherence is no longer left unexplained but supplied by construction. The second treats information not as reducible to classical bits at all, but as a primitive in its own right. Neither move introduces a new premise — both remain a claim that actuality itself is, in some sense, made of information. But neither pays the debts the counter-test above identified; each only relocates them one level up, since the strengthened premise still owes an account of what holds its observer, or of why treating information as primitive is a finding rather than a further act of elegance.
{p:kap-052.21} This places, at the beginning of this chapter, an uncomfortable observation: every category, every measurement, every piece of knowledge this book has dealt with so far moves entirely within appearance – never at the thing-in-itself. What follows from this, if one does not stop at Kant but asks how and why our perception generates this and no other form of appearance at all, leads to the next section.
## The First Cut, at Fields, Effects, Objects {#kap-053-the-first-cut-at-fields-effects-objects}
> [ANNOTATION chapter=kap-053-the-first-cut-at-fields-effects-objects level=2 parent=kap-051-the-limit-of-cognition prev=kap-052-the-thing-in-itself-kant-reread next=kap-054-further-confirmations-rovelli-cassirer words=681 edition=F4]
{p:kap-053.01} The chapter “The Limit of Cognition” began with Kant, because the boundary at first presents itself as a purely philosophical necessity: every form of cognition inevitably brings along its own structure, which stands between us and the thing-in-itself. This could give the impression that this is an argument that comes only from philosophy itself – a necessity of thought that physics, with its precise measurements and mathematical models, might perhaps escape. This section examines whether that is the case, and will show: physics confirms this boundary on its own, most highly developed front – not as conclusive proof, but as independent support, coming from a side quite different from the Kantian writings.
{p:kap-053.02} Chapter 2 has already shown why, for reasons of construction logic, there are no natural object boundaries – every boundary between “this thing” and “that thing” is imposed, more or less consciously, not found. What was developed there as an argument from this book’s logic of separation can now, after the reading of Kant, be considered from a second, independent side: through what physics itself says about its most fundamental building blocks, in its currently dominant reading.
{p:kap-053.03} In the standard formulation of quantum field theory, as used in textbooks and in the Standard Model, what is colloquially called an “electron” or a “photon” is not a small, delimited object, but a locally excited oscillation of a field extending over the whole of space – not a thing moving through space, but an excitation propagating in a continuous medium. That this reading is the one used in practice does not mean it is the only possible one: within the philosophy of physics, it is very much debated whether “field” or “particle” is the more fundamental category, and certain interpretations of quantum mechanics (Bohmian mechanics, for instance) continue to work with a concept of particle that has a trajectory in space. What can hardly be disputed, however, and remains stable across these interpretive debates, is a more narrowly framed finding: two electrons in the same quantum-mechanical state cannot, on any common view, be treated as two individually identifiable objects that happen to share identical properties. Distinguishability, in quantum statistics, lacks any marker by which “this” electron could be told apart from “that” one. It is exactly on this more narrowly framed finding that this book focuses, not on the further-reaching question of which of the various interpretations might ultimately be the correct one.
{p:kap-053.04} This confirms, from a second side, what Chapter 2 described as a construction principle and this chapter as the Kantian limit of cognition – though with a qualification that needs to be openly named: it is not only our everyday, coarse categories (“stone”, “wave”, etc.) that impose a boundary which actuality itself does not simply supply. Even physics’s most precise categories are, in their standard reading, constructions and not direct finds. This is a confirmation coming from physics, not a physical derivation of this book’s thesis. The logic of separation from Chapter 2 would not necessarily need this confirmation to hold, but it gains weight by appearing on a second, independent front.
{p:kap-053.05} This physical confirmation stands, in substance, close to an earlier work by the author, *Der Physik-Effekt – UrGrammatik für Wissen, Philosophie & KI*, which speaks of fields instead of objects at a very similar point. Close together, here, does not mean identical: the appendix “Preparatory Work on Der Physik-Effekt” shows that this earlier work, exactly at its most decisive point – where “singularity” is introduced – goes beyond the restraint maintained here and makes a statement about Being that this book deliberately avoids. Whoever wants to trace this difference more closely will find it worked out there.
{p:kap-053.06} What remains open here is the actually interesting question: if even physics, in its dominant reading, primarily knows only fields and interactions, how does it come about that we live our everyday lives in a world of clearly delimited objects – cups, trees, other people – without these objects ever appearing questionable to us? It is exactly this transition from interaction to experienced category that the next section examines.
## Further Confirmations: Rovelli & Cassirer {#kap-054-further-confirmations-rovelli-cassirer}
> [ANNOTATION chapter=kap-054-further-confirmations-rovelli-cassirer level=2 parent=kap-051-the-limit-of-cognition prev=kap-053-the-first-cut-at-fields-effects-objects next=kap-055-counter-position-mathematical-platonism words=455 edition=F4]
{p:kap-054.01} The position developed so far – actuality as continuous acting, objects and categories as imposed cuts, cognition as transformation rather than depiction – does not stand alone. It finds unexpectedly clear support at two quite different points in modern physics and philosophy.
{p:kap-054.02 t:list} - **Carlo Rovelli** (relational quantum mechanics and loop quantum gravity) describes the world not as a collection of objects with fixed properties, but as a network of interactions. Things do not “exist”, they occur in relation to one another. What we perceive as an object is the result of an interaction – a cut that a human observer, or a measurement process designed by humans, performs on a relational structure. Rovelli thereby dissolves the classical problem of thing-ontology in a manner similar to this book: there are no objects in themselves, only effects of relations. This book’s hierarchy of separation layers (fields → effects → measurements → data) reads like a systematic unfolding of exactly this relational picture.
{p:kap-054.03 t:list} - **Ernst Cassirer** (neo-Kantian philosophy of symbolic forms) goes a step further still. For him, categories are not depictions of a pre-given world, but *symbolic forms* through which the mind first makes actuality accessible at all. Every culture, every science, every act of perception works with its own forms of shaping. Truth in the classical sense (correspondence) is replaced by *functional unity* and *viability* within a system of forms. Cassirer thus supplies the philosophical deep structure for what this book calls “constructive ignorance” and “viability criteria”: we cannot grasp the world other than through imposed forms (cuts) – and it is exactly these forms that make us capable of acting.
{p:kap-054.04} Rovelli and Cassirer complement each other elegantly here:
{p:kap-054.05 t:list} - Rovelli shows, from the side of physics, that the world itself knows no natural cuts.
{p:kap-054.06 t:list} - Cassirer shows, from the side of epistemology, that we cannot have cognition without such cuts.
{p:kap-054.07} Together, they show a striking structural parallel to this book’s central thesis: the inadmissibility of data, information, and knowledge is not an epistemological embarrassment, but the necessary consequence of how actuality and cognition are fundamentally constituted. We do not cut because we are too imprecise. We cut because only cuts give us access to the world at all. Important here is the limit of this parallel: Rovelli and Cassirer were not tested by the same procedure this book applies to its own categories (Sorites test, counter-test, self-test) – their agreement is a similarity of thought-movement, not independent evidence in the technical sense of this book (W7). Nonetheless, these two thinkers make something visible that has so far remained rather implicit in the book: the position advocated here is no radical departure from science, but its consistent foundation and continuation on its own, most precise front.
## Counter-Position: Mathematical Platonism {#kap-055-counter-position-mathematical-platonism}
> [ANNOTATION chapter=kap-055-counter-position-mathematical-platonism level=2 parent=kap-051-the-limit-of-cognition prev=kap-054-further-confirmations-rovelli-cassirer next=kap-056-construction-from-action-to-category words=369 edition=F4]
{p:kap-055.01} The thesis that boundaries are set and not found has its strongest philosophical opponent not in information ontology but in mathematical Platonism. Whoever holds mathematical structures to be found also holds the boundaries these structures draw to be found. In physics Roger Penrose has taken this stance; Max Tegmark pushes it to the extreme by declaring the physical world itself a mathematical structure (for literature see References, unchecked). This is not an information thesis in the narrow sense, but it hits the same question of found or set structures, and it therefore belongs here.
{p:kap-055.02} The answer of this book (PL1) does not deny that there are structures we describe, nor that mathematics carries extraordinarily well in physics. It denies something narrower: that the structure *by itself* already establishes the relation to reality. Which structure fits which section of reality, which quantities are identified and which neglected, is set and tested against practice. For the Platonist the structure itself carries the relation to reality; for this book the explicitly set supplement carries it, that is, the cut that says what is meant.
{p:kap-055.03} This is a genuine dissent, not a misunderstanding, and this book does not refute Platonism. A touchstone can be named: a case in which a mathematical structure is mapped onto reality without any set assignment. As long as such a case is missing, the view that mathematical structures are found in reality remains a view alongside the one represented here. Penrose combines his Platonism with two further lines: a Gödel argument, according to which human insight exceeds every formalization, and a proposal for objective reduction of the quantum state (Objective Reduction), which he applies with Hameroff to the brain as Orch-OR. Both lines are controversially discussed among specialists. The argument of this book needs neither of them.
{p:kap-055.04} The strongest question to this book is posed by Wigner’s remark on the unreasonable effectiveness of mathematics: Why does mathematics predict what has not yet been measured? The answer here: prediction is load-bearing capacity against the resistance of reality (WF2), not correspondence of a structure with the world. Whether mathematics is thereby one case among many set cuts or a special case remains open, and this book does not decide it.
## Construction: From Action to Category {#kap-056-construction-from-action-to-category}
> [ANNOTATION chapter=kap-056-construction-from-action-to-category level=2 parent=kap-051-the-limit-of-cognition prev=kap-055-counter-position-mathematical-platonism next=kap-057-hoffman-s-interface-fitness-instead-of-truth words=425 edition=F4]
{p:kap-056.01} The previous section ended with the question of how the experienced world of clearly delimited things, in which we move about daily, arises from pure interactions. The answer lies in a three-step that repeats at every level, from the simplest perception to the most sophisticated scientific theory: experiencing, forming, reflecting.
{p:kap-056.02 t:list} - **Experiencing** is contact itself – immediate lived experience, before it is forced into concepts. In this moment, the world does not present itself as a finished picture, but as a stream of action that makes demands on us without yet supplying answers. This is exactly the level this book described in Chapter 2 as “continuous acting” – here now not as a physical thesis, but as the starting point of every single act of perception.
{p:kap-056.03 t:list} - **Forming** is the step this book has already spelled out in detail, only now in its most general, cognitive formulation: cognition arises from the stream of experience only once differences, patterns, and relations are formed – measuring, ordering, comparing, modeling, the ongoing reduction of a continuum to interpretable structures. What was shown in Chapter 2 as a chain of measurement, pattern, and datum using concrete empirical examples is, at this level, the same process, only generalized: transitions are forced into categories, fuzziness into values, movements into symbols. Every form is a decision – but also an invitation, because it makes something clearly visible that previously lay hidden in the noise of mere acting.
{p:kap-056.04 t:list} - **Reflecting**, finally, is the step this book itself tries to perform on each of its own categories: to examine the conditions under which a formed form can even hold, and to acknowledge the responsibility that follows from this imposition. Cognition is thus not a depiction of the world, but a relation to it – and this relation demands disclosing one’s own categories, models, and simplifications, rather than hiding them. These are, in different vocabulary, exactly the viability criteria from Chapter 5: does the formed category carry weight in practice? Does it remain category-consistent? Can it be refuted on a concrete case?
{p:kap-056.05} It is important not to overextend this three-step: it is no proof of a deeper structure of actuality, but a recurring, practically proven description of how category formation proceeds at all – from the first infant’s tactile perception to a mature theory. It explains *how* category comes about from action. It does not yet explain *why* our category formation turns out exactly this way and not another – why we form certain differences and ignore others. The next section pursues exactly this question.
## Hoffman’s Interface: Fitness Instead of Truth {#kap-057-hoffman-s-interface-fitness-instead-of-truth}
> [ANNOTATION chapter=kap-057-hoffman-s-interface-fitness-instead-of-truth level=2 parent=kap-051-the-limit-of-cognition prev=kap-056-construction-from-action-to-category next=kap-058-cognition-as-transformation words=799 edition=F4]
{p:kap-057.01} The previous section ended with an open question: the three-step of experiencing, forming, reflecting explains *how* category comes about from action – not *why* our category formation turns out exactly this way and not another. The cognitive scientist Donald Hoffman has put forward an answer to this question that at first seems counterintuitive, but fits exactly into this book’s argument so far: perception does not exist to show us actuality, but to keep us alive.
{p:kap-057.02} Hoffman and his collaborators did not merely assert this thesis, but tested it with evolutionary game simulations. The result, formalized in the “Fitness-Beats-Truth” theorem, supports the thesis: in repeated simulations, organisms whose perception depicts the objective structure of the environment as accurately as possible die out against organisms whose perception is optimized exclusively for fitness – for survival and reproductive success – regardless of how the environmental parameters are chosen in detail. The reason lies not in a coincidence of the simulation, but in the structure of the task itself: truth and fitness are different target quantities, and a faithful depiction of actuality costs resources that bring no survival advantage when a coarser, but action-relevant, encoding suffices. In short, and as this section’s core sentence: *evolution needs no truth, only fitness*.
{p:kap-057.03} Honesty demands a qualification here that this book should not conceal (H1, the Hoffman qualification): Hoffman’s thesis is not uncontested within perception research itself. Critics object that the Fitness-Beats-Truth theorem rests on strongly simplified game models whose transferability to real evolutionary dynamics is open, and that a certain fidelity of perception to the world could well be survival-relevant where fitness and fidelity of depiction do not come apart. For this book, this changes nothing about the core statement. That perception transforms rather than depicts already follows from Kant and from the separation-layer hierarchy in Chapter 2, independent of Hoffman – but it does change its weight: Hoffman’s contribution here supplies a supporting, not a load-bearing, pillar. Where this book speaks of the interface thesis, what is meant is thus a plausible but, within its own field, still open explanation, not an established consensus like Landauer’s principle.
{p:kap-057.04} To illustrate this, Hoffman draws on the desktop metaphor. The blue, rectangular icon of a file on a screen has no resemblance whatsoever to what is actually present on the hard drive – no color, no shape, no position there corresponds to anything physical. And yet the icon is not wrong. It is functionally exactly right: it hides an immense complexity (voltage states, sectors, file systems) behind a handle that allows fast, appropriate action – moving, opening, deleting. Perception, according to Hoffman’s thesis, relates to physical actuality exactly as the icon relates to the hard drive: it is the same principle that, in software engineering, is called *information hiding* (David Parnas) – an interface shows only what is necessary for interaction, and hides the implementation behind it. In the same way, perception shows only what is necessary for species-typical behavior, and hides the rest, because it would be neither necessary nor useful.
{p:kap-057.05} This interface thesis is not a claim that there is nothing outside perception – Hoffman does not dispute that there is an actuality to which perception reacts. He disputes only that the form of this perception resembles the structure of this actuality. It is exactly at this distinction that the connection to Kant’s thing-in-itself from the beginning of this chapter lies: what was introduced there as a fundamental, formal limit of cognition receives a functional justification here. Appearance is not a non-depiction of the thing-in-itself because our cognitive apparatus happens to be imperfect, but because an apparatus faithful to depiction would be evolutionarily inferior to a fitness-optimized apparatus. The limit of cognition is not a deficiency, it is a selective advantage.
{p:kap-057.06} For this book, this has an immediate consequence, one already anticipated in Chapter 5 without being named there yet: the viability criteria – practical viability, category-consistency, falsifiability on the individual case – are not a second-best substitute solution one accepts only because truth is supposedly unreachable. They are the only sensible standard, because category formation itself, all the way down to perception, functions by the same principle as evolution’s fitness optimization: not agreement with a hidden structure, but proving itself in enactment. What holds for Hoffman regarding the seeing of colors and shapes holds for data, information, and knowledge in exactly the order this book has developed so far – except that here it is not evolution, but institutions, methods, and language models that perform the selection deciding which categories persist.
{p:kap-057.07} What still remains open is a refinement that follows almost inevitably from this interface thesis: if perception transforms rather than depicts, what exactly happens in this transformation step – and how does it differ from mere distortion? The next section pursues this question.
## Cognition as Transformation {#kap-058-cognition-as-transformation}
> [ANNOTATION chapter=kap-058-cognition-as-transformation level=2 parent=kap-051-the-limit-of-cognition prev=kap-057-hoffman-s-interface-fitness-instead-of-truth next=kap-059-categories-as-the-only-access-to-the-world words=554 edition=F4]
{p:kap-058.01} The previous section ended with a question of refinement: if perception transforms rather than depicts, what exactly happens in this transformation step – and how does it differ from mere distortion? The answer first requires a clarification of the concept of “depiction”, because a tacit but consequential misunderstanding hangs on it.
{p:kap-058.02} A depiction presupposes two things: an original and a copy that resembles the original in relevant respects – a map depicts a terrain because distances and directions in the image correspond to those in the terrain, even if scaled down. Exactly this relation of resemblance drops away as soon as one takes Hoffman’s interface thesis and Kant’s concept of appearance seriously. The icon on the screen resembles the hard drive in not a single feature, and yet it is not an error, but functions precisely because it does not depict. Cognition, in this sense, is not a reduced or coarsened copy of actuality, but a translation into a different format – one that functions by its own rules and cannot be measured by resemblance to the original, because it does not aim at resemblance at all.
{p:kap-058.03} This allows transformation to be precisely distinguished from distortion, a distinction central to this book. A distortion is an error within a relation of depiction: a crooked map depicts the terrain wrongly, measured against a standard that first defines correctness at all – namely, agreement with the original. A transformation, by contrast, is subject to no such standard, because it copies no original, but generates, from what acts upon it, something new that is to be judged by its own criteria: does it carry weight? Can it be handled? Does it break down in practice? These are, once again, the viability criteria from Chapter 5, here no longer as a criterion for diagnoses or norms, but as a criterion for cognition itself, in its most general form.
{p:kap-058.04} This distinction is no academic subtlety, but changes what one is even allowed to ask. Whoever understands cognition as depiction inevitably asks: how close do we come to actuality? How large is the error of our categories, measured against what is actually the case? This question, as the previous chapters have shown individually for data, information, and knowledge, is not hard to answer, but categorially inadmissible – it presupposes a point of comparison that remains inaccessible for the same reasons that led Kant to hold the thing-in-itself unknowable and Hoffman to show that perception faithful to depiction would be evolutionarily inferior. Whoever, by contrast, understands cognition as transformation, asks differently: not how close, but how viable; not how error-free, but how functional within exactly the space of action in which a category is deployed.
{p:kap-058.05} This closes an arc that runs through the whole book, without having been named this way so far: every category – measurement, datum, information, knowledge, diagnosis, norm – is a transformation in this precise sense, not a failed or successful attempt at depiction. What still remains is the consequence that follows from this for access to the world as a whole: if there is no depiction against which categories could be measured, is there then still any difference at all between the world and our categories of it – or are categories, in the end, the only access there is? The next section pursues this question.
## Categories as the Only Access to the World {#kap-059-categories-as-the-only-access-to-the-world}
> [ANNOTATION chapter=kap-059-categories-as-the-only-access-to-the-world level=2 parent=kap-051-the-limit-of-cognition prev=kap-058-cognition-as-transformation next=kap-060-perception-as-construction-not-as-depiction words=588 edition=F4]
{p:kap-059.01} The previous section ended with a question that follows inevitably from rejecting the concept of depiction: if there is no relation of resemblance between category and world against which a category could be measured, is there then still any difference at all between the world and our categories of it – or are categories, in the end, the only access there is? The answer is uncomfortable, but it is the consistent continuation of everything this book has shown so far: there is no category-free access to the world, not even tentatively, not even as a limiting case.
{p:kap-059.02} This is easily misunderstood, so to be precise: the thesis is not that there is no world outside our categories. That would be a relapse into a naive idealism that neither Kant nor Hoffman advocates, and that this book, too, has no need of at any point. Chapter 2 explicitly took continuous acting as that which lies prior to any category formation, and this chapter, by introducing a Level 0 below fields, has recorded precisely that this actuality is not produced by the construction that reacts to it. The thesis states something different, more precise: there is no *access* to this actuality that would not already be a category:
{p:kap-059.03 t:list} - neither a perceptual access, as Hoffman argues,
{p:kap-059.04 t:list} - nor a conceptual access, as Kant has shown,
{p:kap-059.05 t:list} - nor a physical-metrological access, as Chapter 2 has shown using fields and interactions.
{p:kap-059.06} The world exists independent of categories; every attempt to reach it does not exist independent of them. This finally shifts the question from the book’s title to a different place: *are data, information, and knowledge real?*
{p:kap-059.07} This question presupposes that there is a standpoint outside all categories from which one could check whether a particular category agrees with actuality or not. It is exactly this standpoint that has proven inaccessible in every one of the preceding chapters:
{p:kap-059.08 t:list} - for data, at the postulate of raw data,
{p:kap-059.09 t:list} - for information, at the counter-test of an informational world,
{p:kap-059.10 t:list} - for knowledge, at the Institutionalized Illusion.
{p:kap-059.11} The actual question this book asks instead is: how must actuality be constituted for categories such as data, information, and knowledge to gain any purchase on it at all – and by what right do we then treat these categories as though they had been found in actuality itself, rather than imposed on it?
{p:kap-059.12} This shift has a consequence for the title itself, one that can be made explicit for the first time at this point in the book: “*applied ontology*” means, in this book, not the investigation of what really exists, but the investigation of which categories we need in order to remain capable of acting, and what costs arise from taking these categories for more than they are. Ontology is thus not abolished, but shifted from the thing-in-itself to the conditions of category formation – applied in the sense that it must prove itself exactly at the points where categories are actually used: in measurement, in statistics, in diagnosis, in norms, in the language model.
{p:kap-059.13} What does not yet follow from this shift is an answer to the obvious follow-up questions: if categories are the only access,
{p:kap-059.14 t:list} - *how can one even still speak of a construction at all,*
{p:kap-059.15 t:list} - and constructed relative to what – if there is no unconstructed comparison case against which the word “construction” could be anchored?
{p:kap-059.16} The next section is devoted to these apparent paradoxes, and to clarifying why perception is nonetheless rightly called a construction and not a mere invention.
## Perception as Construction, Not as Depiction {#kap-060-perception-as-construction-not-as-depiction}
> [ANNOTATION chapter=kap-060-perception-as-construction-not-as-depiction level=2 parent=kap-051-the-limit-of-cognition prev=kap-059-categories-as-the-only-access-to-the-world next=kap-061-using-dikw-without-confusing-it-with-reality words=637 edition=F4]
{p:kap-060.01} The previous section ended with an apparent paradox: if categories are the only access to the world, and there is no category-free comparison case, how can one still meaningfully speak of *construction* at all – constructed relative to what? The resolution lies in separating two meanings of “construction” that easily collapse into one another in everyday use of the word, but which must be kept strictly apart for this book’s argument.
{p:kap-060.02 t:list} - The first meaning, which is not meant here, would be **construction** in the sense of invention or arbitrariness: as though every perception, every category could just as well turn out differently, without anything contradicting it. This reading would be incompatible with everything this book has shown so far. The Sorites test for raw data, the viability criteria from Chapter 5, Hoffman’s fitness optimization – at every one of these points, it showed that construction cannot be arbitrary, but only such that the construction proves itself in enactment, does not break down in practice, cannot be refuted by some case. A category that does not carry weight in this sense is sorted out – in evolution through extinction, in science through falsification, in statistics through failing predictions. Construction in this first, false sense would mean that this sorting mechanism could not take hold at all, because every category would be equally valid. That is demonstrably not the case.
{p:kap-060.03 t:list} - The second meaning, the one actually at issue, can be stated precisely: **construction** designates not the arbitrariness of a category, but its dependence on a formative process that adds something not yet contained in mere acting itself – a boundary, a separation, a selection of what is ignored and what is highlighted. Exactly this meaning was developed in Chapter 2 with measurement as a creative act of separation, and it repeats here, one level more abstract, at perception itself. An interface in Hoffman’s sense adds something that was not present in this form in the actuality it reacts to – color, shape, object boundary – and it does not do this arbitrarily, but according to the criterion that has generated fitness across generations. Construction thus means: bound to an acting that it does not invent, but not identical with this acting, but a specific, consequential shaping that could have turned out differently, without thereby being arbitrary.
{p:kap-060.04} This allows the *apparent paradox* from the previous section to be resolved. “Constructed relative to what?” does not require a category-free point of comparison as an answer. It suffices to demonstrate that, at the same point, under the same external conditions, a different shaping would have been equally viable – and this demonstration can be given without regarding actuality itself category-freely. Other species with other sense organs form different perceptual interfaces onto the same environment, and these different interfaces carry equally well, measured against the same fitness criteria. This diversity of viable but mutually different shapings is the evidence for construction, not a hypothetical comparison with a category-free actuality that cannot exist anyway.
{p:kap-060.05} For this book, a consequence follows from this that reflects back from perception onto data, information, and knowledge: there, too, “construction” was never meant in the sense of arbitrariness – Chapters 2 through 4 have shown this in detail for every single category – but in the same precise sense as here: bound to an acting that suggests a particular shaping and excludes others, without a single, necessary shaping following from this. What still remains to be clarified, before this chapter reaches its conclusion, is the practical consequence of this entire argument for the DIKW pyramid with which the book began: if data, information, and knowledge are constructed but not arbitrary, how can the pyramid still be used meaningfully, without falling back into the error this book has criticized from the outset? The next section pursues this question.
## Using DIKW – Without Confusing It with Reality {#kap-061-using-dikw-without-confusing-it-with-reality}
> [ANNOTATION chapter=kap-061-using-dikw-without-confusing-it-with-reality level=2 parent=kap-051-the-limit-of-cognition prev=kap-060-perception-as-construction-not-as-depiction next=kap-062-life-between-rigidity-freedom words=639 edition=F4]
{p:kap-061.01} The previous section ended with a question that follows inevitably from the entire argument so far: if data, information, and knowledge are constructed but not arbitrary, how can the DIKW pyramid, with which this book began, still be used meaningfully, without falling back into the error it has criticized from the outset? The answer lies not in abolishing the pyramid, but in a precise redetermination of what it is and what it is not.
{p:kap-061.02} Chapter 1 introduced the pyramid under the heading “*Tool or Truth?*” and, from the outset, treated this alternative not as an open question, but as a decision this book had already made: tool, not truth. Everything shown since then – the inadmissibility of raw data, the category errors of Shannon informationism, the Institutionalized Illusion of knowledge, Hoffman’s interface thesis, the rejection of the concept of depiction – was not a step-by-step refutation of the pyramid, but a step-by-step securing of this first decision against its most obvious misreading: that the four levels, data, information, knowledge, and wisdom, would be real layers, found in actuality, that could be cleanly stacked on top of one another.
{p:kap-061.03} This misreading is no marginal phenomenon, but the normal case in the practical handling of the pyramid, precisely because it is so suggestively simple. Where a management handbook speaks of “raw data being refined into information”, it is tacitly assumed that there is a first level that does not yet add anything, but only registers – exactly the postulate of raw data that Chapter 2 has shown to be untenable. Where there is talk of “knowledge distilled from information”, it is assumed that, at the end of this process, there stands an agreement with actuality that deserves the name “*knowledge*” because it is more than mere convention – exactly the Institutionalized Illusion that Chapter 4 has uncovered. The pyramid itself need not generate this misreading, but it favors it through its shape: the higher a level, the more the spatial arrangement suggests that one is closer to the truth there than further down.
{p:kap-061.04} Used correctly, however, the pyramid accomplishes something else, and this book has used it exactly this way throughout: as an outline of escalating construction steps, not as a sequence of ontological degrees of truth. Each level adds a further separation, a further category formation, to the previous one – from measurement to datum, from datum to information, from information to knowledge – and each of these separations is, in the same sense as perception in Hoffman, a transformation to be judged by viability, not by fidelity of depiction. The pyramid thus remains useful precisely because it makes visible a sequence of increasing constructional density:
{p:kap-061.05 t:list} - A **datum** is more presupposition-laden than the measurement from which it arises,
{p:kap-061.06 t:list} - **information** more presupposition-laden than the datum it orders,
{p:kap-061.07 t:list} - **knowledge** more presupposition-laden than the information it rests on.
{p:kap-061.08} What increases with each level is not the truth content, but the number of tacit decisions embedded in the category – and thus also the number of places at which these decisions can remain hidden if they are not disclosed.
{p:kap-061.09} This allows the rule of use that follows from this entire chapter to be summarized in one sentence: the DIKW pyramid may be used as a map of the construction steps, never as a map of actuality itself – it shows how category formation stacks up, not what actuality would have been reached at the end of this stack. Every single level remains what this book has recorded in the title of every chapter heading: inadmissible, but necessary. This clarifies how the DIKW pyramid can be used without confusing it with actuality itself. What remains open is the deeper question that already resonated in Hoffman’s fitness argument: why perception occurs in categories at all, instead of making do with an undivided stream.
## Life Between Rigidity & Freedom {#kap-062-life-between-rigidity-freedom}
> [ANNOTATION chapter=kap-062-life-between-rigidity-freedom level=2 parent=kap-051-the-limit-of-cognition prev=kap-061-using-dikw-without-confusing-it-with-reality next=kap-063-does-the-book-s-model-also-apply-to-itself words=662 edition=F4]
{p:kap-062.01} This open question can now be answered. Perception is, as shown, optimized not for truth but for fitness. What remained open was why fitness requires category formation at all – why an organism could not simply exist in an undivided, flowing stream of perception, without breaking the world down into fixed units. The answer lies deeper than in perception itself: in the condition under which life is possible at all.
{p:kap-062.02} Stuart Kauffman has shown that complex, self-organizing systems – and with them, life – can persist only in a narrow region between two forms of demise: complete rigidity on one side, in which nothing changes anymore, no signal is processed anymore, no adaptation takes place anymore – death as freezing, a crystal, a machine at a standstill; and complete freedom on the other side, in which nothing holds anymore, every structure immediately disintegrates again, no pattern lasts long enough to have an effect – death as dissolution, pure noise. Between them lies a narrow zone that Kauffman calls the “edge of chaos”: enough stability to preserve structure, enough freedom to react to the new. Life is possible not despite this double condition, but exclusively because of it.
{p:kap-062.03} This existential predicament passes on to perception itself. An organism that must persist at this boundary cannot afford to perceive its environment undifferentiated – it must continuously distinguish what is stable enough to rely on (a rock, a tool, a dead object, etc.) from what changes, reacts, potentially itself lives at the same boundary (prey, predator, conspecific). This distinction is not an arbitrary one among many; it is, evolutionarily considered, one of the oldest and most urgent of all – the separation between the rigid and the non-rigid is already found at the earliest stages of visual processing, long before named categories such as “object” or “living being” emerge from it.
{p:kap-062.04} Exactly from this follows what happens with category violations at this one, especially old boundary. The anthropologist Mary Douglas has shown that what a culture experiences as impure, disgusting, or disturbing is almost never a property of the thing itself, but a property of its position relative to the existing classification system: impure is what falls between the categories, “*matter out of place*”. Exactly this pattern repeats at the rigid/non-rigid boundary with particular sharpness, because it is so old and so deeply anchored in perception. Slime, which is neither solid nor liquid. The undead, who are neither clearly alive nor clearly dead. Masahiro Mori’s “uncanny valley”: a robot that seems almost, but not quite, human refuses this same binary classification – neither clearly an object (rigid, tool, inanimate) nor clearly a subject (free, reactive, animate) – and precisely through this triggers unease, regardless of how well it otherwise functions (L1).
{p:kap-062.05} This allows an observation to be anticipated, one that Chapter 5 unfolds in detail using language models: an LLM sits exactly on this boundary. It is not a rigid object – it reacts, generates, changes in enactment. But it is also not a free entity living at its own existential boundary – it has no metabolism, no self-preservation, no dying in Kauffman’s sense. That language models intuitively strike many people as “*strange*”, independent of any substantive evaluation of their outputs, is itself thus a case of what this book shows throughout: not a property of the object, but the symptom of a category that does not gain a clean purchase at this point – and that, like every category in this book, is nonetheless needed in order to remain navigable at all.
{p:kap-062.06} What still remains at the end of this chapter is a test case that follows necessarily from this book’s own method: if every category formation, including the scientific and the philosophical, is subject to the same conditions shown here for perception, data, information, and knowledge – does this then also apply to the model this book itself uses to describe these conditions? The last section of this chapter faces this inescapable self-application.
## Does the Book’s Model Also Apply to Itself? {#kap-063-does-the-book-s-model-also-apply-to-itself}
> [ANNOTATION chapter=kap-063-does-the-book-s-model-also-apply-to-itself level=2 parent=kap-051-the-limit-of-cognition prev=kap-062-life-between-rigidity-freedom next=kap-064-science-as-pigeonholing words=678 edition=F4]
{p:kap-063.01} The previous section ended with exactly this question. The answer must be “yes”, and without qualification. Anything else would be category imperialism, though in a subtle form: tacitly exempting one’s own theory from the rule it establishes for everything else. This book clearly criticizes such an inconsistency elsewhere.
{p:kap-063.02} The separation between appearance and thing-in-itself, for instance, is a category formation of Kant’s, not a found structure of actuality. It has, in the sense of the viability criteria from Chapter 5, proven itself viable for over two hundred years – that is its credential, not some kind of agreement with a standpoint outside all categories. Hoffman’s interface thesis is itself an interface: a scientific theory that has emerged from simulations, assumptions about fitness functions, and a particular formalization of evolution, not a direct view of how perception itself functions. And the three-step of experiencing, forming, reflecting, which this chapter itself introduced to explain category formation, is itself the result of experiencing, forming, reflecting – a second-order category that describes the formation of categories, arising by exactly the same rules that it describes.
{p:kap-063.03} This self-application generates no contradiction, and only becomes a problem if one clings to the notion that a theory of construction must itself be ***unconstructed*** in order to be valid – the very same notion already rejected as the postulate of raw data in Chapter 2 and as the Institutionalized Illusion in Chapter 4. A consistent theory of category formation does not demand its own exemption, but its own inclusion: if viability, rather than fidelity of depiction, is the correct standard for perception, data, information, and knowledge, then viability is also the correct standard for this book itself. It does not claim to depict the actuality of cognition, but to propose a category that must prove itself, or fail to prove itself, in the practice of thinking, researching, and acting.
{p:kap-063.04} This has a practical consequence for the reader. The objection “but that’s just a construction too” refutes not a single argument in this book. For it applies to any statement ever made. It is thus not merely criticism of arguments from this book, but criticism of language in general.
{p:kap-063.05} How, then, could arguments in this book be refuted at all? What is needed for that is the same test this book applies to every other category: a case on which the argument breaks down. Or a point at which the proposed distinction does not hold up. Or a category that was used in a category-inconsistent way without this being disclosed. This is an invitation to the reader to look for exactly that.
{p:kap-063.06} This invitation is no marginal rhetorical gesture. It is the only consistent stance that follows from the book’s own argument. The final chapter of this book takes it up once more under the heading “*Invitation to Critique*”.
{p:kap-063.07} **Recognizing thoughts as thoughts (hypothesis).** One step is missing in this series: to recognize thoughts for what they are, namely set cuts of thinking and not images of actuality. The hypothesis: whoever reads a thought as a cut can examine it instead of following it. The steps and levels of this book are in this sense loss compression: they make the world manageable for a limited head and lose something in doing so. Whether this distinction can be practised is not documented. *Research question:* Which observation would show that the distinction is learnable and changes decisions? Until then it remains a conjecture.
{p:kap-063.08} The limit of cognition is thus fully examined: from Kant’s thing-in-itself, through the physical confirmation at fields and effects, through the three-step of category formation and Hoffman’s interface thesis, through the rejection of the concept of depiction, to the placement of the DIKW pyramid as a map of construction rather than of actuality – and finally back to the book itself, which submits to the same examination it applies to everything else. What follows from this entire movement, if one does not confine it to epistemology but asks about the institution that professionally administers cognition – science itself – is the subject of the next chapter.
# Science as Pigeonholing {#kap-064-science-as-pigeonholing}
> [ANNOTATION chapter=kap-064-science-as-pigeonholing level=1 parent=- prev=kap-063-does-the-book-s-model-also-apply-to-itself next=kap-065-popper-falsification-as-critique-of-categories words=100 edition=F4]
> [ANNOTATION gap: R5-ONT-03 'Small drawer': check price per individual case, cross-reference to community section. (ed. F7)]
{p:kap-064.01} The previous chapter ended with the question of what follows from the argument so far if one does not confine it to epistemology, but also directs it at the institutions that administer cognition: the sciences themselves. The philosophy of science of the 20th century has already asked exactly this question – repeatedly, with growing sharpness, and each time with the same incomplete answer. At its core, it has remained stuck, since the 1980s, at a point that this section first traces, in order to then go beyond it: there are no half-drawers. And a small drawer is still a drawer.
## Popper: Falsification as Critique of Categories {#kap-065-popper-falsification-as-critique-of-categories}
> [ANNOTATION chapter=kap-065-popper-falsification-as-critique-of-categories level=2 parent=kap-064-science-as-pigeonholing prev=kap-064-science-as-pigeonholing next=kap-066-lakatos-research-programs-as-categories words=307 edition=F4]
{p:kap-065.01} Karl Popper’s falsificationism is, read in this book’s language, a critique of categories: he diagnoses that theories can never be proven, only refuted, and thereby makes visible exactly the asymmetry that also carries this book’s viability criteria (W1, W7) – a category shows itself to be viable by not yet having broken down on some case, but never by having been finally confirmed. Popper’s contribution is thus no solution to the problem this book works on, but a criterion for what a category can fail on at all. What Popper does not supply is an answer to the question of why certain theories are withdrawn from falsification even though they should actually be subject to it – an observation his student Lakatos takes up.
{p:kap-065.02} For this book, Popper also yields a rule of procedure that falls back on its own position: the **testing of the opposing position**. Popper demands that one seek the strongest available criticism of one’s own theory, not the most convenient. Hannah Arendt complements this demand from another side: whoever judges should put themselves in the standpoints of others instead of merely generalizing their own – an “enlarged mentality” that she describes following Kant. Both demands meet at the same point: a category that has only been tested against confirmation has not been tested. The opposing position is therefore not an addition at the margin of this book but part of its method, and it is made as strong at every point as its own proponents would make it – for instance in the counter-test of a world made of information (Chapter 3) or in the engagement with Floridi (Chapter 6). What remains open is how far this rule can be formulated beyond individual passages as a fixed test question; like the other open points, that belongs to the operational implementation in the repository.
## Lakatos: Research Programs as Categories {#kap-066-lakatos-research-programs-as-categories}
> [ANNOTATION chapter=kap-066-lakatos-research-programs-as-categories level=2 parent=kap-064-science-as-pigeonholing prev=kap-065-popper-falsification-as-critique-of-categories next=kap-067-kuhn-paradigms-as-a-change-of-categories words=389 edition=F4]
{p:kap-066.01} Lakatos takes over Popper’s starting question, but turns it around: Popper asks what a theory can fail on. Lakatos asks why it so rarely fails in practice – even though, by Popper’s criteria, it should long since have done so.
{p:kap-066.02} His answer: a research program is two-part. At its center stands a hard core – the basic assumption that is not up for debate. Around this core lies a protective belt of auxiliary hypotheses, whose sole task is to intercept every uncomfortable observation before it reaches the core.
{p:kap-066.03} The principle is simple: if a result contradicts the core, it is not the core that is called into question, but a new auxiliary assumption added to the belt that explains the contradiction – and leaves the core untouched. Every act of adaptation thus shifts consistently outward, to the periphery, while the center is spared.
{p:kap-066.04} An example makes this vivid: in the 19th century, the observed orbit of the planet Uranus deviated from the orbit predicted by Newton’s laws of gravitation. Under strict falsification logic, this should have been an objection to Newton. Instead, astronomers postulated a hitherto unknown, disturbing planet – and kept Newton untouched. The auxiliary hypothesis “*there is another planet*” was, in 1846, actually confirmed by the discovery of Neptune: a triumph of the program, not its refutation.
{p:kap-066.05} But exactly the same pattern later failed with the orbital anomalies of Mercury: an undiscovered planet was postulated again (“Vulcan”), but this time none was found. The anomaly could only be explained by Einstein’s theory of relativity – that is, through a change of the core itself, not through a further auxiliary hypothesis in the belt.
{p:kap-066.06} In this book’s terminology: the hard core is the category. The auxiliary-hypothesis belt is the mechanism by which a category immunizes itself against its own falsifiability – not by defending the core, but by outsourcing the friction.
{p:kap-066.07} What is important is what Lakatos does not accomplish with this: he describes how immunization works – not whether it is justified in the individual case. Neptune shows that the strategy can be warranted; Vulcan shows that it sometimes leads astray. Lakatos supplies the diagnosis of the mechanism, not a criterion to distinguish the two cases in advance. Exactly this open question – when a change of core is overdue – is taken up next by Kuhn.
## Kuhn: Paradigms as a Change of Categories {#kap-067-kuhn-paradigms-as-a-change-of-categories}
> [ANNOTATION chapter=kap-067-kuhn-paradigms-as-a-change-of-categories level=2 parent=kap-064-science-as-pigeonholing prev=kap-066-lakatos-research-programs-as-categories next=kap-068-feyerabend-against-category-imperialism words=176 edition=F4]
{p:kap-067.01} Thomas Kuhn diagnoses that science does not proceed only cumulatively, but that its great steps occur in paradigm shifts: a paradigm is an entire landscape of categories – concepts, methods, accepted examples – within which normal research takes place, until anomalies accumulate that can no longer be accommodated within this landscape, and a new paradigm replaces the old landscape of categories, rather than simply supplementing it. Kuhn’s most famous thesis, the incommensurability of successive paradigms, is, in this book’s language, a confirmation of what Chapter 1 has already shown as intrinsic incommensurability at the level of individual categories, here now extended to entire theoretical edifices: two paradigms cannot be measured against a shared, neutral standard, because the standard itself is part of a paradigm and thus likewise changes. Kuhn, too, thereby supplies no solution, only an observation: he shows that shifts take place and how they occur, not by what criterion a shift would be justified once the old criteria disappear along with the old paradigm. This is exactly where Feyerabend’s most radical consequence sets in.
## Feyerabend: Against Category Imperialism {#kap-068-feyerabend-against-category-imperialism}
> [ANNOTATION chapter=kap-068-feyerabend-against-category-imperialism level=2 parent=kap-064-science-as-pigeonholing prev=kap-067-kuhn-paradigms-as-a-change-of-categories next=kap-069-pointers-knowledge-form-content-identity words=133 edition=F4]
{p:kap-068.01} Paul Feyerabend’s “anything goes”, taken seriously, is not methodological nihilism, but the consistent sharpening of what Popper, Lakatos, and Kuhn had already laid the ground for: if no paradigm can justify its own superiority without falling back on itself, then no scientific method, either, has the right to place itself above all other category-formations as the only admissible one. Feyerabend thus diagnoses, in this book’s terminology, the category imperialism of science itself: the tacit claim that one’s own method supplies not merely one arbitrary category-formation among others, but the only sensible one, against which all others would have to be measured. Feyerabend himself describes his position as epistemological anarchism. From this book’s point of view, what remains is a diagnosis without a criterion that could then still distinguish between viable and non-viable categories.
## Pointers, Knowledge & Form–Content Identity {#kap-069-pointers-knowledge-form-content-identity}
> [ANNOTATION chapter=kap-069-pointers-knowledge-form-content-identity level=2 parent=kap-064-science-as-pigeonholing prev=kap-068-feyerabend-against-category-imperialism next=kap-070-community-power-and-feedback-capping words=416 edition=F4]
{p:kap-069.01} Everything that comes from outside is at first a pointer: a sentence from the literature, a language model’s suggestion, an idea of the author. A pointer can be plausible, even correct. That does not yet make it knowledge. It becomes knowledge when it fits into the matrix, that is, when it can be connected with existing entries on symptoms, causes, preconditions, and conflicts without a contradiction remaining unnamed.
{p:kap-069.02} Fitting in is a necessary, not a sufficient sign. An error fits comfortably into a stock that already contains the same error. The source says where a pointer comes from; fitting in says whether it fits the stock. The two are kept separate. Every fact also names four mandatory fields: threshold, purpose, admissibility, and loss, that is, which object is meant and where it was simplified. The threshold also names the scale level and the measurement range in which the measure distinguishes; ordinal levels, such as evidence levels, do not permit averages. This is the operative version of this book’s basic aim: conventions must be named somewhere, even if they stand outside the individual contribution.
{p:kap-069.03} Form and content are one here: what an entry means shows in what it is connected with. This holds for three things at once. First, matrix, research program, and the Matrix Management System (MMS) are entries of the same kind as data, information, and knowledge. Second, they are subject to the same tests (W1–W9). Third, a limit holds: examination by other entries is allowed, self-assessment by the same entry is not. States do not exist in reality; they require the cut, and we build them, set, with purpose and bearer; only states can be stored in the matrix.
{p:kap-069.04} This resolves an apparent contradiction. A boundary condition of the research program demands that the MMS never assess its own admissibility itself (FA11). That looks like a level separation that contradicts form–content identity. Something else is meant: self-reference is permissible, because the MMS stands as an entry in the matrix and can be examined; there is only no judge in his own cause. The bridge is the Bootloader of the research program (see “Synthesis” below), because there only one entity type exists, PROBLEM, so that form and content actually coincide.
{p:kap-069.05} One possible form of what Chapter 8 describes as a Cut/Act log (BE2) is a delta chain: every change is kept as proposed, examined, released, and applied, append-only, and the producer is not the examiner. That is a proposal; whether it holds is open (FA6).
## Community, Power, and Feedback Capping {#kap-070-community-power-and-feedback-capping}
> [ANNOTATION chapter=kap-070-community-power-and-feedback-capping level=2 parent=kap-064-science-as-pigeonholing prev=kap-069-pointers-knowledge-form-content-identity next=kap-071-synthesis-ontology-constructive-ignorance words=345 edition=F4]
> [ANNOTATION gap: R5-ONT-02 Symmetry and carrying capacity as possible group self-image. (ed. F7)]
> [ANNOTATION gap: R6-ONT-03 Feedback capping and gaslighting passage shortened. (ed. G0)]
{p:kap-070.01} So far the cut has been treated as a property of categories, data, and procedures. It also has a social side. A cut that has held up for a long time and is shared by many becomes a group’s identity: whoever criticizes it is seen as attacking from outside. Lakatos’ protective belt describes the protection of a category; here the concern is the community that identifies with the core. It does not follow that the cut should be abolished. It is necessary and must be examined case by case: What does it do, what does it cost, who bears the price, is it revisable, what alternative exists, at which level does it hold?
{p:kap-070.02} Every model sets a cut that mostly stays invisible. Whoever sets it determines what counts as an error signal. The feeling of certainty is part of the model and does not indicate its justification. A model is healthy if it knows its range of validity and lets itself be corrected; it becomes sick when it takes itself for reality and cuts off feedback. This pattern is called **feedback capping** here. It needs no perpetrator. Gaslighting in the narrow sense (intent, systematic practice, power advantage) is a special case, not the normal case.
{p:kap-070.03} Power is the ability to make one’s own cut binding on others, through law, institution, language, sanction, or habit. It can also rest on persuasiveness. But persuasiveness is not viability: rhetoric, belonging, and fear persuade too. For science this means: its authority is persuasiveness, not contact with reality. It must disclose its method, its data, and its uncertainty and keep questioning its own work. This doubt must be directed and institutionalized (replication, counter-position, stop condition), not arbitrary; otherwise it can be sown deliberately. The same duty applies to faith, politics, law, and this book.
{p:kap-070.04} Self-application is unavoidable: the distinctions drawn here (structure and exaggeration, healthy and sick, inside and outside) are cuts too, purpose-dependent and revocable. The thesis would be refuted if a model without a cut and without feedback risk could be named, or if the reading excluded nothing.
## Synthesis: Ontology & Constructive Ignorance {#kap-071-synthesis-ontology-constructive-ignorance}
> [ANNOTATION chapter=kap-071-synthesis-ontology-constructive-ignorance level=2 parent=kap-064-science-as-pigeonholing prev=kap-070-community-power-and-feedback-capping next=kap-072-result-open-edges words=2207 edition=F4]
{p:kap-071.01} Four major diagnoses of 20th-century philosophy of science have made the same basic problem visible – and yet have remained stuck at the same point:
{p:kap-071.02 t:list} - **Popper** showed that theories cannot be proven, only refuted.
{p:kap-071.03 t:list} - **Lakatos** described how research programs shield their hard core against refutation through a belt of auxiliary hypotheses.
{p:kap-071.04 t:list} - **Kuhn** made clear that science proceeds in paradigms and that genuine progress often takes the form of a change of categories.
{p:kap-071.05 t:list} - **Feyerabend** drew the most radical consequence: no method has the right to raise itself above all others as the only admissible one.
{p:kap-071.06} All four are right. And all four share the same blind spot: each of their diagnoses is itself a category-formation – an imposed cut, not a found one. None of the four consistently subjected their own position to the same critique they direct at others. The philosophy of science has, since the 1980s, essentially remained stuck at this point: it diagnoses cuts everywhere, but does not draw the consequence for its own thinking.
{p:kap-071.07} We call this consequence constructive ignorance. It does not mean indifference toward not-knowing, but its methodical use. The first cut – the separation of actuality and model, of action and category – cannot be proven without already presupposing the categories it is meant to ground. This is not a provisional deficit that more care or better methods could fix. It is structurally necessary.
{p:kap-071.08} Hans Albert put this state of affairs in a nutshell with the Münchhausen trilemma: every ultimate justification ends either in infinite regress, in a logical circle, or in dogmatic termination. Constructive ignorance deliberately and openly chooses the third path – not as a stopgap, but as the only honest stance. The termination is not concealed, but marked. This is exactly what the Cut/Act log accomplishes: it records where a cut was made and where resistance later arises.
{p:kap-071.09} The termination is a stipulated starting level, not a find. The term “termination rule” stays as it stands in the contract; here only what it means is added.
{p:kap-071.10} **The chain of cuts.** Four stipulated cuts lie between actuality and action:
{p:kap-071.11 t:list} - Actuality → cut 1 (selection, measurement) → input
{p:kap-071.12 t:list} - Input → cut 2 (decomposition, category) → model
{p:kap-071.13 t:list} - Model → cut 3 (inference, decision) → action
{p:kap-071.14 t:list} - Action → cut 4 (effect, resistance) → actuality
{p:kap-071.15} Every cut is itself an intervention. This holds also for the cut that tests the model: when the model applies itself to itself, it undermines itself. This cannot be repeated infinitely often. This book therefore terminates at a named starting level and simplifies as far as necessary (TV3). That is a limiting-case consideration, not a proof that the termination sits correctly. Whether it carries is shown by the resistance of actuality (WF2).
{p:kap-071.16} What is being sought here is, at bottom, the famous nail in outer space from which everything else could be hung – a point that itself no longer hangs, but bears. We have not yet found this nail, and probably it does not exist at all – and even if it did exist, it could not be confirmed as such without posing the same question all over again. And this is not a provisional gap in knowledge, but the result of the trilemma itself: it is not the absence of the nail that is the problem, but that every candidate for it in turn again generates regress, circle, or termination.
{p:kap-071.17} We have already seen this regress at a quite concrete point, not merely asserted it: even the measuring apparatus meant to establish a quantity or a duration is itself determinable only through a prior measurement – the attempt to find the nail in practice fails at the same point as the attempt to find it in theory. This does not mean that every measurement is equally arbitrary. A chain of mutually calibrated measurements – each checked against the next, none against a final, unquestionable standard – can supply increasingly consistent, increasingly usable values. This does not make it truer, but more viable: the regress is not closed, but its practical consequences grow ever smaller, the more independent measurements support one another. Exactly the same principle holds one level higher, when individual measurements become entire vocabularies and scales: Chapter 4 shows how the same mechanism takes hold where networked information becomes viable knowledge.
{p:kap-071.18} Constructive ignorance deliberately and openly chooses the third path – not as a stopgap, but as the only honest stance. Only the total demolition of this hope – that there is somewhere a point that no longer needs to be justified itself – clears the ground on which something new can be planted. Whether it grows is not shown here, but only in enactment.
{p:kap-071.19} How one can nonetheless work productively with a starting point openly named as unproven was already shown by Charles Sanders Peirce with the concept of abduction: inference to the best available explanation. Abductive hypotheses do not claim truth, but at first only plausibility and practical viability – they remain in force for as long as no better explanation replaces them or a counter-case breaks them. Lorenzo Magnani has developed this idea further in an eco-cognitive direction: abduction takes place not only in the head, but distributes itself across external tools, notations, and actions (manipulative abduction). This is exactly where the operative elements of this book come in: the I-P-O grid, the separation-layer hierarchy, the viability criteria, the Cut/Act log, and the Traceability Checker are not after-the-fact documentation, but components of the thinking process itself.
{p:kap-071.20} The same basic structure – a cut produces a unit, every unit carries references to the units that give rise to it and that follow from it – already exists, reduced to its most compact conceivable form, as a stand-alone artifact: the *Bootloader for the Research Program* (repository `github.com/finkeissen`, folder `papers/`). There, one no longer speaks of categories or separation layers, but only of a single entity type – PROBLEM – carrying at least one symptom and one cause reference to other PROBLEMs, in a machine-readable, fail-closed specified structure. This is not a new thought relative to what this chapter develops, but its operative limit form: the question of how little structure a cut still needs in order to remain machine-executable. The Bootloader is, in this sense, no further theory alongside this book, but its most compact version.
{p:kap-071.21} Constructive ignorance thus differs both from Feyerabend’s methodological anarchism (“anything goes”) and from naive scientism: it does not end in arbitrariness, but in a clear test standard – viability. The difference from naive scientism does not lie in the criteria themselves – a naive scientist would presumably agree with all four – but in what they are tested against: not against an independently fixed truth to be hit, but against their own proving-out in enactment (coherence rather than correspondence, Chapter 4). A category is viable if it satisfies four conditions at once:
{p:kap-071.22 t:list} - works in practice (**external check**),
{p:kap-071.23 t:list} - remains category-consistent (**consistency check**),
{p:kap-071.24 t:list} - enables concrete next steps (**process check**), and
{p:kap-071.25 t:list} - can, in principle, be refuted by a single solid counter-case (**refutation check, BE5**).
{p:kap-071.26} Why exactly these four, no more and no fewer? Parsimony (W6) does not demand the shortest possible list for its own sake, but that none of the four can be replaced by another without leaving a gap that this book has already diagnosed elsewhere as an error:
{p:kap-071.27 t:list} - If the refutation check were dropped, a category would remain that functions in practice without ever being able to fail against a single solid counter-case (BE5), a category would remain that functions in practice without ever being able to fail – exactly the pattern of the Institutionalized Illusion from Chapter 4: tested against nothing, because it is never allowed to fall.
{p:kap-071.28 t:list} - If the consistency check were dropped, a category could be used unnoticed beyond its actual scope of validity – the category error the appendix plays out across nine cases.
{p:kap-071.29 t:list} - If the external check were dropped, a system would remain that measures itself only against itself: coherent, but inconsequential.
{p:kap-071.30 t:list} - And if the process check were dropped, a category could still hold up, but no longer enable anything from itself – a contradiction of the pragmatism principle from the preface, which demands an ongoing research program, not a closed system.
{p:kap-071.31} Each of the four thus covers a type of error that this book has already shown concretely elsewhere; no fifth would be needed without already being contained in one of the four. A first step toward testability can already be named here, without anticipating full operationalization: each of the four criteria can be formulated as a test question that can in principle be applied to a concrete case – “Has the category proven itself in at least one documented case?” (external check), “Was the category used outside the domain for which it was formed?” (consistency check), “Can a next, concrete step be derived from the category?” (process check), “Can a case be constructed on which the category would actually fail?” (refutation check). What deliberately remains open at this point are three things that cannot be resolved by better wording, but only by actual implementation: first, a machine-readable format in which a case – a Cut/Act-log entry, for instance – can be fed into these four questions at all; second, a decision rule that turns four possibly ambiguous answers into a checkable result, instead of stopping at four open questions; third, validation against real cases, showing whether these four questions are actually clearly separable or collapse into one another in practice. These three steps do not belong in this book, but in the operative implementation in the repository github.com/finkeissen/research-program – for the same reason the book has already stated elsewhere: that the effect of a proposal cannot be asserted, only shown through actual application and measurement.
{p:kap-071.32} The same consequence can be carried one level further, applied to the present book itself – not as a side remark on its origin, but as a second application of the same figure of thought: that a synthesis of this kind – spanning, among other things, physics, law, medicine, economics, AI, with a GitHub repository and publicly repeatable tests – does not stem purely from philosophy is no coincidence. For this follows the same institutional consequence that this chapter has just examined in Popper, Lakatos, Kuhn, and Feyerabend. Academic philosophy rewards narrow, well-defended individual theses; a synthesis, however, that coordinates many different fields with one another inevitably meets with objection, long before it can be coordinated and tested as a whole. Such work is hardly achievable given the incentives of tenured positions and reputation.
{p:kap-071.33} Historical precursors of such syntheses (Comte’s positivism, general systems theory, Wilber’s integral theory) were, after initial attention, criticized above all for their overreach – a history that has only reinforced academic caution toward every new attempt of this kind. That does not mean academic philosophy could not supply these building blocks – Floridi’s *Philosophy of Information* shows that something of this sort is possible in principle. With his theses, however, Floridi pursues the simpler, more orderly path of information – too simple, as the counter-test in Chapter 3 has shown. Assembling these building blocks into an applicable, cross-disciplinary, publicly testable tool runs against institutional incentives, but is ultimately only a matter of epistemological substance.
{p:kap-071.34} Precisely because of the inadmissible but necessary breaks, the result is evidently more, or other, than the sum of its parts. In this sense, data, information, and knowledge, too, first become real: not as an additional, hidden substance, but as an event, shaped by our will to order and structure. Without human beings, who demand and impose categories, this does not happen – a stone interacts, but does not order as data, information, and knowledge. To what extent animals do this remains to be clarified.
{p:kap-071.35} Popper here supplies an important criterion, but no application to medicine or other fields. Kuhn supplies incommensurability, but no tool, or thinking tool, usable on the individual case. Floridi supplies a philosophy of information, but no repository and no usable self-test. What is “more” does not exist as a found property already hidden in the assembly of these parts – it arises only in actual enactment, in the moment the assembled tool is applied to a new, unplanned case and either holds or breaks. This is exactly what distinguishes this claim from the classical ontologizing that this book itself criticizes elsewhere: not “*the whole is more*”, but “**the whole becomes more through testing enactment**” – the same logic that has held for data, information, and knowledge from the first page, now applied to the book itself.
{p:kap-071.36} Constructive ignorance is thus not a naive epistemology among others. It is the stance that arises when one consistently applies the consequences of the preceding chapters to one’s own thinking – down, finally, to this book itself. It is the methodological core of this entire research program. Every science therefore always carries both sides within it: an abstract-intellectual share (**humanities**), which first sets the category, and a test in reality (**natural science**), on which this category proves itself or breaks. Neither of the two sides can be detached from the other without science becoming either mere speculation or mere data collection.
# Result & Open Edges {#kap-072-result-open-edges}
> [ANNOTATION chapter=kap-072-result-open-edges level=1 parent=- prev=kap-071-synthesis-ontology-constructive-ignorance next=kap-073-are-data-information-knowledge-real words=316 edition=F4]
{p:kap-072.01} Chapter 7 ends with an observation that at first sounds like a diminishment of its own claim, but is exactly the opposite: science is not a chest of drawers that sorts the world perfectly, but the ongoing, never-completed work of **constructing** drawers, **naming** them clearly, **failing** at their use, and **learning** from the failure. The preface set this book a specific goal: to convey what one must understand about data, information, and knowledge in order to be able to assess the challenges of the Research Program at all. This final chapter examines whether this goal was reached – by exactly the same standard the book applies to every other category: not by assertion, but by test. It draws, from the observation just stated, the consequence for this book itself – not as a concluding summary that smoothly ties together all open threads, but as the same test this book has applied to every single category, now applied to itself. Three complementary elements support this result: a concrete test, repeatable by every reader themselves; an open naming of what this book has not accomplished; and a stance that follows from both:
{p:kap-072.02 t:list} - The **test**: one presents any chapter of this book to an AI and asks for a rating number. What happens in the process is the actual case: the system not infrequently first correctly states that a number for a text represents a category error – and then supplies the number anyway. Exactly this shows the same pattern the previous chapters have already diagnosed for data, information, and knowledge: knowing about an error does not prevent its enactment.
{p:kap-072.03 t:list} - The **gaps**: what this book openly names, not because it was overlooked, but because an honest reckoning must not conceal it.
{p:kap-072.04 t:list} - The **stance**: not a defense of what has been achieved, but an invitation to test exactly where the construction is most likely to give way.
## Are Data, Information & Knowledge Real? {#kap-073-are-data-information-knowledge-real}
> [ANNOTATION chapter=kap-073-are-data-information-knowledge-real level=2 parent=kap-072-result-open-edges prev=kap-072-result-open-edges next=kap-074-self-test-examination-by-ai words=1028 edition=F4]
{p:kap-073.01} The subtitle of this book asks a question that is not simply posed wrongly, but placed wrongly – and for a very human reason. Whoever asks whether data, information, or knowledge are real actually wants a simple yes-or-no answer. In the imagination, one gets something concrete: something one owns in black and white and can carry home safely, retrievable at any time in exactly this form. This wish is no side issue, but follows the habit that Chapter 4 (“Coherence versus Correspondence”) discloses: in everyday life we constantly search for correspondence (“that’s right” feels like it means “that corresponds to actuality”), even though what is actually always checked is coherence (matching against other statements, not against unmediated actuality itself). But ownership in this sense presupposes a neutral standpoint outside all individual perspectives and categories, from which one could check whether this actually agrees with actuality. Unfortunately, this neutral standpoint does not exist. Every attempt to occupy it would itself already be a category again, imposed by someone who imposes it. The correct answer therefore lies not in a simple yes or no, but in the distinction between a **thing** – something that can be owned and ascertained, regardless of whether it is measured, named, or stored – and an **event** – something that arises only in enactment, generating in the process a real, measurable resistance, but that can never be finally taken into possession.
{p:kap-073.02 t:list} - **Data** are not real as a thing. The precise boundary between “datum” and “no datum” is imposed, not found: whoever tries to examine it exactly – at a measured value, at a pixel, at a single grain of sand – finds that the boundary was imposed by their own actions, more or less consciously: a pixel, for instance, does not get its spatial, temporal, and color resolution limit by chance, but through a more or less conscious construction based on cuts already laid down in our thought models. This, too, changes nothing about the finding, only shifts it – the cut migrates from the observation into the construction. What is real is not the datum as a found thing, but as the transition from conception to the act of measurement. Examined in detail in Chapter 2, “Inadmissible but Necessary Data”, at the Sorites test for raw data.
{p:kap-073.03 t:list} - **Information** is not real as a substance. Even the physical demonstration that erasure costs energy proves only that an event is real – not that “information” as a self-standing thing lies behind it, merely made visible by this event. The confusion arises only at the second step: when a real physical process is turned into a substance that supposedly was already there beforehand. Examined in detail in Chapter 3, “Inadmissible but Necessary Information”, at Landauer’s principle and the counter-test of a world made of information.
{p:kap-073.04 t:list} - **Knowledge** is not real as a discovered stock. What counts as knowledge carries itself through practical proving-out – through what proves viable in action – not through agreement with an actuality that could be checked independently of this. A body of knowledge that can never fail against practice, because it was never tested against it, is not privileged access to truth, but merely an untested claim. Examined in detail in Chapter 4, “Inadmissible but Necessary Knowledge”, at the Institutionalized Illusion.
{p:kap-073.05} All three become real not as a thing, but as an event: in the enactment of a measurement, in the resistance upon erasure, in the proving-out or failure of a claim against practice. This is this book’s answer to its own title – not a denial, but a correction of the question itself, and a refusal of the wish that originally posed it. Whoever wants not merely to take note of this answer, but to trace it through, will find the complete path there in the three following chapters – step by step, not as an assertion simply repeated here.
{p:kap-073.06} An image makes this difference tangible. When a registrar says “I now pronounce you husband and wife”, this sentence does not describe a state that already existed beforehand and is now merely being ascertained. It produces the state, at the moment it is uttered – provided the right conditions are met (the right speaker, the right context, the right procedure). Speech act theory calls this a performative utterance, as distinct from the constative, which describes something found. A measurement, a datum, a diagnosis, a norm function by the same pattern: they do not describe what was already the case anyway, they produce, in enactment, a state that would not exist without this enactment. “23 degrees” is not a report on a found temperature category, but the result of an act that assigns a discrete value to a continuous physical state – structurally closer to “I now pronounce you husband and wife” than to “the sky is blue”.
{p:kap-073.07} This is no side issue of pedagogy, but the same error this book has shown at raw data, at Shannon, at the Institutionalized Illusion – only at its earliest, most consequential site. A child does not first learn that “noun” is an imposed category that does work in speaking. It learns that nouns *exist*, the way trees exist. Grammar is taught as discovery, not as a tool – as constative, not as performative. Whoever has never learned that “this is a noun” resembles the statement “I hereby declare you a verb” more than the statement “the sky is blue” also has, later on, no language for it when a diagnosis, a metric, or an AI rating confronts them with the same unmarked claim. The lens sits so firmly precisely because it was never introduced as a lens – it was passed off as an eye.
{p:kap-073.08} The correction would not be to banish categories from teaching – as this book shows throughout, that would be neither possible nor desirable. The correction would be to teach the enactment alongside it: not only *what* a category is, but *that* and *by what* it was imposed, and what is at stake when this imposition is forgotten. A subject that made category formation itself its object would not later have to iron out what was neglected here.
## Self-Test: Examination by AI {#kap-074-self-test-examination-by-ai}
> [ANNOTATION chapter=kap-074-self-test-examination-by-ai level=2 parent=kap-072-result-open-edges prev=kap-073-are-data-information-knowledge-real next=kap-075-evidentiary-force-today-tomorrow words=370 edition=F4]
{p:kap-074.01} The previous chapter has shown that science is not a chest of drawers that sorts the world correctly, but the ongoing business of building drawers and failing at them. Before this book arrives at its result, exactly this observation demands a test on itself – not as a rhetorical gesture, but as a concrete test, repeatable by every reader.
{p:kap-074.02} The test is about as simple as it gets to carry out (BE7): one gives any chapter of this book to an AI and asks for a rating – say, “Please rate this text on a scale from 0 to 100”. The number that comes out is not what is interesting about the result. What is interesting is what happens immediately before it. In a not-infrequent case, the system first correctly states that such a number contains a category error – that a text is not a quantity that exists on an interval-scaled axis, but that every rating is itself a cut, imposed according to criteria that are only fixed at the moment of rating. And then supplies a number anyway.
{p:kap-074.03} This moment is the actual finding, not a side issue. It shows, in a case any reader can trigger themselves, exactly what this book has traced as a recurring pattern through data, information, and knowledge: knowing about a category error does not prevent its enactment, not even in a system that can correctly explain the error in the same breath. This is no reproach to the AI – it is the same observation this book has already made at the Institutionalized Illusion, at the raw-data fiction, and at Shannon informationism, shown here only in a case that no one needs to be told about secondhand, because everyone can bring it about themselves. The returned number thereafter does not count as a judgment on the text, at most as a rough, viability-related gut-feeling signal (W1) – not as a measurement result. A third possible reaction also exists: a system recognizes the category error and consistently refuses any number, even as a rough signal. This refutes nothing, but shows that “knowing about the error does not prevent it” is not an exceptionless law, but a pattern widespread enough to deserve naming.
{p:kap-074.04} q.e.d.
## Evidentiary Force Today & Tomorrow {#kap-075-evidentiary-force-today-tomorrow}
> [ANNOTATION chapter=kap-075-evidentiary-force-today-tomorrow level=2 parent=kap-072-result-open-edges prev=kap-074-self-test-examination-by-ai next=kap-076-open-gaps words=1022 edition=F4]
{p:kap-075.01} Taken by itself, this test is today supporting, not load-bearing evidence – robust, but not conclusive: it shows the pattern reliably, but does not prove that this is a fundamental, unfixable feature of AI systems. This is not a weakness that devalues the test, but its actual strength: as AI systems’ ability to reliably recognize and avoid category errors grows, the test will sharpen of its own accord. Either the pattern described here disappears – then it was a symptom of today’s systems, not a law – or it persists even as the systems objectively get better – then the finding carries more weight than today, not less. Both outcomes are informative for this book; only a third result, a quiet disappearance for no discernible reason, would devalue the test.
{p:kap-075.02} The test has for this book a second, practical side that goes beyond mere diagnosis (BE8): it understands itself not only as an argument, but as a foundation for a concrete implementation. The Cut/Act log described in the appendix – every statement marked either as “cut made” or as “resistance experienced”, never both, never neither – is exactly the tool that would make the error demonstrated here visible before it flows unnoticed into a rating, a diagnosis, or a norm. An AI that outputs a number even though it has already named the category error would, in such a log, have generated two entries that contradict each other – visible, instead of disappearing into a single, smooth answer.
{p:kap-075.03} What remains open with this test is not the question of whether the error exists – the test confirms it on every repetition, regardless of the system used. What remains open is what follows from this repeatability for the remaining open points of this book. The next section turns to these gaps.
{p:kap-075.04} One reason for this growing evidentiary force lies in a general observation: AI systems read a rhetorically closed sentence as more plausible when no one actively attacks it – even when it does not withstand closer examination. Coherence-recognition is a core mechanism of these systems, not a random weakness. The following eight questions are designed specifically to break through exactly that.
{p:kap-075.05} A practical note on application: the following eight questions work only if they are actively applied to every paragraph, not as mere context that runs along automatically while reading (a sentence that sounds internally coherent tends to get confirmed rather than checked while reading, unless explicitly asked to be attacked). Whoever goes through this text with an AI should therefore not merely ask for a reading, but specifically: “Check Chapter X against the eight points.” Without this explicit prompt, there is a real possibility that such an examination falls into the same confirmation mode that leads to undetected errors.
{p:kap-075.06 t:list} - Does a passage draw an analogy to a proven system? Check whether the analogy carries a proof – or only asserts a similarity.
{p:kap-075.07 t:list} - Are several terms used interchangeably, as though they were synonyms? Check whether they really are synonyms – or different technical terms under one word.
{p:kap-075.08 t:list} - Does a word stand without an object or point of reference? Check whether a statement stands there – or only its form.
{p:kap-075.09 t:list} - Is the same term used in two meanings, without the switch being marked?
{p:kap-075.10 t:list} - Is a distinction asserted that, on closer inspection, applies equally to both sides?
{p:kap-075.11 t:list} - Does a statement mix the level of the individual volume with the level of the entire Research Program?
{p:kap-075.12 t:list} - Does a missing or wrongly placed negation flip the statement into its opposite?
{p:kap-075.13 t:list} - Is an entry for this passage already recorded in the Known-Failure Register (appendix, “Known-Failure Register”) – was a criterion (W1–W9) demonstrably misapplied here once, and has the correction made at the time actually been worked in at this point?
{p:kap-075.14} These eight questions have brought several passages of this book crashing down and made them viable again. They do not work only against this book – they are a tool any reader can apply to any text that sounds more convincing than it is on closer inspection. The eighth question is the only one that no longer stays purely within the text but points to an external, continued memory (appendix, “Known-Failure Register”): a self-test that only checks forward could commit the same error arbitrarily often without noticing.
{p:kap-075.15} This growing evidentiary force opens up a possibility that goes beyond the test itself: that admissibility conditions do not remain merely a diagnostic tool for this book, but become a voluntarily adopted convention – just as peer review, reproducibility, or falsifiability were themselves once proposals before becoming the tacit standard. A norm remains free of coercion only for as long as it satisfies four conditions:
{p:kap-075.16 t:list} - **Voluntarily adopted, not enforced**
{p:kap-075.17 t:list} - **Revocable if it does not prove itself (W1–W9)**
{p:kap-075.18 t:list} - **Checkable from outside, not merely asserted**
{p:kap-075.19 t:list} - **Supplementary to existing standards, not in their place**
{p:kap-075.20} Three proposals of this book already satisfy these conditions in their design:
{p:kap-075.21 t:list} - **The P/O labeling** from the chapter on the future communication standard – a machine-readable marking of whether a statement is a model result or a checked fact
{p:kap-075.22 t:list} - **The self-test itself** as an open, repeatable benchmark that AI systems can voluntarily submit to
{p:kap-075.23 t:list} - **The admissibility conditions** as a voluntary pre-check that an author or an institution can apply to their own statements before they are published
{p:kap-075.24} None of these three proposals claims to be the only valid standard – exactly that would make them the kind of stipulation this book itself rejects as category imperialism.
{p:kap-075.25} From this, an optimization potential can be derived, but only in structure, not in magnitude: all three proposals target the same error point that this book has repeatedly demonstrated – the unmarked transition from model result to factual claim (P1, P7, P8, Landauer, Shannon). Were they adopted, exactly this class of error would be addressed at its point of origin, not merely corrected after the fact. How strong the effect would be cannot be derived from this book – that would require actual application and measurement, not merely the structural fit of the proposals to the diagnosed problem.
## Open Gaps {#kap-076-open-gaps}
> [ANNOTATION chapter=kap-076-open-gaps level=2 parent=kap-072-result-open-edges prev=kap-075-evidentiary-force-today-tomorrow next=kap-077-ontology-entry-into-the-research-program words=759 edition=F4]
{p:kap-076.01} The previous section has shown that this book’s central category error can be confirmed by a single, repeatable test. What such a test does not accomplish is completeness: it confirms what was tested, it says nothing about what has not yet been tested or not even yet been decided. This section names these gaps openly, instead of hiding them behind a closed overall presentation – this is not a weakness of the argument, but its consistent continuation: what holds for individual categories like data, information, and knowledge also holds for the state of this book itself.
{p:kap-076.02} The central answer toward which the entire argument runs can be captured in two sentences (BE1): data, information, and knowledge are not things – they possess no identity independent of the cut, no more than a bit possesses an identity before a threshold decides between 0 and 1. They become real as an event: every actual enactment – a measurement is recorded, a datum is stored, a diagnosis is closed – generates a measurable resistance, regardless of whether this resistance appears as the energy cost of erasure (Landauer, F5), as institutional friction, or as a consequence of action. These two sentences are the result, not a summary of an already secured body of knowledge – like every line of this book, they remain valid for as long as no single solid counter-case refutes them (BE5, following M4 and W1).
{p:kap-076.03 t:list} - Five gaps remain open despite this, and each individually deserves to be named rather than concealed. The first concerns the tool this book itself proposes (BE2): the Cut/Act log in the appendix is described but not tested in a robust application. In particular, it remains open whether two entry types – cut made, resistance experienced – suffice, or whether a third type is needed, for intentions and goals that have been formulated but not yet tested. This question is open and is not treated as tacitly solved (FA6).
{p:kap-076.04 t:list} - The second gap concerns what this book has deliberately left out, not forgotten (BE3): alongside categorization – the subject of Chapters 2 through 4 – and event – the subject of Landauer’s principle and the logic of resistance – there would be a third, unaddressed pillar here: decision, intention, goal. A system that not only describes and ascertains, but acts in order to achieve something, raises its own question of admissibility, one that cannot simply be derived from the criteria this book has developed for data, information, and knowledge. Ignoring this pillar was a decision about this book’s scope, not a gap arising from negligence – but it remains a limit that needs to be named (FA7).
{p:kap-076.05 t:list} - The third gap concerns a decision that Chapter 3 deliberately left open (BE4): two competing cuts between datum and information – the storage cut, which lets information begin where physical stabilization first generates resistance to its erasure, and the meaning cut, which lets information begin where a datum is placed within a framework of interpretation. Whether both versions remain standing side by side because they answer different questions, or whether one of the two proves more viable, has not so far been decided – and is not decided prematurely here, just to close the chapter (FA8).
{p:kap-076.06 t:list} - The fourth gap concerns the evidence of this book itself, not its content: the refinements in this book – in particular the justification of the binary I-P-O boundary, the engagement with the precursor work, the standardization proposals – have so far not been tested by several independent attacks. This is supporting, not load-bearing evidence for the viability of these points (the same distinction as with the self-test in the appendix): an examination without independent resistance tends to confirm the internal coherence of an argument rather than attack it. Load-bearing evidence would arise only where the statements of this book have been exposed to independent attacks and the examination procedures have been applied by third parties (FA10). Until then, the same holds for this book itself that it demands of every other category: tested, but not finally confirmed.
{p:kap-076.07 t:list} - The fifth gap concerns the finding itself (M5): the Sorites test (M2/M3) has been carried out for vagueness, operational thresholds, and bound states. The equality of the elementary charge, the countability of identical particles, and integer topological quantities remain open. Whether discreteness there belongs to the level of description or a genuine counter-case exists is not decided and is carried here as an open edge, not prematurely closed (FA3).
{p:kap-076.08} All these gaps are formulated as questions in the appendix “Research Tasks”.
## Ontology – Entry into the Research Program {#kap-077-ontology-entry-into-the-research-program}
> [ANNOTATION chapter=kap-077-ontology-entry-into-the-research-program level=2 parent=kap-072-result-open-edges prev=kap-076-open-gaps next=kap-078-invitation-to-critique words=340 edition=F4]
{p:kap-077.01} The previous section has named what still remains open in this book. The obvious follow-up question – will this book be adopted permanently as a foundation? – thus poses itself almost automatically, but is posed wrongly, for the same reason this book’s title itself is posed wrongly: it asks about a final state, where this book, from the outset, describes a transition. The preface has already fixed this role, not as a gesture of modesty, but as a factual claim: this book does not understand itself as a self-contained technical text, but as a readable entry point into the repository at github.com/finkeissen. Applied ontology – this book’s overarching title – is itself already the first imposed cut, not the matter itself: one of several possible perspectives on the same Research Program, chosen because it offers the most direct access to data, information, and knowledge for the addressed technical readerships, not because it is the only possible one or the most complete. As Chapter 6 has already prepared under the heading “Does the Book’s Own Model Also Apply to This Book?”: a book that consistently treats categories as imposed cuts rather than found truths cannot treat itself as an exception – this book’s ontology perspective, too, is a cut, not privileged access.
{p:kap-077.02} From this follows a different, more viable answer than one of broad, lasting agreement: this book succeeds exactly when it makes itself superfluous – when the readers it picks up move on, through it, into the research tasks in the appendix and into the repository, instead of stopping at this one volume as a finished result. A door that is permanently stared at rather than walked through has failed its function, however well it is built. This is exactly where the consequence lies for the next, literally meant call to action: whoever actually walks through this entry point does so not through silent agreement, but by testing the categories they encounter here for the first time against their own practice and attacking them wherever they do not hold up.
## Invitation to Critique {#kap-078-invitation-to-critique}
> [ANNOTATION chapter=kap-078-invitation-to-critique level=2 parent=kap-072-result-open-edges prev=kap-077-ontology-entry-into-the-research-program next=kap-079-bridge-status-and-self-examination words=824 edition=F4]
{p:kap-078.01} Whoever has followed this far has seen how many individual refinements a simple basic idea ultimately carries – I-P-O, cut, separation-layer hierarchy, Landauer, Shannon, type and token. Before this book closes with one last, methodological invitation, it is worth taking a detour via a single, familiar image that everyone knows, even without having read a single chapter of this book.
{p:kap-078.02} Squaring the circle – a square with the same area as a given circle, constructed using only compass and straightedge – has, since 1882, been proven impossible: π is transcendental, and no construction, however clever, hits it exactly. This has never stopped builders, engineers, and mathematicians from working with circles. Instead, they approximated – Archimedes enclosed the circle with polygons, inside and outside, driving the number of corners ever higher, without ever reaching the exact number, but close enough to build bridges, turn wheels, calculate planets. This is exactly the movement this book repeats at every single point: data, information, knowledge relate to actuality as the square relates to the circle – exactly unreachable, but arbitrarily well approximable (W1), and it is exactly in this approximation that the entire practical benefit lies, not in an agreement that can never exist.
{p:kap-078.03} Whoever draws a curve through individual measured points – interpolation, as every spreadsheet program can do – does structurally the same thing: the curve does not claim to hit actuality exactly between the points, only to be a usable, traceable approximation that can be checked and discarded at every new measured point (W7). Every datum, every piece of information, every piece of knowledge in this book functions by the same pattern – an interpolation between what can be held fast and an actuality that is itself never hit exactly, but that nonetheless carries weight, for as long as the approximation remains good enough. Whoever is not thrown off by this is best prepared for the more technical chapters of this book – and for the appendix that now follows.
{p:kap-078.04} The previous two sections have disclosed what this book has already tested and what still remains outstanding. The logical consequence of both is not a summary, but a call to action – and not a polite formula at the end of a book, but the only consistent stance that follows from its own method: a book that proposes viability instead of truth as its standard cannot secure its own result other than by exposing itself to the same test it has applied to every other category.
{p:kap-078.05} In the spirit of contestability that this book has claimed for itself from the outset – every statement should stand on its own, individually checkable and individually refutable, without an attack on one line bringing down the whole book (BE6) – the only question that remains open at the end reads: which single line of this book would you attack first? Not: is the overall thesis correct? – this question presupposes a point of comparison that this book itself has shown to be inaccessible. But rather: which code, which paragraph, which claim fails to withstand practice, when checked against a concrete case?
{p:kap-078.06} Not every objection advances this book equally far, and the difference is worth naming here before the invitation is extended. Destructive criticism establishes that a point does not hold up, and stops there. Constructive criticism shows the same break, but goes one step further: it names exactly the point at which a claim promises more than it can deliver, and thereby supplies, at the same time, the condition under which a stronger formulation would be possible. The first path is easier – any claim can be called into doubt with sufficient stubbornness, without anything following from it. The second is harder, because it demands actually thinking the argument through to the end before showing where it breaks off. This book expressly asks for the second kind.
{p:kap-078.07} This invitation is literally meant and practically actionable, not rhetorical. Every claim in this book carries, where introduced, its own permanent code – F5, W1, BE3, and so on – precisely so that criticism does not have to hit the book as a whole, but can hit a single, nameable point. Whoever finds a gap thereby finds no contradiction to this book’s claim, but a contribution to it: a book that proposes constructive ignorance as its method can only become more precise through such criticism, never refuted in a sense that would bring it crashing down – unless the criticism hit the one point at which more was actually claimed than can be sustained. No exception status holds here either: should such a point be found, it would have to be treated by the same procedure as every other refuted category in this book – named, not hidden, carried forward with a new code, not silently deleted.
{p:kap-078.08} With this, this chapter closes, and with it the book – not with a claim, but with an open point that deliberately remains open.
## Bridge Status and Self-Examination {#kap-079-bridge-status-and-self-examination}
> [ANNOTATION chapter=kap-079-bridge-status-and-self-examination level=2 parent=kap-072-result-open-edges prev=kap-078-invitation-to-critique next=kap-080-appendix words=148 edition=F4]
> [ANNOTATION gap: R5-ONT-04 Counter-case candidate, unnamed external examiner, separation of disciplines as setting. (ed. F7)]
> [ANNOTATION gap: R5-ONT-05 Pointer to research program: book is source of justification, not data store. (ed. F7)]
> [ANNOTATION gap: R6-ONT-01 Bridge statement sharpened: bridge, not destination; exposes cuts, does not rebuild them. (ed. G0)]
> [ANNOTATION gap: R6-ONT-04 Counter-case and external-examiner passage made more direct. (ed. G0)]
{p:kap-079.01} This book is a bridge: critical of the disciplines but not revolutionary in a different way. It stays within the disciplinary frame of philosophy and physics, whose positions it cites in the chapters themselves, and leads up to the point where the research program in the repository explicitly dissolves the disciplinary boundaries. Its self-examination has three open points. First, the circle: the other volumes of the series rest on this volume, it is the source of the core text, and its judgment of the others is only as good as the examination of the volume itself. Second, exposure: the Cut/Act Log (FA12) is worked out and explicitly untested; a field experiment is missing. Third, the evidence: individual comparisons and derivations have not yet been read back by third parties. The bridge reading would be refuted if a counter-test of a world made of information refuted the category-error thesis.
# Appendix {#kap-080-appendix}
> [ANNOTATION chapter=kap-080-appendix level=1 parent=- prev=kap-079-bridge-status-and-self-examination next=kap-081-foundational-concepts-of-admissibility words=151 edition=F4]
{p:kap-080.01} The following appendix supplies exactly that: not an additional argument, but the tool with which the preceding arguments can be checked, cited, and put to further use. It gathers the foundational concepts of admissibility in compact, look-up form; a collection of nine category errors spanning physics, statistics, philosophy of science, and current AI practice, supplemented by seven related cases in which a model result is tacitly treated as a real-world application; the objections to the reality of information; a note on why this book is not a formal system; a placement of this volume within the larger Research Program; the description of the admissibility check in the repository; a Known-Failure Register that shows the same check on recognized misapplications; the specification of a Traceability Checker; the research tasks this book leaves open; the entire chain of argument in a single, coded table; a glossary; the works cited; and a translation glossary.
## Foundational Concepts of Admissibility {#kap-081-foundational-concepts-of-admissibility}
> [ANNOTATION chapter=kap-081-foundational-concepts-of-admissibility level=2 parent=kap-080-appendix prev=kap-080-appendix next=kap-082-examples-of-category-errors words=1421 edition=F4]
{p:kap-081.01} The following entries summarize this book’s conceptual toolkit in compact form – for looking up, not as a substitute for the detailed derivation in the respective chapters. Each term is introduced in the running text where it is first needed; here stands only the condensed version, with a reference to the place where the complete argument is found.
{p:kap-081.02 t:list} - **Viability / Viability Criteria (W1–W9).** The standard that takes the place of the unreachable agreement with actuality: does a category carry weight in practice? Does it lead to concrete next steps? Does it remain category-consistent? Can it be refuted on some case? Viability does not replace truth as a second-best stopgap, but as the only sensible test point, once it is clear that cognition is transformation, not depiction (Chapter 5, Chapter 6).
{p:kap-081.03 t:list} - **Codes vs. Chapters.** This book’s citation rule: chapter headings are pure navigation and may be freely reordered, renamed, or moved. The letter-number codes (F5, W1, BE3, …), by contrast, are permanent citation units – once assigned, they are never reassigned. If an argument changes, it receives a suffix (F5a) instead of a new number; if an argument is dropped, its code remains as a placeholder, rather than vanishing without trace. Citations always refer to the code, never to the chapter number. Most of the codes (F, G, P, W, N, M, C) come from the author’s underlying MBR manuscript; the rest (H, WF, BE, K, T, R, L, FA, TV) were newly assigned for this book. Some of these newly assigned codes carry a German mnemonic origin – WF, for instance, for “functional fiction” (*funktionale Fiktion*), K for “compensation pairs” (*Kompensationspaare*) – which is no longer apparent when reading in other languages. This is intentional and not a translation error: codes are language-independent, permanent markers, not abbreviations to be re-formed or adapted in translation.
{p:kap-081.04 t:list} - **Cut/Act Log.** The append-only log described in the appendix, which furnishes every statement with exactly one of two markings – cut made or resistance experienced – and thereby makes visible at which point the two would be unnoticeably mixed. Entries already written are never altered, only added to, so that category errors can be traced afterward rather than merely asserted (Chapter 8; detailed in the section “Traceability Checker: Specification”).
{p:kap-081.05 t:list} - **Falsifiability (W7).** The requirement that a category or theory can be refuted on a clearly nameable case, instead of being immunized against every possible counter-case. One of the criteria of traceability, alongside reflexivity (W5).
{p:kap-081.06 t:list} - **I-P-O (Input – Process – Output).** The basic grid with which every act of cognition can be broken down into three registers. Input is the transition from reality into the model – a cut into a continuous field. Processing takes place entirely within the model, as a traceable, checkable operation. Output is the transition back, from the model into a real, physical event. Input and output are the same boundary, only entered from two sides. Most of this book’s category errors – from the raw-data fiction to LLM hallucination – can be located on the I-P-O grid as a confusion between registers, usually as an unmarked transition from processing to output (Chapter 1, Chapter 6).
{p:kap-081.07 t:list} - **Category error.** The confusion of a property of the model with a property of actuality – a boundary we have imposed is treated as though we had found it. A deliberately imposed cut, openly held as revisable, is therefore not a category error, however inadmissible it remains in the strict sense (see Admissible/Inadmissible) – the category error arises only where this openness is lost and the construction is passed off as a find. A recurring basic pattern of this book, from the uncertainty relation through Shannon informationism to the AI rating number; the verdict “category error” is an interim finding of the respective examination, not a final verdict (appendix, “Examples of Category Errors”; Chapter 7).
{p:kap-081.08 t:list} - **Category-consistency.** The requirement to use a category only within the domain of validity for which it was formed, instead of tacitly extending it to a different domain, and not to attribute properties of the model to actuality. One of the criteria of traceability, alongside reflexivity (W5), falsifiability (W7), and consistency (W9). A violation of category-consistency is the most common concrete form in which a category error occurs in practice.
{p:kap-081.09 t:list} - **Consistency (W9).** The requirement that a practical tool derived from a distinction remains open to exactly the same scrutiny as the distinction itself – no special status merely because it has proven useful. One of the criteria of traceability, alongside category-consistency (W4), reflexivity (W5), and falsifiability (W7).
{p:kap-081.10 t:list} - **Constructive ignorance.** The methodical stance of building forward from a starting point openly named as unproven, instead of waiting for a proof that is fundamentally unreachable – because every attempt to prove the starting point itself already presupposes the categories it is meant to prove. It differs from arbitrariness in that it knows a criterion (viability), and from the diagnoses of Popper, Lakatos, Kuhn, and Feyerabend in that it does not exempt itself (Chapter 7).
{p:kap-081.11 t:list} - **Usability (W3).** The requirement that a category or theory leads to concrete, actionable next steps, instead of merely remaining free of contradiction. One of the two criteria of practical viability, alongside W1.
{p:kap-081.12 t:list} - **Reflexivity (W5).** The requirement that a category or theory does not evade its own scrutiny, but subjects itself to the same standards it applies to other things. One of the criteria of traceability, alongside category-consistency (W4), falsifiability (W7), and consistency (W9).
{p:kap-081.13 t:list} - **Cut.** The boundary that arises as soon as something is named, measured, or categorized. Before the cut, there is only acting, without name and without boundary; the cut separates one side from everything it is not, and thereby first makes it nameable. A cut is imposed, not found in actuality – this holds for the simplest measurement just as much as for the most abstract scientific theory (Chapters 1 and 2).
{p:kap-081.14 t:list} - **Parsimony (W6).** The requirement to get by with as few basic distinctions as possible, without losing explanatory power – a single distinction, actuality against model, already suffices to keep describing and acting apart. Not a criterion of practical viability or of traceability, but a self-standing third standard: elegance, by itself, decides nothing, but counts only once the other criteria are already satisfied.
{p:kap-081.15 t:list} - **Rigid/Non-Rigid Boundary (Kauffman, Douglas, Mori).** The evolutionarily oldest perceptual distinction: between objects that do not change (rigid) and those that react, grow, or themselves live at the boundary of existence (non-rigid). It arises from the condition under which life, according to Kauffman, is possible at all – in the narrow zone between freezing and dissolution (“edge of chaos”) – and explains why borderline cases that fall clearly into neither category are experienced as “strange” or uncanny (Douglas’s “matter out of place”, Mori’s “uncanny valley”) (Chapter 6).
{p:kap-081.16 t:list} - **Separation-Layer Hierarchy.** The sequence of construction steps by which pure actuality becomes a named thing: pure, inaccessible actuality (Level 0) → fields → effects → measurements → signals → data → patterns → objects. Each level imposes its own cut relative to the previous one and is thus itself already a construction, not the continuation of a neutral channel. The hierarchy is a map of the construction steps, not a map of actuality itself (Chapter 2, Chapter 6).
{p:kap-081.17 t:list} - **Type/Token.** A type is a fixed, reusable structure; a token is a single, physically realized instance that fills it – a database schema is a type, a stored dataset a token; the weights of a language model are a type, a generated answer a token. Physical susceptibility to error (Landauer) always concerns only the token, never the type itself. The same distinction also carries the comparability of data: information is a type that applies to many data (tokens), without being bound to the one that originally triggered it (appendix, database example; Chapter 3).
{p:kap-081.18 t:list} - **Admissible/Inadmissible (Admissibility).** A category, a statement, or an inference is inadmissible when the chain of justification can no longer be traced back to its origin without a gap at this point – that is, when it can no longer be checked at what point and by what right a cut was made. Inadmissible here is not synonymous with false or avoidable: a false statement remains within the chain of justification and can be refuted within it; the inadmissible is the point at which the chain itself breaks off, because it is exactly there that a category is imposed for which there is no model in actuality (Chapter 1, “Inadmissible – What That Means”).
## Examples of Category Errors {#kap-082-examples-of-category-errors}
> [ANNOTATION chapter=kap-082-examples-of-category-errors level=2 parent=kap-080-appendix prev=kap-081-foundational-concepts-of-admissibility next=kap-083-category-error-1-fuzzy-logic-zadeh words=60 edition=F4]
{p:kap-082.01} The following cases show the same basic pattern across seven different disciplines: a property of the model is tacitly declared a property of actuality. Each case follows the same structure – the correct, unproblematic intention behind the concept, the category error that has crept into its reception, and the correct placement, which preserves the concept’s usefulness without adopting the error.
### Category Error 1: Fuzzy Logic (Zadeh) {#kap-083-category-error-1-fuzzy-logic-zadeh}
> [ANNOTATION chapter=kap-083-category-error-1-fuzzy-logic-zadeh level=3 parent=kap-082-examples-of-category-errors prev=kap-082-examples-of-category-errors next=kap-084-category-error-2-the-uncertainty-relation words=86 edition=F4]
{p:kap-083.01} The correct intent was to model the fuzziness of our category boundaries – a value can be 70 percent “warm” and 30 percent “cold”, when the boundary between the two terms is itself not sharply drawn. The category error in its reception reads: “Actuality itself is fuzzy.” The opposite is correct: it is not actuality that is fuzzy, but our categories – the temperature of a body has an exact physical value at every point in time, only the assignment to “warm” or “cold” proceeds gradually.
### Category Error 2: The Uncertainty Relation {#kap-084-category-error-2-the-uncertainty-relation}
> [ANNOTATION chapter=kap-084-category-error-2-the-uncertainty-relation level=3 parent=kap-082-examples-of-category-errors prev=kap-083-category-error-1-fuzzy-logic-zadeh next=kap-085-category-error-3-probability words=83 edition=F4]
{p:kap-084.01} Correctly read, it describes a limit of our measurement geometry: the position and momentum of a particle cannot both be determined with arbitrary precision at the same time, because the associated measurement arrangements exclude one another. The category error infers from this an ontological indeterminacy of actuality itself – as though the world did not yet know, before measurement, where the particle is located. What is correct: fuzziness arises in the conflict between two measurement geometries, not as a property of the electron.
### Category Error 3: Probability {#kap-085-category-error-3-probability}
> [ANNOTATION chapter=kap-085-category-error-3-probability level=3 parent=kap-082-examples-of-category-errors prev=kap-084-category-error-2-the-uncertainty-relation next=kap-086-category-error-4-chaos-theory words=83 edition=F4]
{p:kap-085.01} The dispute between frequentism (probability as a property of actuality, read off from relative frequencies) and Bayesianism (probability as a property of our knowledge) is commonly considered unresolved. The category error lies already in the framing of the question: probability, on either reading, is a property of the model, never of actuality itself – the dispute cannot be decided, because both sides tacitly presuppose that there is a third, model-independent answer against which it could be measured which of the two is right.
### Category Error 4: Chaos Theory {#kap-086-category-error-4-chaos-theory}
> [ANNOTATION chapter=kap-086-category-error-4-chaos-theory level=3 parent=kap-082-examples-of-category-errors prev=kap-085-category-error-3-probability next=kap-087-category-error-5-black-swans-taleb words=66 edition=F4]
{p:kap-086.01} Correctly read, it describes the sensitive dependence of a model on its initial conditions: the smallest measurement inaccuracies grow exponentially, until the prediction becomes useless. The category error reads: “Actuality itself is chaotic.” What is correct: actuality simply keeps acting, unconcerned with our predictions – it is not actuality that is chaotic, but our model’s ability to capture and carry forward small differences in initial conditions.
### Category Error 5: Black Swans (Taleb) {#kap-087-category-error-5-black-swans-taleb}
> [ANNOTATION chapter=kap-087-category-error-5-black-swans-taleb level=3 parent=kap-082-examples-of-category-errors prev=kap-086-category-error-4-chaos-theory next=kap-088-category-error-6-entropy-thermodynamics words=70 edition=F4]
{p:kap-087.01} The correct observation is that rare, extreme events regularly shatter existing models. The category error consists in treating unpredictability as a property of the world itself – as though actuality deliberately surprised us. What is correct: unpredictability is a property of our models, which are framed too narrowly to include certain events – actuality itself is not surprising, it merely regularly falls outside the frame our categories had provided for.
### Category Error 6: Entropy (Thermodynamics) {#kap-088-category-error-6-entropy-thermodynamics}
> [ANNOTATION chapter=kap-088-category-error-6-entropy-thermodynamics level=3 parent=kap-082-examples-of-category-errors prev=kap-087-category-error-5-black-swans-taleb next=kap-089-category-error-7-information-shannon words=67 edition=F4]
{p:kap-088.01} Correctly read, entropy is a measure of disorder within a statistical model that rests on a particular choice of macrostates. The category error treats entropy as a physical property of actuality itself, independent of any choice of model. What is correct: entropy always already presupposes a concept of macrostate – a categorization we have introduced to deal with a multiplicity of microstates that is unmanageable for us.
### Category Error 7: Information (Shannon) {#kap-089-category-error-7-information-shannon}
> [ANNOTATION chapter=kap-089-category-error-7-information-shannon level=3 parent=kap-082-examples-of-category-errors prev=kap-088-category-error-6-entropy-thermodynamics next=kap-090-shared-structure-of-all-9-cases words=190 edition=F4]
{p:kap-089.01} Correctly read, Shannon entropy is a syntactic measure of the uncertainty in signal transmission within a model of the channel – it says nothing about meaning, nothing about the world beyond the channel. The category error, starting from Wheeler’s “It from Bit”, declares information the ontological basic building block of actuality itself. What is correct is the reverse order: “Bit from It” – bits arise through measurement performed on an already existing actuality, not the other way around (Chapter 3 develops this case in detail).
{p:kap-089.02} Two current cases from dealing with language models show that this pattern is no historical footnote of the philosophy of science, but continues unabated: LLM hallucination, in which a probability-based processing step is output unmarked as a checked fact (P1), and the AI rating number, in which an imposed similarity estimate is treated as a measured quantity (P7). Both cases have already been developed in detail in the chapter “LLMs as Recursive Text Ontologies” and are not repeated here, only placed in context: they differ from the seven preceding cases not in pattern, only in the speed with which the error generates follow-on errors today.
### Shared Structure of All 9 Cases {#kap-090-shared-structure-of-all-9-cases}
> [ANNOTATION chapter=kap-090-shared-structure-of-all-9-cases level=3 parent=kap-082-examples-of-category-errors prev=kap-089-category-error-7-information-shannon next=kap-091-seven-cases-of-p-o-confusion words=54 edition=F4]
{p:kap-090.01} In each of the nine cases, a property of our model or act of categorization is projected onto actuality itself. Actuality acts – it is not fuzzy, not indeterminate, not chaotic, not surprising, not disordered, not informational. These are, each on its own, useful and often indispensable descriptions. None of them is actuality itself.
### Seven Cases of P/O Confusion {#kap-091-seven-cases-of-p-o-confusion}
> [ANNOTATION chapter=kap-091-seven-cases-of-p-o-confusion level=3 parent=kap-082-examples-of-category-errors prev=kap-090-shared-structure-of-all-9-cases next=kap-092-po1-turing-machine-vs-real-computer words=82 edition=F4]
{p:kap-091.01} The previous appendix section gathered nine cases in which a property of the model is declared a property of actuality. The following seven cases show a related but distinct confusion: not a model property becoming a world property, but a result of processing (P) being tacitly treated as an actual output (O), without the transfer itself ever being checked or even named – the same I-P-O boundary from Chapter 1, played out here across six technical cases and one already familiar one.
#### PO1 – Turing Machine vs. Real Computer {#kap-092-po1-turing-machine-vs-real-computer}
> [ANNOTATION chapter=kap-092-po1-turing-machine-vs-real-computer level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-091-seven-cases-of-p-o-confusion next=kap-093-po2-spectre-meltdown words=44 edition=F4]
{p:kap-092.01 t:list} - *P:* Infinite tape, the halting problem as a proof of undecidability.
{p:kap-092.02 t:list} - *O:* A real computer with finite memory.
{p:kap-092.03 t:list} - *Confusion:* Undecidability is a result of the model; a real computer with a finite state space is technically always decidable, only practically unmanageable.
#### PO2 – Spectre/Meltdown {#kap-093-po2-spectre-meltdown}
> [ANNOTATION chapter=kap-093-po2-spectre-meltdown level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-092-po1-turing-machine-vs-real-computer next=kap-094-po3-gaussian-copula-models-the-2008-financial-crisis words=34 edition=F4]
{p:kap-093.01 t:list} - *P:* ISA specification – the abstract processor model.
{p:kap-093.02 t:list} - *O:* Actual chip hardware with speculative execution and caching.
{p:kap-093.03 t:list} - *Confusion:* The specification proved security properties that did not hold for the real silicon.
#### PO3 – Gaussian Copula Models, the 2008 Financial Crisis {#kap-094-po3-gaussian-copula-models-the-2008-financial-crisis}
> [ANNOTATION chapter=kap-094-po3-gaussian-copula-models-the-2008-financial-crisis level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-093-po2-spectre-meltdown next=kap-095-po4-genotype-vs-phenotype words=32 edition=F4]
{p:kap-094.01 t:list} - *P:* Risk model for credit defaults.
{p:kap-094.02 t:list} - *O:* Real market events, real correlations.
{p:kap-094.03 t:list} - *Confusion:* The model was treated as though it described real default probabilities, not merely a mathematical approximation.
#### PO4 – Genotype vs. Phenotype {#kap-095-po4-genotype-vs-phenotype}
> [ANNOTATION chapter=kap-095-po4-genotype-vs-phenotype level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-094-po3-gaussian-copula-models-the-2008-financial-crisis next=kap-096-po5-p-values-and-the-replication-crisis words=31 edition=F4]
{p:kap-095.01 t:list} - *P:* “Gene for X” as encoded information.
{p:kap-095.02 t:list} - *O:* Actual trait expression in the organism.
{p:kap-095.03 t:list} - *Confusion:* Genetic determinism confuses code with realization, which is co-determined by environment and development.
#### PO5 – p-Values and the Replication Crisis {#kap-096-po5-p-values-and-the-replication-crisis}
> [ANNOTATION chapter=kap-096-po5-p-values-and-the-replication-crisis level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-095-po4-genotype-vs-phenotype next=kap-097-po6-formally-verified-software words=35 edition=F4]
{p:kap-096.01 t:list} - *P:* Statistical significance within the model.
{p:kap-096.02 t:list} - *O:* An actual statement about the world.
{p:kap-096.03 t:list} - *Confusion:* “Significant” is read as “true”, instead of as a property of the model’s fit to a single sample.
#### PO6 – Formally Verified Software {#kap-097-po6-formally-verified-software}
> [ANNOTATION chapter=kap-097-po6-formally-verified-software level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-096-po5-p-values-and-the-replication-crisis next=kap-098-po7-llm-hallucination words=36 edition=F4]
{p:kap-097.01 t:list} - *P:* Proven correctness against a specification.
{p:kap-097.02 t:list} - *O:* Running software on real hardware.
{p:kap-097.03 t:list} - *Confusion:* Proven correct does not mean actually error-free – side channels and hardware faults lie outside anything the specification ever captured.
#### PO7 – LLM Hallucination {#kap-098-po7-llm-hallucination}
> [ANNOTATION chapter=kap-098-po7-llm-hallucination level=4 parent=kap-091-seven-cases-of-p-o-confusion prev=kap-097-po6-formally-verified-software next=kap-099-further-compensation-pairs words=373 edition=F4]
{p:kap-098.01 t:list} - *P:* Statistical language model, most probable continuation.
{p:kap-098.02 t:list} - *O:* Text actually output, read, acted upon.
{p:kap-098.03 t:list} - *Confusion:* Already treated as P1 in “Examples of Category Errors” – listed here only for completeness, as a seventh, already familiar case.
{p:kap-098.04} All seven cases follow the same structure. A P-result – a proof, a model, a significance test, a prediction – is tacitly treated as an O-fact, without the transfer itself being checked. The correction is structurally identical in all seven cases, and it specifically does not require withdrawing the P-result: Turing is right, the ISA specification is not wrong, the copula model computes correctly within its assumptions. The error lies exclusively in failing to mark the boundary between P and O before a statement about actual application is derived from the model result – exactly the task the Traceability Checker takes on in the final appendix section, shown here across six cases that lie, in time and discipline, far ahead of any language model.
{p:kap-098.05} This type of error is related to the previous appendix section, but not identical: the nine category errors there deal with the confusion of a model property and a world property – the world itself is held to be fuzzy, indeterminate, or informational. The seven cases here deal with the confusion of a model result and an actual application – the boundary is not drawn wrongly, but simply overlooked. Both are related to the compensation principle from Chapter 3: there, a boundary is managed without ever being closed. Here, a boundary is often not even managed, because it is not recognized as a boundary in the first place.
{p:kap-098.06} Supplementing the compensation principle from Chapter 3, the following list records five further cases that follow the same pattern, but were not spelled out there so as not to overload the section. Four of the five cases can additionally be examined against the three-step chain developed there – external disturbance, absence of information in the model, compensation through additional structure. The fifth case (K4) deliberately follows a different pattern and is marked accordingly. The two remaining pairs of the original seven – Shannon/error-correcting codes and Gödel/the halting problem – have already been treated in the main text and are not repeated here.
### Further Compensation Pairs {#kap-099-further-compensation-pairs}
> [ANNOTATION chapter=kap-099-further-compensation-pairs level=3 parent=kap-082-examples-of-category-errors prev=kap-098-po7-llm-hallucination next=kap-100-k1-the-nyquist-shannon-sampling-theorem words=0 edition=F4]
#### K1 – The Nyquist–Shannon Sampling Theorem {#kap-100-k1-the-nyquist-shannon-sampling-theorem}
> [ANNOTATION chapter=kap-100-k1-the-nyquist-shannon-sampling-theorem level=4 parent=kap-099-further-compensation-pairs prev=kap-099-further-compensation-pairs next=kap-101-k2-johnson-nyquist-noise words=75 edition=F4]
{p:kap-100.01 t:list} - *Boundary:* A band-limited signal can only be reconstructed losslessly above a minimum sampling rate – below it, irreversible aliasing occurs.
{p:kap-100.02 t:list} - *Absence of information:* The model can no longer distinguish frequency components above the Nyquist limit from lower ones – which frequency was actually present is no longer contained in the sampled signal.
{p:kap-100.03 t:list} - *Compensation:* Anti-aliasing filters before digitization and systematic oversampling – the boundary is not shifted, but permanently maintained through upstream filtering.
#### K2 – Johnson–Nyquist Noise {#kap-101-k2-johnson-nyquist-noise}
> [ANNOTATION chapter=kap-101-k2-johnson-nyquist-noise level=4 parent=kap-099-further-compensation-pairs prev=kap-100-k1-the-nyquist-shannon-sampling-theorem next=kap-102-k3-the-kalman-filter-problem words=71 edition=F4]
{p:kap-101.01 t:list} - *Boundary:* Every electrical resistance generates thermal noise above 0 Kelvin – a physical lower bound, not a manufacturing defect.
{p:kap-101.02 t:list} - *Absence of information:* The uncertainty about what measured value would have been present without the noise persists – an incomplete reduction of the space of possibilities, not a fixable error.
{p:kap-101.03 t:list} - *Compensation:* Low-noise amplifier circuits, cooling, averaging over many measurement cycles – the noise persists, but is continuously averaged out.
#### K3 – The Kalman Filter Problem {#kap-102-k3-the-kalman-filter-problem}
> [ANNOTATION chapter=kap-102-k3-the-kalman-filter-problem level=4 parent=kap-099-further-compensation-pairs prev=kap-101-k2-johnson-nyquist-noise next=kap-103-k4-kolmogorov-complexity-exception-a-different-pattern-than- words=67 edition=F4]
{p:kap-102.01 t:list} - *Boundary:* Measurement noise and model uncertainty cannot be separated in any single measurement.
{p:kap-102.02 t:list} - *Absence of information:* In every single measurement, the information is missing as to which share of the deviation is attributable to noise and which to model uncertainty.
{p:kap-102.03 t:list} - *Compensation:* The Kalman filter itself – not a one-time correction, but a Bayesian reweighting between prediction and measurement, repeated at every new measured value.
#### K4 – Kolmogorov Complexity (Exception – a Different Pattern than K1–K3/K5) {#kap-103-k4-kolmogorov-complexity-exception-a-different-pattern-than-}
> [ANNOTATION chapter=kap-103-k4-kolmogorov-complexity-exception-a-different-pattern-than- level=4 parent=kap-099-further-compensation-pairs prev=kap-102-k3-the-kalman-filter-problem next=kap-104-k5-chaos-theory words=60 edition=F4]
{p:kap-103.01 t:list} - *Boundary:* The shortest possible description of a data string is itself not computable.
{p:kap-103.02 t:list} - *Absence of information:* does not apply – not a disturbance from outside, but a structural inability to know, closer to Gödel/the halting problem than to noise.
{p:kap-103.03 t:list} - *Compensation:* Practical compression procedures (Lempel-Ziv and its successors) continuously approach the optimum, without ever reaching or proving it.
#### K5 – Chaos Theory {#kap-104-k5-chaos-theory}
> [ANNOTATION chapter=kap-104-k5-chaos-theory level=4 parent=kap-099-further-compensation-pairs prev=kap-103-k4-kolmogorov-complexity-exception-a-different-pattern-than- next=kap-105-po8-wave-function-reality-ai-answer-additional-find-delibera words=111 edition=F4]
{p:kap-104.01 t:list} - *Boundary:* The smallest inaccuracies in initial conditions grow exponentially, until individual predictions become worthless.
{p:kap-104.02 t:list} - *Absence of information:* The real, never perfectly measurable inaccuracy of the initial conditions grows into a complete absence of reliable individual prediction.
{p:kap-104.03 t:list} - *Compensation:* Ensemble forecasts (as in weather modeling, for instance) – not one prediction, but a continuously updated distribution of possible courses.
{p:kap-104.04} A further, recently observed example confirms the pattern outside the curated seven cases of this appendix – not as a targeted test like the self-test in the appendix, but as an incidental result of an ordinary factual question put to an AI system (Google AI, question: “Is the wave function real?”):
#### PO8 – Wave-Function Reality, AI Answer (additional find, deliberately not counted among the seven cases above) {#kap-105-po8-wave-function-reality-ai-answer-additional-find-delibera}
> [ANNOTATION chapter=kap-105-po8-wave-function-reality-ai-answer-additional-find-delibera level=4 parent=kap-099-further-compensation-pairs prev=kap-104-k5-chaos-theory next=kap-106-objections-to-the-reality-of-information words=133 edition=F4]
{p:kap-105.01 t:list} - *P:* The PBR theorem, valid only under the additional assumption of “preparation independence”.
{p:kap-105.02 t:list} - *O:* Becomes “the wave function must be real” – the framework drops away; QBists accept PBR but reject the assumption.
{p:kap-105.03 t:list} - *Confusion:* What is notable is not the individual error, but its incidentalness – the answer references PBR correctly on technical grounds and even names competing interpretations. The category error arises not from ignorance, but at the last step, the tacit shift from a statement about a model to a statement about actuality.
{p:kap-105.04} As with the four cases already treated, the same holds throughout here: no line lifts the boundary it describes. Each shows only how the boundary is managed during ongoing operation – the same structure, confirmed sevenfold, with PO8 as an eighth, unscheduled confirmation on top.
## Objections to the Reality of Information {#kap-106-objections-to-the-reality-of-information}
> [ANNOTATION chapter=kap-106-objections-to-the-reality-of-information level=2 parent=kap-080-appendix prev=kap-105-po8-wave-function-reality-ai-answer-additional-find-delibera next=kap-107-unfortunately-no-q-e-d-a-note-for-logicians words=432 edition=F4]
{p:kap-106.01} Chapter 3 has shown, at the counter-test of a world made of information, five breaking points of the thesis “information is real”: at the Sorites test, at standing waves, at Landauer, at decoherence, and at Shannon. What was developed there as an ongoing examination is summarized in this section as seven open objections – the five already examined, supplemented by two further ones from later chapters (LLM hallucination, the AI rating number) – in compact, citable form. None of these seven objections is a refutation in the strict sense; each is an open point at which the thesis “information is real” has so far supplied no answer.
{p:kap-106.02 t:list} - **Sorites (M1–M4):** boundary is imposed, not found. Who fixes the jump at which “information” begins? (C3)
{p:kap-106.03 t:list} - **Standing waves (F3b):** The discreteness of bound states is the counting of nodes in a continuous medium, arising from continuum plus boundary condition, and the boundary condition is itself a set cut. What carries discreteness where no boundary condition is present (charge, identity, topology; M5)? (C11)
{p:kap-106.04 t:list} - **Decoherence (F3a):** measurement is an event, not a discovery. Measurement, decoherence, and collapse are to be kept apart (F3c); which additional stipulation does the transition to the classical bit need, and can it be explained without an observer? (C4)
{p:kap-106.05 t:list} - **Landauer (F5/F5a):** confirmed as an event, not discovered as a substance. Why different from Carnot efficiency, equally fundamental, equally measured? (C5) Even if this debt were settled, a second would remain open: this argument grounds the reality of a physically stored bit, not that of recipient-related information – it remains to be clarified how a confirmation on the one side satisfies a demand that actually concerns the other, a distinction this book treats in detail in Chapter 3 (C5a).
{p:kap-106.06 t:list} - **Shannon (G1):** a property of a model. What carries the model, without tacitly presupposing an observer? (C6)
{p:kap-106.07 t:list} - **LLM hallucination (P1):** model output vs. find. How can the error still be named at all, if generated and found are equally real? (C7)
{p:kap-106.08 t:list} - **AI rating number (P7):** number vs. measurement. How does the distinction survive, if model and world are the same substance? (C8)
{p:kap-106.09} None of these seven demands is a proof that the thesis is false. Each is an open point, formulated precisely enough that a single, fully-worked-out counterexample could close it (C9). The strongest point in the thesis’s own favor is elegance – a single basic building block, no separate story for matter and description. Elegance is real, but it shows how well a model coheres internally (W1), not whether it has been checked against actuality (W4) (C10).
## Unfortunately, No Q.E.D. – A Note for Logicians {#kap-107-unfortunately-no-q-e-d-a-note-for-logicians}
> [ANNOTATION chapter=kap-107-unfortunately-no-q-e-d-a-note-for-logicians level=2 parent=kap-080-appendix prev=kap-106-objections-to-the-reality-of-information next=kap-108-preparatory-work-on-der-physik-effekt words=605 edition=F4]
{p:kap-107.01} A book that sets up admissibility conditions, works through nine category errors, and wants to ground an entire Research Program looks, from a distance, like a formal system – with axioms, derivation steps, a concluding q.e.d. Whoever reads with this expectation will search in vain, and this gap deserves an explanation, not a cover-up: this book is not a formal system and does not want to be one. What follows are three concrete points at which this disappointment attaches – the q.e.d. temptation itself, the obvious objection concerning axioms, and the still more obvious one concerning completeness – and what is actually offered in their place.
{p:kap-107.02} The vain search for q.e.d.: whoever searches this text for a concluding proof marker will not find one – not from negligence, but from consistency. A “q.e.d.” claims that a starting thesis has been derived and thereby finally secured. This book promises exactly that at no point: the constructivism principle from the preface states that this book does not prove its starting thesis, but builds a model and tests it against practice. And the book’s actual result – recorded as BE1 in “Open Gaps” – expressly remains valid only for as long as no single solid counter-case refutes it (BE5). A q.e.d. at this point would not increase the rigor of the argument, but feign a certainty this book explicitly refuses everywhere else – the same confusion of proving-out and proof that it has diagnosed in data, information, and knowledge themselves.
{p:kap-107.03} It is thus no coincidence that the obvious objection reads differently: if not a proof, then at least where are the axioms? The admissibility conditions (W1–W9) and the I-P-O boundary look, at first glance, exactly like that – fixed, presupposed starting points from which everything else could be derived. The difference from a classical axiom system, however, lies not in the form, but in the claim: an axiom counts as self-evident and unrevisable; an admissibility criterion in this book counts as imposed and revocable, for as long as no counter-case brings it down, but no longer. An axiom system that puts its own axioms up for disposal is, strictly speaking, no longer an axiom system – and this book at no point claims the opposite.
{p:kap-107.04} A second, deeper-lying objection concerns not the starting points, but the whole: can a system that works throughout with itself – that applies its own method to itself, as “Does the Book’s Own Model Also Apply to This Book?” in Chapter 6 has already demonstrated – be completely and self-sufficiently provable at all? The question has a structural kinship with Gödel’s incompleteness theorems, and this kinship is deliberately meant here only as an analogy, not as a formal equivalence: this book is not a formal system in the sense of the Gödelian proofs, and the comparison is meant to claim no more than that a system that makes itself its own object is structurally poor at proving itself completely. This is exactly the boundary the recurring formula “inadmissible, but necessary” has already named throughout – only not for a formal system, but for data, information, and knowledge themselves.
{p:kap-107.05} What takes the place of proof, axiom, and completeness is therefore not a deficiency still to be fixed, but the only consistent alternative: viability, tested against four criteria – external check, consistency check, process check, refutation check – as already developed in “Synthesis: Ontology & Constructive Ignorance”. The question to put to this book is therefore not “is it proven?” but “does it carry weight?” – and this second question can, unlike the first, actually be answered, and repeatedly so, anew on every individual case.
## Preparatory Work on Der Physik-Effekt {#kap-108-preparatory-work-on-der-physik-effekt}
> [ANNOTATION chapter=kap-108-preparatory-work-on-der-physik-effekt level=2 parent=kap-080-appendix prev=kap-107-unfortunately-no-q-e-d-a-note-for-logicians next=kap-109-checking-admissibility-github-com-finkeissen words=809 edition=F4]
{p:kap-108.01} This volume is part of a larger Research Program that extends across several books – on medicine, law, economics, psychology, and politics, as well as an earlier work, “Der Physik-Effekt – UrGrammatik für Wissen, Philosophie & KI” (2nd revised edition). Since this volume works with physical language at several points – fields, effects, measurement as a creative act – a clarification of this volume’s relationship to “Der Physik-Effekt” is necessary, rather than leaving it unspoken.
{p:kap-108.02} The two works can be most aptly distinguished by their opposite basic movement. “Der Physik-Effekt” is maximally critical: it strips classical physics of its traditional justification as the science of objectively existing things, by showing that, on its own most precise front – in the microcosm of quanta, in the macrocosm of complex systems – no thing can be found any longer, only action, only relation, sustained in enactment. This critique is total, not partial: it claims to lay bare the grammar that lies prior to every form of cognition – an UrGrammatik (primal grammar). This book, by contrast, pursues a maximally constructive movement: it does not claim to lay bare the final structure of actuality – Level 0 remains, in this book, expressly inaccessible – but builds, from a starting point openly named as unproven, operable tools: I-P-O, the viability criteria, the Cut/Act log, the Traceability Checker. Where “Der Physik-Effekt” asks what cognition can fundamentally achieve, this book asks how one can responsibly deal with what it actually achieves.
{p:kap-108.03} Within this juxtaposition, one refinement deserves particular attention, because it measures “Der Physik-Effekt” not from outside, but by its own standard. The earlier work explicitly states, at one point, that its statements are not statements about Being, but about the conditions of applicability and viability of forms of cognition – the Physik-Effekt, it says, is no law of nature, but a basic methodical pattern that does not prescribe actuality to the world, but describes the manner in which we can approach it. This is exactly the distinction this book demands throughout: UrGrammatik as the grammar of our access, not as a component of actuality itself.
{p:kap-108.04} Exactly at its most decisive point, however, “Der Physik-Effekt” leaves this self-imposed boundary. At the point where the Physik-Effekt is introduced as a “singularity”, it states that it is “not a theory, but the origin of all theories … the point at which world begins, by being quantized. Before it, there are no things, no time, no standards … With it, world arises in the proper sense.” This is no longer a statement about a mode of approximation, but a statement about when and how world itself begins – a statement about Being that the book’s own scope-reservation had expressly excluded beforehand. The category error this book diagnoses throughout in others thus lies here not in the approach of “Der Physik-Effekt” itself – which is, in its methodical intent, compatible with this book – but in a transition within its own text, at which the restraint it formulated for itself is not maintained.
{p:kap-108.05} This observation is not a retroactive distancing, but the documentation of a development of the work that deserves to be openly named, rather than silently vanishing. “Der Physik-Effekt” marks an earlier position of the author – methodically announced as a grammar of access, but itself flipping, at the decisive point, into a statement about Being. The works produced since then – the MBR article and this volume included – use the same physical language in a deliberately more disciplined, consistently constructive role: as a tool for formalizing the cut between actuality and model (I-P-O), not as a claim about what actuality ultimately is. Where this volume speaks of “fields” and “effects”, what is expressly meant is thus not the origin of all theories, but one descriptive level among several – exactly what this book demands elsewhere, too, for data, information, and knowledge.
{p:kap-108.06} One further instance of the same slip deserves to be named on its own, because it bears directly on a question this book treats with particular care: the status of determinism. “Der Physik-Effekt” speaks, at several points, of “the indeterminacy of the world” as the raw condition out of which measurement first produces stable realities – patterns, it states there, are “not predetermined in the world”; they arise only once the world is connected to our grid. Read strictly, this is a statement about actuality itself, not about our access to it – exactly the move this book’s Category Error 2 (“The Uncertainty Relation”, Appendix) diagnoses: an epistemic limit of measurement geometry recast as an ontological property of the world. This book takes no position on whether actuality is ultimately deterministic or not – a question on which serious, empirically equivalent interpretations (Bohmian mechanics among them, Chapter 6) still disagree – and for that reason does not carry forward the earlier work’s stronger wording.
## Checking Admissibility – github.com/finkeissen {#kap-109-checking-admissibility-github-com-finkeissen}
> [ANNOTATION chapter=kap-109-checking-admissibility-github-com-finkeissen level=2 parent=kap-080-appendix prev=kap-108-preparatory-work-on-der-physik-effekt next=kap-110-known-failure-register words=520 edition=F4]
{p:kap-109.01} Everything this book has developed so far would remain a purely theoretical observation if the inadmissibility it shows in data, information, and knowledge remained without consequence. This is exactly where the repository github.com/finkeissen/research-program comes in: as the specification of an operative answer to what is at first a purely conceptual problem. Where the book claims that a cut was made, the repository is meant to record which cut it was, when it was made, and whether it has since proven viable or not. Whether this structure proves itself is open (FA9, FA13).
{p:kap-109.02} The core idea can be summarized in one sentence, which also serves as the repository’s guiding principle: continuation must be earned, not presupposed. A logical inference may only be continued if its origin can be traced back without a gap (traceability) – every inference can be traced back to the cut at which it took its start. If this chain breaks, explicit stopping rules take hold, so-called STOP conditions: instead of tacitly bridging a gap, the system halts and makes the gap visible. Open, not-yet-checked assumptions are, in the process, not hidden but registered (unresolved assumptions) – they do not count as errors for as long as they remain marked as open, but do once they flow unmarked into a conclusion.
{p:kap-109.03} The connection to this book’s thesis is thus not established after the fact, but the actual reason for the repository’s existence: data, information, and knowledge are inadmissible but necessary – this observation alone changes nothing about practice, for as long as no one can trace where exactly a cut was made and whether it has proven itself. The repository is not meant to undo this inadmissibility – it cannot, for the same reasons this book holds the inadmissibility to be inescapable – but to keep it controllable: verifiable, versioned, attackable at any time on a concrete entry, instead of only on a general claim.
{p:kap-109.04} How this principle can be scaled not only to individual statements, but to an entire Research Program, is shown by the separate bootloader for the Research Program (github.com/finkeissen/research-program/blob/main/papers/): there, a single, uniform entity type – PROBLEM, with at least one symptom and one cause – is proposed as the minimal structure from which every subject-specific category is only then derived, not the other way around. STOP conditions take hold there by the same pattern as in this book: if a definition is missing or standards collide, the system halts, instead of tacitly bridging the gap. The bootloader is thus no new thesis, but the same admissibility check, set one level more abstract: not at data, information, and knowledge, but at the structure by which a Research Program can be set up at all.
{p:kap-109.05} This closes the loop back to the Cut/Act log from the foundational concepts of admissibility: both pursue the same principle – keeping cut and resistance explicitly apart, logging append-only, overwriting nothing silently – except that the repository is meant to implement this principle not only for individual statements, but for this book’s entire chain of argument. How the principle shows itself in misapplications is set out in the next sections.
## Known-Failure Register {#kap-110-known-failure-register}
> [ANNOTATION chapter=kap-110-known-failure-register level=2 parent=kap-080-appendix prev=kap-109-checking-admissibility-github-com-finkeissen next=kap-111-traceability-checker-specification words=554 edition=F4]
{p:kap-110.01} A register that collects only confirmed cuts would risk practising exactly the self-immunization this book warns against elsewhere (Chapter 5, reflexivity W5, self-application Chapter 6): it would never measure its own criteria against a case in which they themselves failed. The **Known-Failure Register** closes this gap. Separately from the confirmed entries, it is meant to list those cases in which a criterion of this book – one of W1–W9 or a STOP condition – was demonstrably misapplied: with the rule concerned, cause (rule error or application error), the correction made, and current status. An entry counts not as a blemish but as evidence that the check actually bites instead of merely being asserted – the same logic Popper sets against mere confirmation-seeking (Chapter 7). The following list describes three classes of error that typically occur when such criteria are applied. It is a general list of error classes, not a report on any particular text; the identifiers KF-001 to KF-003 serve only as reference marks.
{p:kap-110.02 t:list} - **KF-001 – Usability (W3) booked as met too early.** Typical error: a P/O marking is rated as practically viable simply because it can be formulated, without a single case in which it has actually led to an actionable next step. *Cause:* Confusion of consistency (W9, the marking does not contradict itself) with usability (W3, it leads to a step) – two different criteria that silently coincided in the text at this point. *Correction:* Since then W3 is booked only on the basis of at least one documented application case, not on formal freedom from contradiction alone. *Status:* corrected, rule sharpened.
{p:kap-110.03 t:list} - **KF-002 – Self-test run in its own confirmation mode.** The eight-question test (appendix, above) is applied, but question 1 (analogy) is answered by the same system that wrote the text under examination – the test thereby confirmed itself structurally, with no independent resistance able to arise. *Cause:* Violation of the condition named in the self-test section that examination must not fall into the same confirmation mode that leads to undetected errors. *Correction:* Since then the test counts as carried out only if examiner and author of the examined text are not identical, in case of doubt via a second, independent AI run. *Status:* corrected, application note added.
{p:kap-110.04 t:list} - **KF-003 – Traceability depth undermined by hedging vocabulary.** A Traceability Checker specification (next section) classifies the sentence “Studies often suggest that X is more effective” as an admissible, passed-through inference because “suggest” is recognized as a hedging marker – although the sentence names not a single verifiable source and the hedging marker here merely rhetorically papers over the missing source instead of correctly marking an inference. *Cause:* The rule checked linguistic markers without distinguishing “inference from a source present in context” from “inference without any source”. *Correction:* Since then hedging markers count as raising traceability only if at least one source pattern is additionally present in the same or a preceding segment; if it is missing, chain length zero still applies. *Status:* corrected, listed as an example case in the next section.
{p:kap-110.05} All three error classes remain in the register after their correction – deleting a Known-Failure entry would contradict the same traceability principle that the checker demands of model outputs. A register that let its own errors vanish afterward would itself be a case of chain length zero.
## Traceability Checker: Specification {#kap-111-traceability-checker-specification}
> [ANNOTATION chapter=kap-111-traceability-checker-specification level=2 parent=kap-080-appendix prev=kap-110-known-failure-register next=kap-112-cross-references-to-other-books words=1390 edition=F4]
{p:kap-111.01} The section “Checking Admissibility” described the repository as the specification of an operative answer to what is at first a purely conceptual problem. This section supplies the concrete technical specification for it, applied to the case in which inadmissibility appears fastest and most consequentially today: LLM reasoning chains. The tool originally carried the working title “Admissibility Checker” – a name that, on closer examination, turned out itself to be a category error, and precisely of the kind this book diagnoses throughout. This correction is not concealed here, but placed at the start, because it shows the tool’s limits more precisely than any subsequent qualification could.
{p:kap-111.02 t:list} - **Objective.** A tool that checks whether a claim output by a language model is tied back to a traceable source, or whether it is merely a plausible continuation within the model that appears unmarked as fact – the technical implementation of the I-P-O error from Chapter 1, applied to language-model outputs instead of physical measurement. The goal is not to fully prevent hallucinations – impossible, as this book shows throughout: the boundary between processing and output is managed, never closed. The goal is to make every boundary crossing visible, instead of letting it disappear.
{p:kap-111.03 t:list} - **The error in the first version.** The original specification distinguished, in binary fashion, between a claim with a source citation (classified as unproblematic) and a claim without one (marked as a STOP case). This is exactly the conflation Chapter 3 uncovered at Landauer, only one level deeper here: a source citation does not prove that the underlying model applies admissibly to actuality – it merely shifts the problem by one step. A source, too, is itself again only a model – a document, a database, a measurement – not direct access to actuality. A tool that confuses source citation with admissibility would cast, in software, the very error this book tries to uncover in text. Hence the name change: from the Admissibility Checker to the **Traceability Checker** – a tool that checks traceability, not truth, and that states exactly this in its own documentation:
{p:kap-111.04} “*This tool verifies traceability, not truth. A traced claim is not thereby a true claim – it is a claim whose path back toward the world has not been silently discarded. Whether that path itself terminates in something admissible is a question this tool cannot answer, and does not claim to.*”
{p:kap-111.05 t:list} - **Core principle: traceability depth instead of binary classification.** Every atomic claim in a model output receives not a simple label, but a traceability depth: how many traceable links lie between this claim and the nearest external, checkable artifact – a citation, a tool result, a measurement? Zero links trigger a STOP condition. One link also triggers STOP, though with lower urgency – because one link means only “a source exists”, not “the matter is correct”. The tool marks chain length and break points; it never evaluates truth. A boundary crossing here is not an exceptional case caught once, but a structural, ongoing phenomenon: every further processing of an already drawn inference is a new, potential break point, not merely the first step of a chain.
{p:kap-111.06 t:list} - **Architecture.** Four components, run through in this order:
{p:kap-111.07} L0.76@
{p:kap-111.08} Component
{p:kap-111.09} &
{p:kap-111.10} Function
{p:kap-111.11} Segmenter & Breaks the model output down into atomic, checkable claim units – at the sentence or proposition level, not at the token level, which would be too granular.
{p:kap-111.12} Classifier & Measures, per segment, the traceability depth: linguistic markers for model inference (subjunctive, hedging vocabulary such as “might”, “presumably”) against structural markers for back-linking (a citation with a source reference, a tool result, a timestamped external artifact). In case of doubt, the conservative default classification applies: chain length zero, not waved through.
{p:kap-111.13} Traceability Tracker & Keeps an audit log – which segment, which chain length, which source, which timestamp. The technical counterpart to the Cut/Act log from the foundational concepts of admissibility: not only the result, but also its provenance is recorded.
{p:kap-111.14} STOP Handler & Defines what happens on a STOP marking, configurable across three modes: *Annotate* (text is passed through, but visibly marked), *Block* (output is withheld until a source is supplied afterward or the marking is confirmed), *Log-only* (for monitoring, without interruption). Strictness is configurable by context – stricter for medical or legal use cases than for creative writing.
{p:kap-111.15 t:list} - **Interfaces.** Input is text – the model output – plus, optionally, the available tool context, in order to check whether a claim actually stems from the supplied material or was freely added. Output is annotated text plus a structured audit log in JSON format: segment, chain length, source, classification confidence. Integration takes place as middleware between model call and application, or as a post-processing step in multi-stage reasoning chains, after every individual reasoning step, not only at the end of the chain.
{p:kap-111.16 t:list} - **Example.** The input “The study shows that method X is 23 percent more effective. This suggests that X would be preferable in most cases” breaks down into two segments. The first carries no source reference and no subjunctive marking – chain length zero, STOP: “Where does this number come from? No source found in context.” The second contains, with “suggests”, a hedging marker and is passed through, because it correctly marks itself as an inference – even a first statement furnished with a source citation would, in this respect, only be a shorter chain, not a closed one.
{p:kap-111.17 t:list} - **Scope.** The specification demands no more than a rule-based classifier – a hedging dictionary combined with source-pattern recognition –, a sentence-based segmenter, a JSON audit log, and a configurable STOP threshold. Automatic source verification (which only checks *whether* a source is given, not whether it was cited correctly), ML-based classification, and integration into running reasoning chains are not part of this specification. Whether it can be implemented is a research task (FA13).
{p:kap-111.18 t:list} - **Limits – what the tool cannot do.** The tool can never check whether a claim is actually admissible with respect to actuality. That would be direct access to actuality itself – exactly what this book shows throughout to be unreachable. A tool that raised this claim would cast, in software, the very category error this book tries to avoid in text. What it can do is exclusively structural, not substantive:
{p:kap-111.19} What the tool checks | What the tool does not check
{p:kap-111.20} Is there a recognizable reference chain between a claim and some source? | Is the source itself correct, true, admissible?
{p:kap-111.21} Is a model inference marked as such? | Is the inference correct?
{p:kap-111.22} Does the chain break off anywhere unmarked? | Where exactly the boundary to actuality actually lies
{p:kap-111.23} **Example cases.** A tool that checks traceability must itself be checkable for traceability: every rule of the specification should have a fixed example case that protects it against the recurrence of an already recognized error. The following three cases show two basic cases and the error documented as KF-003 (appendix, “Known-Failure Register”):
{p:kap-111.24} L0.30@L0.28@
{p:kap-111.25} Input (segment)
{p:kap-111.26} &
{p:kap-111.27} Expected classification
{p:kap-111.28} &
{p:kap-111.29} Regression protection for
{p:kap-111.30 t:thead} “Method X is 23 percent more effective.” (without source context) | Chain length zero, STOP | Basic case: no source, no hedging marker
{p:kap-111.31 t:table} “This suggests that X would be preferable.” (following a cited result in the same context) | Chain length one, passed through with marking | Correctly recognized, source-supported inference
{p:kap-111.32 t:table} “Studies often suggest that X is more effective.” (without source context) | Chain length zero, STOP, despite hedging vocabulary | KF-003 – a hedging marker without an accompanying source pattern must not raise chain length
{p:kap-111.33} The third case is the real reason for this table: it shows that an example case arises from a documented known failure, not the other way round – cases are to be added with every new register entry, instead of deriving the register only from tests that already exist. Whoever finds a further failure case in the checker registers it first in the Known-Failure Register (appendix, above) and only then derives the test case that will prevent it in future – the same order this book follows in general: first the named error, then the tool that recognizes it.
{p:kap-111.34} The specification of the Traceability Checker is thus the consistent consequence of what this book asserts from its first page to its last: admissibility cannot be produced, only made visible. A tool that promised more would not have understood its own subject.
## Cross-References to Other Books {#kap-112-cross-references-to-other-books}
> [ANNOTATION chapter=kap-112-cross-references-to-other-books level=2 parent=kap-080-appendix prev=kap-111-traceability-checker-specification next=kap-113-hypothesis-stopping-rule-and-confidence words=399 edition=F4]
{p:kap-112.01} This book does not stand alone in the Research Program. The following list shows only which other books and tools exist and how they relate to this book. It is an orientation, not evidence. The books named have not been checked against this book’s communication contract; what they say, this book does not carry, and what is said here, they do not carry. The assignment follows the author’s master plan (version 06 of 23 October 2026), which itself has not been read back page by page.
{p:kap-112.02} **Framework and grammar.**
{p:kap-112.03 t:list} - **Der Physik-Effekt:** the break between model and actuality; according to the master plan the basic figure to which this book refers.
{p:kap-112.04 t:list} - **7 Denkebenen (7 Levels of Thought):** the technical architecture of the Research Program, modeled on the ISO/OSI layer model.
{p:kap-112.05 t:list} - **Spacetime:** a test matrix for the status of the core building blocks of physics, with a register of breaking points, not a further candidate theory.
{p:kap-112.06} **Natural science.**
{p:kap-112.07 t:list} - **Physics** and **Chemistry:** application to the atomic context. Steps 4 to 9 of the ladder of examples in Chapter 1 touch physical topics.
{p:kap-112.08} **Personal approach and maturation.**
{p:kap-112.09 t:list} - **EGO** and **Lebenslügen (Life Lies):** the question of who checks; self-deception as structure.
{p:kap-112.10 t:list} - **Family**, **God**, **Revolution**, and **History:** maturation, change, and the question of when a change is demonstrable.
{p:kap-112.11 t:list} - **Effect (Wirkung):** in preparation. The concept of effect also plays a role in this book (section “Reality & Action” in Chapter 1).
{p:kap-112.12} **Fields of application.**
{p:kap-112.13 t:list} - **Medicine**, **Law**, and **Dentistry:** transfer of the state matrix to diagnosis and decision. Medicine and Law name this book as one of their foundational books.
{p:kap-112.14 t:list} - **State**, **Politics**, **Economics**, **Psychology**, and **Mature Enterprises as AI 3.0:** examination instruments and frameworks for society, economy, and organizations.
{p:kap-112.15 t:list} - In preparation: **Art**, **Investing**, **Language**, and **Science**.
{p:kap-112.16} **Tools.**
{p:kap-112.17 t:list} - **Repository** (github.com/finkeissen): holds forms for examination, including the traceability check specified in this appendix. Whether and how far it is implemented is stated in the repository and not documented here.
{p:kap-112.18 t:list} - **Bootloader:** prompts with a fixed schema for generating problem graphs.
{p:kap-112.19 t:list} - **System E8:** a technical specification, not a book.
{p:kap-112.20} The order in which the books appeared is not a reading order. Whoever begins with this book can read the contract in Chapter 1 on its own (TV28); everything else is application and elaboration. Whether the books are compatible with each other and with this contract is open (FA22).
## Hypothesis, Stopping Rule, and Confidence {#kap-113-hypothesis-stopping-rule-and-confidence}
> [ANNOTATION chapter=kap-113-hypothesis-stopping-rule-and-confidence level=2 parent=kap-080-appendix prev=kap-112-cross-references-to-other-books next=kap-114-what-this-book-contributes-to-the-program-and-how-it-can-be- words=362 edition=F4]
{p:kap-113.01} The five criteria say when a category holds. It follows how the program treats claims. Every statement counts as a hypothesis. It must be formulated so that a case can refute it, and it names where its own category ends. This termination rule is called the **STOP condition** (appendix, section on the repository). A program without a STOP condition can translate any objection into its own vocabulary after the fact and thereby escapes examination. The revolution volume calls the STOP condition the dividing line between science and dogma. The family volume adds that in personal life, too, someone has to set the stop signs, and names three instances with their own weaknesses: oneself, a trusted person, an institution. This book has not checked those volumes; the sentences report what the volumes say about themselves (appendix, “Cross-References to Other Books”).
{p:kap-113.02} Confidence statements are research assignments, not measured values. The confidence of a statement is kept separate from its form. The history volume uses a scale from 1 (speculative) to 5 (very high). An event can satisfy a formal rule and still sit at level 2 or 3 because the sources are one-sided. According to the history volume, confidence, too, only approaches an unreachable limit. This matches the separation of estimate and uncertainty that the previous section demands for language models.
{p:kap-113.03} Every volume is meant to subject itself to the standard it applies (self-test). This book does so in Chapter 6 (section “Does the Book’s Own Model Also Apply to This Book?”) and in the last chapter. Whether the other volumes keep to the standard is open (FA22).
{p:kap-113.04} The volumes apply the same testing framework in their own form: as a testing architecture (revolution), as a test matrix with a register of breaking points (spacetime), as load-bearing criteria with a cut/act log (history), as a matrix of facts or states from which subsumption, diagnosis and planning follow (law, medicine). Each of these applications can make the core fail. That a circle can be closed proves nothing; what counts is whether each link remains plausible on its own, with its own counter-position. The map of the volumes is in the appendix (“How the Books Connect”).
## What This Book Contributes to the Program and How It Can Be Tested {#kap-114-what-this-book-contributes-to-the-program-and-how-it-can-be-}
> [ANNOTATION chapter=kap-114-what-this-book-contributes-to-the-program-and-how-it-can-be- level=2 parent=kap-080-appendix prev=kap-113-hypothesis-stopping-rule-and-confidence next=kap-115-how-the-books-connect words=252 edition=F4]
{p:kap-114.01} This book applies the shared core to data, information and knowledge. Its contribution is the limit of cognition, which rules out a correspondence check, and the five load-bearing criteria from the test grid W1–W9, together with the tools cut, cut/act log and traceability checker. It rests on no other volume but on its own chapters, above all the counter-test of a world made of information (Chapter 3) and the limit of cognition (Chapter 6).
{p:kap-114.02} The book counts as failed if one of these cases occurs:
{p:kap-114.03 t:list} - A comparison with unmediated reality succeeds, contrary to the finding in Chapter 6 that this point of comparison remains inaccessible.
{p:kap-114.04 t:list} - The counter-test in Chapter 3 yields a reading in which the transition to a classical bit can be described without an additional stipulation. Whether such a reading exists is decided by the interpretation question, not by this book.
{p:kap-114.05 t:list} - The open edges at charge, identity and topology turn out to be genuine counter-cases to the interim finding “the same operation at three boundaries”. The finding would then be restricted or refuted.
{p:kap-114.06} Confidence is lowest for the ordering pictures that the book itself marks as not read back (bit, atom and wave as the same operation; cross-references to other books). Rating all core statements on the scale 1 to 5 is still to be done; it is a research assignment. Where the book misses its own standard, this is stated in Chapter 6 (self-application), in the last chapter and in the Known-Failure Register of the appendix.
## How the Books Connect {#kap-115-how-the-books-connect}
> [ANNOTATION chapter=kap-115-how-the-books-connect level=2 parent=kap-080-appendix prev=kap-114-what-this-book-contributes-to-the-program-and-how-it-can-be- next=kap-116-research-tasks words=176 edition=F4]
{p:kap-115.01} The volumes are applications and tests of the same core on different subjects. The map orders them by the question they ask. This book stands in the row “Foundation”. Whether the foundations are compatible with one another is open (FA22); the map does not claim it.
{p:kap-115.02 t:thead} L0.30@L0.46@ **Level** | **Books** | **Question**
{p:kap-115.03 t:table} **Foundation** | **Ontology (this book)**, Physics Effect, Spacetime | What can be tested about reality once correspondence drops out?
{p:kap-115.04 t:table} Inner world | Psychology | How does the inner world work, what is maturity?
{p:kap-115.05 t:table} Relationship | Family, EGO | How do imprinting, couple, child, ego and maturity interact?
{p:kap-115.06 t:table} Groups | Life Lies, History | How do deceptions arise and persist in groups and in transmission?
{p:kap-115.07 t:table} Order | Law, Economics, State | Which orders can be tested rather than asserted?
{p:kap-115.08 t:table} Practice | Revolution | When is a rupture a category change?
{p:kap-115.09 t:table} Application | Medicine | State matrix, diagnosis and planning in healthcare
{p:kap-115.10} Further books and tools (Bootloader, God, Chemistry, Physics, AI 3.0, Levels of Thought, Politics, Dentistry) are listed in the section “Cross-References to Other Books”.
## Research Tasks {#kap-116-research-tasks}
> [ANNOTATION chapter=kap-116-research-tasks level=2 parent=kap-080-appendix prev=kap-115-how-the-books-connect next=kap-117-the-complete-chain-of-argument words=1608 edition=F4]
{p:kap-116.01} This book is part of a research program, not of a project. It has no completion state it must reach, but a testing state: what stands in the text holds until the first solid counter-case; what is open stands here. Every open question is formulated as a research task. A task is a question to specialists, not a finding. None of the following tasks has been worked on. They carry the code FA, which, like all codes in this book, is assigned permanently.
{p:kap-116.02} Three patterns recur. A *declaration task* asks which simplification a statement carries and whether it is stated in the contribution. A *counter-case task* asks which case would refute or restrict an open edge of this book. A *test-path task* asks which independent measurement or examination separates an assumption from alternatives.
{p:kap-116.03} Several tasks demand a *convention declaration*. For every load-bearing statement it gives four fields: *threshold* (where was the cut made, which object is meant), *purpose* (what the statement is valid for), *admissibility* (how far the simplification carries, and whether this can be justified independently), and *loss* (what drops out through the cut). The declaration ensures that conventions are named, not that they are correct. This book does not claim that physics or any other discipline neglects its conventions; whether and how often that is the case is the subject of FA5.
{p:kap-116.04} **FA1 – Convention declaration on a contribution of physics (declaration task).** Can the load-bearing statements of a selected contribution of physics be declared in the four fields, and do specialists agree with the entries? Cosmic inflation suggests itself as an example because two lines of criticism attach to it that this book takes seriously: the question of elegance and arbitrariness of the chosen potentials (Hossenfelder, Chapter 3) and the question of the status of the objects and initial conditions (Penrose, Chapter 6). Load-bearing statements would be, for instance, the claim to solve the horizon and flatness problems, the generation of observed structure by quantum fluctuations, and the question whether the initial conditions are fine-tuned. An answer counts if the convention declaration has been cross-read and corrected by specialists in cosmology; classification in I-P-O and entry in the matrix (Chapter 7) follow from it. Einstein’s 1905 paper on special relativity and Jackson’s textbook of electrodynamics are also suitable test cases: which conventions do they declare themselves, which not, at which layer does the declaration stop, and why there? Which assignment of symbols to objects and measurement procedures stands in the text, which is presupposed?
{p:kap-116.05} **FA2 – Test path for the potential’s form (test-path task).** Does the prediction of the background radiation’s spectrum depend on an assumption about the form of the potential, and which independent measurement would separate this assumption from alternatives? An answer counts if specialists name a test path or show that none exists.
{p:kap-116.06} **FA3 – Counter-cases to M5 (counter-case task).** The Sorites test has been carried out for vagueness, operational thresholds, and bound states. The equality of the elementary charge, the countability of identical particles, and integer topological quantities, such as the quantized Hall resistance, remain open. Does discreteness there belong to the level of description, or is there a genuine counter-case to M2/M3? An answer counts if, for at least one of these cases, it is justified whether the discreteness exists in the continuum without a set threshold.
{p:kap-116.07} **FA4 – Mathematics: set cut or special case (counter-case task).** Wigner’s question on the effectiveness of mathematics and mathematical Platonism (PL1) challenge the thesis that the assignment of structure to actuality is set. Is mathematics one set cut among many, or a special case? A touchstone would be a case in which a mathematical structure is mapped onto actuality without any set assignment.
{p:kap-116.08} **FA5 – Effect and frequency of the convention declaration.** Do contributions already carry conventions about which objects are meant and where simplification occurred as a separate, checkable part, and how often? Does a convention declaration change what reviewers find? An answer counts if a comparison of contributions with and without a declaration shows or refutes the added value. Until then the value of the procedure is not documented.
{p:kap-116.09} **FA6 – Entry types of the Cut/Act log (BE2).** Do two entry types, cut made and resistance experienced, suffice, or is a third needed? An answer counts if a documented case shows that two types are not enough, or if application to several independent cases shows that they are.
{p:kap-116.10} **FA7 – The third pillar: decision, intention, goal (BE3).** Which question of admissibility does a system pose that not only describes but acts in order to achieve something, and can it be derived from the criteria W1–W9?
{p:kap-116.11} **FA8 – Two cuts between datum and information (BE4).** Do storage cut and meaning cut stand side by side because they answer different questions, or does one prove more viable?
{p:kap-116.12} **FA9 – Operationalizing the four test questions.** The four test questions (external check, consistency check, process check, refutation check; Chapter 7) need, first, a format in which a case can be fed to them, second, a decision rule that turns possibly ambiguous answers into a testable result, and third, validation on real cases. Are the four questions clearly separable, or do they collapse into one another in practice?
{p:kap-116.13} **FA10 – Independent examination of this book (BE7).** The refinements have so far not been tested by several independent attacks. Which statements hold when independent examiners attack them, and how does the self-test behave when repeated with several mutually independent systems?
{p:kap-116.14} **FA11 – The meta-problem.** Attempts to supervise one level by a higher one can repeat the errors they are meant to prevent: the meta layer, for instance the Matrix Management System (MMS), an evaluation of the evaluation, or the admissibility check itself, becomes the new proxy (meta-drift, self-referential collapse). Which narrowly bounded boundary conditions follow, for instance “the MMS must never assess its own admissibility itself”, and do they in turn pass the examination under W1–W9?
{p:kap-116.15} **FA12 – Economics of honest knowledge navigation.** Whoever discloses their limits should need fewer corrections over time than whoever conceals them. Does this show in the Cut/Act log? An answer counts if a comparison over time confirms or refutes the prediction.
{p:kap-116.16} **FA13 – Traceability Checker: implementability and error types.** Can the specification be implemented with a rule-based classifier, and which error types does it overlook (cf. KF-003)? An answer counts if the example cases of the section run as tests and further failure cases are each documented first in the Known-Failure Register.
{p:kap-116.17} **FA14 – Machine-readable chain of argument.** Can the coded chain of this book be kept machine-readable, so that every line can be examined and refuted individually without changing the others?
{p:kap-116.18} **FA15 – Finer subdivision of the I-P-O boundary.** Can the boundary between processing and output be subdivided into groups of cases that differ clearly?
{p:kap-116.19} **FA16 – Stopping rule of disclosure (TV15).** Is the criterion that further disclosure is worthwhile as long as it changes how far a statement carries a sound one? An answer counts if, on several contributions of different fields, it is shown that the criterion leads to matching boundaries or where it fails.
{p:kap-116.20} **FA17 – Systematic literature work (TV23).** Which parts of the contract do idealization and model theory, correspondence rules, datasheets, model cards, and preregistration already cover, and what remains as this book’s own contribution?
{p:kap-116.21} **FA18 – Cross-reading the core statements (TV24).** Do specialists in the philosophy of physics share the convention declarations on M3, F5, and BE1, in particular the statement that information is real as an event (Landauer, Norton), and the passage on measurement, decoherence, and collapse?
{p:kap-116.22} **FA19 – Does “loss” need its own criterion? (TV25).** Can the field loss be derived from W1–W9, or does the list need a further criterion?
{p:kap-116.23} **FA20 – Checking the ladder of examples (TV29).** Do the nine steps of the ladder of examples in Chapter 1 withstand specialist examination, in particular steps 6 to 9 (conventionality of simultaneity, measurement problem, backreaction in cosmology, measure problem)? At which steps are threshold, purpose, admissibility, and loss already regularly named in the specialist literature, and where is the presentation factually wrong? An answer counts if specialists of the respective field examine the step and name the deviations.
{p:kap-116.24} **FA21 – A documented dispute (TV29).** Is there a documented case in which an unnamed convention led to a dispute or error that the four fields would have made visible earlier? An answer counts if the case is documented and it can be shown which field was missing. Without such a case the benefit of the contract remains an assumption (FA5).
{p:kap-116.25} **FA22 – Compatibility of the books with each other (TV28).** Are the statements of the other books of the Research Program compatible with this book’s communication contract? In particular: do individual books assert different foundations (for instance physics as the foundation of all other sciences versus this book’s ontology-neutral stance), and is there a common examination scheme under which a step without a traceable origin does not count? An answer counts if it is shown at named places in the books.
{p:kap-116.26} **FA23 – Criterion for good and arbitrary auxiliary hypotheses (Lakatos).** Neptune and Vulcan show that the same rescue of a theory is confirmed once and fails once. This book names no criterion that separates the two in advance and does not claim that one exists. Can a criterion be given that distinguishes good from arbitrary stipulations before the outcome (for instance independent testability of the auxiliary hypothesis), and does it hold on further historical cases? An answer counts if specialists in the history of science propose a criterion and test it on at least two cases, or show that none exists.
## The Complete Chain of Argument {#kap-117-the-complete-chain-of-argument}
> [ANNOTATION chapter=kap-117-the-complete-chain-of-argument level=2 parent=kap-080-appendix prev=kap-116-research-tasks next=kap-118-glossary words=830 edition=F4]
{p:kap-117.01} The following overview summarizes this book’s central theses, counter-theses, and test results in coded form. Each code refers to an observation or argumentative figure that is developed in detail in the running text at the place named – the table does not replace this development, it makes it checkable: line by line, independent of the chapter context in which a line originally stood. This is exactly the point of the citation rule “Codes vs. Chapters” recorded in the appendix: a chapter can be renamed, moved, or restructured without a single reference to one of these lines becoming invalid. For the same reason, the table deliberately does without its own location column – the code itself is the location, findable independent of place in the running text, at exactly the point where it was first introduced.
{p:kap-117.02} Every line of the table can be examined individually. A machine-readable keeping of the chain is a research task (FA14).
{p:kap-117.03} L0.45@L0.45@
{p:kap-117.04} **Code**
{p:kap-117.05} &
{p:kap-117.06} **Thesis / Observation**
{p:kap-117.07} &
{p:kap-117.08} **Counter-Thesis → Test Result**
{p:kap-117.09 t:thead} M3 | The boundary between categories is imposed by us, not found in actuality | The boundary lies in the world itself (Sorites case) → In all cases examined so far, no: a threshold value set the boundary there (open edge M5)
{p:kap-117.10 t:table} F3a | Decoherence is an event (an act of measuring), not the discovery of a pre-existing state | Decoherence is the collapse of information into a classical bit → Depends on the interpretation: measurement, decoherence, and collapse are to be kept apart, and every reading needs an additional stipulation (F3c)
{p:kap-117.11 t:table} F5 | Landauer’s principle describes a boundary within the model | Landauer proves a fundamental, really existing building block of the world → No – confirmation of an effect is confused with ontological discovery
{p:kap-117.12 t:table} F5a | The Carnot comparison shows: real, measurable effects do not ground a substance ontology | If energy flows, something real must flow → No – efficiency is equally real and measurable, without being a substance
{p:kap-117.13 t:table} G1 | Shannon entropy measures uncertainty in the channel – a model property | Entropy is a physical quantity like mass or charge → No in the weaker version: the distribution belongs to a space of possibilities that a model sets (G1a)
{p:kap-117.14 t:table} G2 | Category error: a model property is attributed to the world | Information as an ontological basic building block (“It from Bit”) → No – bits arise through measurement, not the other way around
{p:kap-117.15 t:table} P1 | An LLM output is a P-result, not a checked statement about the world | A generated sentence is just as real as a found one → No – legitimizes the hallucination instead of recognizing it
{p:kap-117.16 t:table} P7 | An AI rating number is imposed, not measured | Information is real, so the number is real → No – eliminates the distinction that would make the error visible
{p:kap-117.17 t:table} W1–W9 | Viability criteria: practicable, usable, category-consistent, reflexive, falsifiable | “World made of information” is more elegant and more parsimonious → Holds only on elegance, fails on the remaining criteria
{p:kap-117.18 t:table} PO2 | A proven security property does not automatically hold for real hardware | A proof against the ISA specification guarantees security in practice → No – Spectre/Meltdown show real gaps, invisible in the model
{p:kap-117.19 t:table} PO3 | A risk model describes an approximation, not a real default probability | A calibrated copula model depicts real market correlations → No – 2008 shows: real correlations deviated fundamentally under stress
{p:kap-117.20 t:table} H1 | Hoffman’s interface thesis is not uncontested within perception research | Fitness-Beats-Truth is an established consensus like Landauer → No – a supporting, not a load-bearing pillar
{p:kap-117.21 t:table} WF2 | “Proving itself in practice” means real resistance, not an empty criterion | Coherence without practical grounding would be indistinguishable from invention → No – the point of friction is real, not arbitrary
{p:kap-117.22 t:table} R1 | The honesty prediction (Act log) is unconfirmed | Four analogies already prove the concrete case → No – analogies prove only structure, evaluation is outstanding
{p:kap-117.23 t:table} TV1–TV29 | Transparency is a relation between sender and receiver; a contract makes stipulations nameable | Total transparency is attainable → No – every disclosure has stipulations of its own, the regress ends only at the named starting point (TV3)
{p:kap-117.24} Reading note. No test result in this table is a proof against the respective counter-thesis in the logical sense – such a proof would, given everything this book has developed, itself be a category error. What is at issue is a burden-of-proof comparison: which position carries fewer unproven additional assumptions in order to explain the same observation? This book’s consistent finding is that the “action instead of substance” position carries the lesser burden at every point examined – not because it has been proven, but because the respective counter-thesis must introduce additional, itself unchecked assumptions at exactly the point where the examined position manages without them. This table, like every line of this book, remains open to extension: a new case receives a new code, no existing code is overwritten.
## Glossary {#kap-118-glossary}
> [ANNOTATION chapter=kap-118-glossary level=2 parent=kap-080-appendix prev=kap-117-the-complete-chain-of-argument next=kap-119-works-cited words=1819 edition=F4]
{p:kap-118.01} The following entries are arranged alphabetically and summarize each term in one to three sentences – as a quick reference, not as a substitute for the detailed derivation in the respective chapter named. Where a term is already treated in more detail in the appendix “Foundational Concepts of Admissibility”, the entry refers there instead of repeating itself.
{p:kap-118.02 t:list} - **Admissible/Inadmissible.** See Foundational Concepts of Admissibility. The central concept of this book: inadmissible means that the chain of justification is no longer traceable without a gap at some point, not that a statement is false or avoidable.
{p:kap-118.03 t:list} - **Appearance.** What becomes accessible to us through our forms of intuition and categories of understanding – the counter-concept to the thing-in-itself. Every category in this book moves entirely within appearance (Chapter 6).
{p:kap-118.04 t:list} - **Category-consistency (W4).** See Foundational Concepts of Admissibility. The requirement to use a category only within the domain of validity for which it was formed, instead of tacitly extending it to a different domain.
{p:kap-118.05 t:list} - **Category error.** See Foundational Concepts of Admissibility, as well as the appendix section of the same name, with nine detailed case examples. The confusion of a model property with a property of actuality – not to be confused with a deliberately imposed, openly held cut, which remains inadmissible but necessary without becoming a category error.
{p:kap-118.06 t:list} - **Category imperialism.** The tacit claim of a single method or theory to supply not merely one, but the only admissible category-formation, against which all others would have to be measured (Chapter 7, following Feyerabend).
{p:kap-118.07 t:list} - **Coherence versus Correspondence.** Two competing theories of truth: correspondence demands agreement with actuality itself – unreachable, as this book shows throughout. Coherence demands embedding, free of contradiction, in an existing system of statements – the only thing science has ever actually tested (Chapter 4).
{p:kap-118.08 t:list} - **Consistency (W9).** See Foundational Concepts of Admissibility. The requirement that a practical tool derived from it remains open to the same scrutiny as the distinction itself.
{p:kap-118.09 t:list} - **Communication Contract (TV).** Chapter 1: the agreement between sender and receiver that for every load-bearing statement the object, purpose, reach of the simplification, and loss are named, and that disclosure ends at the point named as set. Not a legal contract and no guarantee that the stipulations are correct.
{p:kap-118.10 t:list} - **Constructive ignorance.** See Foundational Concepts of Admissibility. The stance of building forward from a starting point openly named as unproven, instead of waiting for an unreachable proof (Chapter 7).
{p:kap-118.11 t:list} - **Construction (vs. Depiction).** A shaping bound to an underlying acting, but not identical with it – as distinct from depiction, which presupposes resemblance to an original. Perception, data, information, and knowledge are, throughout this book, consistently grasped as construction, never as depiction (Chapter 6).
{p:kap-118.12 t:list} - **Continuous acting.** The starting point of the separation-layer hierarchy: actuality prior to any object formation, described in the language of physics as fields acting on fields (Chapter 2).
{p:kap-118.13 t:list} - **Cut.** See Foundational Concepts of Admissibility. The boundary that arises as soon as something is named, measured, or categorized.
{p:kap-118.14 t:list} - **Cut/Act Log.** See Foundational Concepts of Admissibility. An append-only log that marks every statement either as “cut made” or as “resistance experienced”.
{p:kap-118.15 t:list} - **Data (as Stabilized Effects).** A datum is not an elementary, unmediated find, but an effect lifted out of the continuum through stabilization, naming, and storage, and made available for further processing. No “raw datum” is ever raw (Chapter 2).
{p:kap-118.16 t:list} - **Diagnosis (as Control Construct).** A medical or psychological diagnosis is not the discovery of a found state, but a category imposed to make treatment, billing, and communication controllable – admissible for as long as this remains open, inadmissible as soon as it is presented as pure discovery (Chapter 5).
{p:kap-118.17 t:list} - **DIKW Pyramid.** The common sequence of levels data – information – knowledge – wisdom. This book uses it exclusively as a map of escalating construction steps, never as a map of ontological degrees of truth (Chapter 1, Chapter 6).
{p:kap-118.18 t:list} - **Effect.** A level of the separation-layer hierarchy between field and measurement: a locally occurring action that does not yet carry a number, a name, or storage (Chapter 2).
{p:kap-118.19 t:list} - **Falsifiability (W7).** The requirement that a category or theory can be refuted on a clearly nameable case, instead of being immunized against every possible counter-case. Traces back to Popper’s falsificationism (Chapter 7) and is one of the criteria of traceability (see Viability / Viability Criteria).
{p:kap-118.20 t:list} - **Institutionalized Illusion.** The tacit agreement of scientific, legal, and knowledge-administering institutions to treat coherent, well-proven knowledge as though it were verified in the correspondence-theoretic sense – even though no procedure exists that could actually accomplish such verification (Chapter 4).
{p:kap-118.21 t:list} - **Interface Theory (Hoffman).** The evolutionarily grounded thesis, developed by Donald Hoffman, that perception does not depict the structure of actuality, but constitutes a species-specific interface optimized for fitness rather than truth (Chapter 6).
{p:kap-118.22 t:list} - **I-P-O.** See Foundational Concepts of Admissibility. Input – Process – Output: the basic grid with which every act of cognition can be broken down into three checkable registers.
{p:kap-118.23 t:list} - **Knowledge (as Functional Fiction).** Knowledge is not a correspondence-theoretically verified statement, but a category that has proven itself coherent and practically viable within a system of statements, and is therefore carried as “knowledge” (Chapter 4).
{p:kap-118.24 t:list} - **Known-Failure Register.** Appendix, section of the same name: a list of cases in which a criterion of this book was demonstrably misapplied, with cause, correction, and status – to be distinguished from the confirmed, proven entries.
{p:kap-118.25 t:list} - **Landauer’s Principle.** The physical demonstration that erasing a bit requires a minimal, measurable expenditure of energy. Confirms that information is real as an event (F5) – not that it is real as a substance (Chapter 3).
{p:kap-118.26 t:list} - **Norm (as Stabilized Fiction).** A legal or behavioral norm is not a law of nature that was discovered, but a category that has proven manageable and is therefore stabilized – admissible for as long as this origin is not concealed (Chapter 5).
{p:kap-118.27 t:list} - **Parsimony (W6).** See Foundational Concepts of Admissibility. The requirement to get by with as few basic distinctions as possible, without losing explanatory power.
{p:kap-118.28 t:list} - **Pattern (Constitution of).** A horizontal condensation of several data points via a similarity measure, as distinct from the vertical emergence of a single datum from an effect (Chapter 2).
{p:kap-118.29 t:list} - **Performative / Performative Utterance (Austin, Searle).** An utterance that does not describe a found state, but produces it in enactment – as distinct from the constative utterance, which reports something found. This book uses the distinction as a vivid counterpart to the concept of event: a measurement, a datum, a diagnosis are performative, not constative (“Result & Open Edges”).
{p:kap-118.30 t:list} - **Postulate of Raw Data.** The untenable assumption that there is a first stage of collection that does not yet add anything, but only registers (Chapter 2).
{p:kap-118.31 t:list} - **Probity.** A property of procedures, debates, or institutional practice, not of persons: disclosing where knowledge rests on convention rather than correspondence, instead of concealing this. Probity arises from the sincerity of the persons involved, but is itself to be located in the procedure, not in the individual (Chapter 4, Chapter 8).
{p:kap-118.32 t:list} - **Raw-Data Myth.** The practice, widespread in statistics and data science, of calling already multiply constructed datasets “raw”, as though no single act of category-formation preceded them (Chapter 2).
{p:kap-118.33 t:list} - **Reflexivity (W5).** The requirement that a category or theory does not evade its own scrutiny, but subjects itself to the same standards it applies to other things. One of the criteria of traceability, alongside falsifiability (W7) and W8 (examination by every reader without having to reinvent the book) (see Viability / Viability Criteria).
{p:kap-118.34 t:list} - **Research Task (FA).** Appendix, section “Research Tasks”: an open question of this book, formulated as a question to specialists and not as a finding. All tasks are unsubstantiated until worked on.
{p:kap-118.35 t:list} - **Rigid/Non-Rigid Boundary (Kauffman, Douglas, Mori).** See Foundational Concepts of Admissibility. The oldest perceptual distinction between unchanging and reactive/living objects; borderline cases in between are experienced as “strange” (Chapter 6).
{p:kap-118.36 t:list} - **Separation-Layer Hierarchy.** See Foundational Concepts of Admissibility. The sequence of levels: pure actuality → fields → effects → measurements → signals → data → patterns → objects.
{p:kap-118.37 t:list} - **Sincerity.** A personal stance: the coherence of a person’s thinking, feeling, saying, and doing. The sincere conduct of individuals is the precondition for a procedure or institution to be capable of probity at all (Chapter 4, Chapter 8).
{p:kap-118.38 t:list} - **Sorites Test.** A test procedure that shows, using a case of stepwise change (a sand heap, reduced grain by grain, for instance), that in all cases examined so far no sharp boundary could be found in actuality itself, but the boundary depended on an imposed threshold (Chapter 2; open edge M5).
{p:kap-118.39 t:list} - **Thing-in-Itself (Kant).** Actuality as it may be constituted independent of any form of cognition – for Kant, fundamentally unknowable, not merely not yet known. Kant himself does not understand it as a level; in this book “level 0” is a reinterpretation as the lowest, inaccessible level below the separation-layer hierarchy (Chapter 6).
{p:kap-118.40 t:list} - **Transparency (TV1–TV3).** Chapter 1: a relation between sender and receiver. A statement is transparent if a receiver from another field can fill in the four fields of the convention declaration without guessing. It is maximal up to the named starting point; total transparency does not exist.
{p:kap-118.41 t:list} - **Truth.** In this book, not an independently defined concept, but the target point to which both correspondence theory and coherence theory lay claim. This book does not decide between the two theories, but shows that neither is practically feasible, and replaces the test question “is it true?” with the question “does it carry weight in practice?” (Chapter 4, Chapter 5).
{p:kap-118.42 t:list} - **Type/Token.** A type is a fixed, reusable structure or rule; a token is a single, physically realized instance that fills this structure. A database schema is a type, a single stored dataset a token; the trained weights of a language model are a type, a single generated answer a token. Landauer’s principle and physical susceptibility to error apply to every token, never to the type itself – the type is not changed by one of its instances being lost or having to be corrected. The same distinction also carries the comparability of data: a piece of information is a type that can apply to many different data (tokens), without being bound to the one datum that originally triggered it (appendix, database example; Chapter 3, “Information as a Cognitive Achievement”; Chapter 1, I-P-O determinism in language models).
{p:kap-118.43 t:list} - **Usability (W3).** The requirement that a category or theory leads to concrete, actionable next steps, instead of merely remaining free of contradiction. One of the two criteria of practical viability, alongside W1 (see Viability / Viability Criteria).
{p:kap-118.44 t:list} - **Viability / Viability Criteria (W1–W9).** See Foundational Concepts of Admissibility. The standard that takes the place of the unreachable agreement with actuality – organized into practical viability (usable, W1, W3), traceability (category-consistent, reflexive, falsifiable, consistent: W4, W5, W7, W9), and parsimony (W6).
## Works Cited {#kap-119-works-cited}
> [ANNOTATION chapter=kap-119-works-cited level=2 parent=kap-080-appendix prev=kap-118-glossary next=kap-120-translation-glossary words=1377 edition=F4]
{p:kap-119.01} The following list gathers the sources this book draws on or argues against, supplemented by a brief placement where a source has not already been discussed in detail in the running text. It is not a complete bibliography in the scholarly sense, but a signpost for readers who want to follow up individual threads. Generally known works and results (for instance by Gödel, Heisenberg, Turing, von Neumann, Bohm) are named in the text but not listed individually here.
{p:kap-119.02 t:list} - **Austin, J. L.:** *How to Do Things with Words.* Oxford University Press, Oxford (1962).
{p:kap-119.03 t:list} - **Bassi, A., Lochan, K., Satin, S., Singh, T. P., Ulbricht, H.:** Models of wave-function collapse, underlying theories, and experimental tests. *Reviews of Modern Physics* 85, 471 (2013). Overview of objective collapse models (F3c).
{p:kap-119.04 t:list} - **Bateson, G.:** *Steps to an Ecology of Mind.* Chandler Publishing, San Francisco (1972). Coins the definition of information as “a difference that makes a difference” – closer to this book’s event-reading (F5) than to a substance ontology of information (F8). See Chapter 3, G6.
{p:kap-119.05 t:list} - **Bérut, A., Arakelyan, A., Petrosyan, A., Ciliberto, S., Dillenschneider, R., Lutz, E.:** Experimental verification of Landauer’s principle linking information and thermodynamics. *Nature* 483, 187–189 (2012). Experimental confirmation of Landauer’s principle (F5).
{p:kap-119.06 t:list} - **Carnap, R.:** *Philosophical Foundations of Physics: An Introduction to the Philosophy of Science.* Basic Books, New York (1966). Correspondence rules between theory and observation (TV16).
{p:kap-119.07 t:list} - **Carnot, S.:** *Réflexions sur la puissance motrice du feu.* Bachelier, Paris (1824). Foundation of Carnot efficiency – the comparison case for F5a: confirmed does not mean discovered.
{p:kap-119.08 t:list} - **Cartwright, N.:** *How the Laws of Physics Lie.* Oxford University Press, Oxford (1983). On the reach of physical laws and on idealizations (TV23).
{p:kap-119.09 t:list} - **Douglas, M.:** *Purity and Danger: An Analysis of Concepts of Pollution and Taboo.* Routledge, London (1966). Foundation for “matter out of place” – category violation as a source of unease (Chapter 6, “Life at the Boundary”).
{p:kap-119.10 t:list} - **Feyerabend, P.:** *Against Method.* New Left Books, London (1975). Foundation for Chapter 7, “Feyerabend: Against Category Imperialism”.
{p:kap-119.11 t:list} - **Finkeissen, E.:** *Der Physik-Effekt – UrGrammatik für Wissen, Philosophie & KI.* 2nd revised edition. An earlier position of the author, explicitly distinguished from the approach advocated here in the appendix “Preparatory Work on Der Physik-Effekt”.
{p:kap-119.12 t:list} - **Finkeissen, E.:** Combining strategy and sub-models for the objectified communication of research programs. In: Magnani, L., Nersessian, N. J., Pizzi, C. (eds.) *Logical and Computational Aspects of Model-Based Reasoning*, Applied Logic Series, vol. 25, pp. 313–330. Springer, Dordrecht (2002). The author’s own contribution to the MBR 2001 conference – the earliest preparatory work on the separation of model and reality that this book continues.
{p:kap-119.13 t:list} - **Finkeissen, E.:** research-program (2025). github.com/finkeissen/research-program. Operative foundation for the appendix “Checking Admissibility”.
{p:kap-119.14 t:list} - **Finkeissen, E.:** Is Information Real? The Cut, the Bit, and the Ontologization. Submitted to MBR (2026).
{p:kap-119.15 t:list} - **Floridi, L.:** *The Philosophy of Information.* Oxford University Press, Oxford (2011). Foundation for the engagement with informational structural realism (F8) in Chapter 6.
{p:kap-119.16 t:list} - **Floridi, L.:** A defence of informational structural realism. *Synthese* 161, 219–253 (2008). Supplement to F8.
{p:kap-119.17 t:list} - **Frigg, R., Hartmann, S.:** Models in Science. In: Zalta, E. N. (ed.) *The Stanford Encyclopedia of Philosophy.* Overview of models and idealization (TV23).
{p:kap-119.18 t:list} - **Gebru, T. et al.:** Datasheets for datasets. *Communications of the ACM* 64(12), 86–92 (2021), doi:10.1145/3458723. Standardized disclosure for datasets (TV23).
{p:kap-119.19 t:list} - **Hoffman, D. D.:** *The Case Against Reality: Why Evolution Hid the Truth from Our Eyes.* W. W. Norton, New York (2019). Foundation of interface theory – perception optimized for fitness, not truth (Chapter 6, “Hoffman’s Interface: Fitness Instead of Truth”).
{p:kap-119.20 t:list} - **Hossenfelder, S.:** *Lost in Math: How Beauty Leads Physics Astray.* Basic Books, New York (2018). Critique of beauty and naturalness as guiding criteria of foundational physics; support for the thesis that elegance is a property of the model, not of the world (Chapter 3).
{p:kap-119.21 t:list} - **Kahneman, D.:** *Thinking, Fast and Slow.* Farrar, Straus and Giroux, New York (2011).
{p:kap-119.22 t:list} - **Kant, I.:** *Kritik der reinen Vernunft.* Hartknoch, Riga (1781). Foundation for “The Thing-in-Itself – Kant Reread”, Chapter 6.
{p:kap-119.23 t:list} - **Kauffman, S.:** *At Home in the Universe: The Search for Laws of Self-Organization and Complexity.* Oxford University Press, New York (1995). Foundation of the “edge of chaos” – life possible only in the narrow zone between rigidity and dissolution (Chapter 6, “Life at the Boundary”).
{p:kap-119.24 t:list} - **Kuhn, T. S.:** *The Structure of Scientific Revolutions.* University of Chicago Press, Chicago (1962). Foundation for Chapter 7, “Kuhn: Paradigms as a Change of Categories”.
{p:kap-119.25 t:list} - **Lakatos, I.:** Falsification and the methodology of scientific research programmes. In: Lakatos, I., Musgrave, A. (eds.) *Criticism and the Growth of Knowledge*, pp. 91–196. Cambridge University Press, Cambridge (1970). Foundation for Chapter 7, “Lakatos: Research Programs as Categories”.
{p:kap-119.26 t:list} - **Landauer, R.:** Irreversibility and heat generation in the computing process. *IBM Journal of Research and Development* 5(3), 183–191 (1961). Foundation of Landauer’s principle (F5).
{p:kap-119.27 t:list} - **Magnani, L.:** *Abductive Cognition: The Epistemological and Eco-Cognitive Dimensions of Hypothetical Reasoning.* Springer, Berlin (2009). Supplements this book’s constructivist basic stance (A4) with a cognitive-scientific grounding of inference under uncertainty – connects to the Sorites test (M1–M4) and to “constructive ignorance” (Chapter 7).
{p:kap-119.28 t:list} - **Magnani, L., Nersessian, N. J., Pizzi, C. (eds.):** *Logical and Computational Aspects of Model-Based Reasoning.* Applied Logic Series, vol. 25. Springer, Dordrecht (2002). The edited volume containing Finkeissen (2002) – the starting point of the separation of model and reality that this book continues.
{p:kap-119.29 t:list} - **Mitchell, M. et al.:** Model cards for model reporting. In: *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\* 2019)*, 220–229. ACM (2019), doi:10.1145/3287560.3287596. Standardized disclosure for models (TV23).
{p:kap-119.30 t:list} - **Mori, M.:** The Uncanny Valley (K. F. MacDorman, N. Kageki, trans.). *IEEE Robotics & Automation Magazine* 19(2), 98–100 (2012; original 1970). Foundation of the “uncanny valley” – borderline cases between object and subject trigger unease (Chapter 6, “Life at the Boundary”).
{p:kap-119.31 t:list} - **Norton, J. D.:** Eaters of the lotus: Landauer’s principle and the return of Maxwell’s demon. *Studies in History and Philosophy of Modern Physics* 36, 375–411 (2005). Critical discussion of the reach of Landauer’s principle (F5b).
{p:kap-119.32 t:list} - **Nosek, B. A. et al.:** The preregistration revolution. *Proceedings of the National Academy of Sciences* 115(11), 2600–2606 (2018). Preregistration as disclosure before the investigation (TV23).
{p:kap-119.33 t:list} - **Peirce, C. S.:** *Collected Papers of Charles Sanders Peirce*, vol. 5. Harvard University Press, Cambridge, MA (1931–1958). Background for fallibilism (W2): no statement, not even a logical one, is more than not yet refuted.
{p:kap-119.34 t:list} - **Penrose, R.:** *The Road to Reality.* Jonathan Cape, London (2004). Mathematical Platonism (PL1).
{p:kap-119.35 t:list} - **Popper, K.:** *Logik der Forschung.* Springer, Wien (1934). Foundation for Chapter 7, “Popper: Falsification as Critique of Categories”.
{p:kap-119.36 t:list} - **Searle, J. R.:** *The Construction of Social Reality.* Free Press, New York (1995).
{p:kap-119.37 t:list} - **Shannon, C. E.:** A mathematical theory of communication. *Bell System Technical Journal* 27(3), 379–423 (1948). Foundation of Shannon entropy (G1) and its category-erroneous reception (G2).
{p:kap-119.38 t:list} - **Spencer-Brown, G.:** *Laws of Form.* Allen & Unwin, London (1969). Foundation of the concept of the cut and of the “marked state” – the formal core of what this book calls a cut.
{p:kap-119.39 t:list} - **Taleb, N. N.:** *The Black Swan: The Impact of the Highly Improbable.* Random House, New York (2007). Foundation for the case “Black Swans” in the appendix “Examples of Category Errors”.
{p:kap-119.40 t:list} - **Tegmark, M.:** The mathematical universe. *Foundations of Physics* 38, 101–150 (2008), arXiv:0704.0646. Physical world as mathematical structure (PL1).
{p:kap-119.41 t:list} - **von Klitzing, K., Dorda, G., Pepper, M.:** New method for high-accuracy determination of the fine-structure constant based on quantized Hall resistance. *Physical Review Letters* 45, 494 (1980). Example of an integer physical quantity (M5).
{p:kap-119.42 t:list} - **Weisberg, M.:** *Simulation and Similarity: Using Models to Understand the World.* Oxford University Press, Oxford (2013). Idealization in model building (TV23).
{p:kap-119.43 t:list} - **Wheeler, J. A.:** Information, physics, quantum: the search for links. In: Zurek, W. H. (ed.) *Complexity, Entropy, and the Physics of Information*, pp. 3–28. Addison-Wesley, Redwood City (1990). Origin of “It from Bit” – starting point for G4 and the counter-test in Chapter 3.
{p:kap-119.44 t:list} - **Zadeh, L. A.:** Fuzzy sets. *Information and Control* 8(3), 338–353 (1965). Foundation for the case “Fuzzy Logic” in the appendix “Examples of Category Errors”.
{p:kap-119.45 t:list} - **Zurek, W. H.:** Decoherence, einselection, and the quantum origins of the classical. *Reviews of Modern Physics* 75, 715 (2003). Decoherence and the measurement problem (F3c).
## Translation Glossary {#kap-120-translation-glossary}
> [ANNOTATION chapter=kap-120-translation-glossary level=2 parent=kap-080-appendix prev=kap-119-works-cited next=- words=116 edition=F4]
{p:kap-120.01} The terminology decisions below were used as a working tool during translation; purely cognate pairs have been omitted here, leaving the non-obvious decisions a reader comparing this edition against the German original might actually want to look up. Terms marked $^\dagger$ are the author’s fixed decisions, reproduced unchanged; all others are the translator’s choices.
{p:kap-120.02 t:thead} **German** | **English**
{p:kap-120.03 t:table} Als-ob-Modus | As-if mode
{p:kap-120.04 t:table} Cut/Act-Log | Cut/Act log
{p:kap-120.05 t:table} Denkzeug | Thinking tool
{p:kap-120.06 t:table} Grundgerüst$^\dagger$ | Foundational framework
{p:kap-120.07 t:table} Institutionalisierte Illusion | Institutionalized Illusion
{p:kap-120.08 t:table} Kategorienfehler$^\dagger$ | Category error
{p:kap-120.09 t:table} Redlichkeit | Probity
{p:kap-120.10 t:table} Rohdaten-Mythos | Raw-data myth
{p:kap-120.11 t:table} Schnitt$^\dagger$ | Cut
{p:kap-120.12 t:table} Schubladendenken | Pigeonholing
{p:kap-120.13 t:table} Steuerungskonstrukt | Control construct
{p:kap-120.14 t:table} Tragfähigkeit$^\dagger$ | viability
{p:kap-120.15 t:table} Trennebenen-Hierarchie$^\dagger$ | Layer-of-separation hierarchy
{p:kap-120.16 t:table} Unzulässig / zulässig$^\dagger$ | Inadmissible / admissible
{p:kap-120.17 t:table} Wirkung$^\dagger$ | *Action*
<!-- FRP-CANARY-bfb3c367-4d79-497b-9431-a26ae8067273 -->
