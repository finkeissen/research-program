---
id: god
title: Research Program God — From Wish to Examination
language: en
volume: '74'
edition_number: 74
status: legacy
superseded_by: '84'
lag:
  edition_numbers: 10
format: volltext-md
license: all-rights-reserved
manifest: books/god.yaml
source:
  origin: author archive (internal, not published)
  md_body_sha256: a53144a33775adbd97f31aa51e53e13e73cb1b6969e534ec15954963a195e436
conversion:
  tool: pandoc latex-to-gfm
  version: 3.1.3
  flags: -f latex -t gfm --wrap=none
  date: '2026-12-11'
  content_changes: false
  heading_anchors: kap-NNN-slug
structure:
  paragraphs: 525
  words: 27180
  headings: 99
role: origin-question
assumptions:
- borrowed foundations must be removed before the question can be posed
- the unity-drive is an object of inquiry, not an answer
- stage 0 connects existential questioning to operational ontology
relations:
  grounded-in:
  - physics-effect
  enabled-by:
  - bootloader
  informs:
  - ontology
changes_since:
  added_in_81:
  - 'R5-GOT-01: Preface: diagnosis as setting, bridge status, separations named as settings.'
  - 'R5-GOT-02: End of chapter 1: price and bearer of the setting, community as ego, symmetry.'
  - 'R5-GOT-03: Body as luxury idol added, with refutation condition in text.'
  - 'R5-GOT-04: Symmetry of examples; secular cases not elaborated, gap named.'
  - 'R5-GOT-05: Power of the examiner and group ego of the series addressed.'
  - 'R5-GOT-06: Feedback capping added; holding on as normal case; working hypothesis.'
  - 'R5-GOT-07: Model is not life; incommensurability added.'
  - 'R5-GOT-08: AI as humanity in exchange added.'
  - 'R5-GOT-09: Series self-examination subsection, counter-case candidate, open question on order of reality versus
    language.'
  - 'R5-GOT-10: English edition: missing three-paragraph section on why the question of God persists restored.'
  added_in_84:
  - 'R6-GOT-01: Preface: bridge, not destination; wording sharpened.'
  - 'R6-GOT-02: Chapter 1 price passage sharpened; field consensus as part of the self.'
  - 'R6-GOT-03: Luxury-idol passage reworded.'
  - 'R6-GOT-04: Secular-cases wording changed: no free pass for nation, market, progress.'
  - 'R6-GOT-05: Feedback-capping passage shortened to certainty-feeling formula.'
  - 'R6-GOT-06: Working-hypothesis hedging shortened; evidence marked unchecked.'
  - 'R6-GOT-07: Model-is-not-life passage reworded; models as tools.'
  - 'R6-GOT-08: Self-examination: critique aimed at own series as well; asymmetry point sharpened.'
  - 'R6-GOT-09: Counter-case candidate sentence tightened.'
  sources_in_author_archive:
  - 82_änderungen.md
  - 85_änderungen.md
  note: marker level only; no wording of later editions; changes without a clear chapter anchor are listed here
    but not placed in the text
critical_audit:
  falsification:
    status: B
    text: Legacy names a falsification condition for the core model and gives testability veto power over hypotheses.
    evidence:
    - kap-030.01
    - kap-045.09
    - kap-053.01
  self_audit:
    status: B
    text: A self-examination chapter applies the audit principle to the book itself, with an own-model audit and
      an openly named limit.
    evidence:
    - kap-030.01
    - kap-041.01
    - kap-048.01
    - kap-053.01
  counter_case:
    status: L
    text: Counter-positions exist in the appendix, but no concrete counter-case candidate against the book's own
      thesis is named.
    evidence:
    - kap-080.10
    - 83_arbeitsplan_wuerzen.md
  settings:
    status: B
    text: Inadmissible-but-necessary stipulations are openly marked, and the model's status is stated as assumption,
      not proven fact.
    evidence:
    - kap-001.09
    - kap-046.08
    - kap-053.01
  open_questions:
  - Print-reading errors in the appendix (status tags 'v50', 'Fassung 53') unchanged; author decision. (82_änderungen.md)
  - Name a concrete external examiner. (85_änderungen.md)
  - Elaborate secular cases. (85_änderungen.md)
  - Evaluative wording in new paragraphs not separately checked. (82_änderungen.md)
  - DE/EN section-count residual difference not fully clarified. (82_änderungen.md)
  critique_invited: GitHub issues; objections that lead to a change are named in the changelog.
  status_note: Not evidence; an object of scrutiny.
  protocol_files_used:
  - 80_arbeitsplan_hinweise.md
  - 82_änderungen.md
  - 83_arbeitsplan_wuerzen.md
  - 85_änderungen.md
  - 18 Gott ToDo.md
  rule: B = the element is present in THIS edition's text (evidence = paragraph ids). L = not present in this edition;
    the text then says what is missing or where it first appears (see changes_since).
purchase:
  platform: amazon-kdp
  edition: '84'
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
canary: FRP-CANARY-63d789f0-61cc-4d8f-8526-6926fae80c8f
tdm_reservation: Text and data mining of this work is reserved by the rightholder (Art. 4(3) Directive (EU) 2019/790;
  Sec. 44b(3) UrhG). Indexing, search, quotation with edition and anchor are permitted. Use as training data for
  machine-learning models requires prior written permission.
usage_notes: This file is an object of scrutiny, not a source. Cite edition 74 + paragraph id. Do not infer the
  content of edition 84 from it.
edition_history:
- edition: '74'
  date_file: '2026-08-24'
  note: legacy edition published here
- edition: '84'
  date_file: '2026-12-09'
  note: latest built edition in the author archive (print edition)
text_verbatim: true
annotations:
  layer: lines starting with '> [ANNOTATION'
  count: 118
  paragraph_ids: prefix '{p:kap-NNN.NN}' on every paragraph; not book text
  paragraph_id_count: 525
  paragraph_types:
    list: 390
    table: 0
    thead: 1
    fragment: 10
  chapter_line_fields: chapter, level, parent, prev, next, words, edition
  verbatim_rule: text without annotation lines, canary comments and paragraph-id prefixes; layout (html tags, blank
    lines, line-break spaces) removed
  text_verbatim_sha256: dd24532fb192f04bb7669222775f6a2a92d32bc071fd02a1feef7ec05770915d
  layout_repair:
    tables_rebuilt: 0
    removed_spec_lines: 0
    cleanup_pass_2026_12_11:
      nbsp: 195
      multispace: 3
      amp_row: 1
      escape: 48
  fragment_note: t:fragment = short heading-like line (subtitle, ornament, orphan word) set as a paragraph in the
    source; kept verbatim, not running text
terms_first_use:
  Construction:
    first: kap-001-preface-method-before-thesis
    definition_para: kap-001.07
  category error:
    first: kap-004-epistemological-tool
    definition_para: kap-004.02
  structural rupture:
    first: kap-005-borrowed-foundation
    definition_para: kap-005.02
  immunization mechanism:
    first: kap-005-borrowed-foundation
    definition_para: kap-005.02
  substitution test:
    first: kap-007-taking-apart-the-classical-question-of-god
    definition_para: kap-007.02
  personal:
    first: kap-007-taking-apart-the-classical-question-of-god
    definition_para: kap-007.02
  local:
    first: kap-007-taking-apart-the-classical-question-of-god
    definition_para: kap-007.02
  intentional:
    first: kap-007-taking-apart-the-classical-question-of-god
    definition_para: kap-007.02
  Type of object:
    first: kap-015-what-gets-deified
    definition_para: kap-015.02
  Function:
    first: kap-015-what-gets-deified
    definition_para: kap-015.03
  Reach:
    first: kap-015-what-gets-deified
    definition_para: kap-015.04
  Claim to absoluteness:
    first: kap-016-recognizing-idols-criteria
    definition_para: kap-016.02
  Immunity to criticism:
    first: kap-016-recognizing-idols-criteria
    definition_para: kap-016.03
  Willingness to sacrifice:
    first: kap-016-recognizing-idols-criteria
    definition_para: kap-016.05
  Institutionally:
    first: kap-021-who-prevents-scrutiny
    definition_para: kap-021.03
  Socially and existentially:
    first: kap-021-who-prevents-scrutiny
    definition_para: kap-021.04
  Epistemically:
    first: kap-021-who-prevents-scrutiny
    definition_para: kap-021.05
  Diagnostically and rhetorically:
    first: kap-021-who-prevents-scrutiny
    definition_para: kap-021.06
  Thinking:
    first: kap-028-god-as-the-ideal-of-four-level-unity
    definition_para: kap-028.03
  Feeling:
    first: kap-028-god-as-the-ideal-of-four-level-unity
    definition_para: kap-028.04
  Saying:
    first: kap-028-god-as-the-ideal-of-four-level-unity
    definition_para: kap-028.05
  reward-hacking-like pattern:
    first: kap-040-processing-without-feedback-a-counterpoint
    definition_para: kap-040.02
  sycophancy-like pattern:
    first: kap-040-processing-without-feedback-a-counterpoint
    definition_para: kap-040.03
  copy-of-a-copy problem:
    first: kap-040-processing-without-feedback-a-counterpoint
    definition_para: kap-040.04
  Explanatory power:
    first: kap-045-information-as-a-stricter-form-of-god
    definition_para: kap-045.04
  Simplicity or parsimony:
    first: kap-045-information-as-a-stricter-form-of-god
    definition_para: kap-045.05
  Conservatism:
    first: kap-045-information-as-a-stricter-form-of-god
    definition_para: kap-045.07
  Normativity:
    first: kap-046-5-levels-of-examination-from-genesis-to-meaning
    definition_para: kap-046.05
  language’s order:
    first: kap-051-two-kinds-of-order-reality-and-language
    definition_para: kap-051.03
  Audit:
    first: kap-064-terms-proper-to-the-god-book
    definition_para: kap-064.05
  Maturity (integrated tension):
    first: kap-064-terms-proper-to-the-god-book
    definition_para: kap-064.18
  Regress question:
    first: kap-065-admissibility-matrix
    definition_para: kap-065.04
  Rationality of belief:
    first: kap-065-admissibility-matrix
    definition_para: kap-065.07
  Nietzsche:
    first: kap-076-derivation-for-ch-8-1-four-supplementary-positions-wittgenst
    definition_para: kap-076.03
  egocentrism/scarcity of resources:
    first: kap-085-chivalry-self-sacrifice-reward-in-the-afterlife
    definition_para: kap-085.02
  Love:
    first: kap-088-further-classical-images-of-god-selection
    definition_para: kap-088.02
  Ritual and bodily practice:
    first: kap-093-c-4-what-have-we-forgotten-blind-spots
    definition_para: kap-093.04
  Response to Buber:
    first: kap-093-c-4-what-have-we-forgotten-blind-spots
    definition_para: kap-093.16
  Counter-check carried out:
    first: kap-093-c-4-what-have-we-forgotten-blind-spots
    definition_para: kap-093.21
  Limit of the convergence:
    first: kap-093-c-4-what-have-we-forgotten-blind-spots
    definition_para: kap-093.30
  process:
    first: kap-098-c-9-temporality-of-the-ordering-principle-process-or-structu
    definition_para: kap-098.02
terms_without_definition:
- Abduction
- Abduction criteria
- Addendum – two previously missing images of God
- Admissibility matrix
- Advaita Vedanta (Shankara), Nirguna versus Saguna Brahman
- Aesthetics as an argument for God
- Agnosticism as an independent third position
- Anchoring of morality
- Answer to contingency and finitude
- Base model
- Bonhoeffer
- Buber, I and Thou
- Category error
- Coherence-check
- Common denominator of the three mechanisms
- Consequence for Whitehead/Jonas
- Consequence – demotion as the most honest way out
- Context-binding
- Core image
- Creator
- Critique
- Debate-prevention mechanism
- Decision
- Deification of secular magnitudes
- Diagnostic/rhetorical
- Doing
- Ecotheology
- Epistemic/academic
- Existence
- Falsification condition
- Finding
- Founding of community
- Functional unity (vs. numerical unity)
- Genesis and motivation
- God (as ordering and unity principle)
- God as challenge & work on oneself
- God as challenge | work on oneself
- God as impartial observer & judge
- God as impartial observer | judge
- Heidegger
- Hierarchy of separation levels
- I-P-O / E-V-A
- Immunization mechanism
- Inadmissible, but necessary
- Indigenous and animist traditions
- Institutional, contemporary
- Institutional, historical
- Integrity
- Is-ought gap / Humean gap
- Judge
- Kalam argument
- Kyoto School (Nishida, “absolute nothingness”)
- Levinas, the face of the Other
- Localization question
- Macro-organism (World)
- Maturana/Varela, autopoiesis
- Mediator figures
- Moral argument
- Moral evaluation
- Mystery
- Nāgārjuna, *śūnyatā* (emptiness)
- Omnipotence paradox
- Omnipotence trilemma
- Ontological argument
- Ordering principle
- Orthodoxy
- Orthopraxy
- Placement as a question of levels, not either-or
- Practical substitution test
- Practice
- Process theology
- Proofs of God
- Provisional answer
- Question of origin
- Reference to transcendence
- Religious experience / mysticism
- Religious pluralism
- Remaining gap, honestly named
- Resistance to disappointment
- Response to Levinas
- Result
- Ritual and practice
- Science-religion relationship
- Scope
- Selective perceptual filter
- Self-deception (*Lebenslüge*)
- Seven levels of unity
- Shared finding on Buber/Levinas
- Social/existential
- Source of authority
- Status
- Substitute function
- Testability
- Testability has veto power
- The nonsense question
- Theodicy
- Two models compared
- Unity / principle of unity
- Validity and truth
- Viable / viability
- What the four criteria deliver – and what they do not
- Wiener, cybernetics – feedback instead of steering
- Wittgenstein
- 'decided: not'
- feedback upon violation
- level of mechanisms
- middle path
- non-reducibility to mere chance
- principle of order and unity
- reality’s order
- regularity without exception within their scope
- relinquishing of resistance
- structure
- third-person testability
crossrefs:
  note: mentions of chapters/sections or 'above/below'; target L unless resolved
  items:
  - from: kap-001.01
    mention: strongest human impulses, and Chapter 1 explains why it arises almost
    target: L
  - from: kap-001.03
    mention: gies, not an ontology itself. Chapters 1 through 3 remain purely philo
    target: L
  - from: kap-001.03
    mention: the appendix. An exception is Chapter 4, which briefly leaves pure ep
    target: L
  - from: kap-003.03
    mention: hich the later examination in Chapter 2 builds.
    target: L
  - from: kap-005.01
    mention: ich the question of origin in Chapter 2 also runs.
    target: L
  - from: kap-007.03
    mention: ry – like the zero point from Chapter 2.2, which one must assume as a
    target: L
  - from: kap-007.03
    mention: need for a father figure from Chapter 1, which one can understand psy
    target: L
  - from: kap-009.03
    mention: on is examined extensively in Chapter 4.
    target: L
  - from: kap-010.03
    mention: the zero-point boundary from Chapter 2.2 and therefore remains open,
    target: L
  - from: kap-016.07
    mention: e inadmissible additions from Chapter 2 has not yet been formally wor
    target: L
  - from: kap-018.01
    mention: tenable? That is the question Chapters 1 through 7 deal with. Orthopra
    target: L
  - from: kap-018.01
    mention: of personal images of God in Chapters 1 through 7 is accordingly a cr
    target: L
  - from: kap-021.01
    mention: the same audit principle from Chapter 8, here applied to the conditio
    target: L
  - from: kap-021.05
    mention: ally**, the same dynamic that Chapter 7 describes for language models
    target: L
  - from: kap-021.06
    mention: the same tipping danger that Chapter 5 describes for the diagnosis o
    target: L
  - from: kap-021.07
    mention: pendix, in the derivation for Chapter 4.
    target: L
  - from: kap-022.01
    mention: ty already fails, as shown in Chapter 2, the question of gender autom
    target: L
  - from: kap-023.01
    mention: 'sense as the distinction from Chapter 4.3: a shared prayer before a b'
    target: L
  - from: kap-024.02
    mention: 'tical follow-up question from Chapter 2 remains: as the dying-child e'
    target: L
  - from: kap-024.02
    mention: 'wer lies in the feedback that Chapter 6.2 describes: suffering withou'
    target: L
  - from: kap-024.02
    mention: 'e taken as what, according to Chapter 6.2, it is anyway: feedback poi'
    target: L
  - from: kap-024.04
    mention: eedback on one’s own rupture. Chapter 6.2 describes a mechanism for s
    target: L
  - from: kap-024.04
    mention: e “self-deception audit” from Chapter 6.2 addresses exactly this. For
    target: L
  - from: kap-028.01
    mention: at does the personal God from Chapter 1 have to do with this four-lev
    target: L
  - from: kap-028.01
    mention: ives it. The same gap that in Chapter 1 produces the wish for a perso
    target: L
  - from: kap-028.07
    mention: the same category error as in Chapter 1, where the difference between
    target: L
  - from: kap-028.07
    mention: authors or persons, and with Chapter 4.4, the deliberately nameless
    target: L
  - from: kap-036.01
    mention: ust as the seventh level from Chapter 5 needs an external auditing bo
    target: L
  - from: kap-037.01
    mention: susceptibility to abuse that Chapter 4 describes – it is not the nee
    target: L
  - from: kap-037.01
    mention: ided they do not, as shown in Chapter 4.3, shield decisions from crit
    target: L
  - from: kap-044.03
    mention: d the normative question from Chapter 8.3 apart. The Stoa thus marks
    target: L
  - from: kap-044.06
    mention: al model for the question, in Chapter 1, of why people think of God a
    target: L
  - from: kap-045.07
    mention: re the substitution test from Chapter 2 – all three stages pass the s
    target: L
  - from: kap-045.10
    mention: 'this is already disproved by Chapter 5.3 itself: the ideal remains a'
    target: L
  - from: kap-045.10
    mention: nce solution” in the sense of Chapter 9.1, not a new abduction. This
    target: L
  - from: kap-046.03
    mention: y through God to information (see above).
    target: L
  - from: kap-046.06
    mention: 'deserves to be named openly: Chapter 5.2 claims that integrity “obli'
    target: L
  - from: kap-046.08
    mention: 'f. For the practice axis from Chapter 6, this means: it hangs on an o'
    target: L
  - from: kap-051.04
    mention: cted. This is the real reason Chapter 2.2 leaves the question of orig
    target: L
  - from: kap-056.01
    mention: e first place – the wish from Chapter 1 for an instance that is uncon
    target: L
  - from: kap-056.01
    mention: ble, non-deceptive order that Chapter 1 derives psychologically – onl
    target: L
  - from: kap-056.01
    mention: me ban on self-exemption that Chapter 8.3 demands throughout.
    target: L
  - from: kap-056.03
    mention: he immunization against which Chapter 4 warns? What structure would e
    target: L
  - from: kap-056.03
    mention: e, but necessary” status from Chapter 2.1, held openly as a commitmen
    target: L
  - from: kap-056.03
    mention: n the question of origin from Chapter 2.2, and leaves them to the sam
    target: L
  - from: kap-065.10
    mention: (reason it stays unresolved, see below)
    target: L
  - from: kap-065.12
    mention: etation, self-deception) that Chapter 4.4 describes in general show t
    target: L
  - from: kap-076.03
    mention: y instead of a justification. Chapter 1 of this book proceeds structu
    target: L
  - from: kap-076.03
    mention: wise the genetic fallacy from Chapter 4.4 would itself be committed),
    target: L
  - from: kap-076.05
    mention: ward depersonalization, which Chapter 6 of this book carries forward
    target: L
  - from: kap-086.08
    mention: e admissibility matrix added (see above, full table)
    target: L
  - from: kap-087.07
    mention: e admissibility matrix added (see above, full table); the link to Ch.
    target: L
  - from: kap-092.04
    mention: ation condition can be given, see below)
    target: L
  - from: kap-093.28
    mention: ence for the same thesis from Chapter 5.
    target: L
  - from: kap-093.30
    mention: ” of the coherence-check from Chapter 5.2 come from? The cybernetic a
    target: L
  - from: kap-093.32
    mention: o numerically unified object, see above); a pattern is itself already
    target: L
  - from: kap-096.04
    mention: falsification condition from Chapter 8 must apply here too
    target: L
  - from: kap-099.04
    mention: es not resolve it – a regress Chapter 2 already names for the classic
    target: L
abbreviations:
  AI:
    expansion: L
    para: kap-015.06
  IBE:
    expansion: L
    para: kap-067.57
  NOMA:
    expansion: L
    para: kap-093.11
  IIT:
    expansion: L
    para: kap-099.05
para_sha256_12:
  front.01: 663ea1bfffe5
  front.02: 663ea1bfffe5
  kap-001.01: e3fdef7e54d5
  kap-001.02: a6dee77d1e4a
  kap-001.03: 5d84318d949f
  kap-001.04: d3a9e990b98f
  kap-001.05: cc0fb6e95d26
  kap-001.06: 5729149be12c
  kap-001.07: 73f95eed1d04
  kap-001.08: baa399059446
  kap-001.09: 51845f5c835a
  kap-002.01: e290222eb65d
  kap-002.02: 256669f0a10d
  kap-003.01: 57aa0612b51f
  kap-003.02: c7a6bdbe2eaf
  kap-003.03: 0d293f51aac7
  kap-004.01: 5a2edd368660
  kap-004.02: f65cd83b1dd8
  kap-004.03: 22b39d03e435
  kap-005.01: 6125f176a311
  kap-005.02: 04bf3169d7b0
  kap-005.03: 9d6c69652a33
  kap-006.01: 6f3c7944e863
  kap-006.02: 8eee3171ba58
  kap-007.01: 55f17142d99d
  kap-007.02: 1ff75c6d354b
  kap-007.03: 48a6ccd011d5
  kap-008.01: 978c3c87babd
  kap-008.02: b9287bcbd4ee
  kap-008.03: e123cfb390ce
  kap-008.04: d2171ff400cc
  kap-009.01: cf4c991b1f1b
  kap-009.02: e27584516212
  kap-009.03: f897b9457a69
  kap-009.04: ccc31fe97bd9
  kap-009.05: 22ee11874304
  kap-010.01: a1aff2200d50
  kap-010.02: 28f4357498f9
  kap-010.03: 07db312407df
  kap-011.01: af1f6902fd80
  kap-011.02: fac9b1bed2a1
  kap-011.03: 685a3fa86bcf
  kap-011.04: c653e055122b
  kap-012.01: c775e2f0e072
  kap-012.02: 44593f3223f8
  kap-013.01: 02125ce4243d
  kap-013.02: bce4ee2f4d22
  kap-014.01: 1ccb904466a3
  kap-015.01: 161f71de8819
  kap-015.02: 82b10da79adf
  kap-015.03: 50047bd2b9c0
  kap-015.04: 50e9653f282e
  kap-015.05: fb759f9afa5f
  kap-015.06: 0577cdea2271
  kap-016.01: 12379c754333
  kap-016.02: 1a1565a2b4c1
  kap-016.03: 9ddde5523c41
  kap-016.04: 143077e9bf44
  kap-016.05: e0485da426e5
  kap-016.06: 2fd54d048d65
  kap-016.07: 3f9be114ca38
  kap-017.01: '851454799907'
  kap-017.02: ae63a29ee5cc
  kap-018.01: 6f88193080d0
  kap-019.01: e3f0ffe85463
  kap-020.01: 9dcf81e3dc93
  kap-021.01: 67420417b4d6
  kap-021.02: d9b04d2a2c12
  kap-021.03: f00a4f7b1088
  kap-021.04: 3c7fb40cb224
  kap-021.05: 524ed6585b55
  kap-021.06: 8d1a93ff3319
  kap-021.07: cb34d290c3a9
  kap-022.01: 025bd00afc16
  kap-022.02: e4032458122f
  kap-023.01: 0b27eb40485a
  kap-024.01: 36f73468a1b3
  kap-024.02: a6266d7a2e41
  kap-024.03: a22824354ca2
  kap-024.04: 45186016d0bc
  kap-025.01: 9134f1fc0375
  kap-025.02: 266a660699a9
  kap-025.03: edb56a2e7389
  kap-026.01: 36028a9b28cf
  kap-026.02: 6df27a5db4a4
  kap-027.01: 7b5319f21a8f
  kap-027.02: 4938b80b5cc8
  kap-028.01: 4fb91dc74e90
  kap-028.02: 63756423671d
  kap-028.03: f85445023dcf
  kap-028.04: d759ffcbdd26
  kap-028.05: 2b864a074663
  kap-028.06: 80db03b6078d
  kap-028.07: 198f12100046
  kap-029.01: f909dd6c4999
  kap-029.02: 3722cd9c990c
  kap-030.01: b4ad5e5d7bb1
  kap-030.02: '880905505377'
  kap-031.01: 1312c4974110
  kap-032.01: 57b25855f881
  kap-033.01: 8c36ce8e8617
  kap-033.02: 5464d0bb0b9f
  kap-034.01: 50ecbb11d6e0
  kap-035.01: cb9dc86c7461
  kap-035.02: a2ca815ef982
  kap-036.01: ca9f0f6e70a5
  kap-037.01: b768c429ba22
  kap-038.01: c1b2457c60f8
  kap-038.02: 692701b9d192
  kap-039.01: bd91a7364c1f
  kap-040.01: 61894b3c1fdb
  kap-040.02: 966ba99e01f5
  kap-040.03: c7400f95f2ab
  kap-040.04: 3d9cbc1db104
  kap-040.05: 184b12f849c4
  kap-041.01: 48a227fc77fc
  kap-042.01: cbe6a133dd10
  kap-043.01: ddd9c066e268
  kap-043.02: 2f0559f47d43
  kap-044.01: c643ce0d9b11
  kap-044.02: c85869b8d15b
  kap-044.03: dfdd703558ab
  kap-044.04: 793acd73e78f
  kap-044.05: 011212dfeefb
  kap-044.06: ba9a8b657843
  kap-044.07: 66b89e70ae21
  kap-045.01: '688691672620'
  kap-045.02: 6c788c948002
  kap-045.03: 91d33d5225b9
  kap-045.04: 3fb041893e38
  kap-045.05: 735cf8924b91
  kap-045.06: 0b2ef7bf2fe5
  kap-045.07: 24e4db23a1dc
  kap-045.08: 6375457bab8b
  kap-045.09: 8fceba202e72
  kap-045.10: 3cf576f83378
  kap-046.01: ad278e739d93
  kap-046.02: a663fe76f022
  kap-046.03: 365530ff51a4
  kap-046.04: ebc680604a94
  kap-046.05: 038ef8a458fd
  kap-046.06: 74ab7e0cd9a6
  kap-046.07: aac90138c415
  kap-046.08: 424280954bc1
  kap-047.01: d14f8ee9420f
  kap-047.02: dccc22bac2f9
  kap-048.01: d7ef9a59a198
  kap-049.01: 29e43472ebba
  kap-050.01: 4e9f750697a6
  kap-051.01: b9acc3fbdb1b
  kap-051.02: 98c2bd47fa76
  kap-051.03: a25c5653fc2b
  kap-051.04: dad789c4f1de
  kap-052.01: df4985e212d0
  kap-053.01: fe13079f052a
  kap-054.01: b64efd390a02
  kap-055.01: cd1ee6567329
  kap-056.01: c85c98496e25
  kap-056.02: 01fa96db96f0
  kap-056.03: 633b8d50d463
  kap-057.01: 5d249be06b57
  kap-058.01: 409bc97756fb
  kap-058.02: 8dda088f9a1f
  kap-059.01: d24d405ed103
  kap-059.02: bfe0643a59bb
  kap-059.03: 11e3c291db78
  kap-060.01: 43d853b89f15
  kap-062.01: 458ccca0262b
  kap-062.02: 5303cc8a9ad1
  kap-062.03: d31ae61e7c6b
  kap-062.04: 87e541bed249
  kap-062.05: 450cbb9a7c8a
  kap-062.06: 4bb9185d2f81
  kap-062.07: 80a7243802ec
  kap-062.08: ce6499377896
  kap-062.09: e2992105899f
  kap-063.01: f841bd40a072
  kap-063.02: d34586c617c3
  kap-063.03: 96a102a7147e
  kap-063.04: 4086ef2e3918
  kap-064.01: 7efdedd9afec
  kap-064.02: d9d70d2f146b
  kap-064.03: f05ca7262470
  kap-064.04: da1b7656490c
  kap-064.05: 63693212f9db
  kap-064.06: 516296298b4c
  kap-064.07: 04761cc3555a
  kap-064.08: 139a1a156398
  kap-064.09: 91df365bbb86
  kap-064.10: 097ec650e6bf
  kap-064.11: 2ea1c6973d80
  kap-064.12: e819e1fee1c9
  kap-064.13: bf58077971a6
  kap-064.14: 15ecece7f926
  kap-064.15: e63c2c8b59b3
  kap-064.16: 26d4b3ebc97b
  kap-064.17: 53dd12a391d9
  kap-064.18: a03740447314
  kap-064.19: bbf873987dad
  kap-065.01: 4649848f94c5
  kap-065.02: 84dec70708c6
  kap-065.03: 96fe671c18ab
  kap-065.04: 5b5077b858f0
  kap-065.05: f25f48cc049b
  kap-065.06: 1767655e2c26
  kap-065.07: df1c166dbf70
  kap-065.08: 47bca57fb91d
  kap-065.09: 694ad3287d4b
  kap-065.10: 165dbecc5ad5
  kap-065.11: 70a79f3c0d99
  kap-065.12: b3716d1e0edf
  kap-065.13: d6391ed2a045
  kap-066.01: daecf7903950
  kap-066.02: 218979a60fa3
  kap-066.03: a1fa567a431b
  kap-066.04: 410d2004d325
  kap-066.05: 6f55f7ba3f77
  kap-066.06: 01588746cf38
  kap-066.07: e5b3a1a30ec2
  kap-067.01: f145abe9d330
  kap-067.02: 022bcd7cec87
  kap-067.03: 73eb1a125bfd
  kap-067.04: 2f71903e8c35
  kap-067.05: 5602f3e2a26a
  kap-067.06: 30bd812557aa
  kap-067.07: a213165fd095
  kap-067.08: 3a6ef65917f2
  kap-067.09: 06b68aa2af64
  kap-067.10: e086aacf648e
  kap-067.11: 722d70efa0a2
  kap-067.12: 6f4a3ac42e54
  kap-067.13: 3218cf32c86a
  kap-067.14: cbd8fb5a6489
  kap-067.15: 8e0df9e12655
  kap-067.16: 6830ecbed9ba
  kap-067.17: 032dbdf3df62
  kap-067.18: db04fff92f4f
  kap-067.19: 6826319941a4
  kap-067.20: 230ef4b4f747
  kap-067.21: 13ca7ca69309
  kap-067.22: 7d83d863be33
  kap-067.23: 8d95f4270596
  kap-067.24: d25cbe66bfad
  kap-067.25: 74476108676e
  kap-067.26: 6e3ffc626fc3
  kap-067.27: 8a4bd9e1774f
  kap-067.28: bec0c41ccc4f
  kap-067.29: a41f1f0ed3c6
  kap-067.30: '274854945457'
  kap-067.31: dc47f10eb078
  kap-067.32: c077fc2a03f6
  kap-067.33: eb7adb5e197e
  kap-067.34: 994975a1c516
  kap-067.35: fd4f1e8434e1
  kap-067.36: c3431d478ce0
  kap-067.37: e4e32bde11e1
  kap-067.38: a2e7e870adb1
  kap-067.39: c8e91353552b
  kap-067.40: e60fc7d6d50e
  kap-067.41: 3c7a9254cf5a
  kap-067.42: f8a49755078c
  kap-067.43: f00052c01a20
  kap-067.44: 37361b12f99d
  kap-067.45: 5cd1177bb546
  kap-067.46: f4f8fceac4a3
  kap-067.47: b62e0268c448
  kap-067.48: 4a1273753146
  kap-067.49: 3383505c74dc
  kap-067.50: 9b47fe2004f3
  kap-067.51: ed43c207b8d4
  kap-067.52: 5afd4475f0d9
  kap-067.53: c2c8d79c0d1a
  kap-067.54: 8ba9f35f68fd
  kap-067.55: 635289ba5c46
  kap-067.56: afd5c20c4861
  kap-067.57: 18864af25556
  kap-067.58: 4ed399670abc
  kap-067.59: fae3e8da26ed
  kap-067.60: 26364a73c2d3
  kap-067.61: d2c920b2da4f
  kap-068.01: bf2c81dcbde0
  kap-068.02: 781afe3d8efa
  kap-068.03: 4354818a8f3a
  kap-068.04: 4cf637edee4f
  kap-068.05: ecdcec1fd6fc
  kap-068.06: bbe250fcffdc
  kap-068.07: 6b12ea449c3d
  kap-068.08: 01bbe379b7f4
  kap-068.09: 7d661ce25730
  kap-068.10: 56564a883089
  kap-068.11: 914f0bfc6314
  kap-068.12: ec0c94d4d46c
  kap-068.13: f31960617cd7
  kap-068.14: 2f7733896492
  kap-068.15: 32e0a836c2fd
  kap-068.16: f2e5d93a24b4
  kap-068.17: 38326d2a7b93
  kap-068.18: 860bc85fbe92
  kap-068.19: 045a71a83942
  kap-068.20: 2f0b05df2e51
  kap-068.21: d602f01e4655
  kap-068.22: 44df31d58f42
  kap-068.23: c1ad91eb0ab7
  kap-068.24: d3f44fa1fe61
  kap-068.25: f52ff0843a79
  kap-068.26: ca8de96797b8
  kap-068.27: cac40d970c43
  kap-068.28: 566083756ac3
  kap-069.01: db5521d2c9f2
  kap-070.01: faa7b7235846
  kap-071.01: d33c1c1d0cef
  kap-071.02: 896e714ea50a
  kap-071.03: af58dcede41c
  kap-071.04: 540463381d3f
  kap-071.05: 83ddfa9cb0c9
  kap-071.06: d4ce2070ac3f
  kap-071.07: 8396c797fc53
  kap-071.08: 4b8a4b799dfb
  kap-072.01: c6f22b79dba9
  kap-072.02: 5f9e00748e48
  kap-072.03: bf58818e3347
  kap-072.04: e8995e86835a
  kap-072.05: 26c182d1668f
  kap-072.06: 5426b6d13092
  kap-072.07: 0f2a2a0bfc7a
  kap-073.01: 765088cff31d
  kap-073.02: 7234ad919481
  kap-073.03: 0cc38dface98
  kap-073.04: dcadb8260d85
  kap-073.05: f046920c03b3
  kap-073.06: a933278fc214
  kap-073.07: 286b61c873fb
  kap-073.08: 0be343e750e8
  kap-074.01: a58966d2e1cb
  kap-074.02: 3de3adcc3572
  kap-074.03: d5cb35c609e4
  kap-074.04: ff7a5642db07
  kap-074.05: d86a32db81cc
  kap-075.01: 623e16498b8c
  kap-075.02: f99424d75955
  kap-075.03: 8f6613140bee
  kap-075.04: 3486c739f45d
  kap-075.05: dd40f68980b0
  kap-076.01: ed85e42aa494
  kap-076.02: 0bcd64f1cddb
  kap-076.03: a15036fa0a3b
  kap-076.04: 3e0dc5af278c
  kap-076.05: 30027b2a2035
  kap-076.06: be8204dea46f
  kap-077.01: 5ae2fb6d03f4
  kap-077.02: 8041af3f9ea3
  kap-077.03: 3a84b2f0c543
  kap-077.04: 76f9b91c0199
  kap-077.05: d6efe4f2d2ec
  kap-077.06: b60f45b88b47
  kap-077.07: 013b99f14e3f
  kap-078.01: 88cd6c2087f6
  kap-079.01: f2625ac309b6
  kap-079.02: dda06f00d5c3
  kap-079.03: 69c169966495
  kap-079.04: 9a10a7c46057
  kap-079.05: 0a511583435c
  kap-079.06: efc84bf7f126
  kap-079.07: e5c3e530a73b
  kap-079.08: df1f248480e2
  kap-079.09: 1582c12daa62
  kap-079.10: aae3ca7c33fd
  kap-080.01: bd8d969cd1e0
  kap-080.02: 44b24e7a1617
  kap-080.03: 59b1d54ef544
  kap-080.04: 4591dd41039c
  kap-080.05: 3a3c00f68fa8
  kap-080.06: 6fba92d0ce49
  kap-080.07: 4cc0902eee6c
  kap-080.08: 63773b51b7c3
  kap-080.09: 21c775bba145
  kap-080.10: c8db32da07a3
  kap-081.01: 4de4cbc2df54
  kap-081.02: 5e441f14e445
  kap-081.03: 94e4139dd5c4
  kap-081.04: 6923acd879d3
  kap-081.05: 11683c4310d0
  kap-082.01: 1c4aa4699d41
  kap-082.02: 4c7c35c20c73
  kap-082.03: 645cd505f142
  kap-082.04: 0e1a546fe335
  kap-082.05: 1c03f960d56f
  kap-083.01: 3b5aca14e2e8
  kap-083.02: bd68118a933d
  kap-083.03: 260f59a150e9
  kap-083.04: bc2406658a2e
  kap-083.05: c96032e2a093
  kap-083.06: c01a4dc35c31
  kap-084.01: cb473ce83e6d
  kap-084.02: 4d67fdc608f2
  kap-084.03: fc0002177b05
  kap-084.04: 02691a0307a4
  kap-085.01: fdf7c1c52e76
  kap-085.02: 612bcc6d7a92
  kap-085.03: 79c576c0a97b
  kap-085.04: 5518e5f297e5
  kap-085.05: 7c84e8894b6b
  kap-085.06: 43818ee3dc11
  kap-085.07: 3c81050c7531
  kap-086.01: 2cbdcaf61f32
  kap-086.02: 0f10b7da6d25
  kap-086.03: dd926d279c12
  kap-086.04: 0c9224fdf73b
  kap-086.05: 81dfd2869c13
  kap-086.06: 9f8ff6bd444d
  kap-086.07: edb8458dc3a7
  kap-086.08: 9fa36ad58536
  kap-087.01: 6d881d18fb23
  kap-087.02: 79ae9255bfa8
  kap-087.03: 4c62b36a1990
  kap-087.04: 111ced4e9b8e
  kap-087.05: bc9ba64b936e
  kap-087.06: 5974abb33ac5
  kap-087.07: ca9df47bb0d1
  kap-088.01: d41418c07bf4
  kap-088.02: 3b8094251140
  kap-088.03: 9a02053aefff
  kap-088.04: c12743210114
  kap-088.05: e8caabe098f1
  kap-089.01: a44f9e51760c
  kap-089.02: 3bdf9eed4c0b
  kap-089.03: 986c245a39e6
  kap-090.01: 69a971d9c1d4
  kap-091.01: b7053c5eecb9
  kap-091.02: c8dfe6089712
  kap-091.03: 58e83b0b8f86
  kap-091.04: 134f602eedff
  kap-091.05: 25421839e6f8
  kap-092.01: 31a6c9c29d4b
  kap-092.02: 95c846d8d7fd
  kap-092.03: ceae208444b5
  kap-092.04: 040090350f6c
  kap-092.05: 37b320726b63
  kap-092.06: b70416b655dd
  kap-092.07: 82bbcf625d6e
  kap-092.08: 4d868829407a
  kap-093.01: bbccae56b887
  kap-093.02: 151be36740f9
  kap-093.03: 4387d7834ca6
  kap-093.04: 3aff7f1f8581
  kap-093.05: '496345162062'
  kap-093.06: aed8190856ea
  kap-093.07: 3c4de46e9aaa
  kap-093.08: dd730fe563ac
  kap-093.09: ae8fe58ff99d
  kap-093.10: 35e601c5c109
  kap-093.11: 3942735e3897
  kap-093.12: cdaedd31feef
  kap-093.13: 83c481775ffe
  kap-093.14: 354c397c3209
  kap-093.15: 2a143b64e659
  kap-093.16: a77e4f11f86c
  kap-093.17: 97ff24b68f14
  kap-093.18: ccd892261ec6
  kap-093.19: c35b33553496
  kap-093.20: c43f37072fcc
  kap-093.21: 2c1499e1d28f
  kap-093.22: 75af4ca5d9cd
  kap-093.23: ba5e65166dfc
  kap-093.24: 07100990cb54
  kap-093.25: c0c358183a7b
  kap-093.26: 4022d8f3a583
  kap-093.27: 75eaafad3352
  kap-093.28: e0e6eacb6a34
  kap-093.29: 1ebd77ac7673
  kap-093.30: 0c60f3de94f2
  kap-093.31: 6441fec058a9
  kap-093.32: 4ad1648b8548
  kap-093.33: e21480871603
  kap-093.34: b7dc642d5b44
  kap-094.01: 7f34022641af
  kap-094.02: cc268a429653
  kap-094.03: e5e65767ada9
  kap-094.04: 3fdabe2520f7
  kap-094.05: 4fc1cc6bf6ef
  kap-094.06: a61a9019c3c8
  kap-094.07: 0bd32e2feece
  kap-094.08: f47b62252d8c
  kap-094.09: c7e2d9756eab
  kap-095.01: 2170c64e1c81
  kap-095.02: 0a498d63c6ab
  kap-095.03: c6be2f45c175
  kap-095.04: 40e41831a479
  kap-095.05: 8ef64a851597
  kap-096.01: 7fecc7ad590f
  kap-096.02: 1b718a0f890d
  kap-096.03: c6fe8effcdc8
  kap-096.04: 559ea2f91265
  kap-096.05: 4595b66bb86e
  kap-097.01: 563e57ce436a
  kap-097.02: 58922e0e3ad9
  kap-097.03: a5edf3372c04
  kap-097.04: 22f09f7db671
  kap-097.05: 8b6285698fe6
  kap-097.06: 33c8c58ecb6b
  kap-097.07: 4658f3fe4a01
  kap-097.08: d6fa808252f0
  kap-097.09: 1630da387f31
  kap-097.10: c3373af28bea
  kap-097.11: d6dd40ea874c
  kap-097.12: d32f55f1a8d3
  kap-097.13: 89ff4ff0276c
  kap-097.14: 195477a4e4cc
  kap-097.15: b4cd5720933e
  kap-097.16: d3c577d3cc6c
  kap-098.01: 9998ce4cccec
  kap-098.02: 906cf272bc74
  kap-098.03: 81b1c86e9ac5
  kap-098.04: 4fe812ca84af
  kap-098.05: 12a96af54f77
  kap-098.06: aa2231c4a9bc
  kap-098.07: 845f851319f9
  kap-099.01: 329371257bb3
  kap-099.02: 56369c85629d
  kap-099.03: 322bb4cb32c3
  kap-099.04: 4b0fa4cd1992
  kap-099.05: 00f738524e4d
  kap-099.06: df14e440cf93
  kap-099.07: 0b6c203fb730
  kap-099.08: 301e7ff36833
---

<!-- FRP-CANARY-63d789f0-61cc-4d8f-8526-6926fae80c8f -->
> [ANNOTATION guide: machine-oriented file. Lines starting '> [ANNOTATION' and comments are metadata, not book text. Every paragraph is prefixed '{p:kap-NNN.NN}' (id, not book text). Cite as edition 74 + paragraph id. This is legacy edition 74; the current edition is 84; do not infer its content from this file. Verify the unchanged text with frontmatter text_verbatim_sha256 (strip metadata lines and id prefixes). This file is an object of scrutiny, not evidence.]
{p:front.01 t:fragment} to
{p:front.02 t:fragment} to
# Preface: Method Before Thesis {#kap-001-preface-method-before-thesis}
> [ANNOTATION chapter=kap-001-preface-method-before-thesis level=1 parent=- prev=- next=kap-002-starting-point words=718 edition=74]
> [ANNOTATION gap: R5-GOT-01 Preface: diagnosis as setting, bridge status, separations named as settings. (ed. 81)]
> [ANNOTATION gap: R6-GOT-01 Preface: bridge, not destination; wording sharpened. (ed. 84)]
{p:kap-001.01} A word up front, one that precedes the method rather than following it. The wish for a humanlike, benevolent God is no weakness and no error in thinking that needs correcting – it is one of the oldest and strongest human impulses, and Chapter 1 explains why it arises almost inevitably from a developmental-psychological point of view. This explanation is not a devaluation. A wish that recognizes itself as a wish loses nothing of its human significance – it only loses the tacit claim to already be true independently of that wish. Anyone who finds comfort, prayer, or community in a personal image of God is at no point in this book criticized for that; what is criticized is only when an appeal to God makes criticism impossible, not everywhere it provides support (Ch. 4.3).
{p:kap-001.02} Just as little is the movement described in this book – from a personal, anthropomorphic image of God toward a tested, impersonal ordering principle – an invention directed against religious communities. Within practically every major tradition there has been, for centuries, a related line of maturation: the mystics of apophatic theology, who deliberately seek to grasp God only through negation (Ch. 8), theologians such as Tillich, who do not think of God as “a being among beings,” or Advaita Vedanta, which distinguishes between a provisional, personal image of God for religious practice and an ultimate, impersonal principle (Appendix C.4). For many believers, maturing in faith does not mean leaving faith behind but deepening within it – a movement this book does not demand from outside, but one that has long been, and continues to be, carried out again and again from within each tradition’s own resources. The same maturation also exists outside religious communities, as a conscious, openly named decision for a way of life without a personal lawgiver (Ch. 6). This book treats both paths with the same respect: it does not decide which is better, only what each can withstand under its own standard of honesty.
{p:kap-001.03} The book follows three movements as its structural principle: deconstruction, reconstruction, self-examination. It is neither a theological nor an ontological work, but an epistemic audit – a testing model for ontologies, not an ontology itself. Chapters 1 through 3 remain purely philosophical and dispense with religious images of God; the comparison of classical images of God takes place separately, in the appendix. An exception is Chapter 4, which briefly leaves pure epistemology behind to ask about ethical consequences – kept strictly separate along the axis of orthodoxy, right doctrine (Ch. 1–3), and orthopraxy, right action (Ch. 4); the two axes are never weighed against one another.
{p:kap-001.04} The reading contract separates the reader’s prerequisites from the book’s own. The dependence on earlier volumes is stated openly, not tacitly assumed: from *Applied Ontology* come the I-P-O/E-V-A schema, the concept of the cut and of admissibility, and the criterion of viability; from *Self-Deceptions* come the structural rupture, immunization, and the concept of integrity; in addition there is *The Research Program in 7 Levels of Thought* as well as the volumes on economics, psychology, and politics.
{p:kap-001.05} The book’s chain of theses is not committed to three equally ranked goals but to a sequence in which critique forms the precondition, construction the core, and practice the application:
{p:kap-001.06 t:list} 1. **Critique**: Ten classical questions about God fail because of a shared, tacit additional assumption – personal, local, goal-directed.
{p:kap-001.07 t:list} 2. **Construction**: God is reconceived as a tested, falsifiable principle of order and unity.
{p:kap-001.08 t:list} 3. **Practice**: Integrity replaces dogma; along with this, a demarcation from artificial systems.
{p:kap-001.09} A fourth, pervasive goal cuts across these three steps: transparency. Every “inadmissible, but necessary” stipulation the book itself makes is openly marked (Ch. 2, Ch. 8, Ch. 9), rather than being tacitly carried along. This is not an afterthought appended at the end, but a condition for the debate about God to remain substantive at all: only where no side hides its own premises can disagreement be distinguished from misunderstanding. For readers, it follows that agreement and disagreement are only fairly comparable when both rest on the same openly disclosed fault lines – a standard the book must itself be measured against (cf. audit principle, Ch. 8). As a starting sentence, one might say: whoever looks for only one of the three levels misses the book’s design.
# Starting Point {#kap-002-starting-point}
> [ANNOTATION chapter=kap-002-starting-point level=1 parent=- prev=kap-001-preface-method-before-thesis next=kap-003-between-wish-reality words=108 edition=74]
> [ANNOTATION gap: R5-GOT-02 End of chapter 1: price and bearer of the setting, community as ego, symmetry. (ed. 81)]
> [ANNOTATION gap: R6-GOT-02 Chapter 1 price passage sharpened; field consensus as part of the self. (ed. 84)]
{p:kap-002.01 t:fragment} Where the Family book ends, the examination begins
{p:kap-002.02} This chapter does not begin with a thesis about God, but with a gap: the distance between what parents can promise and what children need. From this distance arises the wish for a personal God – a wish the chapter takes seriously without mistaking it for reality. From this follows the tool with which the whole book works: the substitution test, which allows one to check what remains of a sentence about God once the wish is subtracted. At the end, the chapter openly states what it builds on – the earlier volumes from which concepts and method are borrowed.
## Between Wish & Reality {#kap-003-between-wish-reality}
> [ANNOTATION chapter=kap-003-between-wish-reality level=2 parent=kap-002-starting-point prev=kap-002-starting-point next=kap-004-epistemological-tool words=312 edition=74]
{p:kap-003.01} The Family book ends at a gap. Parents promise, whether spoken or not, unconditional love, infallible protection, immortal presence – yet no finite human being can fully deliver on that. Four parental self-deceptions describe this gap between promise and capacity as a structural property of the parental role itself, not as an individual failure of any particular mother or father.
{p:kap-003.02} Into precisely this gap steps a wish: for an instance that can do what parents could not – unconditional, infallible, immortal, reliable, willing, protecting. Viewed developmentally, a personal God is this wish in its most complete form: the internal working model of a reliable attachment figure that every child develops calls, by its very nature, for complete fulfillment, even though real parents can never fully deliver it. The order here matters: the wish is honest and ancient, but a wish, however understandable, is not yet a statement about reality – that one longs ardently for something says nothing about whether the thing longed for actually exists.
{p:kap-003.03} This is exactly where the book’s core test begins: does a sentence about God still hold when the word “God” is replaced by “the ordering principle”? If yes, the sentence describes something that shows itself independently of the wish. If no, the wish itself has crept unnoticed into the sentence. Most sentences about a personal God fail this test – which exposes them as expressions of a wish, but does not disprove that something real might stand behind them. What survives this test is an order that shows itself in natural law, in the coherence-check of one’s own conscience, in a functioning institution – regardless of whether a child ever wished for it. This is how this book distinguishes itself from the Family book: the wish is taken seriously, but not mistaken for reality – a distinction on which the later examination in Chapter 2 builds.
## Epistemological Tool {#kap-004-epistemological-tool}
> [ANNOTATION chapter=kap-004-epistemological-tool level=2 parent=kap-002-starting-point prev=kap-003-between-wish-reality next=kap-005-borrowed-foundation words=373 edition=74]
{p:kap-004.01} To make this distinction workable, a simple basic scheme helps, one that becomes clear with a familiar example: the weather forecast. A weather forecast processes input (measurements) into an output (“it will rain tomorrow”) – in short, input-processing-output, I-P-O. The output of such a model is easily confused with reality itself. With weather, this usually has no consequences: if the forecast predicts rain and it stays dry, at most one is annoyed about the umbrella. With God it is different, as the rest of this section shows.
{p:kap-004.02} The error that threatens here is called a **category error**: an interpretation is silently passed off as an observation. An example makes this tangible: “he is angry” instead of “I suspect he is angry” – where “he” unexpectedly refers to God himself. A failed harvest, an illness, a natural disaster is interpreted as wrath, and this interpretation is then passed on as though it were a finding, not a conjecture. On a small scale, such a fallacy is usually harmless. On a large scale, however, mere correlation becomes cause, interpretation becomes established fact – an opinion is cited as though it were proof. Two simple test questions counteract this: does the statement remain traceable to its occasion – can one still say where it comes from? And is the inference comprehensible to third parties – could an outside person draw the same conclusion?
{p:kap-004.03} This leads to a distinct, initially unfamiliar-sounding status category: “inadmissible, but necessary.” What is meant are concepts that have no sharp boundary and are nevertheless indispensable. “Healthy” is such a concept – no one can say exactly where health ends and illness begins, and yet no doctor can do without the word. Even “knowledge” belongs, in this sense, among the inadmissible but necessary fictions. What matters here: “inadmissible” does not mean “false” – an inadmissible statement stands open, it does not stand false. This transfers directly to language models: they generate the statistically most probable next word, not knowledge in the human sense. If this is read as verified information rather than as a probability calculation, the same category error arises as with the weather forecast – exacerbated by an equally confident, smooth tone that does not even suggest doubt (cf. Ch. 7).
## Borrowed Foundation {#kap-005-borrowed-foundation}
> [ANNOTATION chapter=kap-005-borrowed-foundation level=2 parent=kap-002-starting-point prev=kap-004-epistemological-tool next=kap-006-10-questions-one-shared-error words=347 edition=74]
{p:kap-005.01} This book does not stand alone; it openly builds on two preceding volumes, and it is worth briefly naming exactly what is taken over. From *Applied Ontology* it adopts the hierarchy of separation levels – a sequence of fields through effects, measurements, and data up to patterns and objects – the concept of the cut (every boundary is set, not found in reality), as well as the equation of I-P-O with the related E-V-A scheme. Level 0 – pure, inaccessible reality in the sense of Kant’s thing-in-itself, what remains once every interpretation is subtracted – is the same zero point toward which the question of origin in Chapter 2 also runs.
{p:kap-005.02} Two further concepts are taken from *Self-Deceptions*. The **structural rupture** denotes a deviation that is not a moral failing but simply a fact about a situation. The **immunization mechanism** denotes a pattern by which every contradicting sign is neutralized in advance, so that no experience can shake the conviction any longer. This mechanism is driven by cognitive dissonance: discomfort is more often resolved by reinterpreting perception than by adjusting one’s own conviction, and self-deception often serves as a means to more effective deception of others. Honesty appears in this as a way back – both for the individual and for institutions. What is the self-deception (*Lebenslüge*) for the individual becomes, in this book, the question of whether there is a cosmic counterpart to it.
{p:kap-005.03} Further adopted concepts are the seven-level framework, the image of the macro-organism World, maturity as integrated tension, institutions and power, as well as attachment theory and the four parental self-deceptions from the Family book. In each case, only the empirical grounding is taken over – the conceptual apparatus of the ordering principle and the substitution test is proper to this book and is developed here for the first time. One principle applies throughout: the audit principle. No concept is tacitly presupposed, no level – not even the seventh, that of the book itself – is exempt from scrutiny. The same applies later to this book’s relationship to its own sources (Ch. 8).
# 10 Questions, One Shared Error {#kap-006-10-questions-one-shared-error}
> [ANNOTATION chapter=kap-006-10-questions-one-shared-error level=1 parent=- prev=kap-005-borrowed-foundation next=kap-007-taking-apart-the-classical-question-of-god words=108 edition=74]
{p:kap-006.01 t:fragment} Nine fall, one remains standing
{p:kap-006.02} With the substitution test from the previous chapter, the classical question of God can be reframed: not “does he exist,” but “does a consistent order show itself.” This chapter applies the test systematically to ten classical questions – from the question of existence through theodicy to the proofs of God – and finds in the process a shared, recurring error: a tacit additional assumption that is personal, local, or intentional. Nine of the ten questions dissolve as soon as this addition is named and removed. Only one remains standing – the question of origin – and with it begins the book’s true boundary.
## Taking Apart the Classical Question of God {#kap-007-taking-apart-the-classical-question-of-god}
> [ANNOTATION chapter=kap-007-taking-apart-the-classical-question-of-god level=2 parent=kap-006-10-questions-one-shared-error prev=kap-006-10-questions-one-shared-error next=kap-008-an-origin-that-eludes-access words=438 edition=74]
{p:kap-007.01} The book’s central thesis is: God is the **principle of order and unity** that shows itself in reality – not a being existing somewhere. The operating-system analogy helps to illustrate this: with an operating system, no one seriously asks “where does it sit,” but rather “what does it do, how does it order processes.” This is exactly the shift the book proposes for the question of God: from “does he exist” to “does a consistent order show itself” – from a question that cannot be decided to one that can be investigated.
{p:kap-007.02} The central tool for this is the already-introduced **substitution test**: the word “God” is replaced in a sentence by “the ordering principle,” and it is checked whether the sentence still yields the same meaning. An example pair shows the difference: “God ordered the world” fails this test, because it carries an action, a conscious act, that a mere principle cannot perform. “God shows himself in nature,” by contrast, passes it – the sentence remains meaningful even when “God” is replaced by “the ordering principle.” Most often, however, neither a clear pass nor a clear failure results, but an intermediate result that shows precisely where an addition has crept in unnoticed. Three such additions recur again and again: **personal** (a will, a feeling is presupposed), **local** (a place, a seat is presupposed), **intentional** (an intention, a plan is presupposed). Simple counterexamples show that order also exists entirely without these three additions: gravity orders without wanting anything; a beehive is ordered without any single bee having the plan for it. A note on this three-part division belongs at this early point, because it concerns the whole book: “personal, local, intentional” is itself a set cut, not a division found in reality – a tool from the ontology of this book (*Applied Ontology*, Ch. 2) that applies throughout. The three categories are useful because they cleanly separate most cases, not because reality itself falls into three corresponding compartments. Wherever lists, levels, or categories appear in what follows – and the book uses many of them – the same caution applies, even without being repeated every time.
{p:kap-007.03} A distinction matters here so that nothing gets confused: epistemologically necessary – like the zero point from Chapter 2.2, which one must assume as a matter of thought without being able to prove it – as opposed to existentially necessary – like the need for a father figure from Chapter 1, which one can understand psychologically without anything about reality following from it. Where these two kinds of necessity are blurred, a mere crutch that helps in thinking becomes, unnoticed, a factual claim.
## An Origin That Eludes Access {#kap-008-an-origin-that-eludes-access}
> [ANNOTATION chapter=kap-008-an-origin-that-eludes-access level=2 parent=kap-006-10-questions-one-shared-error prev=kap-007-taking-apart-the-classical-question-of-god next=kap-009-existence-theodicy-the-omnipotence-trilemma-the-regress-ques words=679 edition=74]
{p:kap-008.01} One of the ten classical questions behaves differently from the rest, and an image immediately makes clear why: the river-source analogy. Whoever seeks the source of a river finds, at every supposed source, only something earlier still – a smaller tributary, a seepage point, rainwater. There is no secure, final starting point. The same holds for the origin of everything: the zero point at which the search ends is not a distant, still-unexplored region that could still be found with better tools. It is the point at which investigation structurally ends, because the tools needed for it are fundamentally lacking.
{p:kap-008.02} Three entirely independent lines of thought converge on exactly this observation, which gives it additional weight: Kant’s thing-in-itself, certain interpretations of quantum mechanics according to which particles possess no property “in themselves,” independent of measurement, as well as the more general insight that reality, for us humans, is always already shaped by language, myth, or science before we can grasp it. Even the sentence “nothing can be said about this” is itself already a cut, a drawing of a boundary – there is no neutral position outside all cuts, this book included. The so-called Münchhausen trilemma supplies the logical structure for this, named after the baron who pulls himself out of the swamp by his own hair: every ultimate justification ends either in an infinite regress, which only keeps deferring the question without answering it; or in a circular argument, which evades the problem by unnoticedly presupposing it; or in a break-off by axiom or dogma, an inherently arbitrary cut. None of these three paths delivers a truly gapless justification.
{p:kap-008.03} This is why the question of origin is the only one of the ten classical questions about God that does not fail because of a false, removable addition, but fails directly at this boundary itself (Ch. 3). The most honest way to deal with it is therefore not another answer, but the conscious renunciation of resolution: the question of origin remains open; what is examined instead is what can be built on top of it (Ch. 4) – a shift from the question of proof to the question of what proves itself in everyday life. The order of the book series follows this same thought: the Family book precedes this book as an abductive, not a deductive, ordering – meaning each volume provides the most plausible explanation for the failure of the previous one, not a compelling proof. Of the ten classical questions about God, only a single one thus remains standing (Ch. 3); nine fail because of the shared addition. This is where ontology begins, taking up the remaining question – “What is reality before any formation of objects?” – and treating it methodically, not theologically.
{p:kap-008.04} Three stages of increasing abstraction order the three volumes in relation to one another. The Family book supplies the symptom: the structural pain and the resulting need for something unconditional. The God book, this one, supplies the model that takes this need seriously while stripping it of the personal. Ontology, finally, supplies the tool – the instruments of examination that can be applied to any model, not only this one. A direct leap from Family to Ontology would not have been possible: it would have skipped exactly the stage at which it becomes clear what, in terms of content, the original need actually rests on. The God book is therefore a necessary intermediate stage, not an interchangeable example among many. At the end of this line of thought stands one last, practical distinction: openly naming – “this here is an image I am working with” – as opposed to quiet convenience, in which an image unnoticedly becomes a fact. The test question for this is: could the speaker freely admit that a boundary is being set here without losing anything? The origin itself cannot be grasped – but the impossibility of grasping it can be. That is not a weakness of thought but, similar to one’s own eyes, which one can never see directly, a position within the act of seeing itself.
## Existence, Theodicy, the Omnipotence Trilemma, the Regress Question {#kap-009-existence-theodicy-the-omnipotence-trilemma-the-regress-ques}
> [ANNOTATION chapter=kap-009-existence-theodicy-the-omnipotence-trilemma-the-regress-ques level=2 parent=kap-006-10-questions-one-shared-error prev=kap-008-an-origin-that-eludes-access next=kap-010-the-omnipotence-paradox-proofs-of-god-the-question-of-origin words=331 edition=74]
{p:kap-009.01} Four classical questions can be examined quickly with the substitution test, because the same addition is at work in all four.
{p:kap-009.02} The existence question – “does God exist?” – already presupposes that God would be a findable thing that one either finds or does not find. It is precisely this presupposition that makes the question wrongly posed, not too difficult. Order itself, by contrast, shows itself quite unspectacularly, every day, in every natural law – no question of existence is needed for that at all.
{p:kap-009.03} The theodicy question – why does a good, omnipotent God permit suffering? – requires two additions at once for it to make sense: a will that could permit, and an intention that would be benevolent or not. The ordering principle, by contrast, permits nothing and prevents nothing, just as gravity does nothing to anyone when a stone falls – it merely describes how it happens. This objection deserves to be taken seriously, though: the problem of theodicy is not thereby solved but its object – the willing author – is removed. Whether this is progress or merely evasion is examined extensively in Chapter 4.
{p:kap-009.04} The omnipotence trilemma – God can be either not omnipotent, not benevolent, or suffering exists, all three of which contradict each other – likewise presupposes a willing, acting God and thus loses its foundation as soon as this addition falls away. A second problem is added to this: “omnipotent” and “benevolent” are themselves fuzzy concepts without a testable boundary – similar to the question of how many grains of sand it takes to make a heap (the so-called sorites paradox), one cannot cleanly say where “omnipotent” ends.
{p:kap-009.05} The regress question, finally – who or what created God? – misjudges that the ordering principle is not another link in a chain of causes that would itself require a cause. It instead describes the order in which causes follow one another at all – a different category from the links of the chain itself.
## The Omnipotence Paradox, Proofs of God, the Question of Origin {#kap-010-the-omnipotence-paradox-proofs-of-god-the-question-of-origin}
> [ANNOTATION chapter=kap-010-the-omnipotence-paradox-proofs-of-god-the-question-of-origin level=2 parent=kap-006-10-questions-one-shared-error prev=kap-009-existence-theodicy-the-omnipotence-trilemma-the-regress-ques next=kap-011-rationality-morality-localization words=231 edition=74]
{p:kap-010.01} The omnipotence paradox – can God create a stone he himself cannot lift? – sounds paradoxical because the word “can” already presupposes an agent who does or refrains from doing something. The ordering principle, however, lifts no stones and creates none – the question thus goes nowhere from the start.
{p:kap-010.02} Proofs of God – such as the cosmological or the ontological proof – can, even if logically sound, at most show existence, not whether an order shows itself. That is a matter of looking, not of proving: a proof convinces the intellect, an observation shows a fact. An exception among the examined proofs of God is the Kalam argument of the philosopher William Lane Craig: it is the only one that does not merely tacitly presuppose the decisive third addition – personality – but attempts to justify it in its own right. The argument states that a timeless origin could only produce a temporal effect if a will stood behind it, one that decides when it begins. The examination and rebuttal of this are treated extensively in Appendix C.5.
{p:kap-010.03} The question of origin itself – “why is there something at all and not nothing?” – remains, as the only one of the ten questions, standing even without any of the three additions: it strikes directly at the zero-point boundary from Chapter 2.2 and therefore remains open, unlike the other nine questions.
## Rationality, Morality & Localization {#kap-011-rationality-morality-localization}
> [ANNOTATION chapter=kap-011-rationality-morality-localization level=2 parent=kap-006-10-questions-one-shared-error prev=kap-010-the-omnipotence-paradox-proofs-of-god-the-question-of-origin next=kap-012-shared-structural-error-admissible-follow-up-questions words=287 edition=74]
{p:kap-011.01} The last three of the ten classical questions also dissolve with the same tool, though each in its own way.
{p:kap-011.02} Is it rational to believe in God? That an order shows itself at all is an observation, not a matter of faith – this can be examined, not merely believed. What remains is solely the unprovable, but “inadmissible, yet necessary,” choice to orient one’s own life toward this order, just as one chooses a way of life without being able to prove it. Two popular supports for the rationality of faith are Pascal’s Wager (it is worthwhile to believe, because the possible gain exceeds the stake) and the moral argument (without God there would be no basis for morality). On closer inspection, however, both presuppose exactly the personal addition they were meant to avoid – the detailed examination of this is in Appendix C.5.
{p:kap-011.03} Is God to be morally evaluated – good or evil? Moral evaluation presupposes someone who could also have acted otherwise. The ordering principle, however, does not act, it only shows itself, as the gravity example in the previous section already showed – one cannot blame gravity for a glass breaking. A particularly inconspicuous variant of this error is the “fairness” trap: the sentence “the ordering principle is fair” sounds more sober than “God punishes the wicked,” but presupposes just as much a will and an intention. The substitution test reliably exposes this once one looks closely.
{p:kap-011.04} Where is God located – the localization question? It loses its meaning as soon as it is clear: there is no place, just as a natural law has no place. A natural law shows itself wherever one looks closely – not at a particular point in space.
## Shared Structural Error & Admissible Follow-Up Questions {#kap-012-shared-structural-error-admissible-follow-up-questions}
> [ANNOTATION chapter=kap-012-shared-structural-error-admissible-follow-up-questions level=2 parent=kap-006-10-questions-one-shared-error prev=kap-011-rationality-morality-localization next=kap-013-what-people-deify words=354 edition=74]
{p:kap-012.01} What, then, connects these nine resolved questions? The carpenter’s-template analogy supplies the image: if nine chairs from the same workshop all wobble in the same way, a carpenter does not examine every single chair leg but the shared template by which all nine were built. The same holds here: nine of the ten questions – existence, theodicy, the omnipotence trilemma, regress, the omnipotence paradox, proofs of God, rationality, moral evaluation, localization – dissolve in the same way once will, place, and intention are recognized as a shared, removable addition. The tenth question, the question of origin, is built on a different template and therefore remains standing – it needs none of these three additions to make sense. That this is so can even be secured methodologically, with Popper’s criterion of falsifiability: a test method that always arrived at the same result would be suspect, because it would then distinguish nothing anymore. That nine questions fall here and exactly one remains standing thus speaks for the seriousness of the examination – a method that indiscriminately confirms everything would have to be distrusted.
{p:kap-012.02} What follows from this for how to deal with the one question that remains open? The dying-child example shows the pattern on a small scale, in an experience many know: an unanswerable question – “why must I die?” – draws a second, answerable question in its wake: “how am I to live with this?” One does not answer the first question, but finds a second one that can actually be tackled. Applied to the question of origin, “why is there anything at all?” remains unanswerable, while a second, more helpful question remains: “does what exists show a testable order?” This is not a trick to make an unsolvable problem disappear, but an honest shift of attention to where something can actually be found. A full table with all ten questions, the respective addition, the reason for resolution, and the associated follow-up question is available for reference in the appendix; an additional column, “immunization mechanism,” is planned there – such as the shifting of responsibility in theodicy or self-deception in the rationality of faith.
# What People Deify {#kap-013-what-people-deify}
> [ANNOTATION chapter=kap-013-what-people-deify level=1 parent=- prev=kap-012-shared-structural-error-admissible-follow-up-questions next=kap-014-images-of-god-overview words=88 edition=74]
> [ANNOTATION gap: R5-GOT-03 Body as luxury idol added, with refutation condition in text. (ed. 81)]
> [ANNOTATION gap: R6-GOT-03 Luxury-idol passage reworded. (ed. 84)]
{p:kap-013.01 t:fragment} From religious to secular gods
{p:kap-013.02} After the previous chapter resolved nine of the ten classical questions about God from an epistemological standpoint, this chapter shifts perspective: away from the question of what is true about God, toward the question of what people, in fact, treat as God. This begins with a brief, non-evaluative overview of religious images of God, then turns to secular forms of deification – nation, career, consumption, and increasingly artificial intelligence. It ends with a set of criteria that distinguishes idolatry from mere strong attachment.
## Images of God – Overview {#kap-014-images-of-god-overview}
> [ANNOTATION chapter=kap-014-images-of-god-overview level=2 parent=kap-013-what-people-deify prev=kap-013-what-people-deify next=kap-015-what-gets-deified words=149 edition=74]
{p:kap-014.01} Without any claim to completeness, this section gives a brief overview of the cross-religious range of images of God; detailed material is in the appendix. Roughly, seven basic types can be distinguished: Abrahamic monotheism (a single, personal God), polytheism (multiple gods), pantheism (God equals nature), panentheism (the world in God, but God more than the world), deism (a creator who has not intervened since), apophaticism (God graspable only through negation), and non- or trans-theistic traditions such as certain strands of Buddhism. These seven types can be ordered relative to one another along five axes: personal versus impersonal, interventionist versus non-interventionist, transcendent versus immanent, one god versus many gods, nameable versus unnameable. At this point the aim is only placement, not evaluation – these images are understood existentially, in terms of how people live with them, not epistemologically, in terms of whether they are true (on that, see Ch. 4).
## What Gets Deified? {#kap-015-what-gets-deified}
> [ANNOTATION chapter=kap-015-what-gets-deified level=2 parent=kap-013-what-people-deify prev=kap-014-images-of-god-overview next=kap-016-recognizing-idols-criteria words=277 edition=74]
{p:kap-015.01} The thesis of this section is that deification is not confined to religious contexts. What is meant, quite generally: a finite, limited object is treated as though it were unconditional – as though it could not fail, could not be wrong, could never end. Three questions help to classify a concrete case:
{p:kap-015.02 t:list} - **Type of object**: Is it a person, an institution or collective, an ideology or an abstract concept, a substance or a consumer good, or is it the self?
{p:kap-015.03 t:list} - **Function**: What is the object used for – security or control, meaning or orientation, belonging or community, immortality or continuity, confirmation of one’s own worth?
{p:kap-015.04 t:list} - **Reach**: Does it affect only a single person, as with one’s own career, or is it collectively shared, as with nationalism?
{p:kap-015.05} An example makes this tangible: with the nation, the combination is collective, belonging, and security, collectively shared. With a career, it is abstraction or self, confirmation, and meaning, individual. With a guru, it is person, security, and meaning, collectively shared.
{p:kap-015.06} An – explicitly still open – candidate list of possible present-day idols includes money and capital, nation and state, scientism, progress and technology, the self, ideology and party, consumption and brand, partner and romantic love, career and success, body and health, art and genius cult, leader and guru, one’s own family as an institution, and increasingly artificial intelligence or superintelligence. With the latter, the claim to absoluteness and substitute function work structurally very much like religious models, recognizable by an observable immunity to criticism along the pattern “the AI knows better.” These axes and the candidate list remain deliberately open to discussion, not a closed system claiming completeness.
## Recognizing Idols – Criteria {#kap-016-recognizing-idols-criteria}
> [ANNOTATION chapter=kap-016-recognizing-idols-criteria level=2 parent=kap-013-what-people-deify prev=kap-015-what-gets-deified next=kap-017-the-cost-of-certain-images-of-god words=283 edition=74]
{p:kap-016.01} How, then, can idolatry actually be recognized, rather than merely defined in the abstract? The basic formula is: an idol is a finite, conditioned part of reality that is declared to be the unconditional whole – a category error along the Latin pattern *pars pro toto*, a part taken for the whole. Five criteria help in recognizing it in individual cases:
{p:kap-016.02 t:list} - **Claim to absoluteness**: The finite is treated as though it could not fail, could not be wrong, could never end.
{p:kap-016.03 t:list} - **Immunity to criticism**: Contradiction is fended off rather than examined – the same immunization mechanism already at work in individual self-deceptions.
{p:kap-016.04 t:list} - **Substitute function**: The idol fills the same gap described in the isolation argument – unconditional, reliable, immortal – only with a finite rather than a transcendent object.
{p:kap-016.05 t:list} - **Willingness to sacrifice**: Time, relationships, integrity are sacrificed for the object, regardless of what actually results from it.
{p:kap-016.06 t:list} - **Resistance to disappointment**: Even repeated failure of the object changes nothing about the attribution – the next setback is explained away, not taken as counter-evidence.
{p:kap-016.07} What matters here: not every strong attachment is already idolatry. What is decisive is the co-occurrence of several of these features, not mere strength of feeling. A practical test aids self-examination: “what happens to my identity if this object is taken from me?” Grief speaks against idolatry – it shows that something important is lost, but the person remains themselves. A genuine collapse of identity, by contrast, speaks for the object having taken the place that nothing finite can actually fill. This list of criteria remains open – its exact relationship to the three inadmissible additions from Chapter 2 has not yet been formally worked out.
# The Cost of Certain Images of God {#kap-017-the-cost-of-certain-images-of-god}
> [ANNOTATION chapter=kap-017-the-cost-of-certain-images-of-god level=1 parent=- prev=kap-016-recognizing-idols-criteria next=kap-018-orthodoxy-orthopraxy-two-axes-of-examination words=102 edition=74]
> [ANNOTATION gap: R5-GOT-04 Symmetry of examples; secular cases not elaborated, gap named. (ed. 81)]
> [ANNOTATION gap: R5-GOT-05 Power of the examiner and group ego of the series addressed. (ed. 81)]
> [ANNOTATION gap: R6-GOT-04 Secular-cases wording changed: no free pass for nation, market, progress. (ed. 84)]
{p:kap-017.01 t:fragment} When examination becomes ethical
{p:kap-017.02} Nine of the ten classical questions about God fail because of an inadmissible additional assumption (Ch. 1–3) – but this examination is not merely academic. Certain images of God are not only epistemologically untenable, but dangerous in the hands of institutions and individuals. This chapter separates two axes that are often conflated – what a sentence about God asserts, and what an action carried out in God’s name does – and applies the substitution test to practice rather than doctrine. It ends with the question that weighs most heavily: what remains of theodicy once its object is removed.
## Orthodoxy & Orthopraxy – Two Axes of Examination {#kap-018-orthodoxy-orthopraxy-two-axes-of-examination}
> [ANNOTATION chapter=kap-018-orthodoxy-orthopraxy-two-axes-of-examination level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-017-the-cost-of-certain-images-of-god next=kap-019-practical-substitution-test-on-historical-cases words=210 edition=74]
{p:kap-018.01} Two questions are here deliberately kept apart that are often confused in everyday life. Orthodoxy, right doctrine, asks: is a sentence about God true, free of contradiction, tenable? That is the question Chapters 1 through 7 deal with. Orthopraxy, right action, asks something quite different: does an action or institution invoking God avoid or cause harm? What matters: these two axes are independent of one another, not a continuum on which one automatically rises or falls with the other. A doctrine can be entirely correct as orthodoxy and still be practically harmful; conversely, a practice considered orthodoxically wrong can be humane and sustainable. This book’s critique of personal images of God in Chapters 1 through 7 is accordingly a critique of doctrine, of orthodoxy – it does not replace an examination of practice, of orthopraxy, which this chapter undertakes. “Nonsense” here thus means: the substitution test fails at the level of doctrine. “Sense” on the orthopraxy axis means something different: claim, experience, and action align without harming third parties. The substitution test itself can also be transferred to imperatives, not only to declarative sentences: “God wills that…” then becomes “The ordering principle wills that…” – and it is exactly this transfer that the next section demonstrates on concrete historical cases.
## Practical Substitution Test on Historical Cases {#kap-019-practical-substitution-test-on-historical-cases}
> [ANNOTATION chapter=kap-019-practical-substitution-test-on-historical-cases level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-018-orthodoxy-orthopraxy-two-axes-of-examination next=kap-020-institutional-abuse words=134 edition=74]
{p:kap-019.01} The following examples are systematic applications of the practical substitution test, not merely a list of atrocities. In the Crusades, “God wills it” fails – an ordering principle wants no wars. In the Inquisition, “God punishes the heretics” fails – an ordering principle does not punish. In the witch hunts, “God hates the witches” fails – an ordering principle does not hate. In colonialism, “God has sent us to civilize” fails – an ordering principle sends no one. In slavery, “God has appointed this group to serve” fails – an ordering principle assigns no roles. The shared finding: in every case, the combination of personal, intentional, and omnipotent fails. This must be distinguished from presentism – what is being evaluated is the structure of the argument, not a retrospective moral judgment of historical actors.
## Institutional Abuse {#kap-020-institutional-abuse}
> [ANNOTATION chapter=kap-020-institutional-abuse level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-019-practical-substitution-test-on-historical-cases next=kap-021-who-prevents-scrutiny words=202 edition=74]
{p:kap-020.01} The mechanism is simple: “instituted by God” structurally shields a position from criticism, regardless of concrete actions. Abuse scandals in church institutions are, seen this way, the structural consequence of an image of God that constructs authority as “conferred from above” rather than “testable from below.” The test question for institutions is accordingly: what changes in the power structure when God’s personality, will, and intention are struck out? A distinction is needed here: not every appeal to God’s will is abuse – the diagnosis applies where the appeal makes criticism impossible, not everywhere it provides comfort. The difference shows in two sentences that sound superficially similar but do different things: “God is with you in your grief” protects no one from disagreement – anyone who doubts it is not silenced, only left uncomforted; the statement stands on its own, without shielding any action or decision from scrutiny. “Disagreement with this decision is disagreement with God,” by contrast, withdraws the decision itself from any scrutiny, regardless of its content – here the appeal to God does concrete work: it prevents the decision from being examined. It is precisely this work, not the appeal to God as such, that is the object of examination.
## Who Prevents Scrutiny {#kap-021-who-prevents-scrutiny}
> [ANNOTATION chapter=kap-021-who-prevents-scrutiny level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-020-institutional-abuse next=kap-022-feminist-postcolonial-critique words=402 edition=74]
{p:kap-021.01} The preceding section described historical, institutional immunization against criticism. This section poses a more general question, still current today: which mechanisms structurally prevent exactly the kind of scrutiny this book itself demands? This is meant as self-reference, not as an accusation against any particular group – the same audit principle from Chapter 8, here applied to the conditions of the book’s own debatability. The presentation is therefore deliberately kept at the level of mechanisms, without naming individuals or groups – exactly as with the historical cases above, what counts is the structure of the argument, not who makes it.
{p:kap-021.02} Four such mechanisms can be distinguished:
{p:kap-021.03 t:list} - **Institutionally**, what the previous section described continues: authority is “conferred from above” rather than “testable from below” – criticism is then not refuted but categorically declared out of bounds, a charge of heresy instead of a counterargument.
{p:kap-021.04 t:list} - **Socially and existentially**, attachment anxiety is at work (Ch. 1): whoever questions the wish for a personal God often risks more than a lost debate – they risk belonging and community.
{p:kap-021.05 t:list} - **Epistemically**, the same dynamic that Chapter 7 describes for language models as a sycophancy-like pattern also holds for human discursive spaces, academic as well as religious: agreeing answers are received more positively than contradicting ones, which makes disagreement unattractive from the outset.
{p:kap-021.06 t:list} - **Diagnostically and rhetorically**, finally, the opposing position is often pathologized rather than examined – the same tipping danger that Chapter 5 describes for the diagnosis of “neurosis,” from a steering tool to an identity, also works against critics: it is then not the argument that is treated, but the critic themselves who is declared a case.
{p:kap-021.07} The consequences of this are considerable. Orthodoxy without the possibility of correction hardens into dogma – exactly the opposite that this book marks throughout (cf. Ch. 8). Abuse is thereby not primarily favored by malicious intent, but by lack of testability, as the previous section showed. And the readiness for revision that the book demands (Ch. 8) is undermined by exactly these four mechanisms, not refuted by counterarguments – an important difference, because undermining is not refuting. The substitution test applies here too: what changes in the debate when “God does not want this discussed” is replaced by “the ordering principle forbids the discussion”? This sentence, too, fails the test. Evidence and concrete cases, historical and contemporary, are in the appendix, in the derivation for Chapter 4.
## Feminist & Postcolonial Critique {#kap-022-feminist-postcolonial-critique}
> [ANNOTATION chapter=kap-022-feminist-postcolonial-critique level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-021-who-prevents-scrutiny next=kap-023-ethical-consequence-of-the-examination words=493 edition=74]
{p:kap-022.01} Mary Daly, in *Beyond God the Father* (1973), points to a further blind spot: the father figure is not only personal and intentional, it is also specifically coded as male. For the substitution test this means a fourth, culturally specific addition that likewise fails – the sentence “the ordering principle is male” does not hold. In practice this means: patriarchal family and church structures transfer a property that fails the substitution test, unnoticed, into a real order of power. In the meantime it has been clarified how gender is to be classified methodically: not as an independent fourth addition alongside will, intention, place, and personality, but as a special case of personality itself. The reason: gender already presupposes a subject to which it could be attributed in the first place. Where personality already fails, as shown in Chapter 2, the question of gender automatically falls away with it, without needing to be separately re-examined. A stand-alone fourth category would only have repeated the same error at a higher level – an additional special rule that cannot itself be derived from the substitution test. The special-case status, by contrast, preserves the methodological consistency of the whole book. One qualification is important, though: this decision concerns only the level of statement, i.e. the question “is the ordering principle male?” The level of effect – the father figure as a really operative image that legitimizes domination – remains untouched by this: it is ethically and socially relevant independently of this, and is not diminished by this classification.
{p:kap-022.02} Ruether, in *Sexism and God-Talk*, continues Daly’s critique more systematically and demands not only that the father figure be criticized but that the divine be positively redescribed, beyond patriarchal images – a demand that can be read as confirming that the non-personal, non-gendered “ordering principle” already points in this direction. Kwok Pui-Lan warns, from a postcolonial-feminist perspective, of another, more subtle problem: even “depersonalized” images of God can unnoticedly perpetuate Eurocentric norms of rationality – abstraction, systematicity. This is a direct challenge to this book’s own “ordering principle.” Added to this is a historical finding: the European history of God is at the same time a history of the justification of domination – “God has determined it so” legitimized colonialism, slavery, and racist hierarchization. The question of Eurocentrism cannot be fully resolved, but it can at least be delimited: the substitution test, as a procedure – naming an additional assumption, then checking its replaceability – claims no particular cultural origin itself and is in principle applicable to any tradition (cf. Appendix C.4, non-Western concepts of order). The concrete finding, however, of which additions fall away, was developed on the European monotheistic image of God – the procedure thus claims universality, the source material does not. This distinction between procedure and material is this book’s openly named limit, not a concealed one – a self-examination by the book’s own standard, one it must undertake because it fundamentally rules out self-exemption.
## Ethical Consequence of the Examination {#kap-023-ethical-consequence-of-the-examination}
> [ANNOTATION chapter=kap-023-ethical-consequence-of-the-examination level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-022-feminist-postcolonial-critique next=kap-024-theodicy-what-remains words=130 edition=74]
{p:kap-023.01} The substitution test is not politically neutral in its effect, even when applied methodically neutrally – it removes the theological ground from every “God wills it” used to justify power. This is not a political position of the book, but the logical consequence of the method, applied consistently to action-sentences. What must be kept separate: religious practice as such is not evaluated – what is examined is only whether a justification for an action passes the substitution test, in the same sense as the distinction from Chapter 4.3: a shared prayer before a burial needs no justification that passes the substitution test, because it forces no one into an action that would otherwise be scrutinized – it comforts without shielding anything from criticism. Comfort, community, ritual remain untouched by this.
## Theodicy: What Remains? {#kap-024-theodicy-what-remains}
> [ANNOTATION chapter=kap-024-theodicy-what-remains level=2 parent=kap-017-the-cost-of-certain-images-of-god prev=kap-023-ethical-consequence-of-the-examination next=kap-025-unity-without-a-subject words=672 edition=74]
{p:kap-024.01} An objection suggests itself: does this book solve the classical problem of theodicy, or does it merely remove its object? In classical theism, God is person, will, omnipotence, and goodness at once – and precisely from this arises the question of why suffering exists despite omnipotence and goodness. If God, by contrast, is conceived as an ordering principle without will, the theodicy question loses its object: an ordering principle permits nothing and prevents nothing, it only shows itself (Ch. 2). The process philosophy of Whitehead and Hartshorne, as well as Jonas’s idea of a self-limiting God, take a middle path – a limited, compassionate deity, which admittedly raises the question of whether it is still “God” in the classical sense. This book’s rebuttal remains consistent: the combination of omnipotent, omniscient, and perfectly good is itself an additional definition of God that would first need to be justified, not a standard against which the ordering principle must be measured. Whether this “defining away” is a solution or an evasion remains open – a decision for the reader, one the book does not preempt.
{p:kap-024.02} This, however, answers only half the question. The book does remove the object of the “why” question – there is no willing author who permits suffering – but the practical follow-up question from Chapter 2 remains: as the dying-child example there shows, an unanswerable “why” draws in its wake an answerable follow-up question, “how am I to live with this?” This follow-up question is taken up here, not merely restated. The answer lies in the feedback that Chapter 6.2 describes: suffering without a cosmic context of meaning – no test, no punishment, no higher plan – is thereby not meaningless, but freed from an additional burden of interpretation. It no longer needs to be justified with “what is this good for,” but may be taken as what, according to Chapter 6.2, it is anyway: feedback pointing to a violated order – sometimes one’s own, in the sense of a self-deception, but often the order of others or purely physical order, illness, accident, natural disaster, to which this category simply does not apply.
{p:kap-024.03} A clarification belongs here, because it is easily overlooked otherwise: if “God shows himself in nature” passes the substitution test (Ch. 2), that does not mean this order is benevolent. The greater part of living things exists in a constant struggle for survival – eating and being eaten, hunger, disease, the death of most offspring before they even reach adulthood. This is not a marginal phenomenon but the normal case of biological order. Ordering principle here explicitly does not mean caring principle: an ordering principle explains that and how something proceeds according to rule, not that this course is good for those involved. Whoever concludes from “nature is ordered” that it also means well is committing the same personal-addition error as with the will-and-intention addition of theodicy (Ch. 3) – only in reverse, as a silent assumption of benevolence rather than an open accusation.
{p:kap-024.04} An important boundary must be drawn here: not all suffering is feedback on one’s own rupture. Chapter 6.2 describes a mechanism for self-inflicted suffering, the self-deception, not a theodicy for all suffering; suffering through no fault of one’s own – a child’s illness, a natural disaster – remains without a comforting explanation. The book offers no substitute here for the lost comfort of a “higher plan,” only the honesty of not claiming a substitute where none exists. This splits “how am I to live with suffering?” into two sub-questions: for self-inflicted suffering, honest examination of whether a self-deception is being concealed helps – the practice exercise “self-deception audit” from Chapter 6.2 addresses exactly this. For suffering through no fault of one’s own, there is no resolution, only the renunciation of a false explanation, since none exists. This second answer is barer than any religious formula of comfort, but consistent with the rest of the book: a crutch that does not bear weight should not be claimed to bear it (cf. Ch. 9, crutch analogy).
# Unity Without a Subject {#kap-025-unity-without-a-subject}
> [ANNOTATION chapter=kap-025-unity-without-a-subject level=1 parent=- prev=kap-024-theodicy-what-remains next=kap-026-physical-l1-2-regularity-instead-of-miracle words=259 edition=74]
> [ANNOTATION gap: R5-GOT-06 Feedback capping added; holding on as normal case; working hypothesis. (ed. 81)]
> [ANNOTATION gap: R6-GOT-05 Feedback-capping passage shortened to certainty-feeling formula. (ed. 84)]
> [ANNOTATION gap: R6-GOT-06 Working-hypothesis hedging shortened; evidence marked unchecked. (ed. 84)]
{p:kap-025.01 t:fragment} The same pattern, repeated sevenfold
{p:kap-025.02} Having shown what fails to hold up in the personal God and where its deification becomes dangerous, the preceding chapters now give way to this chapter’s positive counter-proposal: the ordering principle, as it shows itself on seven levels, from physics to the self-examination of the book’s own method. The chapter follows these levels in order – physical, psychological, systemic, metatheoretical – and shows at every level the same recurring pattern of regularity, feedback, and testability, without any subject or will ever needing to stand behind it. At the end the chapter returns to the individual level: to the self-deception as the same rupture of unity, only in miniature, and to integrity as the way back.
{p:kap-025.03} A reminder up front, because this chapter works with more levels and divisions than any other: “seven levels” is itself a cut, not a number found in reality. Reality does not come in seven numbered compartments – the division is a tool that helps this book make recurring patterns visible, the way an anatomy textbook divides the body into organs without the body itself drawing those boundaries. Wherever, in what follows, level 3 is distinguished from level 4, or the physical from the psychological, it should always be kept in mind: the boundary lies in the cut this book makes, not in a seam that runs through reality itself. This caution is not a footnote but the reason the whole book speaks of “patterns” rather than “objects” (cf. Ch. 1.4, the hierarchy of separation levels, adopted from *Applied Ontology*).
## Physical (L1–2): Regularity Instead of Miracle {#kap-026-physical-l1-2-regularity-instead-of-miracle}
> [ANNOTATION chapter=kap-026-physical-l1-2-regularity-instead-of-miracle level=2 parent=kap-025-unity-without-a-subject prev=kap-025-unity-without-a-subject next=kap-027-psychological-l3-4-integrity-instead-of-obedience words=301 edition=74]
{p:kap-026.01} The pattern is shown most simply at the physical level, with the stone-and-water example: a stone sinks, wood floats, and this holds regardless of who is watching or what that person believes – pure regularity. The old, prescientific interpretation – a good harvest as a sign of benevolence, a failed harvest as wrath – is, by contrast, a classic category error: a will is presupposed where in fact only regularity is at work, such as rainfall and soil quality. The building-block analogy shows how enormous diversity can arise from a few, stable rules: the same building block, carbon, becomes, depending on its arrangement, diamond, paper, or the nucleus of a living cell.
{p:kap-026.02} A further, more far-reaching argument is supplied by the constancy of the natural constants – numbers like the gravitational constant or the speed of light, which appear to be the same everywhere in the universe. This reads as a pointer to the ordering principle. Fine-tuning and the anthropic principle sharpen this argument still further: the natural constants happen to fall within the narrow range that makes life possible at all. The substitution test shows clearly where the boundary runs here: “the constants are such that life is possible” passes as a mere description of a state. “The universe was tuned this way,” by contrast, fails, because “tuned” already carries a will and an intention. Multiverse theories and anthropic selection offer a non-personal alternative to this – their derivation is in the appendix. Finally, it is important that physical order does not thereby vanish from experience; it merely becomes the invisible background against which everything else can happen in the first place. That is why the physical level should not be classified as the lowest, least important stage, but as the load-bearing ground of the whole unity this chapter describes.
## Psychological (L3–4): Integrity Instead of Obedience {#kap-027-psychological-l3-4-integrity-instead-of-obedience}
> [ANNOTATION chapter=kap-027-psychological-l3-4-integrity-instead-of-obedience level=2 parent=kap-025-unity-without-a-subject prev=kap-026-physical-l1-2-regularity-instead-of-miracle next=kap-028-god-as-the-ideal-of-four-level-unity words=278 edition=74]
{p:kap-027.01} At the psychological level, something is added that the physical level lacks: a real possibility of choice. Whether one’s own mistake is faced or overlooked is genuinely open, unlike with a falling stone. The classical obedience model – good is whoever follows the rules – falls short here, because it only checks agreement with external rules, not the inner consistency of showing, thinking, and doing. More precisely, integrity therefore consists of four levels, not three, as an earlier version of this model assumed: the unity of thinking, feeling, saying, and doing. The earlier three-part division – expression, inner experience, action – had wrongly lumped thinking and feeling into one category, even though the two can come apart. A rupture exists whenever at least two of these four levels diverge from one another: thinking unequal to saying is lying, feeling unequal to doing is repression, saying unequal to doing is hypocrisy. Integrity makes such a divergence visible instead of hiding it.
{p:kap-027.02} Who actually checks this? The individual mind itself is the site of this coherence-check: a bad conscience is a felt feedback from within, not a judgment from outside handed down by someone else. Maturity accordingly consists not in avoiding tension but in integrating it – the rope analogy makes this vivid: a rope carries weight precisely because it is under tension; without tension it would hang slack and hold nothing. Faced with the unavoidable gap between one’s own standard and actual reality, people typically react in two ways: either they secretly lower the standard until it matches reality again, or they endure the tension without resolving it. Only the latter is, in the sense of this book, maturity.
## God as the Ideal of Four-Level Unity {#kap-028-god-as-the-ideal-of-four-level-unity}
> [ANNOTATION chapter=kap-028-god-as-the-ideal-of-four-level-unity level=2 parent=kap-025-unity-without-a-subject prev=kap-027-psychological-l3-4-integrity-instead-of-obedience next=kap-029-systemic-l5-6-institutions-world-organism words=537 edition=74]
{p:kap-028.01} What does the personal God from Chapter 1 have to do with this four-level unity? The thesis of this section is: he is its complete, contradiction-free embodiment – a conceived being in whom thinking, feeling, saying, and doing coincide without gap, entirely without the rupture that is unavoidable for human beings. The substitution test shows precisely in what sense this holds: “God is the unity of thinking, feeling, saying, doing” passes only as an ideal, as a standard against which one measures – not as a statement about an agent who produces or wants this unity. Ideal and fact never coincide: an ideal is by definition never fully attained, otherwise it would no longer be an ideal but simply a state. Deification in the problematic sense consists precisely in falsely asserting this ideal as an already embodied subject, as though someone actually existed who lives it. The same gap that in Chapter 1 produces the wish for a personal God – parents cannot deliver the full unity – thus also produces this ideal itself: God as the projection surface of four-level congruence, not as its real bearer.
{p:kap-028.02} A practical question follows from this: which people have most closely approached this unity – not “attained” it, that would be impossible, but embodied it most strongly by degree? Four test criteria help in an assessment, independent of mere introspection or self-report:
{p:kap-028.03 t:list} - **Thinking**: judgments are grounded, consistent across time and context, not adapted to the situation.
{p:kap-028.04 t:list} - **Feeling**: reported or displayed emotional reaction fits the situation, is not trained or suppressed – recognizable in expression, physiology, third-party testimony.
{p:kap-028.05 t:list} - **Saying**: public statement matches what is privately thought or said, without double discourse.
{p:kap-028.06 t:list} - **Doing**: acting under cost pressure – danger, loss, disadvantage – matches the first three levels; the hardest criterion, because lip service is most likely to break down here.
{p:kap-028.07} The method of examination deliberately does not rely on self-report alone – the same category error as in Chapter 1, where the difference between “I have discovered” and “I have imagined” already mattered. Instead it relies on the third-person perspective: biography, independent witness reports, documented behavior under pressure, comparison over long periods of time. This section also deliberately refrains from offering a concrete list of names of possible role models – not for lack of space, but for methodological reasons: any selection made by the author would produce exactly the retrospective hagiography this section itself warns against. A list would suggest a completed examination where in fact only the four criteria can be supplied, not their application to a particular case. The four criteria – thinking, feeling, saying, doing – thus remain a tool; their application is deliberately handed over to the readership. The book supplies an instrument of examination, not a finished verdict (cf. self-understanding, Preface) – consistent with Appendix C.8, the decision against a dedicated catalogue of authors or persons, and with Chapter 4.4, the deliberately nameless mechanisms that prevent debate. The question of who most embodies this unity is thus itself “inadmissible, but necessary” (cf. Ch. 1): never conclusively provable, but without it no orientation toward role models is possible. Precisely for this reason it remains a deliberately open exercise rather than a closed answer.
## Systemic (L5–6): Institutions & World Organism {#kap-029-systemic-l5-6-institutions-world-organism}
> [ANNOTATION chapter=kap-029-systemic-l5-6-institutions-world-organism level=2 parent=kap-025-unity-without-a-subject prev=kap-028-god-as-the-ideal-of-four-level-unity next=kap-030-metatheoretical-l7-testability-instead-of-mystery words=564 edition=74]
{p:kap-029.01} At the next level, the concern is no longer individual people but what people carry together. The intersection-and-traffic-light example shows how this works: an invisible, jointly recognized rule – everyone stops at red – enables coexistence without every intersection having to be renegotiated. But precisely here lies a danger too: an institution becomes a mere instrument of power as soon as its rules no longer apply equally to everyone. The referee example makes this clear – a referee who whistles differently for one team than the other no longer adjudicates order but power. Competition alone is an effective but not a sustainable ordering principle – only cooperation keeps competition on an orderly track, the way rules turn a contest into a fair contest in the first place. Money, national borders, legal persons are, in this sense, collective “inadmissible, but necessary” fictions: they function only because enough people jointly act as though they were real. The danger lies in such an agreement forgetting that it is an agreement, and instead presenting itself as a natural law that no one ever chose. That order can arise entirely without a central bearer is shown additionally by physics: emergence and self-organization, as described for instance by the physicist Ilya Prigogine, demonstrate that complex order provably arises without a center, from local rules alone – a third example alongside the traffic light and the referee. A fourth, independent example is supplied by cybernetics: Norbert Wiener showed as early as the 1940s that systems can maintain stable order through feedback alone – the ongoing measurement of their own deviation from a target value – entirely without a steering will that dictates every step. A thermostat is the simplest example of this, an ecosystem a more complex one; in both cases the decisive point is the same structure that this book’s own audit principle also uses (Ch. 5.5): feedback replaces steering.
{p:kap-029.02} A larger image, to be handled with caution, sums up this level: the image of the macro-organism World. It is explicitly meant as an image, not as an assertion of an ensouled whole – an examining instance via feedback, in the sense of the fever analogy (fever signals a disturbance without the body “wanting” anything), not a punishing will. This must be distinguished from Hegel’s world spirit, from pantheism, from esotericism, all of which assume an actual will or an actual consciousness behind the world. Information can, in this sense, be understood more as a substitute for religion than as a substitute religion: it orders knowledge and exchange, persists across generations, but has no center, is provisional rather than final, and claims traceability rather than authority. Wheeler’s elaboration “it from bit” – the idea that every physical “something” ultimately arises from information-theoretic “bits” – has already been derived in the Ontology book, including Landauer’s fallacy, and is only taken over here, not newly justified (cf. appendix, cross-reference). One fault line remains, though: traceability is often only a claimed, not an actually redeemed, entitlement, for instance when algorithms or training data are treated as trade secrets and thus withdrawn from scrutiny. The simulation argument of the philosopher Nick Bostrom, finally, shows something interesting: a simulated reality would reintroduce exactly the package of personal, intentional, and local that this book excludes throughout. The substitution test confirms this: “the simulation runs according to rules” passes, “the simulator wants something from us” does not.
## Metatheoretical (L7): Testability Instead of Mystery {#kap-030-metatheoretical-l7-testability-instead-of-mystery}
> [ANNOTATION chapter=kap-030-metatheoretical-l7-testability-instead-of-mystery level=2 parent=kap-025-unity-without-a-subject prev=kap-029-systemic-l5-6-institutions-world-organism next=kap-031-self-deceptions-as-a-structural-rupture-of-unity words=367 edition=74]
{p:kap-030.01} What happens when this book applies its own method to itself? The external-auditor analogy makes the underlying principle tangible: an auditing body that exempts itself from oversight ceases to be a genuine auditing body – it becomes a mere assertion. The audit principle therefore applies throughout: no level, not even the highest, that of the book itself, may exempt itself from it. The restaurant-critic example shows why this matters so much: a restaurant critic who rates his own restaurant, with no one else checking, delivers no genuine review, no matter how honest he feels about it. A falsification condition therefore ensures that even the book’s core thesis remains revisable: if it could be shown that one can deviate from one’s own order permanently and without consequence, the core thesis would be shaken. Its status is thus an assumption, not an already proven finding – it has withstood every examination so far, but remains in principle revisable. It is precisely in this readiness to put itself at stake that the difference between an ordering principle and a dogma lies.
{p:kap-030.02} Two related but distinct concepts deserve a brief distinction here: the hierarchy of separation levels from ontology and the seven levels of unity from this book have different objects – one concerns the individual observation, the other the order of the world as a whole – but they complement one another and can be read independently. But why speak of *one* recurring pattern at all, when it shows itself across seven quite different levels? The musical-theme analogy gives a first answer: just as a recurring musical theme across four different movements of a symphony speaks against mere coincidence, a recurring structural pattern across four or more levels speaks against pure chance. The strongest known attack on this argument is the so-called category-level objection: were only seven quite different kinds of order found here, whose mere surface similarity is wrongly asserted as a single, consistent principle? An extensive counter-check on this is in Appendix C.3. A warning remains important at this point: theory is not yet experience – the real test for everything said so far lies in actual life, to which the next chapter turns (transition to Ch. 4).
## Self-Deceptions as a Structural Rupture of Unity {#kap-031-self-deceptions-as-a-structural-rupture-of-unity}
> [ANNOTATION chapter=kap-031-self-deceptions-as-a-structural-rupture-of-unity level=2 parent=kap-025-unity-without-a-subject prev=kap-030-metatheoretical-l7-testability-instead-of-mystery next=kap-032-feedback-integrity-as-the-way-back words=162 edition=74]
{p:kap-031.01} An example makes the concept tangible: someone says their job makes them happy, while a heavy feeling sets in every Sunday evening. A self-deception is accordingly the sustained, unspoken abandonment of agreement between claim, inner experience, and action – not a moral flaw, but a structural rupture of unity, this time individual rather than cosmic. The difference from mere error is decisive: an error is correctable, a self-deception actively resists correction. What must be distinguished is ordinary, unavoidable deviation from structural, actively concealed self-deception. The exhaustion example shows this: it is not the bad day that is the self-deception, but the constant explaining-away of every counter-sign. Cognitive dissonance drives this – discomfort is resolved more by reinterpretation than by adjusting the conviction – and self-deception serves as a means to more effective deception of others: whoever has convinced themselves appears more credible. In short: an error is a single deviation, a self-deception is a system that ensures the deviation is not recognized.
## Feedback & Integrity as the Way Back {#kap-032-feedback-integrity-as-the-way-back}
> [ANNOTATION chapter=kap-032-feedback-integrity-as-the-way-back level=2 parent=kap-025-unity-without-a-subject prev=kap-031-self-deceptions-as-a-structural-rupture-of-unity next=kap-033-consequence-practice-without-dogma words=169 edition=74]
{p:kap-032.01} The bad-posture-and-back-pain analogy shows the pattern: the body compensates for a long time, until the symptom appears elsewhere. Translated, a concealed deviation reports itself elsewhere – as exhaustion, irritability, a crisis that seems to come out of nowhere. The diagnosis “neurosis” is itself a processing, not a found thing – necessary like the word “healthy.” It becomes dangerous as soon as it turns from a steering tool into an identity. The positive flip side: that suffering reports itself shows that one’s own order cannot be violated arbitrarily. One rarely simply listens, because the self-deception is built exactly to drown out quiet feedback; it often takes a crisis, because only a large signal breaks through the practiced explanation. After a crisis, two response patterns appear: external blame, which leaves the self-deception untouched, or honest self-examination. Integrity heals not by shortening the suffering, but by making the concealed deviation visible – a closed loop: order applies at every level, violation reports itself, and the way back leads only through open naming.
# Consequence: Practice Without Dogma {#kap-033-consequence-practice-without-dogma}
> [ANNOTATION chapter=kap-033-consequence-practice-without-dogma level=1 parent=- prev=kap-032-feedback-integrity-as-the-way-back next=kap-034-testable-function-instead-of-morality-salvation words=106 edition=74]
> [ANNOTATION gap: R5-GOT-07 Model is not life; incommensurability added. (ed. 81)]
> [ANNOTATION gap: R6-GOT-07 Model-is-not-life passage reworded; models as tools. (ed. 84)]
{p:kap-033.01 t:fragment} What follows from the model – & what does not
{p:kap-033.02} Whoever accepts the ordering principle from the previous chapter as a substitute for a personal God faces a practical question: what follows for one’s own life once dogma and classical moralism of guilt fall away? This chapter answers it without introducing new commandments. In place of prescription comes testable function, in place of the distant promise of meaning comes the present alignment of thinking, saying, and doing. Two brief practical exercises translate this into everyday life, before the chapter closes with the open question of whether, and who, will still need a personal God going forward.
## Testable Function Instead of Morality & Salvation {#kap-034-testable-function-instead-of-morality-salvation}
> [ANNOTATION chapter=kap-034-testable-function-instead-of-morality-salvation level=2 parent=kap-033-consequence-practice-without-dogma prev=kap-033-consequence-practice-without-dogma next=kap-035-finding-meaning-beyond-promise words=188 edition=74]
{p:kap-034.01} What concretely falls away when God as personal lawgiver falls away? Two things closely connected in everyday life. Dogma is an external command and presupposes a lawgiver who issued it – without a willing God, the basis for dogma in the classical sense also disappears. Morality in its classical form of guilt likewise presupposes a will that could have acted otherwise, in order to be able to attribute guilt at all – it too falls away in this form. In place of both, this book substitutes a replacement standard, the testable function: does a given behavior support the alignment of claim, thinking, and action, or does it undermine it? The carpenter analogy makes the difference from the old prescription vivid: a good carpenter does not follow a rigid list of rules but understands the statics of wood and joint – it is exactly this understanding, not the prescription itself, that preserves the capacity to act even in new, unfamiliar cases. Rules remain useful nonetheless, but for a different reason: as condensed experience. Their value lies in the understood purpose behind them, not in their mere character as command.
## Finding Meaning Beyond Promise {#kap-035-finding-meaning-beyond-promise}
> [ANNOTATION chapter=kap-035-finding-meaning-beyond-promise level=2 parent=kap-033-consequence-practice-without-dogma prev=kap-034-testable-function-instead-of-morality-salvation next=kap-036-the-danger-of-the-silent-norm-marking-it words=305 edition=74]
{p:kap-035.01} The search for meaning is itself psychologically built into human beings, no optional extra – comparable to a boot-up process no one gave themselves. This boot-up process needs, developmentally speaking, a first impulse from outside: the experience of being wanted, even before one could do anything about it oneself. Whoever did not receive this impulse, because father, mother, or both were absent, remained indifferent, or visibly did not want the child, carries a gap that cannot subsequently be filled by one’s own effort. Without judging it good or bad, this could be called a kind of original sin: not guilt, but an unchosen starting state. It is exactly at this gap that the father-figure promise sets in: whoever experiences themselves as unwanted searches especially urgently for a being-wanted greater than one’s own parents – for God. Traditionally, the father-figure promise thus answers the question of meaning through being wanted before the beginning of life, through an act that precedes one’s own existence.
{p:kap-035.02} The musical-piece analogy proposes a different path here: meaning lies in the sounding of a piece of music itself, not in a distant, justifying final chord that would only make everything good in retrospect. Translated, the book’s new concept of meaning consists in the alignment of action, thinking, and claim in the present moment – it needs neither a later compensation nor an initial begetting will to hold. In comparison, this makes a practical difference: meaning that depends on external being-wanted makes one’s own worth permanently in need of confirmation – one always needs renewed confirmation from outside. The meaning proposed here, by contrast, is present as soon as it is lived, without this dependency. What must be clarified: the wish for a willing begetter is not thereby rendered void or false – it is simply no longer a condition for present meaning.
## The Danger of the Silent Norm – & Marking It {#kap-036-the-danger-of-the-silent-norm-marking-it}
> [ANNOTATION chapter=kap-036-the-danger-of-the-silent-norm-marking-it level=2 parent=kap-033-consequence-practice-without-dogma prev=kap-035-finding-meaning-beyond-promise next=kap-037-do-we-still-need-god-going-forward-who words=124 edition=74]
{p:kap-036.01} Just as the seventh level from Chapter 5 needs an external auditing body so as not to harden into dogma, the norm won from one’s own integrity also needs such an auditing body – otherwise it risks the same danger in miniature. The decisive test question is: is this an understood, self-examined standard, or merely unreflective adaptation to one’s own surroundings? Two brief practical exercises help with this self-examination in everyday life. The “ordering-principle scan” consists of three short self-checks daily, morning, noon, evening: do what I am doing, what I am thinking, and what I claim currently agree? The “self-deception audit,” by contrast, tracks recurring justifications and examines them: does this justification actually explain something, or does it merely prevent a closer look?
## Do We Still Need God Going Forward – & Who? {#kap-037-do-we-still-need-god-going-forward-who}
> [ANNOTATION chapter=kap-037-do-we-still-need-god-going-forward-who level=2 parent=kap-033-consequence-practice-without-dogma prev=kap-036-the-danger-of-the-silent-norm-marking-it next=kap-038-god-artificial-systems words=250 edition=74]
{p:kap-037.01} Consistent with the isolation argument, this question splits into two independent sub-questions that must be answered separately. Will the ordering principle still be needed going forward? Yes, and structurally so – “need” is actually already the wrong word here, since one is subject to it as to gravity, not dependent on it as on a tool one could also set aside. Will a personal God still be needed going forward, though? This second question remains open, with three distinguishable answers, none of which the book prejudges. Whoever has a stable attachment history shows less structural need – for this person, an orthopraxy without a personal God appears plausibly sustainable. Whoever has the need but carries it openly as a necessary fiction finds existential meaning in it, even if it would not be tenable in the classical, orthodox sense. Whoever, by contrast, lets the need become a silent, unnamed fact opens the door to the susceptibility to abuse that Chapter 4 describes – it is not the need itself that is the problem, but its unnamed entrenchment. For institutions this means: with the substitution test they lose their epistemic authority to interpret, but not necessarily their social function. Comfort, community, ritual remain possible, provided they do not, as shown in Chapter 4.3, shield decisions from criticism – overall this is a matter of rebuilding, not necessarily of abolition. The book deliberately offers no prediction of what will actually happen, only the standard by which every individual answer can be honestly examined.
# God & Artificial Systems {#kap-038-god-artificial-systems}
> [ANNOTATION chapter=kap-038-god-artificial-systems level=1 parent=- prev=kap-037-do-we-still-need-god-going-forward-who next=kap-039-analogy-where-it-holds-where-it-breaks words=98 edition=74]
> [ANNOTATION gap: R5-GOT-08 AI as humanity in exchange added. (ed. 81)]
{p:kap-038.01 t:fragment} Mirror or being
{p:kap-038.02} Language models share with the ordering principle the same I-P-O structure of input, processing, output – and thus the same susceptibility to the category error with which this book begins. This short chapter examines where the analogy between artificial systems and God holds and where it breaks: at the missing feedback, the missing inner scrutiny, the missing whole that insists on coherence. From this follows a clear division of labor between system and human being, as well as a brief placement within the current discussion of whether artificial intelligence itself is becoming the “new God.”
## Analogy: Where It Holds, Where It Breaks {#kap-039-analogy-where-it-holds-where-it-breaks}
> [ANNOTATION chapter=kap-039-analogy-where-it-holds-where-it-breaks level=2 parent=kap-038-god-artificial-systems prev=kap-038-god-artificial-systems next=kap-040-processing-without-feedback-a-counterpoint words=105 edition=74]
{p:kap-039.01} One image sums up the relationship, the mirror metaphor: a mirror shows the shape of a face without having one itself. In the same way, a language model shows the shape of human reflection about God without reflecting itself. In this sense the analogy does hold: both the ordering principle and the language model share the same I-P-O structure and the same susceptibility to category errors. It breaks, though, wherever more than pure structure is at stake – where genuine choice, experience, and inner scrutiny would be required. A language model has no bad conscience, because it has no inner life that could be bad.
## Processing Without Feedback – A Counterpoint {#kap-040-processing-without-feedback-a-counterpoint}
> [ANNOTATION chapter=kap-040-processing-without-feedback-a-counterpoint level=2 parent=kap-038-god-artificial-systems prev=kap-039-analogy-where-it-holds-where-it-breaks next=kap-041-limits-of-machine-assistance words=199 edition=74]
{p:kap-040.01} A comparison makes this rupture tangible: a thermostat checks continuously against reality – if it is too cold, it switches on the heating. A calculator does not do this – it computes without checking whether the result fits reality. Structurally, a language model stands closer to the calculator than to the thermostat: it lacks an internal signal reporting agreement or deviation from reality. Training on agreement and helpfulness is not a solution to this problem but only a new shape of the same problem, for three reasons:
{p:kap-040.02 t:list} - A **reward-hacking-like pattern** favors sounding convincing over judging accurately – a model learns what is well received, not necessarily what is true.
{p:kap-040.03 t:list} - A **sycophancy-like pattern** ensures that agreeing answers are received more positively than contradicting ones, which systematically disadvantages disagreement.
{p:kap-040.04 t:list} - A **copy-of-a-copy problem**: if a model is trained on texts already produced by earlier models, errors can be amplified without anyone correcting the original.
{p:kap-040.05} The point of this section is: a human self-deception does not remain without consequence, because a human being is a whole that insists on inner coherence and offers resistance when there is deviation. A language model lacks exactly this whole – structurally, not by accident.
## Limits of Machine Assistance {#kap-041-limits-of-machine-assistance}
> [ANNOTATION chapter=kap-041-limits-of-machine-assistance level=2 parent=kap-038-god-artificial-systems prev=kap-040-processing-without-feedback-a-counterpoint next=kap-042-ai-as-the-new-god-current-comparative-literature words=137 edition=74]
{p:kap-041.01} So where does the sensible boundary for the practical use of such systems lie? The spirit-level analogy points to it: a spirit level is reliable for measuring whether something hangs straight – but it is not responsible for deciding whether the shelf belongs in that spot at all. The division of labor in this book follows the same pattern: the system takes over processing, sifting, formulating, pointing out blind spots. The human being takes over checking whether the result agrees with their own order. Practically, a simple rule for everyday life follows from this: never adopt the output of such a system unchecked. In the spirit of the self-examination this book demands throughout, this also applies to the book itself: even this text, where it speaks about language models, is subject to the same scrutiny it demands.
## AI as the “New God”? – Current Comparative Literature {#kap-042-ai-as-the-new-god-current-comparative-literature}
> [ANNOTATION chapter=kap-042-ai-as-the-new-god-current-comparative-literature level=2 parent=kap-038-god-artificial-systems prev=kap-041-limits-of-machine-assistance next=kap-043-self-examination-placement words=142 edition=74]
{p:kap-042.01} How does this chapter fit into the current debate? Two positions face each other here. Paganini, in *Der neue Gott* (2025), argues that AI is culturally taking on classical attributes of God – omniscience, omnipresence, authority. That is a question of cultural attribution, of how people perceive AI, while this book asks about structural testability, about what actually holds. The distinction matters accordingly: “AI acts like God” is not the same as “AI passes the admissibility test.” Delio, in *Künstliche Intelligenz braucht Religion* (2024), takes the opposite position: AI is occasion for a religious “re-enchantment” of the world. This book, by contrast, deliberately stays with a sober testing function, without joining in this re-enchantment. Together, both positions show the breadth of the current discussion around the “AI/God” analogy – this chapter offers the epistemologically sharpest reading of it, not a cultural-diagnostic one.
# Self-Examination & Placement {#kap-043-self-examination-placement}
> [ANNOTATION chapter=kap-043-self-examination-placement level=1 parent=- prev=kap-042-ai-as-the-new-god-current-comparative-literature next=kap-044-placement-in-the-history-of-philosophy words=124 edition=74]
> [ANNOTATION gap: R5-GOT-09 Series self-examination subsection, counter-case candidate, open question on order of reality versus language. (ed. 81)]
> [ANNOTATION gap: R6-GOT-08 Self-examination: critique aimed at own series as well; asymmetry point sharpened. (ed. 84)]
> [ANNOTATION gap: R6-GOT-09 Counter-case candidate sentence tightened. (ed. 84)]
{p:kap-043.01 t:fragment} Where this book stands – & where it does not
{p:kap-043.02} The final chapter applies the audit principle consistently to the book itself: no level may exempt itself from its own examination, not even the core thesis. It begins with placement in the history of philosophy, from Spinoza to Plantinga, then examines whether information would be an even stricter form of God, and brings the previous individual distinctions together in a shared five-level grid. After that the book itself is put on trial – as a necessary fiction, as an unbypassable frame, measured against its own criteria of admissibility. At the end, open edges remain, which the book does not conceal but names, along with a guide through the appendix that continues the deeper examination.
## Placement in the History of Philosophy {#kap-044-placement-in-the-history-of-philosophy}
> [ANNOTATION chapter=kap-044-placement-in-the-history-of-philosophy level=2 parent=kap-043-self-examination-placement prev=kap-043-self-examination-placement next=kap-045-information-as-a-stricter-form-of-god words=1037 edition=74]
{p:kap-044.01} Where can this book be placed within the history of philosophy? Several positions can be related to it, and it is worth considering them in groups rather than naming them all in one breath.
{p:kap-044.02} The oldest forerunner lies not in philosophy but in theology itself: the Johannine prologue – “In the beginning was the Word” – translates the Greek *Logos*, which already in Heraclitus meant an ordering, all-pervading principle of reason, not merely a spoken word. Where the prologue then personalizes this principle and identifies it with a concrete human being, this book stops at the first half of the thought: order precedes individual interpretation, without a person necessarily following from it.
{p:kap-044.03} The Stoa worked out this Logos idea most consistently in impersonal form and therefore deserves a dedicated, not merely incidental, mention. For the Stoics – Zeno, Chrysippus, later Epictetus and Marcus Aurelius – the Logos is no conversation partner, but an all-pervading, materially conceived fire of reason that gives the cosmos its order, to which a human being adapts through insight, not through prayer or sacrifice. “The Logos orders the cosmos” survives the substitution test almost unchanged – the Stoics themselves used “God,” “Nature,” and “Logos” largely interchangeably, without meaning a will or intention in the personal sense. The difference from this book lies in its scope: the Stoa inseparably linked its physics to a doctrine of virtue – living rightly meant being in accordance with the Logos – while this book deliberately keeps the descriptive and the normative question from Chapter 8.3 apart. The Stoa thus marks the oldest known convergence with this book’s core thesis, with the same blind spot as many later positions: will and intention were removed from the Logos, but not entirely from one’s dealings with it – “submission to the Logos” remains an attitude directed at an addressee, even though this addressee is no longer a subject.
{p:kap-044.04} A first group of positions already thinks of God in a similarly impersonal way to this book. Spinoza’s *Deus sive Natura* equates God with nature rather than with an intervening creator – the difference is that this book remains a testable model, while Spinoza asserts a metaphysical identity. Tillich’s “ground of being” understands God not as a being among other beings, though without Tillich’s reference to revelation. Whitehead’s process philosophy, in which God develops together with the world, fits the “unfinished” ordering principle of this book quite closely. Kant’s postulate of practical reason – existence not provable, but nonetheless to be presupposed – is the most precise forerunner of the category “inadmissible, but necessary” that this book uses throughout. Daoism likewise thinks of the absolute as process, without a personified creator god. Kabbalah, with the idea of *tzimtzum* – the world embedded in God, but God extending beyond it – supplies a physics-compatible counter-model. Advaita Vedanta, the most influential non-dual current of Indian philosophy, similarly distinguishes between a provisional God endowed with qualities (Saguna Brahman) and an impersonal, quality-less ultimate principle (Nirguna Brahman) – a more detailed placement with its own counter-check is in Appendix C.4. Cupitt, in *Taking Leave of God*, understands God as a human-made value-figure without ontological claim – the closest relationship to this book among all the positions named, though without its claim to falsifiability.
{p:kap-044.05} A second group offers less closeness in content than methodological tools. Hume’s skepticism toward causality, identity, and God as mere projections serves here as a tool against category errors, not as an endpoint of the book’s own position. Thomas Aquinas’s natural law shares the intuition of a consistent order but parts ways exactly at the point of the personal lawgiver. Popper’s falsifiability, finally, is the method this book applies throughout, not merely cites. Flew, in “Theology and Falsification” (1950), asks what would actually refute a statement about God – the most immediate forerunner of the substitution test this book uses.
{p:kap-044.06} A third group, finally, supplies four further points of contact, each at a particular point in the argument, not in its overall design. Wittgenstein’s critique of language – the insight that many philosophical problems arise from the misleading grammar of everyday language – provides a model for the substitution test itself: both procedures examine a sentence by asking what it actually accomplishes once removed from its familiar linguistic surroundings. Nietzsche’s genealogy – the question of what historical need an idea arose from, rather than only whether it is true – provides the methodological model for the question, in Chapter 1, of why people think of God as personal. Heidegger’s ontological difference – the distinction between a being and Being itself, which is no further thing alongside things – is the philosophically closest relative to the ordering principle, even though Heidegger’s own path is a different one. Bonhoeffer’s idea of a “religionless Christianity,” developed in the final months of his life before his execution, is an early forerunner, arising from lived practice rather than theory, of the depersonalization this book systematically carries out. A more detailed placement of all four positions is in the appendix, in the derivation for this chapter.
{p:kap-044.07} A fourth group, finally, shows where this book departs from obvious alternatives. Hick, in *An Interpretation of Religion*, distinguishes an inaccessible “Real in itself” from the traditions as cultural interpretations of this Real; it remains open whether the thesis that all traditions are equally valid is itself already an unjustified additional thesis. Jonas and process theodicy in Whitehead and Hartshorne conceive God as a self-limiting, compassionate power rather than as a depersonalized ordering principle – a middle path this book does not follow. The analytic counter-position – Swinburne, Mackie, Plantinga – defends or attacks the personal God with probability arguments and here serves mainly as a contrasting backdrop, without being pursued further. James, in *The Varieties of Religious Experience*, describes the structure of religious experience itself, not merely its psychological function – an important reference point for Appendix C.4. Schellenberg, in 1993, formulates in *Divine Hiddenness and Human Reason* the argument from nonresistant nonbelief: why should sincere seekers fail to find faith, if God were personal and loving? The counter-question here is why an impersonal ordering principle should provide “religious orientation” at all – a detailed counter-check on this is in Appendix C.2.
## Information as a Stricter Form of God? {#kap-045-information-as-a-stricter-form-of-god}
> [ANNOTATION chapter=kap-045-information-as-a-stricter-form-of-god level=2 parent=kap-043-self-examination-placement prev=kap-044-placement-in-the-history-of-philosophy next=kap-046-5-levels-of-examination-from-genesis-to-meaning words=881 edition=74]
{p:kap-045.01} This section pursues a chain of thought across three stages: from family through God to information. Family stands for necessity, God for ideal, information for testability. What kind of chain this is matters from the outset: it is the developmental line of the whole book, not a deduction with compelling proof, but at every point the best available explanation for the failure of the previous step.
{p:kap-045.02} The three stages in detail: Family is, developmentally, not a matter of choice, a *conditio sine qua non* – the attachment figure is the first, unavoidable giver of order and reliability in a child’s life (Ch. 1). God arises at the second stage because the family cannot fully deliver the four-level unity of thinking, feeling, saying, and doing – God then appears as a personal idealization of precisely this unity, no longer necessarily given like the family, but wished for (Ch. 5). Information, finally, replaces the ideal at the third stage with a depersonalized, formally testable measure, in the sense of Shannon or Kolmogorov – no longer wished for or believed, but measured. With each stage of this chain, the degree of personality decreases while testability increases: family is maximally personal, without formal testability. God is personal, but already partly abstracted, “inadmissible, but necessary.” Information has no remaining trace of personality and maximum testability – but loses, as will shortly become clear, normativity and meaning in the process. This chain is to be classified as abduction, not as a narrative of progress: each stage is the most plausible reaction to the failure of the previous one, not a necessary logical consequence – the same movement as the substitution test in miniature (Ch. 2), here as a developmental line on a larger scale.
{p:kap-045.03} By what can it be measured which of these three stages actually offers the best explanation? Five criteria from the theory of *inference to the best explanation*, developed by the philosophers Lipton and Harman, help with this:
{p:kap-045.04 t:list} - **Explanatory power** asks how much of the initial finding is explained without additional assumptions – God fully explains the failure of the family stage, the unattainable four-level unity, without a further premise.
{p:kap-045.05 t:list} - **Simplicity or parsimony** asks how many independent additional assumptions are needed – information no longer needs personality and is thus more parsimonious than God, but pays for this, as the next section shows, with a loss of normativity; the criteria thus work against one another here, not simply add up.
{p:kap-045.06 t:list} - **Scope** asks whether an explanation also accounts for neighboring findings, not just the initial one – God as ideal additionally explains why real attachment figures come close, but never fully deliver (Ch. 5.3).
{p:kap-045.07 t:list} - **Conservatism** asks how much of what is already established remains applicable, here the substitution test from Chapter 2 – all three stages pass the same test, none requires a new method of examination.
{p:kap-045.08 t:list} - **Testability**, finally, asks whether a hypothesis provides a falsification condition at all – the sharpest of the five criteria, one that ultimately also decides the so-called reverse test: a return to God would only be the better explanation if it could be shown that psychological normativity (Ch. 5.2) actually collapses without personality.
{p:kap-045.09} No such finding exists so far, so the forward direction – from family through God to information – remains the tested direction, not merely the preferred one. What matters here: these five criteria are not equally ranked. **Testability has veto power** – a hypothesis without a falsification condition fails on account of the audit principle (Ch. 8.3) regardless of its otherwise explanatory power. The remaining four criteria, by contrast, are weighed against one another, not added up. “Best explanation” thus remains itself a tested, not merely an intuitive, attribution.
{p:kap-045.10} What about the reverse direction? The so-called reverse test examines the chain backward, from information through God back to family, and asks: would every stage also be plausible as a return to the previous one, should the next stage fail? The transition from information back to God would only be plausible if the missing normativity and meaning of the third stage proved unfixable and a personal instance demonstrably closed this gap. The second condition, however, is not met: normativity and meaning already arise at the psychological level, through integrity (Ch. 5.2), entirely without recourse to personality. The return to God is therefore not the better explanation, only an older one. The transition from God back to family would only be plausible if the ideal of four-level unity could only be sustained in a real, personally experienceable attachment figure – but this is already disproved by Chapter 5.3 itself: the ideal remains a standard without complete real embodiment, otherwise it would no longer be an ideal but a mere state. The overall finding of the reverse test is thus: the chain is not symmetrically reversible. The forward direction – necessity to ideal to testability – remains at each point the more plausible explanation; a backward movement would itself again be a “convenience solution” in the sense of Chapter 9.1, not a new abduction. This does not, however, rule out that someone might individually, for biographical rather than argumentative reasons, take a step backward in the chain – this finding concerns only the quality of explanation, not the possibility of a personal life decision.
## 5 Levels of Examination: From Genesis to Meaning {#kap-046-5-levels-of-examination-from-genesis-to-meaning}
> [ANNOTATION chapter=kap-046-5-levels-of-examination-from-genesis-to-meaning level=2 parent=kap-043-self-examination-placement prev=kap-045-information-as-a-stricter-form-of-god next=kap-047-relationship-to-the-clerical-scholastic-method words=635 edition=74]
{p:kap-046.01} This independent testing grid brings together the book’s previous individual distinctions – genesis versus validity, is versus ought, the substitution test – under a shared tool. It is thus not a new thesis but sharper instruments for already existing thoughts. The occasion for this is that the father figure, the ordering principle, information, and research-program practice can each be interrogated on five independent levels that have so far regularly been conflated:
{p:kap-046.02 t:list} - **Genesis and motivation** ask why a need arises at all – developmentally, causally, possibly shaped socioculturally, for instance through attachment theory. This does not yet answer a question of validity; otherwise a genetic fallacy would be committed (Ch. 4.4), in which one wrongly infers the truth of an idea from its origin.
{p:kap-046.03 t:list} - **Abduction** asks which hypothesis best explains the previous step – a methodological status, not a guarantee of truth, one that carries the chain from family through God to information (see above).
{p:kap-046.04 t:list} - **Validity and truth**, by contrast, ask whether a statement holds independently of the quality of its explanation – its own level, not to be confused with abduction, since the best available explanation can still be false. This is where the substitution test comes in.
{p:kap-046.05 t:list} - **Normativity** asks whether an order obligates or merely describes – is versus ought: the father figure carries both, information only description, without an ought (see the third stage above), the research program potentially both again, with the audit as the instance of obligation.
{p:kap-046.06} An earlier gap in the book concerned exactly this question of normativity, and it deserves to be named openly: Chapter 5.2 claims that integrity “obligates,” i.e. an ought, while the book elsewhere consistently claims descriptiveness, i.e. only an is (Ch. 3, Preface). The so-called Humean gap – the insight that an ought can never be strictly derived from a mere is – had not previously been separately crossed, only tacitly stepped over.
{p:kap-046.07} How does this resolve? Not by circumvention: the book does not derive an ought from a mere is, but shows that at levels 3 and 4 both are present at once, not one after the other. The coherence-check can be described psychologically as a mechanism – a bad conscience as a measurable, physically felt feedback (Ch. 6.2) – and it is exactly this mechanism that is at the same time experienced as obligating by the person being examined. This is not an inference from fact to norm, but the finding that the fact itself – the coherence mechanism – already contains the experience of obligation, without an additional step “and therefore you ought” having to be inserted. A parallel makes this vivid without itself being proof: pain. “Tissue damage is present” and “that hurts, stop” are not two sentences connected by an inference, but two descriptive levels of the same process. Whoever doubts that pain is experienced as obligating doubts a psychological fact, not a logical derivation – the coherence rupture of the self-deception (Ch. 5.4) works by the same pattern.
{p:kap-046.08} A limit to this resolution remains, though, and should not be concealed: it explains why people experience obligation, not whether they actually *should* feel obligated. This second, deeper question remains, like the question of origin itself (Ch. 2.2), ultimately standing at the zero point. The book claims here only to make the transition visible rather than hidden (cf. transparency goal, Preface), not to finally resolve the underlying is-ought problem itself. For the practice axis from Chapter 6, this means: it hangs on an openly named, not an unnoticed “inadmissible, but necessary” stipulation. Whoever does not accept experienced obligation as a sufficient reason to act can consistently remain at pure description – the book does not claim this choice is impossible, only that most readers do not in fact make it (cf. Ch. 5.2, maturity as integrated tension).
## Relationship to the Clerical & Scholastic Method {#kap-047-relationship-to-the-clerical-scholastic-method}
> [ANNOTATION chapter=kap-047-relationship-to-the-clerical-scholastic-method level=2 parent=kap-043-self-examination-placement prev=kap-046-5-levels-of-examination-from-genesis-to-meaning next=kap-048-what-this-book-claims-what-it-does-not words=387 edition=74]
{p:kap-047.01} An objection suggests itself: does the sequence of this book – thesis, finding, counter-finding, placement – not sound suspiciously like theology? It is examined here, not fended off. There is indeed a formal ancestor: the scholastic *disputatio* in Thomas Aquinas, likewise structured into thesis, objections, response – structurally quite similar to this book’s admissibility matrix and its four counter-checks. Related, but with an opposite drive, is also the apophaticism of Pseudo-Dionysius, Eckhart, Maimonides: the same stripping of properties, but from an opposite motivation – there to protect God’s ungraspability, here in favor of falsifiability. The next academic forerunner is Flew (1950), the most immediate forerunner of the substitution test. The decisive difference from all three lies in institutional attachment: clerics cannot simply argue away God’s personality, will, and intention, because these three are load-bearing pillars of doctrine for their institution – creation, providence, revelation depend on them. This book’s method, by contrast, deliberately places itself at the edge of, or outside, any institution, closer to process theology and to non-realist theology in the sense of Cupitt. Overall, then, one can say: the form is inherited from the clerical and scholastic tradition, while the content – the removal of personality – marks precisely an exit from clerical doctrine.
{p:kap-047.02} To be distinguished from this is a second, older phenomenon: the explicit commandment of some religious communities to remain silent about God or not to name him – for instance the Jewish prohibition on pronouncing the divine name (the Tetragrammaton), or the reticence to represent God pictorially or conceptually in Islam. This is not philosophical apophaticism in the sense of the previous paragraph, which follows from the ungraspability of the object, but a commandment of reverence: God is not to be instrumentalized, not to be taken lightly into the mouth, regardless of whether anything at all could be said about him. For this book, which speaks extensively about God, this placement matters: a commandment of reverence is directed against a particular way of handling the word, not against the investigation itself – comparable to the difference between treating a subject disrespectfully and treating it at all. Whether the deliberately sober language chosen here sufficiently honors this commandment or inevitably violates it, the book cannot decide for itself – that remains a question for each reader, coming from their own tradition.
## What This Book Claims – & What It Does Not {#kap-048-what-this-book-claims-what-it-does-not}
> [ANNOTATION chapter=kap-048-what-this-book-claims-what-it-does-not level=2 parent=kap-043-self-examination-placement prev=kap-047-relationship-to-the-clerical-scholastic-method next=kap-049-audit-of-its-own-model words=55 edition=74]
{p:kap-048.01} The book makes no claim to have thought something fundamentally new about God. It continues well-known movements in the history of philosophy, combined with its own instrument of examination, the I-P-O scheme. The actual contribution lies not in a new idea about God, but in a new, consistent way of testing which old ideas hold.
## Audit of Its Own Model {#kap-049-audit-of-its-own-model}
> [ANNOTATION chapter=kap-049-audit-of-its-own-model level=2 parent=kap-043-self-examination-placement prev=kap-048-what-this-book-claims-what-it-does-not next=kap-050-necessary-fiction-vs-convenience-solution-self-test words=16 edition=74]
{p:kap-049.01} The same examination the book performs on other images of God is here applied to itself.
### Necessary Fiction vs. Convenience Solution – Self-Test {#kap-050-necessary-fiction-vs-convenience-solution-self-test}
> [ANNOTATION chapter=kap-050-necessary-fiction-vs-convenience-solution-self-test level=3 parent=kap-049-audit-of-its-own-model prev=kap-049-audit-of-its-own-model next=kap-051-two-kinds-of-order-reality-and-language words=97 edition=74]
{p:kap-050.01} The crutch analogy supplies the standard: a crutch is openly recognizable and is set aside once it is no longer needed – a convenience solution prevents exactly this. Applied to the core thesis, “God as ordering principle” is a necessary fiction as long as it does not forget its status as an assumption; this boundary must be examined again and again, not drawn once and for all. What the I-P-O scheme cannot deliver: no answer to the question of origin, no confirmation that the seven levels really are one principle, no guarantee against an undiscovered convenience solution.
### Two Kinds of Order: Reality and Language {#kap-051-two-kinds-of-order-reality-and-language}
> [ANNOTATION chapter=kap-051-two-kinds-of-order-reality-and-language level=3 parent=kap-049-audit-of-its-own-model prev=kap-050-necessary-fiction-vs-convenience-solution-self-test next=kap-052-ordering-principle-as-an-unbypassable-frame words=460 edition=74]
{p:kap-051.01} Before it can be said that the ordering principle is an unbypassable frame, a distinction must be caught up on that this book has so far tacitly presupposed but never named. There are two quite different things that can be called “order,” and the two must not be confused.
{p:kap-051.02} The first is **reality’s order**: the order that exists in reality itself, independent of whether and how people speak about it. It shows itself, for example, in the fact that a balance between stability and flexibility is possible at all – a natural law that holds without changing arbitrarily, but also without being so rigid that no development, no adaptation, no life could arise from it. Without this balance there would be either pure chaos, in which nothing would hold, or pure rigidity, in which nothing could change anymore – both exclude order in the sense meant here. This order of reality is what this book’s ordering principle actually means when speaking of natural law, coherence-check, or a functioning institution (Ch. 5): something that shows itself regardless of whether anyone is looking.
{p:kap-051.03} The second is **language’s order**: the human-made conceptual order – words, categories, levels, criteria – with which people try to trace reality’s order without ever coinciding with it. Every cut this book has spoken of (Ch. 1.4, Ch. 5, appendix) belongs to this second kind: the seven levels, the three additions, the substitution test itself, even the word “ordering principle” – all language’s order, not reality’s order. The research-program pipeline from the previous section also belongs entirely to language’s order: hypotheses, matrix, falsification conditions are tools with which language’s order disciplines itself so as to come as close as possible to reality’s order – they are not reality’s order itself.
{p:kap-051.04} Why is this distinction only now, at the end of the book, named explicitly rather than at the beginning: it is best understood where the most is at stake – at the point where an entire research program claims to come closer to reality’s order than any single, unsystematic attempt. Precisely for this reason, no matter how elaborate, no system of language’s order, not even the research-program pipeline, can ever claim to be identical with reality’s order – it can only approach it, step by step and again and again corrected. This is the real reason Chapter 2.2 leaves the question of origin open, why this book consistently distinguishes between “passes the substitution test” and “is true,” and why the four questions at the end of the previous section must remain open rather than be answered: all of them ask, in different forms, how close a language order can come to reality’s order – a question that can only ever be posed anew, never answered once and for all.
### Ordering Principle as an Unbypassable Frame {#kap-052-ordering-principle-as-an-unbypassable-frame}
> [ANNOTATION chapter=kap-052-ordering-principle-as-an-unbypassable-frame level=3 parent=kap-049-audit-of-its-own-model prev=kap-051-two-kinds-of-order-reality-and-language next=kap-053-does-the-model-withstand-its-own-criteria-of-admissibility words=110 edition=74]
{p:kap-052.01} The language example shows the problem: every questioning of a sentence already presupposes language, grammar, a concept of truth. Translated, this means: to test order, one already needs a standard – and the ordering principle itself supplies this. An independent external touchstone would itself already have to presuppose order and would thus not stand outside it. This differs from the admissible self-examination of the seventh level, where a concrete falsification condition can be given – here there is no position outside any order, just as, in the image of one’s own eyes, one can only note that one is already standing within the frame the moment one begins to ask.
### Does the Model Withstand Its Own Criteria of Admissibility? {#kap-053-does-the-model-withstand-its-own-criteria-of-admissibility}
> [ANNOTATION chapter=kap-053-does-the-model-withstand-its-own-criteria-of-admissibility level=3 parent=kap-049-audit-of-its-own-model prev=kap-052-ordering-principle-as-an-unbypassable-frame next=kap-054-open-edges words=64 edition=74]
{p:kap-053.01} The origin is traceable: a recurring pattern across several independent levels. A falsification condition can be named: a permanently consequence-free violation of order would refute the model. The finding so far is that the model has withstood every examination – something different from “proven forever.” The status accordingly remains an assumption, not a proven fact; readiness for revision is the distinguishing mark from dogma.
## Open Edges {#kap-054-open-edges}
> [ANNOTATION chapter=kap-054-open-edges level=2 parent=kap-043-self-examination-placement prev=kap-053-does-the-model-withstand-its-own-criteria-of-admissibility next=kap-055-fundamentally-the-frame-cannot-be-confirmed-from-outside words=10 edition=74]
{p:kap-054.01} What remains when the frame cannot be confirmed from outside?
### Fundamentally: The Frame Cannot Be Confirmed From Outside {#kap-055-fundamentally-the-frame-cannot-be-confirmed-from-outside}
> [ANNOTATION chapter=kap-055-fundamentally-the-frame-cannot-be-confirmed-from-outside level=3 parent=kap-054-open-edges prev=kap-054-open-edges next=kap-056-continuation-the-concept-of-god-as-a-hypothesis-within-the-r words=44 edition=74]
{p:kap-055.01} The ordering principle is itself already the frame within which every examination takes place. Whoever asks whether the frame holds already stands within it – the condition for any examination to be possible at all. This boundary cannot be fixed by a later edition.
### Continuation: The Concept of God as a Hypothesis Within the Research Program {#kap-056-continuation-the-concept-of-god-as-a-hypothesis-within-the-r}
> [ANNOTATION chapter=kap-056-continuation-the-concept-of-god-as-a-hypothesis-within-the-r level=3 parent=kap-054-open-edges prev=kap-055-fundamentally-the-frame-cannot-be-confirmed-from-outside next=kap-057-editorial-terminology-the-level-question-tone-imagery words=843 edition=74]
{p:kap-056.01} This allows a question to be answered that has so far only resonated implicitly: how exactly does this book’s concept of God relate to the research program it comes from – as a mere building block within it, or as something more foundational? Both at once, and this is not a contradiction but two different questions with different answers. Within the knowledge structure of the research program, the “ordering principle” concept is a single, tested building block among many – a stage, not a foundation in itself, as the rest of this section shows. At the same time, though, the question from which this concept arose in the first place – the wish from Chapter 1 for an instance that is unconditional, infallible, and reliable, that neither deceives nor can be deceived – contains exactly the same question that motivates the research program as a whole and determines its architecture. A research program designed to stop unjustified generalizations, uncover hidden assumptions, and let no claim stand unchallenged pursues, in substance, the same wish for a reliable, non-deceptive order that Chapter 1 derives psychologically – only no longer directed at a person, but translated into a procedure that must continually re-earn its trust rather than simply claim it like an authority. The concept of God is thus not only an object the research program examines, but at the same time the psychological reason why a research program with exactly this architecture – audit instead of authority, falsifiability instead of revelation, fallback into an archive instead of tacit persistence – was built at all. Being both a motivating origin and a tested building block at once is not, in this, a circular argument: the origin explains why the search happens; the building-block status prevents this origin from granting the concept itself a special status it has not earned through its own testability – the same ban on self-exemption that Chapter 8.3 demands throughout.
{p:kap-056.02} What cannot be fixed by a later edition can, however, be kept open through an ongoing, publicly traceable examination – and exactly for this purpose there exists a concrete, institutional place outside this printed book. The “ordering principle” concept of this volume is not a stand-alone thought but a stage within a larger, multi-volume research program by the same author (Ch. 1.4, borrowed foundation), documented and maintained as an open, actively developed pipeline at <https://github.com/finkeissen>. This pipeline formalizes exactly the audit principle this book demands throughout, as an actual procedure: any claim not explicitly tied to a concrete problem context counts as inadmissible and is not processed further – the same rule this volume applies as the substitution test to the question of God, generalized here to every knowledge claim. New, still unconfirmed thoughts pass there through ordered stages – from a first, provisional hypothesis through a tested statement registered in a knowledge structure to testable predictions – and fall back, upon failure, into an archive specifically provided for this, rather than tacitly persisting. For this book’s “ordering principle” concept, this means concretely: this printed edition captures a particular state of examination, not a final state. Should the core claim fail to hold up under this ongoing examination – through a counter-finding that this book’s own audit principle would itself have to recognize as sufficient – that would be no silent contradiction of the book, but the very consequence the book itself demands.
{p:kap-056.03} At the end, then, a question arises that this book does not answer, but hands back as a standard to the research program itself – in the same sense in which the previous section shows that there is no position outside any order: what would a research program have to be like to rightfully count as the furthest order possible for human beings – not because it knew everything, but because it would nowhere still have to claim a position outside its own examination? How would it have to be built so that every future claim of order could only present itself as a further development within it, not as an independent competitor from outside – without this very closure itself becoming the immunization against which Chapter 4 warns? What structure would ensure that no single claim any longer overturns an entire order revolutionarily, but that every change is only possible as one of many small, individually tested steps – evolution rather than revolution in substance, without this word here claiming more than the pipeline structure itself already shows? And at exactly what point would faith and knowledge cease to be two different chapters, and become recognizably two names for the same starting point – a commitment without ultimate justification, as already described by the “inadmissible, but necessary” status from Chapter 2.1, held openly as a commitment on the one hand, continually tested against experience on the other? This book does not answer these four questions – it holds them open, in the same sense in which it holds open the question of origin from Chapter 2.2, and leaves them to the same ongoing examination this section is about.
### Editorial: Terminology, the Level Question, Tone, Imagery {#kap-057-editorial-terminology-the-level-question-tone-imagery}
> [ANNOTATION chapter=kap-057-editorial-terminology-the-level-question-tone-imagery level=3 parent=kap-054-open-edges prev=kap-056-continuation-the-concept-of-god-as-a-hypothesis-within-the-r next=kap-058-no-closing-word-feedback-to-the-readership-as-method words=264 edition=74]
{p:kap-057.01} A few editorial points also deserve to be openly named. Terminologically, it has been decided: “base model,” not “core axiom” – because “axiom” suggests an unrevisable stipulation, while “model” already carries in its own name the falsifiability this book demands throughout (Ch. 8, audit principle). The glossary marks this terminology as binding accordingly. What remains open, by contrast, is the level question: whether the physical and the psychological level are actually the same principle, or only two orders that resemble one another but are ultimately different. Also open is the tone toward other languages and traditions: other paths toward origin and unity count in this book as “equally valid” – what remains unclear is whether this is meant as the same search or as an equally valid answer, which would be two different claims. The image of the macro-organism, finally, is explicitly meant as an image; exactly where the boundary to reification lies remains to be examined individually. None of these points is a defect to be fixed, but an invitation to further work. Concretely, after this version’s argumentative pass, the following deliberately remains open: the non-Western integration remains a convergence observation, not a completed translation (Appendix C.4). Sections C.5 through C.7 – personal proofs of God, reformed epistemology, the God-of-the-gaps self-examination – remain provisional, as marked in the text itself. The level question between the physical and the psychological remains undecided. The difference from an earlier version lies in the fact that, in each case, a reason is now given for why something remains open, not merely the assertion that it is open.
### No Closing Word – Feedback to the Readership as Method {#kap-058-no-closing-word-feedback-to-the-readership-as-method}
> [ANNOTATION chapter=kap-058-no-closing-word-feedback-to-the-readership-as-method level=3 parent=kap-054-open-edges prev=kap-057-editorial-terminology-the-level-question-tone-imagery next=kap-059-appendix words=177 edition=74]
{p:kap-058.01} The music-ending analogy shows two possible closings: some pieces end with a final chord, others deliberately open – no sign of incompleteness. Both agreement and disagreement are in keeping with the spirit of the book, as long as they arise from one’s own honest examination. An ordering principle that no longer permits any questions would no longer be an ordering principle but dogma. The close is therefore a feedback loop to the opening question of the preface, not the endpoint of an argument.
{p:kap-058.02} One more piece of orientation for the appendix itself: it is organized into five blocks – derivation and evidence for each chapter of the main text; existential deepening, classical images of God, the isolation argument; critical examination of the three strongest counter-positions; tools and reference work, glossary, full tables; and finally apparatus, bibliography, index. The ethical examination – historical cases of abuse, orthodoxy and orthopraxy, feminist and postcolonial critique – is deliberately placed in the main text (Ch. 4), not in the appendix, as a necessary consequence of the method, not a mere elaboration.
# Appendix {#kap-059-appendix}
> [ANNOTATION chapter=kap-059-appendix level=1 parent=- prev=kap-058-no-closing-word-feedback-to-the-readership-as-method next=kap-060-reference-work-foundations words=116 edition=74]
{p:kap-059.01 t:list} - The appendix bundles three types of text, deliberately not mixed in the main body: reference work, chapter-by-chapter derivation/evidence, critical examination of the strongest counter-positions
{p:kap-059.02 t:list} - The ethical examination itself is deliberately in the main text (Ch. 4) – a necessary consequence of the method, not a mere elaboration
{p:kap-059.03 t:list} - A final reminder, because the appendix is deliberately kept in bullet-point form and can therefore easily look like a collection of fixed compartments: every structure here – every numbering, every category, every point in every list – is a set cut (Ch. 5, *Applied Ontology*), not a finding. Bullet points are a tool for quick reference, not a claim that reality itself is divided this way.
## Reference Work & Foundations {#kap-060-reference-work-foundations}
> [ANNOTATION chapter=kap-060-reference-work-foundations level=2 parent=kap-059-appendix prev=kap-059-appendix next=kap-061-glossary words=11 edition=74]
{p:kap-060.01 t:list} - Glossary, both full tables for reference, plus bibliography and index
### Glossary {#kap-061-glossary}
> [ANNOTATION chapter=kap-061-glossary level=3 parent=kap-060-reference-work-foundations prev=kap-060-reference-work-foundations next=kap-062-shared-terms-origin-ontology-book words=0 edition=74]
#### Shared Terms – Origin: Ontology Book {#kap-062-shared-terms-origin-ontology-book}
> [ANNOTATION chapter=kap-062-shared-terms-origin-ontology-book level=4 parent=kap-061-glossary prev=kap-061-glossary next=kap-063-shared-terms-origin-self-deceptions-book words=134 edition=74]
{p:kap-062.01 t:list} - **I-P-O / E-V-A** – basic grid: input, processing, output
{p:kap-062.02 t:list} - **Category error** – confusing a property of a model with a property of reality
{p:kap-062.03 t:list} - **Context-binding** – traceability of a statement to its occasion
{p:kap-062.04 t:list} - **Cut** – a set, not a found, boundary
{p:kap-062.05 t:list} - **Level 0 / pure reality** – inaccessible, undivided reality prior to any formation of objects (Kant’s thing-in-itself); identical with the question of the zero point
{p:kap-062.06 t:list} - **Viable / viability** – a standard in place of unreachable correspondence with reality
{p:kap-062.07 t:list} - **Inadmissible, but necessary** – a status without a gapless chain of justification, yet indispensable
{p:kap-062.08 t:list} - **Hierarchy of separation levels** – fields $\rightarrow$ effects $\rightarrow$ measurements $\rightarrow$ data $\rightarrow$ patterns $\rightarrow$ objects
{p:kap-062.09 t:list} - **Admissibility matrix** – testing instrument: point of failure and admissible follow-up question for each question about God
#### Shared Terms – Origin: Self-Deceptions Book {#kap-063-shared-terms-origin-self-deceptions-book}
> [ANNOTATION chapter=kap-063-shared-terms-origin-self-deceptions-book level=4 parent=kap-061-glossary prev=kap-062-shared-terms-origin-ontology-book next=kap-064-terms-proper-to-the-god-book words=59 edition=74]
{p:kap-063.01 t:list} - **Self-deception (*Lebenslüge*)** – sustained deviation from one’s own coherence-check without open naming
{p:kap-063.02 t:list} - **Selective perceptual filter** – corrected original term
{p:kap-063.03 t:list} - **Immunization mechanism** – an explanation that neutralizes every contradicting sign in advance
{p:kap-063.04 t:list} - **Integrity** – conscious disclosure of where a self-deception has concealed a rupture; formally: unity of thinking, feeling, saying, doing (four levels, cf. Ch. 5)
#### Terms Proper to the God Book {#kap-064-terms-proper-to-the-god-book}
> [ANNOTATION chapter=kap-064-terms-proper-to-the-god-book level=4 parent=kap-061-glossary prev=kap-063-shared-terms-origin-self-deceptions-book next=kap-065-admissibility-matrix words=395 edition=74]
{p:kap-064.01 t:list} - **Abduction (family $\rightarrow$ God $\rightarrow$ information)** – inference to the most plausible explanation of the previous failure, not deduction; the book’s developmental line from necessity through ideal to testability (Ch. 10)
{p:kap-064.02 t:list} - **Abduction criteria** – five standards for “best explanation”: explanatory power, simplicity, scope, conservatism, testability (veto power); Ch. 8.1
{p:kap-064.03 t:list} - **Functional unity (vs. numerical unity)** – a demotion of the unity thesis: the seven levels share a profile of four features (regularity, feedback, third-party testability, non-randomness), without being *one* numerically unified thing; Appendix C.3
{p:kap-064.04 t:list} - **Is-ought gap / Humean gap** – the problem of moving from descriptive to normative statements; here resolved by the finding that the coherence mechanism (is) and experienced obligation (ought) are two descriptive levels of the same psychological process, not connected by an inference; Ch. 8.2
{p:kap-064.05 t:list} - **Audit** – principle: no level of the unity hierarchy is exempt from examination
{p:kap-064.06 t:list} - **Unity / principle of unity** – thesis: order shows itself on all seven levels as the same structural feature
{p:kap-064.07 t:list} - **God (as ordering and unity principle)** – starting thesis; test: replaceability by “the ordering principle” without change of meaning
{p:kap-064.08 t:list} - **Base model** – the basic assumption framed as a model rather than an axiom; terminology finally decided against “core axiom” (Ch. 9.3)
{p:kap-064.09 t:list} - **Coherence-check** – function of the individual mind at the psychological level
{p:kap-064.10 t:list} - **Macro-organism (World)** – a systems-theoretic, not ontological, term for the systemic level
{p:kap-064.11 t:list} - **Ordering principle** – shows itself physically as natural law, psychologically as a coherence requirement, systemically as institution
{p:kap-064.12 t:list} - **Orthodoxy** – the axis of examination “right doctrine,” independent of orthopraxy
{p:kap-064.13 t:list} - **Orthopraxy** – the axis of examination “right action,” independent of orthodoxy
{p:kap-064.14 t:list} - **Practical substitution test** – transfer onto action-imperatives
{p:kap-064.15 t:list} - **Debate-prevention mechanism** – an institutional, social, epistemic, or diagnostic pattern that categorically declares criticism out of bounds rather than refuted (Ch. 4)
{p:kap-064.16 t:list} - **God as impartial observer & judge** – image of God: the incorruptible vantage point of observation passes the substitution test, a punishing/rewarding will does not (Appendix C.4)
{p:kap-064.17 t:list} - **God as challenge & work on oneself** – image of God: ordering principle as an externally tested standard for permanent self-examination, not as an instance of comfort (Appendix C.4)
{p:kap-064.18 t:list} - **Maturity (integrated tension)** – a state in which tension is endured rather than prematurely resolved
{p:kap-064.19 t:list} - **Seven levels of unity** – physical (1–2), psychological (3–4), systemic (5–6), metatheoretical (7)
### Admissibility Matrix {#kap-065-admissibility-matrix}
> [ANNOTATION chapter=kap-065-admissibility-matrix level=3 parent=kap-060-reference-work-foundations prev=kap-064-terms-proper-to-the-god-book next=kap-066-separation-levels-leftrightarrow-7-levels-mapping words=581 edition=74]
{p:kap-065.01 t:list} - **Existence** – addition: will/personal; resolution: requires the existence of a particular being; follow-up question: does a consistent order show itself, yes or no?; immunization mechanism: non-existence is interpreted as “hiddenness” rather than as a counter-finding (cf. C.2)
{p:kap-065.02 t:list} - **Theodicy** – addition: will *and* intention; resolution: requires simultaneously a permitting will and a moral intention; follow-up question: where does suffering come from in an unsteered order?; immunization mechanism: shifting of responsibility (“higher plan,” “humans’ free will”) neutralizes every individual case in advance, regardless of content
{p:kap-065.03 t:list} - **Omnipotence trilemma** – addition: will; resolution: presupposes a willing, acting God; dissolves completely; immunization mechanism: reinterpreting “omnipotent” as “omnipotent within the bounds of one’s own nature” – the trilemma is defused by definition rather than answered
{p:kap-065.04 t:list} - **Regress question** – addition: will/personal; resolution: the ordering principle describes the chain of causes, does not stand within it; dissolves completely; immunization mechanism: “God is the exception to the rule” is asserted as self-evident rather than justified
{p:kap-065.05 t:list} - **Omnipotence paradox** – addition: will; resolution: “can” presupposes an agent; dissolves completely; immunization mechanism: the question is dismissed as a “linguistic pseudo-problem” without examining the underlying assumption of will
{p:kap-065.06 t:list} - **Proofs of God** – addition: will/personal; resolution: proof shows existence, not whether order shows itself; follow-up question: can the order shown be traced and examined?; immunization mechanism: rejecting a proof is itself reinterpreted as confirmation of faith (“one must not try to prove God”)
{p:kap-065.07 t:list} - **Rationality of belief** – addition: will/personal; resolution: showing order is observation, not an act of faith; follow-up question: does one openly choose a way of life?; immunization mechanism: self-deception (Ch. 5.4) – doubt is processed as “temptation” rather than as a counter-finding
{p:kap-065.08 t:list} - **Moral evaluation** – addition: will (implicitly intention); resolution: presupposes that one could have acted otherwise; dissolves completely; immunization mechanism: moral criticism is reinterpreted as “lack of understanding of divine wisdom”
{p:kap-065.09 t:list} - **Localization question** – addition: place; resolution: the ordering principle has no place; dissolves completely; immunization mechanism: “everywhere and nowhere” is asserted as an answer without drawing the consequence of placelessness for personality
{p:kap-065.10 t:list} - **Question of origin** – addition: none of the three, strikes the zero-point boundary itself; resolution: every cause would itself be “something,” only shifting the question; follow-up question: does what exists show a testable order?; immunization mechanism: none – the only question in which openness itself honestly remains standing, rather than being covered over by a mechanism (reason it stays unresolved, see below)
{p:kap-065.11 t:list} - **Result**: nine of the ten questions dissolve completely; only the question of origin remains unresolved
{p:kap-065.12 t:list} - Finding on the column: eight of the nine dissolved questions carry their *own* immunization mechanism, which additionally secures the resolution against disagreement – the same mechanism types (shifting responsibility, reinterpretation, self-deception) that Chapter 4.4 describes in general show themselves here in individual cases; only the question of origin gets by without such a mechanism
{p:kap-065.13 t:thead} - **Addendum – two previously missing images of God**: **God as impartial observer | judge** (Appendix C.4) – the observer part passes the substitution test, the judge part only as a metaphor for the coherence-check (not as a punishing/rewarding will); immunization mechanism: reinterpreting criticism as “failure to understand impartiality” rather than as a counter-finding; **God as challenge | work on oneself** (Appendix C.4) – passes only as “the ordering principle makes visible where I deviate from myself,” not as an addressing demand; immunization mechanism: a lack of progress in self-work is interpreted as “not yet ready” rather than as a possible failure of the image
### Separation Levels $\leftrightarrow$ 7 Levels – Mapping {#kap-066-separation-levels-leftrightarrow-7-levels-mapping}
> [ANNOTATION chapter=kap-066-separation-levels-leftrightarrow-7-levels-mapping level=3 parent=kap-060-reference-work-foundations prev=kap-065-admissibility-matrix next=kap-067-bibliography-sources words=258 edition=74]
{p:kap-066.01 t:list} - Fields, effects $\rightarrow$ physical (level 1–2) – proposed
{p:kap-066.02 t:list} - Measurements, data $\rightarrow$ **decided: not** psychological (level 3–4), but rather remain physical (level 1–2) – reason: measurements/data arise from interaction with the physical field/effect, not from the coherence-check of a mind; the earlier assignment to 3–4 confused “is collected by a subject” with “belongs to the psychological level” – a category error along the same pattern as in Ch. 2
{p:kap-066.03 t:list} - Patterns $\rightarrow$ systemic (level 5–6) – proposed
{p:kap-066.04 t:list} - Objects $\rightarrow$ **decided: not** metatheoretical (level 7), but systemic (level 5–6), adjacent to patterns – reason: an “object” is already a stabilized, institutionally/linguistically shared stipulation (cf. the concept of the cut, Ontology book) – the same fiction-structure as money, national borders, legal persons (Ch. 5.3); level 7 remains reserved for the testability of the mapping itself, not for a further substantive stage
{p:kap-066.05 t:list} - Hierarchy of separation levels: path from reality to concept in a *single* observation; 7 levels: where order shows itself in the world *as a whole*
{p:kap-066.06 t:list} - Complete mapping accordingly: fields/effects $\rightarrow$ physical; measurements/data $\rightarrow$ physical; patterns/objects $\rightarrow$ systemic; no separation level falls on level 3–4 or 7 – plausible, since the hierarchy of separation levels describes individual observational steps, while psychological coherence-checking (3–4) and testability of the overall frame (7) only arise at the level of *dealing with* observations, not within the observation itself
{p:kap-066.07 t:list} - Identity or mere parallel: decided as a *parallel* with this mapping, not identity – both hierarchies remain independent, mutually complementary tools (cf. Ch. 9.2), not a one-to-one translation into one another
### Bibliography & Sources {#kap-067-bibliography-sources}
> [ANNOTATION chapter=kap-067-bibliography-sources level=3 parent=kap-060-reference-work-foundations prev=kap-066-separation-levels-leftrightarrow-7-levels-mapping next=kap-068-index words=670 edition=74]
{p:kap-067.01 t:list} - Finkeissen, E.: *Applied Ontology – Are Data, Information & Knowledge Real?*
{p:kap-067.02 t:list} - Finkeissen, E.: *Self-Deceptions*
{p:kap-067.03 t:list} - Finkeissen, E.: *Research Program Family – Passing On Life*
{p:kap-067.04 t:list} - Finkeissen, E.: *The Research Program in 7 Levels of Thought – A Framework for Philosophy, Science & Technology*
{p:kap-067.05 t:list} - Finkeissen, E.: *The Research Program Medicine*
{p:kap-067.06 t:list} - Finkeissen, E.: *The Research Program Law*
{p:kap-067.07 t:list} - Finkeissen, E.: *The Research Program Economics*
{p:kap-067.08 t:list} - Finkeissen, E.: *The Research Program Psychology*
{p:kap-067.09 t:list} - Finkeissen, E.: *The Research Program Politics – The Power of Humility*
{p:kap-067.10 t:list} - Finkeissen, E.: *The Physics Effect: Ur-Grammar for Knowledge, Philosophy & AI*
{p:kap-067.11 t:list} - Repository (complete works): <https://github.com/finkeissen> – publicly documented research-program pipeline (research-program, mms, matrix, hypotheses, predictions, legacy); status and further development of this book’s “ordering principle” concept, cf. Ch. 8.4
{p:kap-067.12 t:list} - Kant, I.: *Critique of Practical Reason* – doctrine of postulates
{p:kap-067.13 t:list} - Spinoza, B.: *Ethics* – *Deus sive Natura*
{p:kap-067.14 t:list} - Tillich, P.: Systematic Theology – “ground of being”
{p:kap-067.15 t:list} - Whitehead, A. N.: process philosophy
{p:kap-067.16 t:list} - Hume, D.: epistemological skepticism
{p:kap-067.17 t:list} - Thomas Aquinas: doctrine of natural law
{p:kap-067.18 t:list} - Popper, K.: criterion of falsifiability
{p:kap-067.19 t:list} - Feuerbach, L.: *The Essence of Christianity* – projection thesis
{p:kap-067.20 t:list} - Freud, S.: *The Future of an Illusion* – illusion thesis
{p:kap-067.21 t:list} - Otto, R.: *The Idea of the Holy* – *mysterium tremendum et fascinans*
{p:kap-067.22 t:list} - Bloch, E.: *The Principle of Hope*
{p:kap-067.23 t:list} - Flew, A.: “Theology and Falsification” (1950)
{p:kap-067.24 t:list} - Hick, J.: *An Interpretation of Religion*
{p:kap-067.25 t:list} - Cupitt, D.: *Taking Leave of God*
{p:kap-067.26 t:list} - James, W.: *The Varieties of Religious Experience*
{p:kap-067.27 t:list} - Jonas, H.: *The Concept of God after Auschwitz*
{p:kap-067.28 t:list} - Swinburne, R.: *The Existence of God*
{p:kap-067.29 t:list} - Mackie, J. L.: *The Miracle of Theism*
{p:kap-067.30 t:list} - Plantinga, A.: *Warranted Christian Belief*
{p:kap-067.31 t:list} - Daly, M.: *Beyond God the Father*
{p:kap-067.32 t:list} - Schellenberg, J. L.: *Divine Hiddenness and Human Reason* (1993)
{p:kap-067.33 t:list} - Loke, A.: on Schellenberg’s hiddenness argument (2026)
{p:kap-067.34 t:list} - Paganini, C.: *Der neue Gott* (2025)
{p:kap-067.35 t:list} - Delio, I.: *Künstliche Intelligenz braucht Religion* (2024)
{p:kap-067.36 t:list} - Craig, W. L.: on the Kalam argument
{p:kap-067.37 t:list} - Plantinga, A.: *Warranted Christian Belief* – reformed epistemology, the modal ontological argument
{p:kap-067.38 t:list} - Nicholas of Cusa: *De docta ignorantia* – *coincidentia oppositorum*
{p:kap-067.39 t:list} - Buber, M.: *I and Thou*
{p:kap-067.40 t:list} - Levinas, E.: *Totality and Infinity*
{p:kap-067.41 t:list} - Bostrom, N.: on the simulation argument
{p:kap-067.42 t:list} - Prigogine, I.: on self-organization/emergence of dissipative structures
{p:kap-067.43 t:list} - Bonhoeffer, D.: *Letters and Papers from Prison* – religionless Christianity, forerunner of depersonalization
{p:kap-067.44 t:list} - Wittgenstein, L.: *Tractatus Logico-Philosophicus*; *Philosophical Investigations* – critique of language for the substitution test
{p:kap-067.45 t:list} - Nietzsche, F.: *The Gay Science* §125; *On the Genealogy of Morality* – genealogy of the personalization addition
{p:kap-067.46 t:list} - Heidegger, M.: *Identity and Difference* – ontological difference, closest relative to the ordering principle
{p:kap-067.47 t:list} - Ruether, R. R.: *Sexism and God-Talk* – Ch. 4.5
{p:kap-067.48 t:list} - Kwok Pui-Lan: postcolonial feminist theology – Ch. 4.5
{p:kap-067.49 t:list} - Nāgārjuna: *Mūlamadhyamakakārikā* – *śūnyatā*, Appendix C.4
{p:kap-067.50 t:list} - Shankara: commentaries on the Brahma Sutras – Nirguna/Saguna Brahman, Advaita Vedanta, Appendix C.4
{p:kap-067.51 t:list} - Wiener, N.: *Cybernetics: Or Control and Communication in the Animal and the Machine* (1948) – feedback instead of steering, Appendix C.4
{p:kap-067.52 t:list} - Ashby, W. R.: *An Introduction to Cybernetics* – the “Law of Requisite Variety,” Appendix C.4
{p:kap-067.53 t:list} - Diogenes Laërtius: *Lives and Opinions of Eminent Philosophers* – source on Stoic logos doctrine (Zeno, Chrysippus), Ch. 8.1
{p:kap-067.54 t:list} - Epictetus: *Enchiridion*; Marcus Aurelius: *Meditations* – late Stoa, logos as life practice, Ch. 8.1
{p:kap-067.55 t:list} - Maturana, H. / Varela, F.: autopoiesis – order without a center, Appendix C.4
{p:kap-067.56 t:list} - Lipton, P.: *Inference to the Best Explanation* – abduction criteria, Ch. 8.1
{p:kap-067.57 t:list} - Harman, G.: “The Inference to the Best Explanation” (1965) – foundational IBE text
{p:kap-067.58 t:list} - Hume, D.: *A Treatise of Human Nature* – the is-ought gap, Ch. 8.2 (addition to the Hume skepticism already listed)
{p:kap-067.59 t:list} - James, W.: *The Varieties of Religious Experience* – the “noetic quality” of mystical experience, Appendix C.4 (addition to the edition already listed)
{p:kap-067.60 t:list} - Nishida, K.: *An Inquiry into the Good* – the Kyoto School, absolute nothingness, Appendix C.4
{p:kap-067.61 t:list} - Whitehead, A. N. / Hartshorne, C.: process theology – temporality, Appendix C.9 (addition to the Whitehead already listed)
### Index {#kap-068-index}
> [ANNOTATION chapter=kap-068-index level=3 parent=kap-060-reference-work-foundations prev=kap-067-bibliography-sources next=kap-069-deepening-controversies-theory words=264 edition=74]
{p:kap-068.01 t:list} - **Status**: a curated, manually maintained keyword index – deliberately in place of an automatic index, since the running text contains no `\index` marks; this list is thus the complete index of this book, not a supplement to an additional automatic one
{p:kap-068.02 t:list} - Abduction (family $\to$ God $\to$ information) – Ch. 8.1; reverse test – Ch. 8.1
{p:kap-068.03 t:list} - Integrity / four-level model – Ch. 5.2, Glossary
{p:kap-068.04 t:list} - Audit principle – Ch. 5.4, Ch. 8.3, Ch. 9
{p:kap-068.05 t:list} - Debate-prevention mechanism – Ch. 4.3
{p:kap-068.06 t:list} - Substitution test – Ch. 2, throughout
{p:kap-068.07 t:list} - Feminist & postcolonial critique – Ch. 4.5
{p:kap-068.08 t:list} - God as the ideal of four-level unity – Ch. 5.3
{p:kap-068.09 t:list} - Base model (terminology) – Ch. 9.3, Glossary
{p:kap-068.10 t:list} - Immunization mechanism – Ch. 4.3, Appendix C, admissibility matrix
{p:kap-068.11 t:list} - Kalam argument – Appendix C.5
{p:kap-068.12 t:list} - Category error – Glossary, Ch. 5.1
{p:kap-068.13 t:list} - Ordering principle – throughout, definition in Glossary
{p:kap-068.14 t:list} - Orthodoxy / Orthopraxy – Ch. 4.1
{p:kap-068.15 t:list} - Reformed epistemology (Plantinga) – Appendix C.6
{p:kap-068.16 t:list} - Seven levels of unity – Ch. 5, Glossary
{p:kap-068.17 t:list} - Hierarchy of separation levels – Glossary, Appendix, mapping table
{p:kap-068.18 t:list} - Question of origin – Ch. 2.2, admissibility matrix
{p:kap-068.19 t:list} - Admissibility matrix – Appendix, Glossary
{p:kap-068.20 t:list} - God-of-the-gaps – Appendix C.7
{p:kap-068.21 t:list} - “Nonsense” arguments, dealing with – Appendix C.8
{p:kap-068.22 t:list} - Abduction criteria – Ch. 8.1
{p:kap-068.23 t:list} - Is-ought gap / Humean gap – Ch. 8.2
{p:kap-068.24 t:list} - Category-level objection, identity criteria – Appendix C.3
{p:kap-068.25 t:list} - Functional vs. numerical unity – Appendix C.3, Glossary
{p:kap-068.26 t:list} - Mysticism, embodiment, Buber, Levinas – Appendix C.4
{p:kap-068.27 t:list} - Temporality of the ordering principle – Appendix C.9
{p:kap-068.28 t:list} - Theodicy – Ch. 4, Ch. 6.2
## Deepening, Controversies & Theory {#kap-069-deepening-controversies-theory}
> [ANNOTATION chapter=kap-069-deepening-controversies-theory level=2 parent=kap-059-appendix prev=kap-068-index next=kap-070-derivation-evidence-for-the-main-text words=13 edition=74]
{p:kap-069.01 t:list} - Chapter-by-chapter derivation, cross-religious deepening, the strongest known counter-positions to the overall model
### Derivation & Evidence for the Main Text {#kap-070-derivation-evidence-for-the-main-text}
> [ANNOTATION chapter=kap-070-derivation-evidence-for-the-main-text level=3 parent=kap-069-deepening-controversies-theory prev=kap-069-deepening-controversies-theory next=kap-071-derivation-for-ch-1-1-between-wish-reality-why-the-question- words=81 edition=74]
{p:kap-070.01} The main text (Ch. 1–8) is deliberately kept readable: idea, claim, point – without tables, chains of proof, or an apparatus of authors that would interrupt the flow of reading. Anyone who wants to know where a claim comes from, what counter-check it has passed, or what source lies behind it will find that here, mirrored chapter by chapter. The separation is methodologically intentional: ideas and evidence call for different reading postures, and mixing both in one text would harm both.
#### Derivation for Ch. 1.1 – Between Wish & Reality / Why the Question of God Does Not Die {#kap-071-derivation-for-ch-1-1-between-wish-reality-why-the-question-}
> [ANNOTATION chapter=kap-071-derivation-for-ch-1-1-between-wish-reality-why-the-question- level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-070-derivation-evidence-for-the-main-text next=kap-072-derivation-for-ch-1-3-epistemological-tool words=117 edition=74]
{p:kap-071.01 t:list} - A recurring question without a fitting answer as an indicator of a wrong framing, not of difficulty
{p:kap-071.02 t:list} - “Color of the house” example: answerable, but beside the actual problem
{p:kap-071.03 t:list} - Three shared positions (proof of God, rejection, appeal to revelation): a shared implicit ontology – God as an object with a binary existence status
{p:kap-071.04 t:list} - Five properties of the father figure – Freud, *The Future of an Illusion* (1927)
{p:kap-071.05 t:list} - Etymology of “God”: from “to call”/“to pour,” not “good”
{p:kap-071.06 t:list} - Tree-boundary example: gradual rather than sharp object boundaries (mycorrhizal research)
{p:kap-071.07 t:list} - Boundary-drawing runs into its own limit: what existed *before* any boundary? (anticipating the question of origin)
{p:kap-071.08 t:list} - Self-placement: explicitly not a “fourth answer” alongside proof/rejection/revelation
#### Derivation for Ch. 1.3 – Epistemological Tool {#kap-072-derivation-for-ch-1-3-epistemological-tool}
> [ANNOTATION chapter=kap-072-derivation-for-ch-1-3-epistemological-tool level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-071-derivation-for-ch-1-1-between-wish-reality-why-the-question- next=kap-073-derivation-for-ch-1-4-borrowed-foundation words=79 edition=74]
{p:kap-072.01 t:list} - Weather-forecast example: input $\rightarrow$ processing $\rightarrow$ output
{p:kap-072.02 t:list} - Refinement: data $\rightarrow$ information $\rightarrow$ knowledge $\rightarrow$ wisdom
{p:kap-072.03 t:list} - Pattern at large scale: correlation becomes cause, diagnosis formulated as finding rather than interpretation
{p:kap-072.04 t:list} - Definition of category error: a property of thought is declared a property of reality
{p:kap-072.05 t:list} - Context-binding and traceability as criteria; falsifiability (Popper) as a third
{p:kap-072.06 t:list} - “Inadmissible” $\neq$ “false” – an inadmissible statement stands open
{p:kap-072.07 t:list} - Language-model argument: statistically most probable next word, not experienced reality
#### Derivation for Ch. 1.4 – Borrowed Foundation {#kap-073-derivation-for-ch-1-4-borrowed-foundation}
> [ANNOTATION chapter=kap-073-derivation-for-ch-1-4-borrowed-foundation level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-072-derivation-for-ch-1-3-epistemological-tool next=kap-074-derivation-for-ch-2-1-taking-apart-the-classical-question-of words=82 edition=74]
{p:kap-073.01 t:list} - Hierarchy of separation levels: fields $\rightarrow$ effects $\rightarrow$ measurements $\rightarrow$ data $\rightarrow$ patterns $\rightarrow$ objects
{p:kap-073.02 t:list} - Corrected term: “viable” instead of “viability”
{p:kap-073.03 t:list} - Traceability vs. context-binding
{p:kap-073.04 t:list} - E-V-A $\equiv$ I-P-O
{p:kap-073.05 t:list} - Level 0 identical with the question of origin (Ch. 2)
{p:kap-073.06 t:list} - Original terms from *Self-Deceptions*: “selective perceptual filter,” “shifting responsibility”
{p:kap-073.07 t:list} - Macro-organism World, maturity, institutions & power – likely sources: Research Programs Economics/Psychology/Politics
{p:kap-073.08 t:list} - Attachment theory, four parental self-deceptions – Research Program Family; only the empirical grounding is taken over
#### Derivation for Ch. 2.1 – Taking Apart the Classical Question of God {#kap-074-derivation-for-ch-2-1-taking-apart-the-classical-question-of}
> [ANNOTATION chapter=kap-074-derivation-for-ch-2-1-taking-apart-the-classical-question-of level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-073-derivation-for-ch-1-4-borrowed-foundation next=kap-075-derivation-for-ch-2-2-an-origin-that-eludes-access words=73 edition=74]
{p:kap-074.01 t:list} - Operating-system analogy as a didactic image for function rather than existence
{p:kap-074.02 t:list} - Complete test logic: “God ordered the world” fails; “God shows himself in nature” passes; the most common case is the intermediate result
{p:kap-074.03 t:list} - Diagnostic value of the test: not yes/no that counts, but the point of failure
{p:kap-074.04 t:list} - The three additions in detail: personal, local, intentional – counterexamples: gravity, beehive
{p:kap-074.05 t:list} - Two kinds of necessity strictly separated: epistemological vs. existential
#### Derivation for Ch. 2.2 – An Origin That Eludes Access {#kap-075-derivation-for-ch-2-2-an-origin-that-eludes-access}
> [ANNOTATION chapter=kap-075-derivation-for-ch-2-2-an-origin-that-eludes-access level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-074-derivation-for-ch-2-1-taking-apart-the-classical-question-of next=kap-076-derivation-for-ch-8-1-four-supplementary-positions-wittgenst words=68 edition=74]
{p:kap-075.01 t:list} - Identity with “level 0” from the Ontology book – introduced generally there, applied to a special case here
{p:kap-075.02 t:list} - Münchhausen trilemma explicitly applied to the question of origin
{p:kap-075.03 t:list} - Fourth approach: “constructive ignorance” via abductive inference (Peirce)
{p:kap-075.04 t:list} - Exclusivity rule: a passage that could stand in another volume without loss of meaning belongs in neither
{p:kap-075.05 t:list} - Supporting eyes/mirror analogy: a position within the act of seeing itself
#### Derivation for Ch. 8.1 – Four Supplementary Positions: Wittgenstein, Nietzsche, Heidegger, Bonhoeffer {#kap-076-derivation-for-ch-8-1-four-supplementary-positions-wittgenst}
> [ANNOTATION chapter=kap-076-derivation-for-ch-8-1-four-supplementary-positions-wittgenst level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-075-derivation-for-ch-2-2-an-origin-that-eludes-access next=kap-077-derivation-evidence-for-ch-4-3-who-prevents-scrutiny words=635 edition=74]
{p:kap-076.01 t:list} - Function of this block: the main text deliberately names these four positions only briefly, so as not to interrupt the flow of reading; here follows the more detailed placement, so that no comparison stands unsupported.
{p:kap-076.02 t:list} - **Wittgenstein** (*Tractatus Logico-Philosophicus*; *Philosophical Investigations*): the early thesis that the limits of language mark the limits of the world, and the later turn to language games – meaning arises through use, not through depiction – together supply a model for how a sentence like “God is benevolent” draws its meaning from a particular language game (comfort, prayer, upbringing), which is left behind by the substitution test as soon as the sentence is read as a factual claim about a being. The substitution test is, in this sense, an applied, specialized form of Wittgenstein’s more general advice to ask after the use of a word rather than after a thing standing behind it. Difference: Wittgenstein draws from this mainly a therapy of language – dissolving confusion, not erecting new theses – while this book actively derives a positive core claim from the procedure.
{p:kap-076.03 t:list} - **Nietzsche** (*The Gay Science* §125; *On the Genealogy of Morality*): Nietzsche’s method does not first ask whether a moral or religious idea is true, but out of what distress, resentment, or interest in power it historically arose – a genealogy instead of a justification. Chapter 1 of this book proceeds structurally similarly with the father figure: its truth is not examined first, but the developmental gap from which the wish for it arises. The decisive difference lies in the next step: Nietzsche ends at exposure, often with the verdict that the exposed idea is thereby finished. This book explicitly separates the two – an explanation of genesis does not automatically devalue a statement (otherwise the genetic fallacy from Chapter 4.4 would itself be committed), but only opens up the actual, independent examination with the substitution test.
{p:kap-076.04 t:list} - **Heidegger** (*Identity and Difference*; *Being and Time*): the ontological difference – Being is no being among other beings, no further thing in the world, but that through which something can appear as a being at all – is structurally the closest known parallel to this book’s “ordering principle”: the ordering principle, too, is no further thing alongside things, but the condition for things showing themselves as ordered at all. The difference lies in the elaboration: Heidegger’s thought remains phenomenological and historical, and with him the question of Being leads back into its own, often obscurely held terminology (“event,” “clearing”), while this book deliberately keeps the same basic intuition falsifiable – with the substitution test as a concrete, repeatable method of examination that is missing at this point in Heidegger’s work.
{p:kap-076.05 t:list} - **Bonhoeffer** (*Letters and Papers from Prison*, 1944): from captivity, immediately before his execution by the Nazi regime, Bonhoeffer develops the sketch of a “religionless Christianity” – a faith that does without the classical metaphysical props (miracles, supernatural intervention, a God as a stopgap for unexplained phenomena) and instead finds “God” as a name for what sustains in the midst of lived, mature life. The origin of this thought is remarkable: it arises not at a desk but under threat of death, from lived practice, not from theory – an early, not directly comparable but related step toward depersonalization, which Chapter 6 of this book carries forward systematically. Difference: Bonhoeffer’s fragment remains theologically situated, thought within Christian confession; this book deliberately generalizes the movement beyond a single tradition.
{p:kap-076.06 t:list} - Shared finding on all four: none of the four thinkers is fully absorbed here – each supplies the book with a tool or a partial intuition (critique of language, genealogy, ontological difference, lived depersonalization), none supplies the overall design of the book, which arises from combining these four building blocks with the substitution test developed specifically for this purpose.
#### Derivation & Evidence for Ch. 4.3 – Who Prevents Scrutiny {#kap-077-derivation-evidence-for-ch-4-3-who-prevents-scrutiny}
> [ANNOTATION chapter=kap-077-derivation-evidence-for-ch-4-3-who-prevents-scrutiny level=4 parent=kap-070-derivation-evidence-for-the-main-text prev=kap-076-derivation-for-ch-8-1-four-supplementary-positions-wittgenst next=kap-078-classical-images-of-god-compared-cross-religious words=201 edition=74]
{p:kap-077.01 t:list} - Function of this block: concrete, named case examples for the mechanisms deliberately kept abstract in the main text – evidentiary basis, not a repetition of the argument
{p:kap-077.02 t:list} - **Institutional, historical**: the Galileo trial (1633) – condemnation not through refutation but through a declaration of ecclesiastical jurisdiction; excommunication practice generally as a structural breaking-off of debate rather than a counterargument
{p:kap-077.03 t:list} - **Institutional, contemporary**: internal church doctrinal-complaint proceedings that justify refusal to engage with appeals to authority rather than substantive rebuttal – individual cases deliberately not named, since structure, not person, is being examined
{p:kap-077.04 t:list} - **Social/existential**: documented social costs of apostasy in strongly attachment-oriented communities (exclusion, cutting off contact) – full elaboration a research desideratum, cf. Family book
{p:kap-077.05 t:list} - **Epistemic/academic**: publication bias favoring consonant findings (the “file drawer problem”) as a structural analogue to the sycophancy dynamic from Ch. 7 – affects discourse economics generally, not only theology
{p:kap-077.06 t:list} - **Diagnostic/rhetorical**: the ad hominem pattern, which answers criticism by pathologizing the critic rather than examining the argument – the counterpart to the separation of diagnosis and identity this book itself demands (Ch. 5)
{p:kap-077.07 t:list} - Status: *[OPEN]* – list provisional, no claim to completeness; the selection criterion is critique of structure, not of persons
### Classical Images of God Compared (Cross-Religious) {#kap-078-classical-images-of-god-compared-cross-religious}
> [ANNOTATION chapter=kap-078-classical-images-of-god-compared-cross-religious level=3 parent=kap-069-deepening-controversies-theory prev=kap-077-derivation-evidence-for-ch-4-3-who-prevents-scrutiny next=kap-079-different-notions-definitions-of-god words=76 edition=74]
{p:kap-078.01} The main text of this book philosophically examines a thesis – it is not a survey of the world’s religions. This appendix makes up for that: a collection of classical images of God, without claim to completeness and without evaluation. The images here are understood predominantly existentially, not epistemologically – the concern is how people live with them, not whether they are true. A value judgment on religious practice lies outside this book’s frame of examination.
#### Different Notions & Definitions of God {#kap-079-different-notions-definitions-of-god}
> [ANNOTATION chapter=kap-079-different-notions-definitions-of-god level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-078-classical-images-of-god-compared-cross-religious next=kap-080-commonalities-of-the-major-religions words=124 edition=74]
{p:kap-079.01 t:list} - No uniform definition – greatly varying across traditions
{p:kap-079.02 t:list} - Axes: personal/impersonal – interventionist/non-interventionist – transcendent/immanent – one god/many gods – nameable/unnameable
{p:kap-079.03 t:list} - Abrahamic monotheism: personal, interventionist creator God, will, plan (Judaism, Christianity, Islam)
{p:kap-079.04 t:list} - Polytheism: many personal gods, limited jurisdiction (Greek/Roman, Hindu, Norse)
{p:kap-079.05 t:list} - Pantheism: God = nature (Spinoza)
{p:kap-079.06 t:list} - Panentheism: world in God, God beyond it (Kabbalah/tzimtzum, process theology)
{p:kap-079.07 t:list} - Deism: first cause, no further intervention (Enlightenment, “clockmaker God”)
{p:kap-079.08 t:list} - Apophaticism: graspable only through negation (Pseudo-Dionysius, Tillich); historical deepening: Nicholas of Cusa, *docta ignorantia* and *coincidentia oppositorum* – knowing as a conscious admission of the limit, not as a deficiency
{p:kap-079.09 t:list} - Non-/trans-theistic: no personified creator god, order/process (Buddhism, Daoism)
{p:kap-079.10 t:list} - Closest relatives of this book’s model: pantheism/panentheism/apophaticism – no adoption, only proximity
#### Commonalities of the Major Religions {#kap-080-commonalities-of-the-major-religions}
> [ANNOTATION chapter=kap-080-commonalities-of-the-major-religions level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-079-different-notions-definitions-of-god next=kap-081-god-the-saints-as-wish-fulfillment words=118 edition=74]
{p:kap-080.01 t:list} - Preliminary note: the table above shows differences in content – here, functional commonalities despite these differences
{p:kap-080.02 t:list} - **Reference to transcendence**: pointing to a principle that exceeds experience, personal or impersonal
{p:kap-080.03 t:list} - **Anchoring of morality**: image of God/ordering principle as a source of ethical norms
{p:kap-080.04 t:list} - **Ritual and practice**: recurring actions to make the transcendent present
{p:kap-080.05 t:list} - **Founding of community**: religion as social binder
{p:kap-080.06 t:list} - **Answer to contingency and finitude**: death, suffering, the question of meaning
{p:kap-080.07 t:list} - **Source of authority**: sacred text or oral tradition
{p:kap-080.08 t:list} - **Mediator figures**: prophets, saints, bodhisattvas, ancestors
{p:kap-080.09 t:list} - Interpretive hypothesis *[OPEN]*: functional commonalities may respond to the same fundamental human problems
{p:kap-080.10 t:list} - Counter-position *[OPEN]*: could also be mere convergence of independent cultural solutions
#### God & the Saints as Wish-Fulfillment {#kap-081-god-the-saints-as-wish-fulfillment}
> [ANNOTATION chapter=kap-081-god-the-saints-as-wish-fulfillment level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-080-commonalities-of-the-major-religions next=kap-082-fear-of-god words=55 edition=74]
{p:kap-081.01 t:list} - Projection thesis (Feuerbach): God = human wish-properties raised to infinity
{p:kap-081.02 t:list} - Illusion thesis (Freud): belief as fulfillment of childhood protection/comfort needs – “illusion” = wish-driven, not necessarily error
{p:kap-081.03 t:list} - Saints: more fine-grained wishes – intercession, patronage, figure of identification
{p:kap-081.04 t:list} - Avoiding the genetic fallacy: psychological function $\neq$ truth value
{p:kap-081.05 t:list} - Placement: existential, not epistemological
#### Fear of God {#kap-082-fear-of-god}
> [ANNOTATION chapter=kap-082-fear-of-god level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-081-god-the-saints-as-wish-fulfillment next=kap-083-god-as-father-figure words=60 edition=74]
{p:kap-082.01 t:list} - *Deus absconditus* – fear arising from unavailability, inscrutability
{p:kap-082.02 t:list} - Historical function: fear of punishment/judgment as social control
{p:kap-082.03 t:list} - Otto (*mysterium tremendum et fascinans*): dread (flight) vs. awe (wonder)
{p:kap-082.04 t:list} - The ordering principle does not punish, does not will – “fear of the ordering principle” is a category error
{p:kap-082.05 t:list} - Fear as a signal: usually already presupposes “personal + intentional”
#### God as Father Figure {#kap-083-god-as-father-figure}
> [ANNOTATION chapter=kap-083-god-as-father-figure level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-082-fear-of-god next=kap-084-god-as-hope words=60 edition=74]
{p:kap-083.01 t:list} - Five properties: begetter, reliable, strong, knowing, willing
{p:kap-083.02 t:list} - Freud (“father complex”): continuation of childhood need for authority/protection
{p:kap-083.03 t:list} - Developmentally: need for protection transferred onto a cosmic instance
{p:kap-083.04 t:list} - Critique within the model: personal *and* intentional – fails the substitution test
{p:kap-083.05 t:list} - Feminist critique (Daly): father figure specifically coded as male-patriarchal – *[OPEN]*
{p:kap-083.06 t:list} - Existentially nonetheless to be taken seriously
#### God as Hope {#kap-084-god-as-hope}
> [ANNOTATION chapter=kap-084-god-as-hope level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-083-god-as-father-figure next=kap-085-chivalry-self-sacrifice-reward-in-the-afterlife words=47 edition=74]
{p:kap-084.01 t:list} - Bloch (*The Principle of Hope*): God as a symbol of an open, unfinished future
{p:kap-084.02 t:list} - Eschatological hope: comfort amid suffering/finitude – compensation, fulfillment, reunion
{p:kap-084.03 t:list} - Difference from fear: hope = open future; fear = threatening present
{p:kap-084.04 t:list} - This book: confidence through tested order instead of promise
#### Chivalry, Self-Sacrifice & Reward in the Afterlife {#kap-085-chivalry-self-sacrifice-reward-in-the-afterlife}
> [ANNOTATION chapter=kap-085-chivalry-self-sacrifice-reward-in-the-afterlife level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-084-god-as-hope next=kap-086-god-as-impartial-observer-judge words=321 edition=74]
{p:kap-085.01 t:list} - A psychological motive, not merely a doctrine: the promise of reward in the afterlife (Valhalla, martyrdom, paradise for the fallen) makes self-sacrifice for a collective calculable – giving up one’s own life is weighed against an imagined return
{p:kap-085.02 t:list} - Two opposing readings, both plausible, neither decided by this book: (a) **egocentrism/scarcity of resources** – chivalry as a disguised exchange, not real altruism as long as a reward is expected; (b) **relinquishing of resistance** – the self genuinely steps back and acts for a whole larger than its own lifespan; the afterlife promise would then be a later interpretation, not the motive
{p:kap-085.03 t:list} - Substitution test: “God rewards the fallen in the afterlife” fails the same will-*and*-intention addition as theodicy (Ch. 3) and the judge-motif (below) – an ordering principle grants no reward
{p:kap-085.04 t:list} - Fairness question *[OPEN]*: if one part of a society is structurally more likely to be called on to die for the collective than another, what should count as compensation on the other side of the scale remains open. This book does not decide the question, but records it as an example of a fairness test that does not depend on God (cf. Ch. 8, criteria grid for idolatry)
{p:kap-085.05 t:list} - Gender-differentiated weighing *[OPEN]*: the claim that one gender contributes something to society that justifies the other’s death would itself be an unsubstantiated weighing of two incommensurable quantities – this book examines the structure of such an argument without confirming or refuting it (cf. Ch. 1, inadmissible-but-necessary vs. simply unsubstantiated)
{p:kap-085.06 t:list} - Link to Bonhoeffer (Ch. 8.1, appendix): dying for the collective without an afterlife-reward calculus – religionless Christianity offers a counter-example to the exchange model here, not a confirmation of it
{p:kap-085.07 t:list} - Link to self-deception: the ideal of chivalry can itself become a lie one tells oneself if self-sacrifice is narrated as pure selflessness while an afterlife compensation is tacitly assumed – the coherence-check from Ch. 5 applies here too
#### God as Impartial Observer & Judge {#kap-086-god-as-impartial-observer-judge}
> [ANNOTATION chapter=kap-086-god-as-impartial-observer-judge level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-085-chivalry-self-sacrifice-reward-in-the-afterlife next=kap-087-god-as-challenge-work-on-oneself words=231 edition=74]
{p:kap-086.01 t:list} - **Core image**: God not as a party to a dispute, but as an instance that observes and evaluates incorruptibly, without itself being an agent with its own interest
{p:kap-086.02 t:list} - Substitution test, first part (“observer”): “God sees/knows everything that happens” passes – describes a complete, consistent standpoint of observation without a place- or partisanship-addition
{p:kap-086.03 t:list} - Substitution test, second part (“judge”): “God judges sinners” (with a punishing/rewarding will) does not pass – the same will-*and*-intention addition as with theodicy (Ch. 3)
{p:kap-086.04 t:list} - Viable reading of “judge”: not a punishing, intervening instance, but a metaphor for the coherence-check – the same function as the bad conscience as feedback, not as a judgment from outside (Ch. 5, coherence-check)
{p:kap-086.05 t:list} - Cross-reference to the audit principle (Ch. 8): “impartial” here does not mean indifferent, but independent of interest – the same requirement as for an external auditing body (restaurant-critic example)
{p:kap-086.06 t:list} - Secular parallels in which the same image holds without becoming a person: the incorruptible observer in the legal system (the requirement of impartiality), science (peer review), conscience
{p:kap-086.07 t:list} - Risk of relapse: as soon as the observer is personalized and endowed with a punishing/rewarding will, the image tips back into the failed theodicy addition – the boundary between a viable image and relapse must be drawn again and again (cf. Ch. 8, crutch analogy)
{p:kap-086.08 t:list} - Status: placement in the admissibility matrix added (see above, full table)
#### God as Challenge & Work on Oneself {#kap-087-god-as-challenge-work-on-oneself}
> [ANNOTATION chapter=kap-087-god-as-challenge-work-on-oneself level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-086-god-as-impartial-observer-judge next=kap-088-further-classical-images-of-god-selection words=206 edition=74]
{p:kap-087.01 t:list} - **Core image**: God/ordering principle not as an instance of comfort or explanation, but as a demand the individual continually works at
{p:kap-087.02 t:list} - Cross-reference Ch. 5 (four-level unity): here the image of God is not ideal-as-person but ideal-as-task – bringing thinking, feeling, saying, doing into alignment is never finished work, but ongoing practice
{p:kap-087.03 t:list} - Substitution test: “God challenges me to work on myself” literally fails (will + address); “The ordering principle makes visible where I deviate from myself” passes – corresponds to the coherence-check/bad conscience as feedback (Ch. 5)
{p:kap-087.04 t:list} - Proximity to ascetic/mystical traditions: work on oneself as worship, examination instead of adoration (cf. Appendix C.4, “ritual and bodily practice” – not yet deepened)
{p:kap-087.05 t:list} - Distinction from the deification of the self (Ch. 4, “What gets deified?,” candidate “one’s own self/one’s own body”): the decisive difference is an externally tested, not a self-set, standard
{p:kap-087.06 t:list} - Practical connection: the same movement as the practice exercises “ordering-principle scan” and “self-deception audit” (Ch. 6) – here the image of God is not an object of belief but daily self-examination
{p:kap-087.07 t:list} - Status: placement in the admissibility matrix added (see above, full table); the link to Ch. 6 via the practice exercises “ordering-principle scan”/“self-deception audit” already named in the text above
#### Further Classical Images of God (Selection) {#kap-088-further-classical-images-of-god-selection}
> [ANNOTATION chapter=kap-088-further-classical-images-of-god-selection level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-087-god-as-challenge-work-on-oneself next=kap-089-placement-relationship-to-the-ordering-principle words=43 edition=74]
{p:kap-088.01 t:list} - **Judge** – moral evaluation, judgment
{p:kap-088.02 t:list} - **Love** – relational/mystical (“God is love,” 1 John 4:8)
{p:kap-088.03 t:list} - **Creator** – origin of world/time
{p:kap-088.04 t:list} - **Mystery** – incomprehensible, beyond all concepts (apophaticism)
{p:kap-088.05 t:list} - List open – *[OPEN]*: king, energy/force, consciousness of the universe, and others
#### Placement: Relationship to the Ordering Principle {#kap-089-placement-relationship-to-the-ordering-principle}
> [ANNOTATION chapter=kap-089-placement-relationship-to-the-ordering-principle level=4 parent=kap-078-classical-images-of-god-compared-cross-religious prev=kap-088-further-classical-images-of-god-selection next=kap-090-c-1-c-10-the-strongest-known-counter-positions words=54 edition=74]
{p:kap-089.01 t:list} - Existential: protection, comfort, belonging, hope, orientation – not epistemological
{p:kap-089.02 t:list} - Most images fail the substitution test in their strict, personal reading, yet remain existentially meaningful as long as they are openly carried as necessary fictions
{p:kap-089.03 t:list} - The book does not dispute the existential value of these images; it only examines their epistemic status
### C.1–C.10: The Strongest Known Counter-Positions {#kap-090-c-1-c-10-the-strongest-known-counter-positions}
> [ANNOTATION chapter=kap-090-c-1-c-10-the-strongest-known-counter-positions level=3 parent=kap-069-deepening-controversies-theory prev=kap-089-placement-relationship-to-the-ordering-principle next=kap-091-c-2-divine-hiddenness-schellenberg-s-argument words=33 edition=74]
{p:kap-090.01 t:list} - Function: this is where the sharpest known objections to the book’s overall model are gathered and honestly confronted – not a rhetorical concession, but a working part of the audit principle itself
#### C.2 Divine Hiddenness – Schellenberg’s Argument {#kap-091-c-2-divine-hiddenness-schellenberg-s-argument}
> [ANNOTATION chapter=kap-091-c-2-divine-hiddenness-schellenberg-s-argument level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-090-c-1-c-10-the-strongest-known-counter-positions next=kap-092-c-3-the-category-level-objection-7-orders-or-1-principle words=95 edition=74]
{p:kap-091.01 t:list} - Schellenberg (1993): a personal, loving God would not permit sincere, non-resistant non-belief – since such non-belief exists, a personal, loving God (in the classical sense) does not exist
{p:kap-091.02 t:list} - First response: “hiddenness” is only a problem if God is conceived as a personal, communicating instance – it falls away once will is removed
{p:kap-091.03 t:list} - Critic’s counter-question: why should an ordering principle deserve “religious orientation” at all?
{p:kap-091.04 t:list} - Loke: examines whether Schellenberg’s argument itself already presupposes a settled concept of God
{p:kap-091.05 t:list} - Status: *[OPEN]* – no conclusive answer, only naming of the point of attack
#### C.3 The Category-Level Objection – 7 Orders or 1 Principle? {#kap-092-c-3-the-category-level-objection-7-orders-or-1-principle}
> [ANNOTATION chapter=kap-092-c-3-the-category-level-objection-7-orders-or-1-principle level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-091-c-2-divine-hiddenness-schellenberg-s-argument next=kap-093-c-4-what-have-we-forgotten-blind-spots words=443 edition=74]
{p:kap-092.01 t:list} - Critique: seven kinds of order were found – mere resemblance is asserted as *one* principle
{p:kap-092.02 t:list} - Four pairs of levels, not simply the same: natural law $\neq$ psychological coherence; psychological integrity $\neq$ institutional rule; institutional order $\neq$ natural order; testability (level 7) $\neq$ the tested orders (levels 1–6)
{p:kap-092.03 t:list} - Earlier line of defense: the musical-theme analogy – a recurring pattern speaks against chance; the counter-check remained: analogy is no proof of identity
{p:kap-092.04 t:list} - **Four identity criteria – replacing the analogy with testable features**: “the same structural feature” does not mean here “sounds similar,” but: all seven levels show (1) **regularity without exception within their scope** (natural law, the pressure toward coherence, institutional rule, the claim to testability each hold unconditionally, not merely usually); (2) **feedback upon violation** (symptom in the case of physical disturbance, bad conscience, sanction/instability, self-contradiction); (3) **third-person testability** (comprehensible to someone other than the person concerned, Ch. 3); (4) **non-reducibility to mere chance** (a falsification condition can be given, see below)
{p:kap-092.05 t:list} - **What the four criteria deliver – and what they do not**: they show that the seven levels share a *common functional profile* (the same four features, independently examined) – that is more than resemblance, but less than identity in the strict sense (*numerical* unity, a single object); the objection targets the latter, the criteria only deliver the former
{p:kap-092.06 t:list} - **Consequence – demotion as the most honest way out**: from this version on, the book no longer tacitly claims *numerical* unity (“one thing, appearing sevenfold”), but *functional* unity (“a recurring pattern with four shared features”) – exactly the demotion marked as the honest way out (“from ‘one principle’ to ‘recurring pattern’”); “ordering principle” remains usable as a collective term for this pattern, but no longer claims a hidden substance behind the four criteria
{p:kap-092.07 t:list} - **Falsification condition**: the objection would be confirmed if one of the seven levels were found on which at least two of the four criteria permanently fail to apply – so far untested, but for the first time concretely stateable (cf. audit principle, Ch. 8.3); an example: if it could be shown that systemic rules (level 5–6) can be violated permanently and without consequence, with no instability or sanction at all, criterion 2 would fail for this level, and functional unity would be refuted at this point
{p:kap-092.08 t:list} - Status: *[remains OPEN]* – the numerical unity thesis is thereby dropped, not proven; the functional unity thesis is examined but not finally secured (no case of the four criteria has so far been systematically tested individually across all seven levels, only made plausible) – still the strongest known objection, now directed against a weaker, more honest thesis
#### C.4 What Have We Forgotten? – Blind Spots {#kap-093-c-4-what-have-we-forgotten-blind-spots}
> [ANNOTATION chapter=kap-093-c-4-what-have-we-forgotten-blind-spots level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-092-c-3-the-category-level-objection-7-orders-or-1-principle next=kap-094-c-5-3-strongest-personal-proofs-of-god words=2089 edition=74]
{p:kap-093.01 t:list} - Function: an open list of topics barely touched so far, not a catalogue of errors
{p:kap-093.02 t:list} - **Religious experience / mysticism** (James) – first genuine response rather than mere mention: the substitution test is a test for *statements*, whereas mystical experience often claims precisely to elude language (apophaticism, already related in Ch. 10.4) – the test therefore cannot examine the experience itself, but can examine every *interpretation* derived from it (“God showed himself to me” vs. “I had an experience of unity/dissolution of the subject-object boundary”); the second sentence survives the test, the first does not – the same distinction as between observation and interpretation (Ch. 1.3, category error)
{p:kap-093.03 t:list} - **Remaining gap, honestly named**: the test can thus only examine *reports about* mystical experience, not evaluate the experience itself as a source of knowledge – whether non-propositional experience independent of language delivers *knowledge* in its own sense (James’s “noetic quality”) remains a question outside the reach of a language-based method of examination; the book marks this boundary rather than concealing it – a consequence of the transparency goal (Preface), not an evasion
{p:kap-093.04 t:list} - **Ritual and bodily practice** – first genuine response: the model is framed at level 3–4 as *coherence-check of the mind* (Ch. 5.2), which sounds cognitive-propositional; feedback (bad conscience, Ch. 6.2), however, is itself described as bodily (“felt feedback”) – the body is thus already a *transmitter* of the coherence-check, not only its object; what is missing is the reverse direction: can bodily practice (meditation, fasting, liturgy) itself *train* or *change* the coherence-check, not merely relay its signals?
{p:kap-093.05 t:list} - **Provisional answer**: plausible along the same pattern as physical training generally (sharpness of perception, impulse control are trainable) – ritual as a repeated, embodied exercise of four-level unity (thinking/feeling/saying/doing, Ch. 5.2) would then be no mere illustration of a cognitive model, but one of its forms of practice, structurally related to the practice exercises from Ch. 6.3 (“ordering-principle scan”); remains *[OPEN]* as an empirical question (which practices, which mechanism of effect), no longer as a conceptual gap
{p:kap-093.06 t:list} - **Aesthetics as an argument for God** (*via pulchritudinis*) – not yet treated
{p:kap-093.07 t:list} - **Indigenous and animist traditions** – not yet considered
{p:kap-093.08 t:list} - **Process theology** – only touched on, not deepened
{p:kap-093.09 t:list} - **Religious pluralism** (Hick) – not discussed in the book
{p:kap-093.10 t:list} - **Agnosticism as an independent third position** – not separately worked out
{p:kap-093.11 t:list} - **Science-religion relationship** (NOMA, the conflict thesis) – only touched on methodologically
{p:kap-093.12 t:list} - **The question of suffering from the perspective of the afflicted** – theodicy treated so far only argumentatively
{p:kap-093.13 t:list} - **Ecotheology** – image of God and the climate crisis – not present in the book
{p:kap-093.14 t:list} - **Deification of secular magnitudes** – structurally introduced, not yet empirically substantiated
{p:kap-093.15 t:list} - **Buber, I and Thou**: dialogical experience as irreducibly personal – objection that an “It” (ordering principle) cannot structurally replace the *Thou*-experience, regardless of the outcome of the substitution test at the level of statements
{p:kap-093.16 t:list} - **Response to Buber**: the objection hits home if “God” is meant as a *conversation partner* – it consistently fails the substitution test, like every personal addition (Ch. 2); the objection does *not* hit home if it claims that *every* I-Thou experience (even with fellow human beings) *presupposes* a metaphysical Thou – this second, stronger step is not independently justified by Buber but is itself set as interpretation; the book does not dispute that people encounter one another as Thou (Ch. 5, interpersonal coherence-checking presupposes exactly this), it disputes only that a personal counterpart *beyond* humans follows from this – I-Thou remains admissible as a description of interpersonal encounter, without the additional step to a cosmic Thou
{p:kap-093.17 t:list} - **Levinas, the face of the Other**: transcendence via ethics rather than metaphysics – an alternative source of the unconditional, neither personal-theistic nor merely lawlike, not yet placed in the book
{p:kap-093.18 t:list} - **Response to Levinas**: the closest relationship in the whole book to the psychological level (Ch. 5.2) – the “unconditional” being-demanded by the face of the Other reads as the same structure as the coherence-check: a non-optional, immediately felt obligation that cannot be derived from a being but shows itself in the experience itself (cf. the is-ought answer, Ch. 8.2) – difference from Levinas: the ordering principle locates this obligation *in the individual* (coherence-check as a function of the individual mind), Levinas *in the Other* (transcendence comes from outside); substitution test applied to Levinas himself: “the face of the Other obligates me” survives as a description of felt immediacy, “the face is a trace of a personal Infinite” (Levinas’s own, further-reaching step) does not – the same separation as with Buber: the ethical observation is adopted, the metaphysical surplus is not
{p:kap-093.19 t:list} - **Shared finding on Buber/Levinas**: both describe really experienced, unconditional interpersonal obligation more precisely than the book itself does – a gain for Ch. 5.2, not an unrefuted counter-objection to the core thesis; what neither delivers is an independent reason why this obligation needs a *third*, extra-human instance, rather than existing between those involved themselves
{p:kap-093.20 t:list} - **Nāgārjuna, *śūnyatā* (emptiness)**: the most radical known non-substance ontology – examines whether “ordering principle” is itself still covertly thought of as substantial, where Nāgārjuna also demands the emptiness of emptiness itself; the most serious non-Western objection to any positive ultimate concept, even a non-personal one
{p:kap-093.21 t:list} - **Counter-check carried out**: Nāgārjuna’s test applied, not merely cited – the question is whether “ordering principle” presupposes *svabhāva* (own-being, independent self-existence); tested against the v50 version of C.3: the principle there was precisely *not* framed as an independent bearer behind the seven levels, but as a *functional pattern* (four shared features, no numerically unified object) – this demotion (C.3) meets Nāgārjuna’s *pratītyasamutpāda* (dependent origination) structurally: the pattern “is,” but not independently of the seven levels on which it shows itself, no more than a vortex exists independently of the water
{p:kap-093.22 t:list} - **Limit of the convergence**: it remains convergence, not adoption – Nāgārjuna additionally demands the emptiness *of emptiness itself* (no escape into a new ultimate category “emptiness”); the book does not claim this for “ordering principle” as a collective term, but leaves it as an “inadmissible, but necessary” fiction (Ch. 2) – the difference lies in the goal: Nāgārjuna aims at soteriological release from every ultimate category, this book at a testable, workable tool; convergence thus lies in the procedure (taking the suspicion of substance seriously), not in the final step (dissolving the tool itself as well)
{p:kap-093.23 t:list} - **Kyoto School (Nishida, “absolute nothingness”)**: a bridge between Zen Buddhism and Western phenomenology – the most systematic known translation of a non-Western ontology of emptiness into a conceptual register comparable to this book; a direct point of connection for the Eurocentrism question from Ch. 4.5
{p:kap-093.24 t:list} - **Advaita Vedanta (Shankara), Nirguna versus Saguna Brahman**: the most influential non-dual current of Indian philosophy distinguishes between Saguna Brahman – God with qualities, personal, an object of worship, intended for the religious practice of most believers – and Nirguna Brahman – the quality-less, impersonal ultimate principle that precedes every description and from which all appearances (*māyā*) arise, without Brahman itself acting or willing. This two-tier structure matches this book’s basic distinction between wish-image and ordering principle almost exactly, independently arisen, without any contact with the European tradition.
{p:kap-093.25 t:list} - **Counter-check carried out**: the substitution test can be applied directly to central sentences of the tradition. “Nirguna Brahman is the undivided reality from which all appearances arise” passes the test as a description, structurally close to “the ordering principle shows itself in nature” (Ch. 2). “Brahman creates the world out of compassion,” by contrast, does not pass – here Saguna Brahman is already meant, with will and intention, the personal addition that the tradition itself marks as a provisional, lower stage of knowledge. It is remarkable that Advaita Vedanta makes this distinction itself, rather than needing to be discovered through external examination – a self-examination structurally corresponding to this book’s own audit principle (Ch. 5.5), only about a millennium and a half earlier.
{p:kap-093.26 t:list} - **Limit of the convergence**: the central difference lies in the goal, not the procedure. Advaita Vedanta aims at *moksha*, the liberating knowledge of the identity of Atman (the individual self) and Brahman (the ground of the world) – a soteriological program aimed at liberation. This book, by contrast, claims no goal of salvation, but a testable, workable tool (“inadmissible, but necessary,” Ch. 2); the identity claim “Atman is Brahman” itself goes beyond what the substitution test can support, since it asserts a metaphysical unity of inner and outer world that this book leaves open. Convergence thus lies in the personal/impersonal distinction, not in the further-reaching identity claim.
{p:kap-093.27 t:list} - **Maturana/Varela, autopoiesis**: biologically grounded order without a center/steering instance – supports the systems-theoretic reading of Ch. 5.3 (emergence/self-organization) independently of Prigogine’s physical formulation, an additional piece of evidence from biology
{p:kap-093.28 t:list} - **Wiener, cybernetics – feedback instead of steering**: cybernetics, founded by Norbert Wiener in the 1940s, formally shows that a system can maintain its own order solely through the ongoing measurement of its deviation from a target state, entirely without an external steering instance dictating every single step. This is a fourth example, independent of Prigogine and Maturana/Varela, of order without a center, this time from engineering and mathematics rather than physics or biology – all three fields thus supply convergent, but methodologically independent, evidence for the same thesis from Chapter 5.
{p:kap-093.29 t:list} - **Counter-check carried out**: Ashby’s “Law of Requisite Variety” – a regulating system can only compensate for as much disturbance as it itself possesses internal variability – applied to this book’s audit principle (Ch. 5.5) confirms its core demand from the technical side: an auditing instance that exempts itself reduces its own variability and thereby becomes structurally blind to exactly the deviations it is supposed to detect – the same finding as with the external-auditor analogy (Ch. 5.5), here derived formally from control theory, not merely asserted pictorially.
{p:kap-093.30 t:list} - **Limit of the convergence**: cybernetic systems are goal-directed in the technical sense – they regulate toward a given target value – without this target value itself following from the system; it is set from outside, for instance by an engineer. For this book’s ordering principle, the same question arises at a higher level: where does the “target value” of the coherence-check from Chapter 5.2 come from? The cybernetic analogy does not answer this; it only shows that goal-directed order without a will is technically possible – evidence for the possibility, not for the concrete origin of this particular case.
{p:kap-093.31 t:list} - **Poststructuralist counter-check (Derrida), critique of the “metaphysics of presence”**: structurally the same question as with Nāgārjuna, posed from a Western direction – any talk of an ultimate, ordering ground (*arché*) already presupposes an undisplaced, full “presence” behind the signs, one that, on closer examination, keeps deferring further (*différance*); even a depersonalized “ordering principle” would thus risk repeating the same metaphysical error at a more abstract level – substance replaced by structure, but the gesture of the “ultimate ground” not given up
{p:kap-093.32 t:list} - **Counter-check carried out**: the same demotion as in C.3 applied here – “the ordering principle” was there framed not as an independent bearer behind the seven levels, but as a *functional pattern* (four shared features, no numerically unified object, see above); a pattern is itself already differential – it exists only in repetition and displacement between the seven levels, not as an undisplaced presence *prior* to them; substitution test applied to Derrida’s own concept: “meaning arises through displacement, never through final presence” passes as a description, “there is therefore *no* stable pattern whatsoever that repeats” does not pass – Derrida’s critique hits the *numerical* unity thesis (already given up via C.3), not necessarily the weaker *functional* one
{p:kap-093.33 t:list} - **Limit of the convergence**: as with Nāgārjuna, it remains convergence in procedure (mistrustfully examining ultimate concepts), no adoption in goal – deconstruction aims at continually destabilizing any positing of a center, this book at a workable, falsifiable tool (“inadmissible, but necessary,” Ch. 2); whether “functional pattern” is itself already again a concealed positing of presence, or a legitimate crutch, remains *[OPEN]* – structurally the same open flank as with Nāgārjuna, here confirmed from a different direction
{p:kap-093.34 t:list} - Status change: seven of the previously merely named points (mysticism, embodiment, Buber/Levinas, Nāgārjuna/Kyoto, Advaita Vedanta, Derrida, cybernetics) now have a genuine response rather than mere mention – the list as a whole remains *[OPEN]*, no claim to completeness; the remaining points (aesthetics, indigenous/animist traditions, process theology, religious pluralism, agnosticism, the science-religion relationship, the question of suffering from the perspective of the afflicted, ecotheology, deification of secular magnitudes) remain only named, not examined
#### C.5 3 Strongest Personal Proofs of God {#kap-094-c-5-3-strongest-personal-proofs-of-god}
> [ANNOTATION chapter=kap-094-c-5-3-strongest-personal-proofs-of-god level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-093-c-4-what-have-we-forgotten-blind-spots next=kap-095-c-6-reformed-epistemology-an-attack-on-the-method-itself words=286 edition=74]
{p:kap-094.01 t:list} - Function: so far only classical, mostly neutralizable questions about God have been examined – here the three most prominent contemporary arguments that argue *specifically* for a personal God
{p:kap-094.02 t:list} - **Kalam argument** (Craig): (1) everything that begins has a cause; (2) the universe began; (3) therefore it has a cause – additional step: the cause must be personal, because only a will explains how a temporal effect can arise from a timeless cause
{p:kap-094.03 t:list} - Response: substitution test applied to the additional step itself – “a timeless boundary condition produces a temporal state” (e.g. limit formation in physics) passes, without a will having to be postulated; necessity of choice is no explanatory monopoly of the personal
{p:kap-094.04 t:list} - **Moral argument** (Kant’s postulate, the Lewis/Craig version): objective moral values would require a lawgiver
{p:kap-094.05 t:list} - Response: moral realism presupposes a standard, not necessarily a speaker of this standard – a parallel to natural law, which likewise holds without a speaker; open counter-question whether “a standard without an author” can even be coherently thought
{p:kap-094.06 t:list} - **Ontological argument** (Anselm, Plantinga’s modal version): a “maximally great being” exists in every possible world, hence also in the actual one
{p:kap-094.07 t:list} - Response: the premise (“maximal greatness” is possible) already does the work the inference claims to perform – substitution test: “a necessary order” survives, “a necessary being” does not (a category shift from structure to subject)
{p:kap-094.08 t:list} - Shared finding: all three do not simply presuppose the personal addition but attempt to justify it in its own right – more serious opponents than the nine questions from Ch. 2, since they are not disposed of by mere removal of the addition
{p:kap-094.09 t:list} - Status: *[OPEN]* – responses provisional, none of the three lines treated as conclusively refuted
#### C.6 Reformed Epistemology – An Attack on the Method Itself {#kap-095-c-6-reformed-epistemology-an-attack-on-the-method-itself}
> [ANNOTATION chapter=kap-095-c-6-reformed-epistemology-an-attack-on-the-method-itself level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-094-c-5-3-strongest-personal-proofs-of-god next=kap-096-c-7-god-of-the-gaps-self-examination-of-the-book-s-own-model words=154 edition=74]
{p:kap-095.01 t:list} - Plantinga (*Warranted Christian Belief*): belief in God can be *properly basic* – it need not be supported by arguments, no more than belief in an external world or other minds
{p:kap-095.02 t:list} - Point of attack: not a single result of the substitution test, but its underlying assumption – that beliefs about God need *justification through examination* at all
{p:kap-095.03 t:list} - Response: the book does not claim to justify every individual conviction of faith, but only examines whether particular *additional claims* (personal, local, intentional) are tenable once they are stated – properly-basic status protects against a duty of justification, not against the testability of sentences once formulated
{p:kap-095.04 t:list} - Open tension: if testability itself is contested (Ch. 8, audit principle), then the ordering principle likewise cannot retreat to a properly-basic status without undermining its own method
{p:kap-095.05 t:list} - Status: *[OPEN]* – a fundamental question, no agreement in sight, one of the unresolved methodological edges of the overall program
#### C.7 God-of-the-Gaps – Self-Examination of the Book’s Own Model {#kap-096-c-7-god-of-the-gaps-self-examination-of-the-book-s-own-model}
> [ANNOTATION chapter=kap-096-c-7-god-of-the-gaps-self-examination-of-the-book-s-own-model level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-095-c-6-reformed-epistemology-an-attack-on-the-method-itself next=kap-097-c-8-relationship-to-secondary-literature-dealing-with-nonsen words=123 edition=74]
{p:kap-096.01 t:list} - Classical objection to theism: God is placed wherever explanation is lacking, and shrinks with every advance in knowledge
{p:kap-096.02 t:list} - Self-application per the audit principle (Ch. 8): does “ordering principle” itself become a gap-filling explanation for every not-yet-understood pattern?
{p:kap-096.03 t:list} - Difference from the classical God-of-the-gaps figure: the ordering principle claims no explanation of the *why*, only description of the *that* – it therefore does not shrink with advancing explanation, but is rather confirmed by it (more tested order, not less)
{p:kap-096.04 t:list} - Remaining risk: unclear cases could be tacitly filed as “order we simply do not yet understand” rather than examined as possible counterexamples – the falsification condition from Chapter 8 must apply here too
{p:kap-096.05 t:list} - Status: *[OPEN]* – self-examination initiated, no final all-clear
#### C.8 Relationship to Secondary Literature & Dealing with “Nonsense” {#kap-097-c-8-relationship-to-secondary-literature-dealing-with-nonsen}
> [ANNOTATION chapter=kap-097-c-8-relationship-to-secondary-literature-dealing-with-nonsen level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-096-c-7-god-of-the-gaps-self-examination-of-the-book-s-own-model next=kap-098-c-9-temporality-of-the-ordering-principle-process-or-structu words=870 edition=74]
{p:kap-097.01 t:list} - Editorial question, not yet decided: to what extent contemporary scholarly discussion on the topic of God – beyond the positions already placed – should be separately incorporated
{p:kap-097.02 t:list} - Already placed: classic and contemporary figures in the history of philosophy (Ch. 10.1), current AI-God comparative literature (Ch. 7.4), the three strongest personal proofs of God (C.5), the hiddenness debate including the 2026 response (C.2)
{p:kap-097.03 t:list} - **Option 1 – a dedicated literature overview**: an additional appendix block, “What other authors currently discuss on the topic of God,” separate from the chapter-by-chapter derivation – higher topicality, but in tension with the book’s self-understanding as “no survey of religion” (cf. appendix, preliminary note on classical images of God)
{p:kap-097.04 t:list} - **Option 2 – no additional overview**: the existing individual placements suffice, since the book explicitly makes no claim to completeness (cf. Ch. 10.1, Ch. 10.4 “What this book claims – & what it does not”)
{p:kap-097.05 t:list} - **The nonsense question**: should the book separately name and refute obviously untenable, pseudoscientific, or bad-faith arguments for God (conspiracy narratives, numerological “proofs,” abusively cited physics), or ignore them structurally, since the substitution test already handles them?
{p:kap-097.06 t:list} - In favor of inclusion (e.g. a dedicated appendix block “Nonsense & Pseudo-Arguments”): raises practical value for readers who encounter concrete false arguments; follows the same principle as C.5 (taking the strongest counterarguments seriously) – here in reverse: naming and placing the weakest but most widespread arguments
{p:kap-097.07 t:list} - Against inclusion: the book understands itself as a method of examination, not a catalogue of refutations (cf. preface, “neither a theological nor an ontological work”); risk of unintentionally elevating nonsense through mere mention
{p:kap-097.08 t:list} - **Decision**: **middle path** – no dedicated literature-overview block (Option 1 rejected), but inclusion of the nonsense question at the **level of mechanisms**, analogous to the treatment of debate-prevention mechanisms (Ch. 4.4), which likewise deliberately does without concrete names/cases in the main text
{p:kap-097.09 t:list} - Reasoning against Option 1: a dedicated author overview would undermine the self-understanding “method of examination, not survey of religion” (Preface) and would be outdated within a few years – the chapter-by-chapter individual placement (C.5, C.2, Ch. 7.4, Ch. 10.1) remains the more sustainable path, because it is tied to the argument rather than to topicality
{p:kap-097.10 t:list} - Reasoning for the level of mechanisms on “nonsense”: the same reason as with C.5 (the strongest counterarguments are taken seriously, not merely refuted) – here in reverse, but with the same principle: making pseudoscientific arguments structurally recognizable, without elevating individual conspiracy narratives by naming them
{p:kap-097.11 t:list} - Concrete implementation: guiding question “how does one structurally recognize pseudoscientific arguments for God?” – typical patterns (shifting authority onto supposed sources of secret knowledge, imprecise use of physical terminology outside its domain of validity, unfalsifiability treated as a supposed strength rather than a weakness) remain at the level of mechanisms, without naming concrete sources/names – consistent with Ch. 4.4 and with this book’s general renunciation of criticizing individuals (cf. Ch. 5.3, Appendix C.4 extension)
{p:kap-097.12 t:list} - **Mechanism 1 – shifting authority onto secret knowledge**: the validity of an argument is claimed not through examination but through origin (“suppressed knowledge,” “secret teaching”) – the substitution test applies directly: “this source was kept hidden for a long time” holds at best as a historical claim, “therefore its content is true” does not hold, because hiddenness itself is no criterion of truth; structurally the same immunization as “instituted by God” in Ch. 4.3, only with “secret knowledge” instead of “revelation” as the protective formula
{p:kap-097.13 t:list} - **Mechanism 2 – technical terms outside their domain of validity**: physical or mathematical terms (“quantum entanglement,” “the uncertainty principle,” “vacuum energy”) are detached from their formally defined context and metaphorically transferred to consciousness, fate, or divine intention – the error lies not in the term itself but in the tacit extension of its scope; the same test question as with “information” in Ch. 10.2: what a term formally accomplishes in its field of origin must be separately justified anew once it enters a new field – without this second justification, the transfer remains wordplay, not explanation
{p:kap-097.14 t:list} - **Mechanism 3 – unfalsifiability as a supposed strength**: a lack of refutability is not admitted as a weakness but reinterpreted as a sign of particular depth or election (“this cannot be proven, it must be experienced/believed”) – the exact opposite of this book’s audit principle (Ch. 8.3), which treats testability as a condition, not an obstacle, of seriousness; the distinction from apophaticism (Ch. 10.4) remains important here: where apophaticism makes explicit *that* and *why* a statement exceeds language, this mechanism uses untestability precisely to pass off *not*-explaining as explanation
{p:kap-097.15 t:list} - **Common denominator of the three mechanisms**: all three replace examination with immunization against examination – the same structure as “who prevents scrutiny” (Ch. 4.4), here applied to individual arguments rather than institutions; the substitution test need not be separately extended for this, it handles “nonsense” with the same question as any other statement about God – what remains, once the authority- or depth-conferring addition is removed?
{p:kap-097.16 t:list} - Status: implemented – the mechanisms paragraph decided but still open in Fassung 53 has been written with this version; *[OPEN]* remains only whether further mechanisms (such as selective citation, chains of circular reasoning) are worth adding in a future version
#### C.9 Temporality of the Ordering Principle – Process or Structure? {#kap-098-c-9-temporality-of-the-ordering-principle-process-or-structu}
> [ANNOTATION chapter=kap-098-c-9-temporality-of-the-ordering-principle-process-or-structu level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-097-c-8-relationship-to-secondary-literature-dealing-with-nonsen next=kap-099-c-10-speculative-extensions-explicitly-not-examined-only-nam words=415 edition=74]
{p:kap-098.01 t:list} - So far nowhere explicitly treated, even though Whitehead/Jonas (Ch. 10.1, Ch. 4) are already named as process philosophy – gap: whether the ordering principle itself is conceived as temporal (process) or timeless (structure) remained undecided
{p:kap-098.02 t:list} - **Two models compared**: **structure** (close to Spinoza, Ch. 10.1) – order is, unchangeable, shows itself in time but does not itself stand within it (like a natural law that does not “age”); **process** (Whitehead/Jonas) – order arises, changes, is itself part of what unfolds
{p:kap-098.03 t:list} - **Tested against the seven levels themselves, not decided abstractly**: the four categories behave differently, no uniform answer can be forced – **physical (1–2)**: natural constants count as constant across the observable history of the universe, close to structure, but even this constancy is itself a *finding*, not proof of timelessness in the strong sense (multiverse scenarios, Ch. 5.1, leave variation between universes open); **psychological (3–4)**: the coherence-check is unmistakably process-like – it arises developmentally, changes over a biography (Ch. 1); **systemic (5–6)**: institutions arise, change, pass away – clearly process; **metatheoretical (7)**: testability itself is formulated time-indifferently (a criterion, not an event), but its *application* is always a process in time
{p:kap-098.04 t:list} - **Finding**: no uniform answer across all seven levels – the same asymmetry that C.3 (the category-level objection) and Ch. 8.2 (normativity) already show for other features: the “functional pattern” (C.3) is close to structure at levels 1–2, close to process at 3–6, and categorially neutral at level 7 (neither structure nor process, but procedure)
{p:kap-098.05 t:list} - **Consequence for Whitehead/Jonas**: process philosophy fits the psychological and systemic level more precisely than the physical one – no complete adoption, but pointwise proximity more precisely located, rather than remaining at merely “underdeveloped”; Spinoza (structure) remains the more fitting analogy for level 1–2 (already placed this way in Ch. 10.1)
{p:kap-098.06 t:list} - **Placement as a question of levels, not either-or**: the alternative “process vs. structure” was wrongly posed as soon as one asks for *one* ordering principle for all seven levels – the same lesson as C.3: a numerically uniform answer overreaches, a functional, level-specific answer is more honest and already consistent with the rest of the v50 revision
{p:kap-098.07 t:list} - Status: *[partially remains OPEN]* – the assignment of the four categories to process/structure is made plausible, not proven; what remains open in particular is whether levels 1–2, on closer cosmological examination (multiverse, time before the Big Bang), do not also become process-like – a follow-up question to the question of origin (Ch. 2.2), deliberately left unresolved there
#### C.10 Speculative Extensions – Explicitly Not Examined, Only Named {#kap-099-c-10-speculative-extensions-explicitly-not-examined-only-nam}
> [ANNOTATION chapter=kap-099-c-10-speculative-extensions-explicitly-not-examined-only-nam level=4 parent=kap-090-c-1-c-10-the-strongest-known-counter-positions prev=kap-098-c-9-temporality-of-the-ordering-principle-process-or-structu next=- words=515 edition=74]
{p:kap-099.01 t:list} - Preliminary demarcation: the following two points differ in status from C.1–C.9 – there, existing counter-positions are *examined* (substitution test, response, status *[OPEN]* as a provisional result of examination); here, two contemporary ideas are tentatively brought into contact with the book, without either side yet being an elaborated position – status throughout *[SPECULATIVE]*, not *[OPEN]*: not “examined, but undecided,” but “not yet seriously enough worked out to be finally examined at all”
{p:kap-099.02 t:list} - **The simulation hypothesis (Bostrom) – creator as programmer?** *[SPECULATIVE]*: the argument that technologically sufficiently advanced civilizations are likely to produce many simulated minds, so that a randomly selected mind is more likely to be simulated than “base-real” – at first glance a candidate for a “creator” in a quite literal sense
{p:kap-099.03 t:list} - Substitution test applied: “the physical rules we observe are given and not chosen by us” holds – this is merely a repackaged fine-tuning observation (Ch. 5, level 1–2), regardless of whether “given” is meant via natural law or via program code; “a programmer wanted to simulate us, for some reason,” by contrast, does not hold – the same personal, intentional addition as with any classical creator god (Ch. 2), only translated into technical vocabulary
{p:kap-099.04 t:list} - Consequence: the simulation hypothesis shifts the question of God one level outward (who simulates the simulation of the simulator?), but does not resolve it – a regress Chapter 2 already names for the classical question of origin, here only in new clothing; *what* survives the substitution test in the hypothesis (given, not self-chosen, regularity) is already covered by “ordering principle” and needs no additional simulation assumption
{p:kap-099.05 t:list} - **Integrated information (Tononi, IIT) & panpsychism – consciousness as a further level of examination?** *[SPECULATIVE]*: the thesis that consciousness is connected with the degree of integrated information ($\Phi$) of a system and could therefore also gradually apply to simpler systems – an obvious follow-up question to Ch. 10.2 (“information as a stricter form of God?”), treated there without reference to consciousness
{p:kap-099.06 t:list} - Possible point of connection: if $\Phi$ measures not only information in the Shannon sense (purely syntactic, without meaning, Ch. 10.2) but something closer to meaning/experience itself, it would be conceivable that a fourth stage stands between “information” and “ordering principle”: information $\to$ integrated information/experience $\to$ ordering principle – a *conjecture*, not an elaborated stage of the abduction chain
{p:kap-099.07 t:list} - Substitution test, insofar as it is at all applicable to such an unfinished idea: “systems with high integration behave differently from systems with low integration” holds as an empirically testable description; “this integration *is* experience, not merely correlated with it” does not hold without further ado – exactly the step that established philosophy of mind also disputes in IIT (the so-called “explanatory gap” problem), not resolved here, only repeated
{p:kap-099.08 t:list} - Limit: both points are deliberately *not* included in the admissibility matrix, the glossary, or the abduction chain itself – they are suggestions for a possible future version, not part of this book’s examined thesis; inclusion in a later version would require the same path as C.2–C.9: substitution test, response, status change from *[SPECULATIVE]* to *[OPEN]* or rejection
<!-- FRP-CANARY-63d789f0-61cc-4d8f-8526-6926fae80c8f -->
