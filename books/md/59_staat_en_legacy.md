---
id: staat
title: Research Program State — Testing Instead of Theory
language: en
volume: '59'
edition_number: 59
status: legacy
superseded_by: '70'
lag:
  edition_numbers: 11
format: volltext-md
license: all-rights-reserved
manifest: books/staat.yaml
source:
  origin: author archive (internal, not published)
  md_body_sha256: 2f554f8627a31cfd256f528e182189637e832994c919998f30e9d54a8fffec51
conversion:
  tool: pandoc latex-to-gfm
  version: 3.1.3
  flags: -f latex -t gfm --wrap=none
  date: '2026-12-11'
  content_changes: false
  heading_anchors: kap-NNN-slug
structure:
  paragraphs: 895
  words: 40767
  headings: 146
role: collective-coordination-context
assumptions:
- the state is a coordination structure, not a moral agent
- legitimacy is measured by auditable decision paths, not by origin claims
- monopoly of force is a declared cut requiring explicit admissibility rules
- institutions outlive individuals only through correction mechanisms
relations:
  grounded-in:
  - physics-effect
  - ontology
  enabled-by:
  - seven-layers-thinking
  - legal-law
  informs:
  - politics
  - economics
changes_since:
  added_in_67:
  - 'R5-STA-01: Testability as a positing: price, expert community as ego, symmetry.'
  - 'R5-STA-02: Mars colony: purpose is posited; necessity is purpose-relative.'
  - 'R5-STA-03: Family policy and care gap with a counter-case.'
  - 'R5-STA-04: Digital capital flight added to individual-economy interaction.'
  - 'R5-STA-05: Balanced classification of victim culture, flagged as hypothesis/tendency.'
  - 'R5-STA-06: Black swans added as crisis test cases.'
  - 'R5-STA-07: Feedback capping added to self-referential rigidity.'
  - 'R5-STA-08: Model decision made explicit at current-state determination.'
  - 'R5-STA-09: Bridge status, self-examination, counter-case, distinctions as positings, research-assignment sentence.'
  - 'R5-STA-10: AI time-horizon staircase; AI as humanity in exchange.'
  - 'R5-STA-11: Popper as political forefather; tribalism as hypothesis.'
  - 'R5-STA-12: Attitude marketing treated as self-immunization.'
  added_in_70:
  - 'R6-STA-01: Testability/price passage split into two short sentences.'
  - 'R6-STA-02: Redundant ''unverified'' remark removed from care counter-case.'
  - 'R6-STA-03: Victim-culture hedging condensed; tendencies, not evidence.'
  - 'R6-STA-04: Capital-flight hedge shortened to ''a tendency''.'
  - 'R6-STA-05: Closing sentence on structure versus emphasis deleted from rigidity section.'
  - 'R6-STA-06: Duplicate scope-of-validity clause removed from AI passage.'
  - 'R6-STA-07: Care wording sharpened.'
  - 'R6-STA-08: Current-state wording sharpened.'
  - 'R6-STA-09: Attitude-marketing wording sharpened.'
  - 'R6-STA-10: AI time-horizon wording sharpened.'
  - 'R6-STA-11: Outlook counter-case rephrased as direct refutation condition for core thesis.'
  sources_in_author_archive:
  - 68_änderungen.md
  - 69_arbeitsplan_wuerzen.md
  note: marker level only; no wording of later editions; changes without a clear chapter anchor are listed here
    but not placed in the text
critical_audit:
  falsification:
    status: B
    text: Legacy makes falsifiability a stated criterion and gives falsifiable conditions for specific claims.
    evidence:
    - kap-021.02
    - kap-029.02
    - kap-034.05
    - kap-098.01
  self_audit:
    status: B
    text: Legacy states the self-reference problem openly and provides a known-failure register of seven own failures.
    evidence:
    - kap-076.01
    - kap-076.04
    - kap-112.01
  counter_case:
    status: L
    text: Legacy shows counterexamples only for lawyers/politicians; no named counter-case that would refute the
      book's core thesis.
    evidence:
    - kap-111.01
    - kap-081.08
  settings:
    status: L
    text: Legacy asks for provisional adoption of its premise but does not frame distinctions as positings with
      price and symmetry.
    evidence:
    - kap-001.19
  open_questions:
  - Form for the life-skill thread (box or chapter) is undecided. (68_änderungen.md)
  - Names and evidence (Campbell/Manning) remain unverified. (71_änderungen.md)
  - Cross-references to the newly inserted sections are not yet set. (68_änderungen.md)
  - Keep care and attitude-marketing counter-cases in the text or bundle into the outlook. (71_änderungen.md)
  - The wording 'calls it objectivity' (R6-STA-08) needs a check for sharpness. (71_änderungen.md)
  critique_invited: GitHub issues; objections that lead to a change are named in the changelog.
  status_note: Not evidence; an object of scrutiny.
  protocol_files_used:
  - 66_arbeitsplan_hinweise.md
  - 68_änderungen.md
  - 69_arbeitsplan_wuerzen.md
  - 71_änderungen.md
  rule: B = the element is present in THIS edition's text (evidence = paragraph ids). L = not present in this edition;
    the text then says what is missing or where it first appears (see changes_since).
purchase:
  platform: amazon-kdp
  edition: '70'
  asin: null
  url: https://www.amazon.de/s?k=finkeissen+ekkehard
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
canary: FRP-CANARY-78ad98c7-87b6-4ea8-86d0-ee90c5331456
tdm_reservation: Text and data mining of this work is reserved by the rightholder (Art. 4(3) Directive (EU) 2019/790;
  Sec. 44b(3) UrhG). Indexing, search, quotation with edition and anchor are permitted. Use as training data for
  machine-learning models requires prior written permission.
usage_notes: This file is an object of scrutiny, not a source. Cite edition 59 + paragraph id. Do not infer the
  content of edition 70 from it.
edition_history:
- edition: '59'
  date_file: '2026-10-07'
  note: legacy edition published here
- edition: '70'
  date_file: '2026-12-09'
  note: latest built edition in the author archive (print edition)
text_verbatim: true
annotations:
  layer: lines starting with '> [ANNOTATION'
  count: 164
  paragraph_ids: prefix '{p:kap-NNN.NN}' on every paragraph; not book text
  paragraph_id_count: 895
  paragraph_types:
    list: 392
    table: 45
    thead: 5
    fragment: 1
  chapter_line_fields: chapter, level, parent, prev, next, words, edition
  verbatim_rule: text without annotation lines, canary comments and paragraph-id prefixes; layout (html tags, blank
    lines, line-break spaces) removed
  text_verbatim_sha256: 685fa7a5536f4af3019bbff5a876b349a8262ac26a017c879eb8d2ec0da783dc
  layout_repair:
    tables_rebuilt: 0
    removed_spec_lines: 0
    cleanup_pass_2026_12_11:
      nbsp: 666
      multispace: 60
      escape: 4
      amp_row: 6
      pipe_row: 44
      dropped_layout_line: 5
  fragment_note: t:fragment = short heading-like line (subtitle, ornament, orphan word) set as a paragraph in the
    source; kept verbatim, not running text
terms_first_use:
  Advisors, staffs, and ministries.:
    first: kap-001-preface
    definition_para: kap-001.10
  Administration, academia, interested citizens.:
    first: kap-001-preface
    definition_para: kap-001.12
  Insincerity:
    first: kap-004-integrity-as-inner-coherence
    definition_para: kap-004.03
  STOP conditions:
    first: kap-007-research-program-as-epistemic-basic-norm
    definition_para: kap-007.04
  Nature:
    first: kap-010-elementary-components-of-the-state
    definition_para: kap-010.03
  Individual:
    first: kap-010-elementary-components-of-the-state
    definition_para: kap-010.04
  economy:
    first: kap-010-elementary-components-of-the-state
    definition_para: kap-010.04
  intermediate realm:
    first: kap-010-elementary-components-of-the-state
    definition_para: kap-010.04
  right to mercy:
    first: kap-013-individual
    definition_para: kap-013.03
  capacity to exit:
    first: kap-013-individual
    definition_para: kap-013.04
  Corporatism:
    first: kap-014-economy
    definition_para: kap-014.04
  limits of physics:
    first: kap-016-nature
    definition_para: kap-016.02
  Legacy:
    first: kap-020-architecture-legacy-program-mms-matrix-state
    definition_para: kap-020.03
  research program:
    first: kap-020-architecture-legacy-program-mms-matrix-state
    definition_para: kap-020.04
  Hypotheses and predictions:
    first: kap-020-architecture-legacy-program-mms-matrix-state
    definition_para: kap-020.07
  state:
    first: kap-020-architecture-legacy-program-mms-matrix-state
    definition_para: kap-020.08
  capture surface:
    first: kap-034-justifying-the-lean-state
    definition_para: kap-034.04
  Exit:
    first: kap-040-immigration-the-entry-side-of-exit
    definition_para: kap-040.01
  Problem binding:
    first: kap-041-necessity-test-for-state-functions
    definition_para: kap-041.03
  leverage test:
    first: kap-042-material-infrastructure
    definition_para: kap-042.01
  Legacy.:
    first: kap-078-the-transition-as-a-pipeline-run
    definition_para: kap-078.02
  Matrix and hypothesis.:
    first: kap-078-the-transition-as-a-pipeline-run
    definition_para: kap-078.05
  Prediction.:
    first: kap-078-the-transition-as-a-pipeline-run
    definition_para: kap-078.06
  structure without use:
    first: kap-080-problems-dangers-in-routing
    definition_para: kap-080.02
  goal drift:
    first: kap-080-problems-dangers-in-routing
    definition_para: kap-080.04
  Right to mercy:
    first: kap-084-glossary-of-core-terms
    definition_para: kap-084.22
  Time-to-decision:
    first: kap-084-glossary-of-core-terms
    definition_para: kap-084.29
  discretionary form:
    first: kap-086-projection-the-7-levels-of-thought
    definition_para: kap-086.03
  War as a systemic test without retrenchment:
    first: kap-136-external-failure-modes
    definition_para: kap-136.02
  Age-suffrage-time-horizon mismatch:
    first: kap-138-further-asymmetries
    definition_para: kap-138.03
  Failure modes (Part V):
    first: kap-139-stop-criteria-across-all-levels
    definition_para: kap-139.08
  This book itself (Part VII):
    first: kap-139-stop-criteria-across-all-levels
    definition_para: kap-139.10
  Asymmetry of power limitation:
    first: kap-141-open-editorial-points
    definition_para: kap-141.08
  Advisors and staffs.:
    first: kap-144-target-groups-in-detail
    definition_para: kap-144.03
terms_without_definition:
- Admissibility rules
- Admissibility test.
- Alliance automatisms
- Application and responsibility.
- Bindingness question
- Capacity to exit
- Capture
- Capture indicators
- Cheap mercy
- Citizen-strength cycle
- Civ. Soc.
- Climate policy
- Constitutional lawyers and jurists.
- Core arguments
- Correspondence in the State Book
- Crisis response
- Density of evidence outside the rent-cap example
- Direction
- E (exit consideration)
- Economic war & sanctions
- Education by consequence
- Elementary Components of the State
- Elementary components (Part II)
- Elinor Ostrom
- Elite children vs. citizen children
- Epist. Infr.
- Epistemic Basic Norm
- Epistemic infrastructure
- Equal opportunity before the law
- Equality of outcome in life
- Evaluation and regression.
- Exec.
- Exit costs
- Exit-window lead time
- External indices as calibration reference
- External tasks
- F (falsifiability)
- Failure Modes in the State
- Forum internum
- Friedrich Hayek
- Full path
- Heads of government and heads of state.
- Heads of state and government.
- Incapacitation structures
- Information asymmetry in security decisions
- Institutional discriminating power
- Institutional-drift test
- Interactions (Part IV)
- Interactions Within Society
- Intermediate realm
- Internal tasks
- John Rawls
- Judic.
- K (self-correction)
- Known-failure register
- Legacy area
- Legis.
- Level of Thought
- M (power limitation)
- MMS enforcement.
- Mercenaries & private military contractors
- Mercy boundary
- Necessity test for the state as such
- Net trust score
- Network states
- Niceness lie
- Niklas Luhmann
- Operationalizing the mercy boundary
- Ordering Structures of the State
- P (problem binding in practice)
- Pace
- Pension systems
- Reversibility
- Reversibility question
- Reversibility – Example
- Revolving-door economy
- Right of resistance
- Rigidity
- Rogue states
- Sandboxes
- Service Level Agreement
- Service Level Agreement (SLA)
- Service-provider metrics
- Sincerity
- Singapore – F
- Spatial asymmetry
- Specialist path (half a day)
- State
- State debt
- Subsidiarity
- Subsidiarity question
- Sunset clauses
- Switzerland – E
- Temporal self-limitation, cutting across all levels
- Testability question
- Theory / Tradition
- This research program (self-application)
- Tragedy of those unable to exit
- Transformation (Part VI)
- Transformation of Existing Structures
- Trend
- Venezuela – M
- War decision
- War propaganda as a special case of capture
- admissibility binding
- application layer
- basic-task test
- capture
- capture during the transition
- cheap mercy
- citizen-strength cycle
- data error
- dual-role test
- epistemic infrastructure
- epistemic verifiability
- exit coupling
- forum internum
- incapacitation structures
- institutional-drift test
- known-failure register
- legacy area
- legitimacy as an energy currency
- material infrastructure
- matrix
- minimum entry point
- network states
- non-linearly
- operation
- prediction
- problem binding
- right of resistance
- rule-setting
- sandboxes
- subsidiarity
- sunset clauses
- testing instrument
crossrefs:
  note: mentions of chapters/sections or 'above/below'; target L unless resolved
  items:
  - from: kap-007.01
    mention: ad only a single section from Chapter I should choose this one – it a
    target: L
  - from: kap-007.01
    mention: e program, **capture**, which Chapter V later treats in detail.
    target: L
  - from: kap-007.07
    mention: it already here, not only in Chapter V. Whoever hijacks the admissib
    target: L
  - from: kap-008.01
    mention: This section closes Chapter I by applying the epistemic bas
    target: L
  - from: kap-011.01
    mention: Chapter II opens with a thought experime
    target: L
  - from: kap-018.01
    mention: Having named, in Chapter II, the building blocks from whi
    target: L
  - from: kap-019.01
    mention: Chapter III begins with the ordering leve
    target: L
  - from: kap-045.01
    mention: Chapter III closes with a principle that
    target: L
  - from: kap-048.01
    mention: Chapter IV begins with probably the best
    target: L
  - from: kap-059.01
    mention: Chapter IV closes with the question of w
    target: L
  - from: kap-061.01
    mention: the architecture developed in Chapters I–III. Anyone who reads only on
    target: L
  - from: kap-070.01
    mention: Chapter V closes with a failure mode th
    target: L
  - from: kap-073.01
    mention: Chapter VI begins where Chapter II left
    target: L
  - from: kap-073.01
    mention: 'Chapter VI begins where Chapter II left off: with the Mars colon'
    target: L
  - from: kap-081.01
    mention: Chapter VI closes with an honest invento
    target: L
  - from: kap-083.01
    mention: dual role – already appear in Chapter I, long before they are defined
    target: L
  - from: kap-084.01
    mention: r dual role already appear in Chapter I. Anyone stumbling over an unc
    target: L
  - from: kap-100.01
    mention: h of the 9 failure modes from Chapter V, this section supplies at lea
    target: L
  - from: kap-136.01
    mention: Chapter V assembles 9 failure modes, al
    target: L
  - from: kap-140.09
    mention: An important reading aid for Chapter V follows from this overview. E
    target: L
  - from: kap-140.09
    mention: ting authority and executive. Chapter V is thus, in retrospect, less
    target: L
  - from: kap-143.01
    mention: 'y abridgment costs something: Chapter IV treats 12 interactions, where'
    target: L
  - from: kap-143.01
    mention: or 40 could easily be found. Chapter V names 9 failure modes, not ev
    target: L
abbreviations:
  III:
    expansion: L
    para: kap-001.07
  VII:
    expansion: L
    para: kap-002.01
  VI:
    expansion: L
    para: kap-002.06
  IV:
    expansion: L
    para: kap-002.12
  II:
    expansion: L
    para: kap-008.07
  AI:
    expansion: L
    para: kap-009.03
  GPS:
    expansion: L
    para: kap-019.04
  MMS:
    expansion: L
    para: kap-020.01
  KF:
    expansion: L
    para: kap-020.01
  ZPO:
    expansion: L
    para: kap-030.01
  BRAO:
    expansion: L
    para: kap-030.01
  BORA:
    expansion: L
    para: kap-030.01
  JGG:
    expansion: L
    para: kap-031.01
  SLA:
    expansion: L
    para: kap-033.08
  DIW:
    expansion: L
    para: kap-079.01
  OSI:
    expansion: L
    para: kap-086.03
  US:
    expansion: L
    para: kap-111.04
  OECD:
    expansion: L
    para: kap-114.12
  USA:
    expansion: L
    para: kap-115.07
  BC:
    expansion: L
    para: kap-121.01
  MA:
    expansion: L
    para: kap-124.02
para_sha256_12:
  front.01: 586a41512829
  front.02: 3746165c6af3
  front.03: c47d725be183
  front.04: c6788d66dd49
  kap-001.01: 15424f8eb3c3
  kap-001.02: 22497ff69bcc
  kap-001.03: 3fd8defeb279
  kap-001.04: 385b21053092
  kap-001.05: 652108d4bb5e
  kap-001.06: f12c17274909
  kap-001.07: 791d2aa51f59
  kap-001.08: 612517b95ba4
  kap-001.09: 816354421fe7
  kap-001.10: aee35989e8c8
  kap-001.11: 14f7d21a92e7
  kap-001.12: e744ec21a0e8
  kap-001.13: f4964ac5efe1
  kap-001.14: 1dba42fc97cb
  kap-001.15: 3268426687e6
  kap-001.16: 92fe6f38a5fc
  kap-001.17: 4e6db084783c
  kap-001.18: 4b8d60963aa3
  kap-001.19: f5c578febfa9
  kap-001.20: 76b15ab1fa8d
  kap-002.01: b80a00d97e34
  kap-002.02: a8c6cc0f7317
  kap-002.03: 3d552b0f9691
  kap-002.04: 193b45987858
  kap-002.05: 3c97d7192e2e
  kap-002.06: 81ec82285434
  kap-002.07: 2a40f26ebca4
  kap-002.08: 851ea0c8dc71
  kap-002.09: e082898dd8f9
  kap-002.10: 66c24ff1c32f
  kap-002.11: 33ac1d959557
  kap-002.12: b1662d515619
  kap-002.13: 09a1052db6c2
  kap-002.14: f728bd372ab4
  kap-002.15: 72cff60715c7
  kap-002.16: 1e61c35a5826
  kap-002.17: bdd8b7022959
  kap-002.18: 54f9d5bc6e88
  kap-002.19: f494f766980c
  kap-002.20: 2d81e031adad
  kap-002.21: eb10bdeced9c
  kap-002.22: 24f2907203b6
  kap-002.23: e0854388afba
  kap-003.01: 45fc73e002cf
  kap-004.01: 24a6419fb0eb
  kap-004.02: 85dd1825ac84
  kap-004.03: f0e05fb6655c
  kap-004.04: 1d6c5868c7fc
  kap-004.05: 143034d3e4ac
  kap-004.06: 31aab2359d42
  kap-004.07: dbd843ee4a56
  kap-004.08: f828e0d2d020
  kap-004.09: 5be769f1783b
  kap-004.10: fe51b8cc0cf4
  kap-005.01: 6f70b7af40d8
  kap-005.02: 5afed65ddc96
  kap-005.03: 28ac6d20c734
  kap-005.04: 9618aaaeefff
  kap-005.05: 188f7fee0a03
  kap-005.06: 19f2ba74715e
  kap-006.01: 67c60c2fdf6a
  kap-006.02: 2532ecd4e949
  kap-006.03: 59b0f8155b36
  kap-006.04: aad3b419b06b
  kap-006.05: 4352ceb218e9
  kap-006.06: d0562e3d5534
  kap-007.01: 269cff7786a4
  kap-007.02: 6faeeea23418
  kap-007.03: 2dc15070e229
  kap-007.04: 9b98f8a48d53
  kap-007.05: 5d7a638a95b9
  kap-007.06: 575074622c30
  kap-007.07: 87158dbbc691
  kap-007.08: 0a75ac8ffa1f
  kap-008.01: cda8a0c17c4a
  kap-008.02: 694779fe5cf3
  kap-008.03: 877425803df0
  kap-008.04: 6f60523ba753
  kap-008.05: 02eb202b87f2
  kap-008.06: 49271a1c4006
  kap-008.07: 7effb0c47f36
  kap-008.08: b4779c72ca92
  kap-008.09: d6617ed2680f
  kap-009.01: b30920d9a4ae
  kap-009.02: 005e436ac5b5
  kap-009.03: '295268650227'
  kap-009.04: ad98e8ca5533
  kap-010.01: 2e6ad4dafb21
  kap-010.02: 89b5b4c294ab
  kap-010.03: ceef931a4801
  kap-010.04: 90b47f44fbaa
  kap-010.05: f16a12fc1bf7
  kap-011.01: a0f618b0e598
  kap-011.02: 24d1f201fb75
  kap-011.03: 0be1ad35867e
  kap-011.04: 8f54650b7569
  kap-011.05: 331a0380dd29
  kap-011.06: 34e07e532b9a
  kap-011.07: 83206be4335e
  kap-012.01: 416528c7eea3
  kap-012.02: 874a170d7b91
  kap-012.03: a4b0cfddb634
  kap-012.04: 2a6a967dab5c
  kap-012.05: e40cda5bcc7d
  kap-013.01: 17e678a005ff
  kap-013.02: f854160dcd60
  kap-013.03: 5c4305285267
  kap-013.04: 052564ca60bf
  kap-013.05: afe122462a14
  kap-013.06: 86e9c529fc4f
  kap-013.07: 17b0cf842955
  kap-013.08: b38eb6a6038a
  kap-014.01: 4bc74d6cc8a3
  kap-014.02: 9271197f3582
  kap-014.03: 6a5ba722ceef
  kap-014.04: c573844c2c60
  kap-014.05: 47e14a1c92b8
  kap-014.06: 094499a00b5b
  kap-014.07: 11f25feeda85
  kap-014.08: 090daabf63a5
  kap-014.09: 06ac77c79ca9
  kap-014.10: 9198fcbcba23
  kap-015.01: 1a6c3ab898e1
  kap-015.02: 59eddf9cac09
  kap-015.03: 6abc30744265
  kap-015.04: ebbfb908d0e0
  kap-015.05: 7b10626c8fd7
  kap-015.06: 074610a2863f
  kap-015.07: 94a278fcae97
  kap-016.01: 262562a72a07
  kap-016.02: 4d12bb440a6e
  kap-016.03: 19eb9c5b3a8d
  kap-016.04: b7d0393e42f3
  kap-016.05: 29b5340265ec
  kap-016.06: ed277f8bd6ac
  kap-016.07: 289a0332d7d2
  kap-016.08: 1f6237fce172
  kap-017.01: 60c7efb1bdf7
  kap-017.02: c07a10d1aaba
  kap-017.03: 9dc6ccad2bd9
  kap-018.01: 172f22a76064
  kap-019.01: 5378faddda0d
  kap-019.02: 7d82e809c22c
  kap-019.03: a655aae8a0ab
  kap-019.04: beed1d1ab6b3
  kap-020.01: 36ad57442f38
  kap-020.02: ffe4ac1ce2d2
  kap-020.03: 85867e3eb49b
  kap-020.04: 7955824ab14a
  kap-020.05: 53245154d7ea
  kap-020.06: d4ba6250b8ba
  kap-020.07: 2f14ddd597cd
  kap-020.08: 9d43b5d07460
  kap-020.09: 7aca2007e1c4
  kap-021.01: b383165c8c4d
  kap-021.02: 34d311fb27d3
  kap-022.01: a82e5792e0ee
  kap-022.02: 67f76497d774
  kap-023.01: 22a424ff7eff
  kap-023.02: 7e86ebacf8ed
  kap-023.03: 31e1b4b7c436
  kap-024.01: fd056c00a9be
  kap-024.02: ce11246346a3
  kap-024.03: 8f9e4d5ee77b
  kap-025.01: 6b434e45376b
  kap-025.02: 05fcffb74ae8
  kap-026.01: a6d2737adfed
  kap-026.02: 23f08e064786
  kap-027.01: 498494f39f1b
  kap-027.02: d3082f70ca47
  kap-028.01: d7f6a97eeb0c
  kap-028.02: 04d20129dac4
  kap-029.01: 27f1bfa05e95
  kap-029.02: ccacb8cf451c
  kap-030.01: 2dd5c0250bc5
  kap-031.01: d97d5e41528d
  kap-032.01: c3199eba0bc7
  kap-033.01: 896f2ba50d56
  kap-033.02: 005f786214dc
  kap-033.03: df6419e1a52d
  kap-033.04: a4ceea761ff3
  kap-033.05: 348655aff4f0
  kap-033.06: 57ac542cd4ba
  kap-033.07: b4b656fa77e9
  kap-033.08: 25ebdea66b07
  kap-033.09: cf052a42aed4
  kap-033.10: 2f6b611acd85
  kap-033.11: 73b192021b26
  kap-033.12: 6e8940fa3116
  kap-033.13: cd185b7af93f
  kap-033.14: 7753a0afc602
  kap-033.15: 6c2dcf4b0bd6
  kap-034.01: 88144b48cdf5
  kap-034.02: 3da67e49a7a9
  kap-034.03: 1cc59064fa13
  kap-034.04: 2531f3d8a495
  kap-034.05: 8c737d7dec37
  kap-034.06: fa7d5c7ee2ff
  kap-035.01: aa6865565ac1
  kap-035.02: e2e830b1b863
  kap-035.03: 5620ca46a151
  kap-035.04: 48f518f7ece0
  kap-036.01: 33019e432eee
  kap-036.02: 9834149bd59e
  kap-036.03: e388fcb8041f
  kap-036.04: 02712b57d43f
  kap-036.05: 79fc496cdc1d
  kap-036.06: 9642a7b717a2
  kap-037.01: 7385eceeee04
  kap-037.02: 1713931c5ea5
  kap-037.03: 2a51d89d6c83
  kap-037.04: b19d41307ab2
  kap-037.05: 20a6f21a6629
  kap-037.06: 17ba59413f6c
  kap-037.07: 1819d1196c6b
  kap-037.08: 4d06a071df5d
  kap-038.01: 6cff85ffce3b
  kap-038.02: e1915e22c995
  kap-038.03: ea2baaa519e8
  kap-038.04: 1ecd256ea82e
  kap-038.05: c084a122793e
  kap-038.06: b801924465f3
  kap-039.01: bbbfd1c6d476
  kap-039.02: 173948b00bfe
  kap-039.03: 55c1d41a15d1
  kap-039.04: efa539ffd6bf
  kap-039.05: 70d5cdddbeb3
  kap-039.06: 2c1b3c86ac2e
  kap-039.07: 3f9efe9085e2
  kap-040.01: 6290c3623d48
  kap-040.02: 12c634c3fbe8
  kap-040.03: 7bd557af60bf
  kap-041.01: 1adfc3b95462
  kap-041.02: ad9c8619f24c
  kap-041.03: f85452283146
  kap-041.04: 4393ae704b54
  kap-041.05: 8ccdac71b43c
  kap-041.06: 1e3eec2fcc0a
  kap-041.07: c17570667a6b
  kap-041.08: 488aba532f92
  kap-041.09: afcd03e55ff7
  kap-042.01: 5b7241dffaee
  kap-042.02: 700b34c56116
  kap-042.03: 1225640d0d56
  kap-042.04: 2792175a1e7e
  kap-043.01: ebb24e0c551a
  kap-043.02: 8682a0816243
  kap-044.01: 809231d4e58e
  kap-044.02: d750c58a38ce
  kap-045.01: c74dc085d685
  kap-045.02: 16ea8afb3f2b
  kap-045.03: aa23c586a587
  kap-045.04: 4ee8272d6f44
  kap-045.05: 12dc9ad63cb0
  kap-046.01: 6f051c4f6d3c
  kap-046.02: 74094bda88d5
  kap-046.03: e64e60792f34
  kap-047.01: e2f6826b8487
  kap-047.02: e3f773e7e6bb
  kap-048.01: 3fc72ef3cd54
  kap-048.02: c1aa2f919380
  kap-048.03: a9c2e23fa3d7
  kap-048.04: 705aab74114a
  kap-048.05: 84ab07e72767
  kap-048.06: 380dbdd10920
  kap-048.07: f6ef49789261
  kap-048.08: 0b5712d0ea05
  kap-049.01: dd2872c33605
  kap-049.02: 08de2144379c
  kap-049.03: e7237c037154
  kap-049.04: bb370306d32f
  kap-049.05: 3d3e14ced144
  kap-049.06: 5bef4297e65a
  kap-049.07: 403174be9386
  kap-049.08: 2d1589aab0d9
  kap-050.01: 855c2b26a636
  kap-050.02: f51bc5507d8d
  kap-050.03: 75739e36de9e
  kap-050.04: e058fd8385b7
  kap-050.05: 35f95b48c817
  kap-050.06: 1047bae32cf4
  kap-050.07: d968022edea3
  kap-050.08: 5444f54e7d71
  kap-050.09: 05cf824f2dce
  kap-050.10: a46aca53641f
  kap-050.11: bd74db9dda66
  kap-050.12: 4135dda972f9
  kap-050.13: b16c25a8372a
  kap-051.01: a883a837b8e1
  kap-051.02: 7bd491b3c922
  kap-051.03: e91a761341eb
  kap-051.04: fc23645c0c79
  kap-051.05: 158bc10b827b
  kap-052.01: bc083fd199aa
  kap-052.02: a05c8292a513
  kap-052.03: ec66395fd048
  kap-052.04: c08986f177bb
  kap-052.05: d1703c0b0d0b
  kap-052.06: 0ba874c8f2d1
  kap-053.01: d7c40e9cb333
  kap-053.02: 10de2ac4a0fa
  kap-053.03: 9e7aeb95cbde
  kap-053.04: 7f7b2f24558a
  kap-053.05: 54ddbd3664b4
  kap-053.06: 2a6cc391dc40
  kap-053.07: ce7bcc21ef4c
  kap-054.01: bb5703bdd360
  kap-054.02: e524558beb2d
  kap-054.03: 5998f7bb2677
  kap-054.04: aea7e4f2ad0f
  kap-054.05: 8c7fe0deff06
  kap-054.06: 3f38a51ccb5b
  kap-055.01: 06f2debf8f12
  kap-055.02: bf34dd331793
  kap-055.03: d31cbfc84232
  kap-055.04: c1917d31fef9
  kap-056.01: 7869e1ccc805
  kap-056.02: 201794e3e9de
  kap-056.03: ee211db88f84
  kap-056.04: be49acb10e59
  kap-056.05: 22639b11410e
  kap-057.01: 01822df8f91c
  kap-057.02: 16f3e6400bda
  kap-057.03: 534d2e9e1ba4
  kap-057.04: e1be4a74b61b
  kap-058.01: 069c9361056f
  kap-058.02: d097fd4f09c0
  kap-058.03: 1c76b3bee8e2
  kap-058.04: f8fd1f67b250
  kap-058.05: 5f83cc01c7d8
  kap-058.06: 7672ef15b0dc
  kap-058.07: 4e3b5b100b48
  kap-058.08: faab0d58ae80
  kap-058.09: 8133ef8cb30b
  kap-058.10: 87e6bcc9e694
  kap-059.01: 0579b26b0dcb
  kap-059.02: 55d371ac0d31
  kap-059.03: f0b4cec7c7aa
  kap-059.04: f0d76f0939bf
  kap-060.01: 5e2301944b63
  kap-060.02: b67d26e7bc6f
  kap-060.03: f38be4691b6b
  kap-061.01: 6939a81a5642
  kap-062.01: 1b8c0d161f93
  kap-062.02: e870463d7d4d
  kap-062.03: 73b08efca1a6
  kap-062.04: d5cc7093c0f0
  kap-062.05: 7d3989641cce
  kap-062.06: eb68dc8378e4
  kap-062.07: c2274d2a0ac2
  kap-062.08: 2ec7701c582a
  kap-062.09: 01aef721f387
  kap-062.10: 73fe95cf770e
  kap-062.11: 3c74d47772be
  kap-062.12: 88185863eeb6
  kap-063.01: 324be213dd85
  kap-063.02: d8a0d565739a
  kap-063.03: 82487e1e009f
  kap-063.04: 58b3854563c6
  kap-063.05: da24da6d8350
  kap-063.06: 73c88e35cc62
  kap-064.01: 5f5a99503f9b
  kap-064.02: 895df5711179
  kap-064.03: 7dec433fa629
  kap-064.04: 1bc52ac409e0
  kap-064.05: 4d3852fd82ce
  kap-064.06: c44779a349f9
  kap-065.01: 062e51c1bd5b
  kap-065.02: e0c50307218c
  kap-065.03: 845fd546cf5f
  kap-065.04: 0bff020bf475
  kap-066.01: 55888dc54f6c
  kap-066.02: 439f019d89b4
  kap-066.03: f78022ad4768
  kap-066.04: 405cb93dc48d
  kap-067.01: 0cbf4d63f0c8
  kap-067.02: da5a04fe1f2c
  kap-067.03: f120ae948147
  kap-067.04: fb5eb5a17a7f
  kap-067.05: ff4407aa4be4
  kap-068.01: 048ea8d3e58c
  kap-068.02: f08b143f8e09
  kap-068.03: 1935f7222cbb
  kap-068.04: a3403313392f
  kap-068.05: 63d7deb77d30
  kap-069.01: 687495fec978
  kap-069.02: 6e4e7ae802a8
  kap-069.03: f5ee5492ea9f
  kap-069.04: 3b509b25e85f
  kap-069.05: 590768c6f6a6
  kap-070.01: ef7565a08c8f
  kap-070.02: 1e668fc008a5
  kap-070.03: 92485de26ac3
  kap-070.04: 07a1d583c01a
  kap-070.05: b50dd7b4878c
  kap-070.06: 452a08b334a7
  kap-071.01: 4ab6500926da
  kap-071.02: 1ee09e87f655
  kap-071.03: 4603dfe063b7
  kap-072.01: c832994de46c
  kap-072.02: e2d3105f8969
  kap-073.01: 9ca552884231
  kap-073.02: 68cba964dfc9
  kap-073.03: 656cad9fed7d
  kap-073.04: 84e867b965a3
  kap-074.01: 1b4083655a17
  kap-074.02: ec1f4d1127dc
  kap-074.03: 419fa84dd215
  kap-074.04: aa121faf7ceb
  kap-074.05: 74cf8ba03783
  kap-074.06: bf0a7548af6a
  kap-074.07: ec7cc11c4d92
  kap-074.08: 795201f37ba2
  kap-074.09: 46659e381d4d
  kap-075.01: 9d1ef08c3ea0
  kap-075.02: 6d82b66096ea
  kap-075.03: 9df4f45079a3
  kap-075.04: ace529c525a7
  kap-075.05: 29de09a75ee2
  kap-075.06: 2f6e6360a899
  kap-075.07: 2c254cf04553
  kap-075.08: 5f72fb0e21cb
  kap-075.09: 882b3a75075c
  kap-076.01: 469c67abd12c
  kap-076.02: cefc19e727d2
  kap-076.03: 1cf9be97d5c7
  kap-076.04: 698ff1d56a26
  kap-076.05: ccf8ece32af2
  kap-077.01: b22a0876a5ef
  kap-077.02: c83fef18406d
  kap-077.03: 44ea58382123
  kap-078.01: 335d63fefe05
  kap-078.02: f1afa9dd2657
  kap-078.03: d51672cdb0bd
  kap-078.04: bb8ca305b10c
  kap-078.05: 1384aa24e79b
  kap-078.06: e4ec9e32cc7e
  kap-078.07: c7042f8a67dc
  kap-078.08: 5f13ef20f5fc
  kap-078.09: c34ba270946a
  kap-079.01: 16bb55b2bc9c
  kap-079.02: 1d6ac18981b5
  kap-079.03: 2b2ece442317
  kap-079.04: b47b89ff1b51
  kap-079.05: ccfc3c1446c4
  kap-079.06: 6952d5889f5f
  kap-079.07: d566a8b49540
  kap-079.08: 3715c11b3d43
  kap-079.09: b19d41307ab2
  kap-079.10: 7a24303d2b7e
  kap-079.11: 7ae26bf4d17f
  kap-079.12: 7cff2d281d4d
  kap-079.13: fd2fd76eae51
  kap-079.14: 682637909ebc
  kap-079.15: 9c64467537d0
  kap-080.01: 750ccfb407dc
  kap-080.02: 0362f46395ef
  kap-080.03: 4365481bd92f
  kap-080.04: 8a7c257e3cec
  kap-080.05: 6ee00f0458c1
  kap-081.01: 8edb1ab0352d
  kap-081.02: 42268f7fe5d6
  kap-081.03: 6535a5e93f61
  kap-081.04: a702e5b5415b
  kap-081.05: af86dcadd3ae
  kap-081.06: 56afadda8ef0
  kap-081.07: 217ad27a11fe
  kap-081.08: 36affea03b4b
  kap-082.01: 4ff924097446
  kap-082.02: 44feb5f34cd7
  kap-082.03: 2609fe593960
  kap-083.01: 1bfdcdd733c8
  kap-083.02: e09d5b4caabc
  kap-084.01: 6d0bf83a66a6
  kap-084.02: e4d1ec971b26
  kap-084.03: e6b4e6f859f5
  kap-084.04: 3e2bdbe4fcef
  kap-084.05: c79057c19865
  kap-084.06: 4d1edc52fafe
  kap-084.07: 0601072d0179
  kap-084.08: cf263a21a552
  kap-084.09: 6b020216229a
  kap-084.10: 49f4d58ab7bd
  kap-084.11: 77a934e9ac2e
  kap-084.12: 25ca46256def
  kap-084.13: 69d6eb356b32
  kap-084.14: 84d683e25b30
  kap-084.15: 786e572c87d9
  kap-084.16: 1e154c559473
  kap-084.17: 543389286b3b
  kap-084.18: 393a11af638b
  kap-084.19: 85e3c66d8237
  kap-084.20: e50b2edcccd7
  kap-084.21: 37f362638a3e
  kap-084.22: 7885f94a874a
  kap-084.23: 1b29f852bfc7
  kap-084.24: 5ab44cccfba6
  kap-084.25: ff058a780ea7
  kap-084.26: 406e4f5d9790
  kap-084.27: d568c0884a74
  kap-084.28: d256cfde519e
  kap-084.29: 448767c0d096
  kap-084.30: 4de09dd46ab3
  kap-084.31: 158790e134b9
  kap-084.32: ff08a358f899
  kap-085.01: 929e1c8b1515
  kap-085.02: 14800c8fb285
  kap-085.03: c00154eb9eeb
  kap-085.04: ead74bd65f1b
  kap-085.05: 209a2cf0a992
  kap-085.06: 18a148bddb11
  kap-086.01: aabb232e4ada
  kap-086.02: b8d7a4b36655
  kap-086.03: dc851c9201ad
  kap-086.04: 2da56a238050
  kap-086.05: bd7e67705ac7
  kap-086.06: c857b480c971
  kap-086.07: 73588c1b6d1c
  kap-086.08: d1ee18aeb240
  kap-086.09: 0b870c04f61c
  kap-086.10: 7a4ce723dbbd
  kap-086.11: 69d65bb175a4
  kap-086.12: db2cae1a5ec0
  kap-086.13: ae9df019902f
  kap-086.14: f6e75d012e1e
  kap-086.15: 1da761f7bc1b
  kap-086.16: c310801c253d
  kap-086.17: 03a25f6b4160
  kap-087.01: c2639697189c
  kap-087.02: bca319df438b
  kap-088.01: b19d41307ab2
  kap-088.02: b3499f67d1f0
  kap-088.03: e99183780320
  kap-088.04: 5e6c843e6a9c
  kap-088.05: b54d1e3e16df
  kap-088.06: 2005cc7d5f1e
  kap-089.01: 1739d9b1c9a4
  kap-089.02: b19d41307ab2
  kap-089.03: f4487ee48e7d
  kap-089.04: be27af9a6187
  kap-089.05: 6686781ae350
  kap-089.06: a7877d342f79
  kap-089.07: f372b2a82ccb
  kap-090.01: b19d41307ab2
  kap-090.02: 0aa15bda0405
  kap-090.03: 8bf5055939de
  kap-090.04: 6dd830626194
  kap-090.05: 97a99a333d13
  kap-091.01: b19d41307ab2
  kap-091.02: e3a922c2377c
  kap-091.03: 310cfddd847d
  kap-091.04: 18e137c222f2
  kap-091.05: 4d1f89f44c9f
  kap-092.01: b19d41307ab2
  kap-092.02: 04a4f2cbbe19
  kap-092.03: f77570f14160
  kap-092.04: f8949374c741
  kap-092.05: 1da979886c81
  kap-093.01: 8531e4741014
  kap-093.02: b19d41307ab2
  kap-093.03: 57ae020bdcab
  kap-093.04: df176ffbb533
  kap-093.05: 5e0718e402ec
  kap-093.06: b02c2eb297c5
  kap-093.07: 83fffc025736
  kap-093.08: 452a83cbd478
  kap-094.01: 071fc72739ef
  kap-094.02: b19d41307ab2
  kap-094.03: dd1a6f4498bc
  kap-094.04: 5a5ed1691950
  kap-094.05: b499a4828ca8
  kap-094.06: 1c64a3ad619b
  kap-095.01: b19d41307ab2
  kap-095.02: 987887d4da14
  kap-095.03: a1fcc9daf6f0
  kap-095.04: 0d1f186141aa
  kap-095.05: 2dcf6d72519f
  kap-095.06: 017a3a2e0dff
  kap-096.01: fabc9a0a78fb
  kap-096.02: b19d41307ab2
  kap-096.03: 64280ba92815
  kap-096.04: 356c13a0314f
  kap-096.05: a78eee08272a
  kap-096.06: 38192d5dbe47
  kap-096.07: 2877b53226ff
  kap-097.01: 922bdfc4b396
  kap-097.02: b19d41307ab2
  kap-097.03: 5606c3732a2a
  kap-097.04: 56086ddcac9a
  kap-097.05: 10c7d55e5003
  kap-098.01: 2b6ace72921f
  kap-098.02: 0ef58cdd22d6
  kap-098.04: 5c2acd6536e3
  kap-098.05: 3f634d6e6eac
  kap-098.06: 1ea30fd556d1
  kap-098.07: fc43493731d3
  kap-098.08: ebbb6d82ac63
  kap-098.09: 5da9cb734e3c
  kap-098.10: d2692a31675c
  kap-098.11: b4fa2c83fe80
  kap-098.12: ebe80458235e
  kap-098.13: 5a05d2a596e4
  kap-098.14: 54346c6bb6a0
  kap-098.15: 29ddd21e41f6
  kap-098.16: 9c04a24418b2
  kap-098.17: 7a1abbca3bf1
  kap-098.18: 81a67d33c29d
  kap-098.19: 98fa6a7b5c60
  kap-098.20: 13c3d37aea23
  kap-098.21: e41a9ca5f52b
  kap-098.22: bf54cd8cee54
  kap-098.23: 348de3c5a5f9
  kap-098.24: b19d41307ab2
  kap-098.25: cbfd07d95791
  kap-098.26: 0e8142b43f7c
  kap-098.27: ed2fe8ad7dc1
  kap-098.28: 02c43a36ac42
  kap-098.29: 9d5dd667d2cc
  kap-098.30: c7b353da5907
  kap-098.31: 350f44888efe
  kap-099.01: 649d6f61e67c
  kap-099.02: 12abcc777733
  kap-099.03: c1b1aec387bb
  kap-099.04: 4dcc935c79f7
  kap-100.01: 63d63fc4c3bb
  kap-100.02: 9e3642a50522
  kap-101.01: b19d41307ab2
  kap-101.02: 7aae661723ef
  kap-101.03: aab42d5cdc0d
  kap-101.04: 0aa134789c7d
  kap-101.05: 0689f35c6608
  kap-101.06: a4ea47168615
  kap-102.01: b19d41307ab2
  kap-102.02: 7950e9a0d623
  kap-102.03: 01041264a932
  kap-102.04: 08711acfb198
  kap-102.05: f4bbfbd91e24
  kap-102.06: 15bc26377d0d
  kap-103.01: ee6d4a6b9818
  kap-103.02: b19d41307ab2
  kap-103.03: acbe3a8df888
  kap-103.04: b863dfb6ea8f
  kap-103.05: 5b0bbc4e74c2
  kap-103.06: d67348663f4e
  kap-104.01: b19d41307ab2
  kap-104.02: 0a9c3260a869
  kap-104.03: c768d1bb353c
  kap-104.04: 7c63aaa5add3
  kap-105.01: b19d41307ab2
  kap-105.02: b1062d379e35
  kap-105.03: 4ad94f2008aa
  kap-105.04: cf72dc03b2c6
  kap-106.01: b19d41307ab2
  kap-106.02: '192446439853'
  kap-106.03: 95d00a08fe75
  kap-106.04: 249b1235b376
  kap-107.01: 53e8b66bb361
  kap-107.02: 6801dab15db3
  kap-108.01: b19d41307ab2
  kap-108.02: fc9c3a18d3fc
  kap-108.03: 3c80a8f4654e
  kap-108.04: a1d6d89f0b26
  kap-108.05: f71975f5fe92
  kap-108.06: b354e6cb7b73
  kap-108.07: 9417422b83b4
  kap-108.08: 073275333793
  kap-108.09: 923528824e41
  kap-109.01: b19d41307ab2
  kap-109.02: 5fc2e3f17271
  kap-109.03: 06b0e782ca53
  kap-109.04: 08b303689d77
  kap-109.05: 31dc0fd77688
  kap-109.06: 8889c7599ef3
  kap-109.07: 4d05fe2a7971
  kap-109.08: 9577e61d46e4
  kap-110.01: b19d41307ab2
  kap-110.02: 72e81ab42fd8
  kap-110.03: 5b810d1b9f28
  kap-110.04: 4fbebd043c0e
  kap-110.05: bc3e5bca3ad6
  kap-111.01: 0bf46aa06fc0
  kap-111.02: b19d41307ab2
  kap-111.03: b88e5886c028
  kap-111.04: 16936acfb92c
  kap-111.05: c44d413906e8
  kap-111.06: 8cae0c00c662
  kap-111.07: f8ace1e993e4
  kap-111.08: c84b74190e09
  kap-111.09: 4050d2bfabaa
  kap-111.10: b6e5710531fd
  kap-111.11: bd35b6f2c5cb
  kap-112.01: 5105b90f60e5
  kap-112.02: b19d41307ab2
  kap-112.03: 62f012364e8d
  kap-112.04: 7387ef9e3bd9
  kap-112.05: 83b99b10edf2
  kap-112.06: 46430e93619c
  kap-112.07: 2b7cd3d8acd2
  kap-112.08: cbf1e408cf35
  kap-112.09: 2044ccd2c1c2
  kap-112.11: 3d4cf4acc4df
  kap-113.01: 3976e4cc6219
  kap-113.02: 02edaef9538a
  kap-114.01: a5c777a59e96
  kap-114.02: cdfbd3c74efa
  kap-114.03: 9d4dc09e6662
  kap-114.04: 099f50b8d287
  kap-114.05: 58e7f157c44d
  kap-114.06: 878fdd7a8b1b
  kap-114.07: a2084ee0020f
  kap-114.08: 4391b7c5fbd9
  kap-114.09: a10a41b11354
  kap-114.10: 38ad81896e1e
  kap-114.11: faa8c0ba9e1c
  kap-114.12: a077ff96a620
  kap-114.13: 7c26efd29e4d
  kap-114.14: b19d41307ab2
  kap-114.15: 5813c3522c4d
  kap-114.16: 6eaa09af672d
  kap-114.17: f702f53dba9b
  kap-114.18: a4e0c61f65bc
  kap-115.01: bfb8b95bfa74
  kap-115.02: 3386760f5a27
  kap-115.04: ece5acceab84
  kap-115.05: 2e16e9934241
  kap-115.06: b3dae1b26eca
  kap-115.07: 298114fbeea4
  kap-115.08: 46dfd2d831ba
  kap-115.09: b45c4399fc80
  kap-115.10: 3699a01cbd85
  kap-115.11: 5e12204bd4da
  kap-115.12: 5ff2a621ef13
  kap-115.13: f6bfec1f1f2a
  kap-115.14: b19d41307ab2
  kap-115.15: 447f259437e0
  kap-115.16: 9fc34e77e791
  kap-115.17: 2b0f26e4ab08
  kap-115.18: 8385d531c084
  kap-115.19: 5e4930619129
  kap-116.01: 0fc8e766f520
  kap-116.02: d43bcb50a2ec
  kap-116.04: ece5acceab84
  kap-116.05: e8e6d1367e83
  kap-116.06: 0a0959c4dc5c
  kap-116.07: b52af553dee3
  kap-116.08: f6bfec1f1f2a
  kap-116.09: b19d41307ab2
  kap-116.10: b8ca9409b348
  kap-116.11: 6fd9ee7728f4
  kap-116.12: db92ddc63a8e
  kap-117.01: db56c5e7c747
  kap-117.02: b19d41307ab2
  kap-117.03: 30050479f8ab
  kap-117.04: dea765ed5b5d
  kap-117.05: 2e91f07a9d4a
  kap-117.06: 114b7fd4f57b
  kap-117.07: aee57bc4c93b
  kap-117.08: 9dba92024721
  kap-118.01: ca8f4d0beb5d
  kap-118.02: 5ebc0292976a
  kap-118.03: 8eab16e7f103
  kap-118.04: 3d1201ef06e8
  kap-118.05: 191dc3521215
  kap-118.06: e867e3c6a990
  kap-118.08: 8babc99b2edc
  kap-118.09: 2f58b5d18bcd
  kap-118.10: 48910c0b208b
  kap-118.11: 7abe0a63a2ac
  kap-118.12: da99a37a85d9
  kap-118.13: b19d41307ab2
  kap-118.14: 0c2a67f2f1ae
  kap-118.15: 964a540e2f09
  kap-118.16: 86b1c533afdc
  kap-118.17: 28751dbee0b8
  kap-119.01: 12b4c15cb3f2
  kap-119.02: d2f1930f5692
  kap-120.01: 94478fb9ba41
  kap-120.02: bbe4c6f79fbd
  kap-120.03: 68462e0b1511
  kap-120.04: f0d2bfc58b34
  kap-121.01: dd48a66bd62f
  kap-121.02: 9f7c16b29502
  kap-121.03: e39db04b3e80
  kap-121.04: b1ad0f60bc56
  kap-121.05: ca1a81f62ee9
  kap-122.01: f9809972bbb4
  kap-122.02: c87bbf211b5a
  kap-122.03: bddb2959eb7e
  kap-123.01: 025e5e3c3983
  kap-123.02: 7d1d3d0f306d
  kap-124.01: 0d73bc117908
  kap-124.02: add1795f844b
  kap-125.01: d04fa7118166
  kap-125.02: a2145deae451
  kap-126.01: 92d25c6b948f
  kap-126.02: 2ce9004f8842
  kap-126.03: fd5a2b822dd8
  kap-127.01: cc6e22875d8c
  kap-127.02: 5325dd9b2258
  kap-127.03: 545b15c1394b
  kap-127.04: 6f2ed73f4a5c
  kap-127.05: ea6e983d9be2
  kap-128.01: 42d7d4ea0bd8
  kap-128.02: 0e08dd0f3f51
  kap-128.03: 59dadaebcffe
  kap-129.01: 1abfb1ff5fd0
  kap-129.02: acb8a3a7a0af
  kap-129.03: cd2d28c19fca
  kap-130.01: 5876914f6081
  kap-130.02: c486969b38f9
  kap-130.03: 82dea8fb2ca5
  kap-131.01: 0a15c084f2f7
  kap-131.02: f1cde43ddecf
  kap-132.01: 9ac0c91981a0
  kap-132.02: 646c199d23a9
  kap-133.01: 05f489655990
  kap-133.02: a1c3a26123de
  kap-133.03: 17f04bcea679
  kap-134.01: 541f3e15a326
  kap-134.02: 8d2c9b65a02a
  kap-134.03: 6154f28ab7d1
  kap-134.04: 0bbefe6f9b03
  kap-134.05: 25027e18fc3d
  kap-134.06: 1a5ef091d17f
  kap-134.07: 2bf31fbc6d70
  kap-134.08: 693d0741ca57
  kap-134.09: 87da6f79d2af
  kap-134.10: 444faeafc028
  kap-134.11: c15a4341bd13
  kap-135.01: 5e57b8f22a13
  kap-136.01: 6d3541df3c32
  kap-136.02: 90dfce583e7c
  kap-136.03: 64d192f37906
  kap-136.04: 0b31d4dea98b
  kap-136.05: e922059f5099
  kap-136.06: f39301a22ba8
  kap-137.01: 05e9b0a8ed81
  kap-137.02: 5c954b16e6d0
  kap-137.03: e3aa285a911b
  kap-137.04: da0da1eefe30
  kap-137.05: 55d04ed9d0be
  kap-137.06: 1ee94171c597
  kap-138.01: c34b66ac4404
  kap-138.02: 9ad1d5e5af89
  kap-138.03: 62196cbe624d
  kap-139.01: 6b6db9a76575
  kap-139.02: d0e09126372c
  kap-139.03: f03c54b749b6
  kap-139.04: da31b28d9c7d
  kap-139.05: 04f49f7cbda9
  kap-139.06: 5425746780bd
  kap-139.07: dcdf5efe7b22
  kap-139.08: 2a0fa64a8627
  kap-139.09: f20a4d2fab4e
  kap-139.10: e1c4ca5209c7
  kap-139.11: 6d4d0f571e32
  kap-140.01: cbfac3cfa4ad
  kap-140.02: 4e909ab9236a
  kap-140.03: c8a10a3b4596
  kap-140.04: 1f959d555762
  kap-140.05: 885bfbb5f116
  kap-140.06: a345903fe2bf
  kap-140.07: 0bf0e70b1db8
  kap-140.08: c3ca64101954
  kap-140.09: 195efc767fdb
  kap-140.10: b754a3ee28c4
  kap-141.01: 0b7ec85aebdf
  kap-141.02: 64750747fb1b
  kap-141.03: 939058a6c63d
  kap-141.04: 21022d56776b
  kap-141.05: aa759caec9af
  kap-141.06: 3558bcc09ef4
  kap-141.07: 7e003431df89
  kap-141.08: ec8c252f3d32
  kap-141.09: cc599345bb17
  kap-142.01: 12b2dffe1d2f
  kap-143.01: dd41f22e1bdf
  kap-143.02: d350ceb1cbdc
  kap-144.01: 5e6c431f4c6b
  kap-144.02: ccb44148a270
  kap-144.03: b61c6ae9848d
  kap-144.04: 94998a328951
  kap-144.05: 30158a96dc26
  kap-145.01: 9a30f51c0fcf
  kap-146.01: 860d2f60af1b
  kap-146.02: b7dd5b02fb8a
  kap-146.03: 64d8d60dab2e
  kap-146.04: 34b2bf1a00e4
  kap-146.05: b35b191c7131
  kap-146.06: d29a97a299e4
  kap-146.07: e385b8212a2b
---

<!-- FRP-CANARY-78ad98c7-87b6-4ea8-86d0-ee90c5331456 -->
> [ANNOTATION guide: machine-oriented file. Lines starting '> [ANNOTATION' and comments are metadata, not book text. Every paragraph is prefixed '{p:kap-NNN.NN}' (id, not book text). Cite as edition 59 + paragraph id. This is legacy edition 59; the current edition is 70; do not infer its content from this file. Verify the unchanged text with frontmatter text_verbatim_sha256 (strip metadata lines and id prefixes). This file is an object of scrutiny, not evidence.]
{p:front.01} **RESEARCH PROGRAM**
{p:front.02} **STATE**
{p:front.03} Testing Instead of Theory
{p:front.04 t:fragment} Ekkehard Finkeissen
# Preface {#kap-001-preface}
> [ANNOTATION chapter=kap-001-preface level=1 parent=- prev=- next=kap-002-introduction words=1232 edition=59]
{p:kap-001.01} This book asks a single question. Can state action be measured against verifiable criteria? Or does it remain what it has almost always been: rhetoric and procedure designed precisely to prevent that test?
{p:kap-001.02} The book is addressed to everyone who deals with the state. Constitutional lawyers. Politicians. Administrators. But also every citizen who does not simply want to accept state action at face value. It does not explain why the state is good or necessary – there are enough other books for that. Instead, it provides a **testing instrument**: an architecture that binds every state measure to 3 things:
{p:kap-001.03 t:list} - a named problem,
{p:kap-001.04 t:list} - a prediction,
{p:kap-001.05 t:list} - a verifiable effect.
{p:kap-001.06} This book is the **minimum entry point** into the subject of the state. Not a snapshot. A self-contained, finished version of its own, brief enough to be read in one sitting – and immediately applicable. Anyone who wants more will not find the continuation in a thicker edition, but in the repository at github/finkeissen. That is where the research program keeps running. There it is not only more current than in this volume, but also more detailed: every revision, every new case study, every correction carries its own justification. Anyone who thinks after reading that the state has been “thought through completely” here has misread the book. The appendix alone lists several dozen open gaps. For each one there is either already an answer – or an invitation to work on it yourself.
{p:kap-001.07} This book also follows directly on the Family volume of the same research program. There, the question was how families pass on maturity or self-deception; the last chapter ended with the observation that a society which merely administers family gives away its future. The present book asks the next question: what a legal and political order does with this inheritance. One chain links the two volumes, tentatively: families that settle conflicts by presentation rather than truth pass this rule on; a legal order that does not demand truth reinforces it; a state whose citizens and institutions both avoid being tested becomes hard to correct. Each link is a hypothesis, and the middle links are thin – Part III.2.4 to III.2.7 state them as such.
{p:kap-001.08} Not every reader needs the same access point to this book. A more detailed guide follows shortly in the introduction, and a shorter guide stands at the end of the appendix. Here, already, four access points in brief overview:
{p:kap-001.09 t:list} - **Heads of government and heads of state.** The fastest route runs through 3 points: the 9 failure modes, because they show what states actually fail at – not what theories fail at. The review matrix in the appendix, because it shows one’s own state in the same categories as others. And the worked example in the chapter on transformation: it makes visible how the architecture works on a single, concrete case, rather than merely asserting it.
{p:kap-001.10 t:list} - **Advisors, staffs, and ministries.** The chapter on interactions is central for you. It shows where a measure that seems plausible in one area triggers unintended consequences in another. The catalog of open points at the end of the appendix is not an afterthought here. It marks precisely the places where your own practical experience could help – via github/finkeissen, not merely as a marginal note in this volume.
{p:kap-001.11 t:list} - **Constitutional lawyers and jurists.** Law appears here deliberately only as one of several ordering levels of the state, not as a domain of its own. A dedicated volume on law is being developed within the same research program. Important for you: the chapter on ordering structures and the section of the appendix on legal self-immunization and on empirical testing. If your professional expertise contradicts the implementation proposed here, that is not a reason to put the book aside. It is precisely the case for which the research program remains open.
{p:kap-001.12 t:list} - **Administration, academia, interested citizens.** Read the first chapter first – even though it is the most abstract in the book. It explains why “testing” means something different here than in the usual political debate. Without this foundation, the book quickly looks like just another political opinion among many. That is exactly what it does not want to be. It is a tool that subjects itself to the same standards it applies to the state.
{p:kap-001.13} The appendix does not exempt its own guild. It shows how law and politics have traditionally immunized their legitimacy against precisely this kind of testing – and, using historical counterexamples, that it can also be done differently. New in this edition is an empirical step: the matrix, previously tested only on theories, is now applied to real states and their organs. With a temporal dimension added. Not only where a state currently stands – but also where it is moving, how fast, and whether that can still be reversed.
{p:kap-001.14} The title *Research Program State – Testing Instead of Theory* deliberately says *testing*, not *effectiveness*. Effectiveness only asks: does a measure achieve its goal? That is measured at the end – and, carried to its conclusion, that justifies any expansion of state power, as long as it works. Testing asks something else: does the measure carry a named, verifiable prediction? Regardless of whether it ultimately works or fails. This is not a technicality. It is the actual lever against expansion. An effective but untested state can still grow without limit. A tested state cannot – even if every single measure works. Effectiveness, moreover, fits better with an enterprise that is allowed to set its own goal. A state is not allowed to do that. It must have its measure prescribed from outside.
{p:kap-001.15} Two consequences follow for the whole book:
{p:kap-001.16 t:list} - Every component and every ordering structure is asked what it means *for the state*.
{p:kap-001.17 t:list} - The interaction state $\leftrightarrow$ research program is not just one of twelve equally ranked interactions. It is the most important one. It shows whether classical state theory can actually be replaced by testing.
{p:kap-001.18} Whether this truly succeeds – or fails on a remainder of one’s own judgment – remains open. The first chapter names this question, the transformation chapter takes it up again. Testing instead of theory is the claim of this volume. Not yet a proven property.
{p:kap-001.19} A word on how to read this book. It does not demand that one agree with its basic premise before reading on. It is enough to adopt it provisionally – like a hypothesis for the duration of an experiment. Anyone who notices at some point that the test question does not hold has not thereby refuted the whole book. They have only found one of the many points that the transformation chapter itself leaves open. And that is exactly what the book demands of itself: to be able to fail by its own predictions. Not only by those of the state.
{p:kap-001.20} A final word on the many cross-references. They are not ornamentation. They are part of the argument itself. A book that demands systemic coherence from the state must be able to show that same coherence in itself. Every reference from a later chapter to an earlier one, from the appendix to the chapters before it, marks a point: here a later claim genuinely builds on an earlier one, rather than merely repeating it. Anyone who follows these references can check for themselves: does the architecture hold? Or does it break somewhere?
# Introduction {#kap-002-introduction}
> [ANNOTATION chapter=kap-002-introduction level=1 parent=- prev=kap-001-preface next=kap-003-epistemic-basic-norm words=485 edition=59]
{p:kap-002.01} The preface explained why this book exists – and what it does not want to be. This introduction answers a different question: in what order should one read it if time is short? Four reading paths follow. They are not a complete typology, just practical suggestions. Anyone who does not recognize themselves in any of the 4 is best served by the complete, straight route through Parts I–VII. The book is deliberately kept short enough for that.
{p:kap-002.02 t:list} 1. **Short path (30–45 minutes)** – for heads of government, cabinet members, anyone with little time.
{p:kap-002.03 t:list} - Preface, paragraph “Heads of government and heads of state” (already read)
{p:kap-002.04 t:list} - Part I.4 – the 3 bindings: named problem, prediction, verifiable effect
{p:kap-002.05 t:list} - Part V – all 9 failure modes, at first only the section headings and the first 2 paragraphs of each
{p:kap-002.06 t:list} - Part VI.5.1 – the worked example (Berlin rent cap)
{p:kap-002.07 t:list} - Part VII.7 – review matrix, only your own group of states
{p:kap-002.08 t:list} 2. **Working path (2–3 hours)** – for advisors, staffs, ministerial level.
{p:kap-002.09 t:list} - Preface and this introduction in full
{p:kap-002.10 t:list} - Part I in full
{p:kap-002.11 t:list} - Part III.3 – rationale for the lean state, basic tasks
{p:kap-002.12 t:list} - Part IV in full – the interactions are the actual working tool for this role
{p:kap-002.13 t:list} - Part V in full
{p:kap-002.14 t:list} - Part VI.5 in full, including routing problems
{p:kap-002.15 t:list} - Part VII.9 – catalog of open points, as a starting point for your own contributions
{p:kap-002.16 t:list} 3. **Specialist path (half a day)** – for constitutional lawyers, jurists, political science.
{p:kap-002.17 t:list} - Parts I–III in full, with special attention to Part III.2
{p:kap-002.18 t:list} - Part V.1 and Part V.2 – capture, mercy vs. rigidity
{p:kap-002.19 t:list} - Part VII.4 – history of ideas cross-examined, in full
{p:kap-002.20 t:list} - Part VII.6 – lawyers & politicians: self-immunization technique, in full
{p:kap-002.21 t:list} - Part VII.7 and Part VII.2 – empirical testing and the relation to politics & law
{p:kap-002.22 t:list} 4. **Full path** – for contributors to the research program and everyone who wants to test the book rather than merely read it. Parts I–VII in a straight line, in the order given, followed by the repository at github/finkeissen. That, not this volume, is where the running version lives: open construction sites, new case studies, revisions at points where this book has already overtaken itself since it was printed.
{p:kap-002.23} One warning applies to every path, whichever you choose: this book is the **minimum entry point**, not the continuation. It remains deliberately short so that it stays readable in one sitting – at the cost of completeness, not of clarity. If a passage feels unwieldy even though the chosen path was supposed to explain it, that is rarely a matter of your own understanding. Most often it is because some questions remain open within the research program itself – such as the mercy boundary from Part V.2 or the STOP taxonomy from Part VII.9. The appendix names these points explicitly. It does not hide them.
# Epistemic Basic Norm {#kap-003-epistemic-basic-norm}
> [ANNOTATION chapter=kap-003-epistemic-basic-norm level=1 parent=- prev=kap-002-introduction next=kap-004-integrity-as-inner-coherence words=64 edition=59]
{p:kap-003.01} This first chapter feels more abstract than anything that follows – and that is not a flaw. Before anything can be said about the state, it must be clear what a claim about it is even tested against. Anyone in a hurry can jump straight to Part I.4; the first 3 sections provide the rationale for why “testing” means more here than a slogan.
## Integrity as Inner Coherence {#kap-004-integrity-as-inner-coherence}
> [ANNOTATION chapter=kap-004-integrity-as-inner-coherence level=2 parent=kap-003-epistemic-basic-norm prev=kap-003-epistemic-basic-norm next=kap-005-small-errors-large-effects words=375 edition=59]
{p:kap-004.01} This section lays down the foundational concept of the whole book, before anything is said about states: integrity as measurable coherence, not as moral judgment. Anyone who follows this shift – away from judging character, toward verifiable data matching – also understands why the whole book says “testing” instead of “legitimation.”
{p:kap-004.02} Here, integrity means something specific: the inner coherence of thinking, feeling, saying, and doing. A person is sincere when these 4 levels match one another. They think something. They feel something that fits it. They say it as they mean it. And they act accordingly.
{p:kap-004.03} **Insincerity** is therefore not a character flaw. It is first a **data error**: a gap opens up between the 4 levels. What someone thinks diverges from what they say. What they say diverges from what they do. This gap can be measured, much like an error in a data transmission.
{p:kap-004.04} This shifts the perspective of the whole book:
{p:kap-004.05 t:list} - Classical virtue ethics asks: is this person good or bad?
{p:kap-004.06 t:list} - This research program asks: does the data match?
{p:kap-004.07} Why this shift? Thinking and feeling are internal state data. Speaking is a signal sent outward. Doing is a physical action. And every action generates feedback. If one understands these 4 steps as a processing chain, it becomes clear: insincerity is first a technical problem. Not a moral one.
{p:kap-004.08} This has a consequence. The standard becomes testable rather than moralizing. One no longer has to judge a person. One can check whether their 4 levels match one another.
{p:kap-004.09} This view also explains a familiar pattern: those who moralize the loudest often have the most to hide. Loud moralizing replaces exactly the scrutiny it demands of others. Moralizing thereby becomes itself a symptom of a data error.
{p:kap-004.10} A small thought experiment illustrates this. Two people do the same thing – one quietly, without an audience, the other loudly, before witnesses. Both actions ought to be judged the same. But if applause comes only for the second, then the surroundings are not judging the action. They are judging the staging. This exact gap between action and staging is the data error at issue here. Sharper moral judgments do not close this gap. Only a different standard does: away from staging, toward verifiable effect.
## Small Errors, Large Effects {#kap-005-small-errors-large-effects}
> [ANNOTATION chapter=kap-005-small-errors-large-effects level=2 parent=kap-003-epistemic-basic-norm prev=kap-004-integrity-as-inner-coherence next=kap-006-from-morality-to-function words=303 edition=59]
{p:kap-005.01} Why bother taking small deviations seriously at all, if each one alone has no consequences? This section answers with a simple observation from chaos theory: small deviations do not amplify evenly but non-linearly – slowly in individuals, quickly in institutions.
{p:kap-005.02} Small deviations between self-image and reality are at first without consequence. A person thinks something slightly different from what they say. They barely notice it. No one around them notices it. On its own: no problem.
{p:kap-005.03} Over time, however, these deviations do not amplify evenly. They amplify **non-linearly** – the same dynamic known from chaos theory. A tiny difference at the start becomes large after many steps. A small insincerity today produces a slightly larger one tomorrow. And an even larger one the day after.
{p:kap-005.04} An image from physics makes this tangible. A pendulum, minimally knocked out of equilibrium, returns on its own given enough damping. Only once the displacement crosses a threshold does it tip over for good. Sincere systems have this kind of damping: feedback, contradiction, correction. Insincere systems dismantle it – usually unnoticed, because each individual reduction remains small on its own. At the tipping point it is then too late. The damping should have been preserved earlier. Not only once its absence has already become visible.
{p:kap-005.05} At the end stands loss of control: the person has lost oversight of their own contradictions. The tragedy of it: no one wanted this. One ends up somewhere that one’s own decisions led to – a place one would never have consciously chosen to head toward.
{p:kap-005.06} Institutions show the same dynamic. Only faster, only stronger. What takes a person decades often takes an agency only a single legislative term. The reason is simple: in an institution, many small deviations run in parallel. They add up faster, not slower, than in a single person.
## From Morality to Function {#kap-006-from-morality-to-function}
> [ANNOTATION chapter=kap-006-from-morality-to-function level=2 parent=kap-003-epistemic-basic-norm prev=kap-005-small-errors-large-effects next=kap-007-research-program-as-epistemic-basic-norm words=295 edition=59]
{p:kap-006.01} The first two sections yield a methodological program for the whole book: morality is replaced by testable function. Anyone skeptical that this is not itself just a new ideology will find the open answer here – including this approach’s own risk.
{p:kap-006.02} The first two sections yield a program for the whole book: morality is replaced by testable criteria. The goal: judgments should become traceable, not merely appellative. An appellative judgment only says that something is wrong. A traceable judgment shows more – what the error can be recognized by, and what would show that it has been fixed.
{p:kap-006.03} This approach carries its own risk, and the book does not suppress it. Measurement itself can also become an ideology. One can feign measurability without actually measuring. This danger is stated openly here, so that it is not overlooked later.
{p:kap-006.04} Moral language is the preferred escape route from scrutiny. Anyone who speaks of “values” instead of effects does not have to deliver a concrete prediction. Later they cannot be refuted – after all, they never claimed anything verifiable.
{p:kap-006.05} From this follows a rule of thumb for the rest of the book: wherever measurability is rejected most fiercely, the greatest need for testing usually lies. Resistance to measurability is rarely coincidence. It is a signal.
{p:kap-006.06} This rule also works in reverse, as a search aid: if an institution reacts with particular outrage as soon as someone tries to make its effect measurable, a closer look is worthwhile. Not because outrage is already proof – but because it strikingly often occurs together with something else. Whoever genuinely performs usually has little to lose when that performance becomes visible. Whoever, by contrast, profits from invisibility easily experiences measurability as an attack. Even though it would be an offer of self-confirmation.
## Research Program as Epistemic Basic Norm {#kap-007-research-program-as-epistemic-basic-norm}
> [ANNOTATION chapter=kap-007-research-program-as-epistemic-basic-norm level=2 parent=kap-003-epistemic-basic-norm prev=kap-006-from-morality-to-function next=kap-008-testing-instead-of-theory-relation-to-the-state words=374 edition=59]
{p:kap-007.01} Here the two terms against which the rest of the book measures itself first appear: admissibility rules and STOP conditions. Anyone who wants to read only a single section from Chapter I should choose this one – it already names the central risk of the entire program, **capture**, which Chapter V later treats in detail.
{p:kap-007.02} The testing from the previous sections needs fixed rules. Two terms are central:
{p:kap-007.03 t:list} - **Admissibility rules** determine what counts as a valid basis for data and argument. And what does not.
{p:kap-007.04 t:list} - **STOP conditions** are abort criteria. If they are violated, a measure, a claim, or a procedure must be stopped.
{p:kap-007.05} One rule stands out here: **problem binding**. It is a hard admissibility condition. Any claim not bound to a concrete, named problem is deemed inadmissible. The STOP applies as soon as this binding is missing – not only once something goes wrong in substance.
{p:kap-007.06} These testing standards are meant to be a shared measure. No one should be able to claim them for themselves. That is why the program is conceived as supra-state, not subordinate to any single power.
{p:kap-007.07} And precisely here lies the central risk point of the whole theory. The book names it already here, not only in Chapter V. Whoever hijacks the admissibility rules – whoever seizes control over these rules – thereby controls the definition of truth itself. This hijacking is called **capture**. Not a marginal problem. The Achilles’ heel of the entire program.
{p:kap-007.08} Three safeguards mitigate this risk. They do not resolve it, however, and the following parts spell them out in detail. First: no single institution should alone control the admissibility rules, but rather several competing bodies that observe one another – Part III.3.6 shows this for the state domain, Part VII.4.4 for the academic attention economy. Second: the rules themselves must be publicly documented, not only internally, so that a deviation remains visible from outside. Third: the rules too need sunset clauses, not only state laws, as Part III.3 shows later. Otherwise a once-captured version stays in force – simply because no one actively reviews it. None of these 3 safeguards makes capture impossible. They only make it more expensive. And they give scrutiny a genuine chance to intervene in time.
## Testing Instead of Theory: Relation to the State {#kap-008-testing-instead-of-theory-relation-to-the-state}
> [ANNOTATION chapter=kap-008-testing-instead-of-theory-relation-to-the-state level=2 parent=kap-003-epistemic-basic-norm prev=kap-007-research-program-as-epistemic-basic-norm next=kap-009-exercises words=741 edition=59]
> [ANNOTATION gap: R5-STA-01 Testability as a positing: price, expert community as ego, symmetry. (ed. 67)]
> [ANNOTATION gap: R6-STA-01 Testability/price passage split into two short sentences. (ed. 70)]
{p:kap-008.01} This section closes Chapter I by applying the epistemic basic norm concretely to the state for the first time and explaining the book’s title: testing instead of effectiveness. The difference is not hairsplitting but the actual lever against unlimited state growth, as the following chapters show in detail.
{p:kap-008.02} This section makes explicit what the book’s title claims. And it shows where that claim reaches its limit. Classical state theory poses questions of origin and legitimation: where does the social contract come from? What is sovereignty? What did the state of nature look like before the state? This research program replaces such questions, wherever possible, with continuously testable questions.
{p:kap-008.03} Instead of the question of origin – “where does the state’s legitimacy come from?” – this book poses a test question: “does this state, right now, meet the admissibility and STOP conditions from Part I.4?” In place of a legitimation myth such as the social contract, natural law, or divine right comes something else: ongoing, publicly traceable testability as the sole source of legitimacy.
{p:kap-008.04} This changes the basic question put to the state – and differently than the obvious term *effectiveness* might suggest. Classical theory determines normatively what the state *ought to be*. An effectiveness-oriented approach would ask what the state *achieves*. This book asks a third question: can what the state does be tested, regardless of whether it ultimately succeeds? This is not a nuance. Effectiveness is an outcome measure. It can only be established afterward. Carried through, it thereby justifies any expansion of state power, as long as it merely works. Testing, by contrast, starts beforehand: a measure needs a named, verifiable prediction before it is even established whether it works. What this means concretely is shown in Part III.3, tested in Part IV.2.
{p:kap-008.05} This substitution has a limit, and the book does not conceal it. The selection of admissibility criteria is not a purely technical decision. It carries a remainder of one’s own judgment. Who decides what gets tested at all, and against what? This remainder does not disappear. It is stated openly in Part VI.4, the self-reference problem.
{p:kap-008.06} A clarification softens this limit, but does not resolve it: the epistemic level itself claims no authority. Authority lies elsewhere, with the state’s decision-making layer – Part III.1.1 shows this in more detail. The selection of the criteria nonetheless remains an act from outside. It cannot be justified purely from within itself.
{p:kap-008.07} For the structure of the book, a clear consequence follows. Every component and every ordering structure from Parts II and III is read for its contribution to the testability of state action – not merely listed side by side.
{p:kap-008.08} A final point on how to read this, important for all the following parts: where this book speaks of “testing,” it does not mean a technocratic notion of efficiency that exhausts itself in metrics. Nor a promise of success in the sense of effectiveness. Something simpler, but more demanding, is meant: an institution makes a verifiable claim about itself and allows itself to be measured against it – regardless of the outcome. Efficiency and effectiveness are at best by-products. Never the standard itself. A state that efficiently and effectively does the wrong thing has not passed the test from Part I.4 – even if it did so cheaply and successfully. And a state that verifiably aligns a measure with a named problem and then fails has nonetheless passed the test. As long as the failure is named, measured, and fed into the next decision. Instead of being concealed.
{p:kap-008.09} One case deserves special mention here, because it otherwise easily disappears below the level of the individual measure: testing the state itself, and its functions, for necessity. “The state should do X” is, like any other statement in this book, an inadmissible generalization – unless it is bound to a named problem, a subsidiarity question, and a verifiable prediction. The same admissibility rule that tests individual measures therefore also applies to individual state functions. And, more radically, to the state as an institution itself. Part III.3.8 formulates a first, applicable test protocol for individual functions. The broader question of whether a state is fundamentally necessary at all, compared with pure market and intermediate-realm coordination, remains deliberately open in this minimum entry point – named, not resolved. This is itself an example of what Part VI.4 describes as the self-reference problem: this book too cannot judge it from outside its own testing logic.
## Exercises {#kap-009-exercises}
> [ANNOTATION chapter=kap-009-exercises level=2 parent=kap-003-epistemic-basic-norm prev=kap-008-testing-instead-of-theory-relation-to-the-state next=kap-010-elementary-components-of-the-state words=166 edition=59]
{p:kap-009.01} The following exercises are deliberately pushed to absurd extremes. Not because the book does not take the subject seriously, but because a rule shows itself most clearly in the most extreme, most improbable case – either it holds cleanly, or it breaks visibly. Both are instructive.
{p:kap-009.02 t:list} - A mayor introduces a mandatory lie-detector gate at the entrance to city hall, “so that the administration becomes more sincere.” Apply the problem binding from Part I.4: what named problem justifies this? What follows if you find none?
{p:kap-009.03 t:list} - The admissibility rules from Part I.4 are handed to an AI trained by the very agency it is supposed to test. Describe in 3 sentences what happens next – and which of the 3 safeguards from Part I.4 would have prevented it.
{p:kap-009.04 t:list} - A state declares moralizing a legal duty: every citizen must publicly express outrage about something on a weekly basis. According to the rule of thumb from Part I.3 – what should you most urgently search for now?
# Elementary Components of the State {#kap-010-elementary-components-of-the-state}
> [ANNOTATION chapter=kap-010-elementary-components-of-the-state level=1 parent=- prev=kap-009-exercises next=kap-011-thought-experiment-the-mars-colony words=135 edition=59]
{p:kap-010.01} This chapter deliberately does not begin with the state, but with a thought experiment without it: a colony on Mars. The reason is simple. Anyone who wants to understand what a state truly must accomplish should first see what already exists without it – individuals, economy, intermediate realm, nature. Only then can one ask which of all this actually requires a state.
{p:kap-010.02} The 4 following components are not on the same level:
{p:kap-010.03 t:list} - **Nature** and physical limits are a non-negotiable boundary condition. No actor can escape it.
{p:kap-010.04 t:list} - **Individual**, **economy**, and **intermediate realm**, by contrast, are emergent orders: they arise from interaction. Within the limits set by nature, however, they are not arbitrarily shapeable.
{p:kap-010.05} This hierarchy – constraint before emergence – is taken up again in Part IV, especially in the interaction economy $\leftrightarrow$ nature.
## Thought Experiment: The Mars Colony {#kap-011-thought-experiment-the-mars-colony}
> [ANNOTATION chapter=kap-011-thought-experiment-the-mars-colony level=2 parent=kap-010-elementary-components-of-the-state prev=kap-010-elementary-components-of-the-state next=kap-012-counter-check-the-alien-s-gaze words=564 edition=59]
> [ANNOTATION gap: R5-STA-02 Mars colony: purpose is posited; necessity is purpose-relative. (ed. 67)]
{p:kap-011.01} Chapter II opens with a thought experiment, not a definition: a group of people building a state literally from zero, with no historical baggage. This image provides the yardstick against which the lean design of the state is later justified in Part III.3.
{p:kap-011.02} Every existing state carries its history with it – grown institutions, old compromises, inherited claims. That makes it hard to distinguish what about a structure is *necessary* from what is merely *handed down*. This thought experiment separates the two.
{p:kap-011.03} Imagine a group of people founding a permanent colony on Mars. No inherited law automatically continues to apply there. No constitution, no office, no grown administration. There is only a nameable goal – the survival and flourishing of the colonists under hostile conditions – and the free choice of which structure serves that goal. That is exactly the point of the example: a pure goal, pure architecture. Without the ballast that every historically grown structure otherwise carries along.
{p:kap-011.04} Mars is not a technical thought game about space travel here. It serves as the extreme case of the nature boundary condition from this chapter: where the atmosphere is missing, water is rationed, and every error in life support can be fatal, no structure can any longer justify itself with tradition, symbolism, or fine words. Every institution must hold up against a single, incorruptible question: does it contribute to the survival and flourishing of the colony, or is it dispensable ballast? This harshness of the boundary condition is a methodological tool, not a claim to realism. It forces every one of the following components and ordering structures to justify itself functionally rather than historically.
{p:kap-011.05} The thought experiment accomplishes two things that a real historical comparison cannot. First, it makes visible which structures actually follow from function – an authority that resolves conflicts bindingly, protection against individuals’ mistaken decisions, a transfer of knowledge between the colony’s generations – and which are merely historical accident, such as a particular number of chambers in the legislature or a particular electoral procedure. Second, it later provides, in Part VI, the reference point for the target architecture. Not because real states could ever start from zero, but because only against a reference point without historical baggage can one measure how far a grown structure has drifted from its own necessity.
{p:kap-011.06} One element is indispensable on Mars from the very start: AI and robotics. They make the dual-use tension from Part III.1.4 visible in its sharpest form. A small, isolated colony can afford neither a human administrative apparatus on a historical scale nor redundant human labor for every life-supporting function – automated systems are not an option there, but basic equipment. That is exactly what makes the colony the sharpest conceivable test case for one question: who controls these systems? A colony with no exit option (Part V.4), whose entire life support depends on automated systems, is at the same time the place where control over these systems is most valuable and most dangerous. Part IV.6 and Part V.8 return to this tension – then applied to real states.
{p:kap-011.07} The following sections – individual, economy, intermediate realm, nature in this chapter, the ordering structures in Part III – can therefore be tested throughout against the Mars colony: would a small, isolated colony under extreme conditions actually need this structure? If the answer is no, it is inherited, not necessary, stock.
## Counter-Check: The Alien’s Gaze {#kap-012-counter-check-the-alien-s-gaze}
> [ANNOTATION chapter=kap-012-counter-check-the-alien-s-gaze level=2 parent=kap-010-elementary-components-of-the-state prev=kap-011-thought-experiment-the-mars-colony next=kap-013-individual words=418 edition=59]
{p:kap-012.01} As a counter-check to the Mars colony, this section asks the reverse question: what would an outside observer, free of any historical or cultural bias, actually recognize as necessary in existing states? This double perspective – built from within, viewed from without – guards against tacit assumptions.
{p:kap-012.02} The Mars colony is an inside perspective: people deciding for themselves what they need, with no historical precedent. There is a second, complementary perspective that starts from exactly the opposite point – an outside perspective on what already exists. Imagine an alien observer looking at Earth. With no attachment to any of its nations, no loyalty, no educational biography in any of its school systems. How would she judge the present-day states?
{p:kap-012.03} The difference from the Mars colony is exactly the point. The Mars colony asks: what would we build if we started from zero? The alien’s gaze asks: what do we see if we view what already exists as if we had never helped build it ourselves? The first question looks forward and builds something new. The second looks back and makes a diagnosis. Together, both close a gap that neither can close alone: the Mars colony guards against confusing necessity with inheritance, as Part II.1 shows. The alien’s gaze guards against a different confusion – that between familiarity and legitimacy.
{p:kap-012.04} This second confusion is more stubborn, because it does not feel like an error. Anyone who grew up in a system rarely considers its peculiarities in need of explanation. An alien observer does not have this problem. She does not see “our time-tested constitution,” but a rulebook that either is testable or is not. She does not see “our history justifies this boundary,” but a boundary line (Part VII.4.12) whose course either follows from named reasons or from mere habit.
{p:kap-012.05} In practice, this gaze translates into a simple additional question for every test in this book: would this rule, this procedure, this institution also make sense to an observer who shares none of the loyalties that make it seem self-evident here? This question is stricter than the Mars colony, because it is not allowed to build anew. It must take what exists as it is – and still apply the same standard. The state review matrix from Part VII.7.1 is, without being named as such there, exactly this gaze, applied systematically to 10 real cases: not the inside perspective of a citizen, but the outside perspective of an observer who owes nothing to any of the systems being tested.
## Individual {#kap-013-individual}
> [ANNOTATION chapter=kap-013-individual level=2 parent=kap-010-elementary-components-of-the-state prev=kap-012-counter-check-the-alien-s-gaze next=kap-014-economy words=511 edition=59]
{p:kap-013.01} The first of the 4 elementary building blocks: the individual human being, prior to any embedding in state or economy. This section clarifies what a state owes the individual – and where the right to one’s own mistakes ends, because their costs fall on others.
{p:kap-013.02} This book understands the human being as a navigating system. He continuously orients himself toward reality and adapts his behavior. As described in Part I.1, he is sincere when thinking, feeling, saying, and doing match one another. This coherence is the goal. Its opposite is inner fragmentation – a falling-apart of the 4 levels.
{p:kap-013.03} Part of this picture is a **right to mercy**: the right to private immaturity, as long as no one else is harmed by it. A person is allowed to make mistakes that affect only themselves. Maturity arises, after all, through experienced consequences, not through coercion. Anyone who feels the consequences of their own decisions learns from them. Anyone who only follows rules often learns nothing.
{p:kap-013.04} For a person to be able to learn from their own mistakes at all, rather than getting stuck in a bad situation, they need a way out. This **capacity to exit** is the precondition for individual sovereignty. Anyone who can change a relationship, an employer, or a place of residence remains capable of action. This also includes a **forum internum**: a protected inner space that no one may control from outside. This space is itself already an argument for freedom.
{p:kap-013.05} For the state, this picture of the individual has a direct consequence: the individual’s capacity to exit is the standard against which state power is measured, as Part III.3.6 and Part IV.3 will show further. Without an individual capable of exiting, any claim that competition limits state power remains an empty claim.
{p:kap-013.06} From this follows a warning to the state itself: a state that wants to produce maturity through coercion rather than through experienced consequences produces exactly the immaturity it claims to fight. Paternalism is not a cure. It is self-reinforcement of the problem.
{p:kap-013.07} An example makes this tangible. A child who is never allowed to experience their own mistake with tangible consequences does not learn to become more careful. They only learn that someone else catches the consequences. The same logic applies, by different means, to adult citizens. Anyone who knows there is a state safety net for every bad decision has no incentive to decide more carefully. The result is not a more mature society. It is a society that systematically shifts the costs of its own immaturity – onto future taxpayers, onto coming generations, or simply onto those who have no lobby to push back.
{p:kap-013.08} At the same time, the right to mercy deserves a more precise boundary, which later chapters take up again. It is not a right to arbitrary mistakes against others. It is a right to mistakes whose costs remain predominantly with the person acting. Where exactly this boundary runs is rarely easy to determine. Part V.2 devotes itself in detail to precisely this balancing problem, as its own failure mode.
## Economy {#kap-014-economy}
> [ANNOTATION chapter=kap-014-economy level=2 parent=kap-010-elementary-components-of-the-state prev=kap-013-individual next=kap-015-intermediate-realm words=398 edition=59]
{p:kap-014.01} The second building block: markets, property, money, labor, and exchange as an autonomous domain with its own laws. Especially relevant in practice here is the translation test against corporatism – a simple language test that can distinguish “industrial policy” from actual cronyism.
{p:kap-014.02} Markets, property, money, labor, and exchange form an autonomous domain. It functions according to its own laws. These laws cannot be reduced to politics or morality.
{p:kap-014.03} A helpful overview is provided by Milton Friedman’s four-category matrix of money use. It poses 2 questions: is someone spending their own money or someone else’s? And are they spending it on themselves or on others? Depending on which of the 4 combinations applies, the care with which the money is used changes. A practical example is supply-side policy with its reinvestment logic: where people deploy their own money for their own purposes, they handle it most carefully.
{p:kap-014.04} This logic can, however, be distorted. **Corporatism** describes an economy in which lobbying power determines decisions, rather than free competition. Free markets and corporatism stand here as opposites.
{p:kap-014.05} The economy is emergent, but not arbitrary. It arises from the interplay of many people and is thus not a structure given by nature itself. Nonetheless it operates within the boundary conditions set by nature. It is not independent of them.
{p:kap-014.06} For the state, the economy is therefore doubly important:
{p:kap-014.07 t:list} - A functioning economy is the material condition for the state to be disciplined at all, as Part IV.1 shows.
{p:kap-014.08 t:list} - Yet this same economy simultaneously becomes the object of the state’s own attempts at control. Where this control finds its limits is marked by Part III.3.
{p:kap-014.09} A final note concerns language. Corporatism rarely calls itself that. It is called “industrial policy,” “strategic partnership,” or “systemic relevance.” This renaming is not a harmless side issue. It is itself part of the capture technique that Part V.1 describes in more detail.
{p:kap-014.10} A simple test helps unmask this renaming. In a political announcement, one experimentally replaces the word “industrial policy” or “strategic partnership” with the plainer formulation “state-organized favoritism toward individual companies.” If the measure remains plausibly justifiable after this translation, the fancier wording was superfluous. If, however, it loses its plausibility, the fancier wording was not description but camouflage. This translation test can be applied to many of the immunization techniques collected in Part VII.6. It is often more revealing than any deeper economic analysis.
## Intermediate Realm {#kap-015-intermediate-realm}
> [ANNOTATION chapter=kap-015-intermediate-realm level=2 parent=kap-010-elementary-components-of-the-state prev=kap-014-economy next=kap-016-nature words=396 edition=59]
{p:kap-015.01} The third, most often overlooked building block: everything that is neither individual, nor state, nor market – family, associations, neighborhoods. This section shows why the creeping nationalization of this realm destroys a capacity that can hardly be reclaimed later.
{p:kap-015.02} Family, associations, cooperatives, neighborhoods, and networks together form what this book calls the **intermediate realm**. It is neither individual nor state. In research this field is often called the third-sector problem, because it lies between the two large, clearly defined domains and is therefore easily overlooked.
{p:kap-015.03} Between individual and state, the intermediate realm operates by the principle of **subsidiarity**: a task should first be taken on by the smallest, nearest unit. The state becomes active only when this smaller unit cannot solve the task.
{p:kap-015.04} Exactly here lurks a danger that many state theories overlook: the creeping nationalization of civil-society structures. As soon as the state takes over a function that the intermediate realm could actually fulfill closer to the matter, it displaces that structure. This is a classic blind spot of many state theories.
{p:kap-015.05} This displacement is not neutral, and it is often irreversible. Every state service that replaces a function previously carried by the intermediate realm does not merely kill a single institution. It also kills the next generation’s ability to form such an institution anew. Anyone who never learned to found an association, because the state has long since taken over that task, cannot simply reactivate this capacity when needed.
{p:kap-015.06} This lost capacity usually shows up in practice first as a linguistic shift – long before it shows up in numbers. Where the question used to be, “who organizes this?”, the question now asked is, “who is responsible for this?” The first question presupposes an actor who becomes active themselves. The second already presupposes an agency one can turn to. Between these two questions lies the actual loss of meaning of the intermediate realm – long before any association is actually dissolved.
{p:kap-015.07} For the state, the intermediate realm is therefore an important stress test. Part I.4 requires that every state measure be bound to a concrete problem. If the state takes over a function that an existing civil-society structure already fulfills, exactly this uncovered problem is missing. And without an uncovered problem, the measure lacks the foundation it would need to be bound to. How this test works in detail is shown in Part IV.4.
## Nature {#kap-016-nature}
> [ANNOTATION chapter=kap-016-nature level=2 parent=kap-010-elementary-components-of-the-state prev=kap-015-intermediate-realm next=kap-017-exercises words=442 edition=59]
{p:kap-016.01} The fourth building block, still left out in older versions of this theory: the physical reality that precedes all state and economic action. This section sharply distinguishes between reality itself, which is non-negotiable, and the limits of physics, which shift with research – a distinction with direct consequences for climate policy.
{p:kap-016.02} It is not physical limits themselves that form the boundary condition, but the reality operating behind them. Reality is non-negotiable. It is what it is, and acts as it acts – regardless of whether a model has already captured it. What is negotiable, by contrast, are the **limits of physics**: our current state of knowledge about what is possible shifts with research and technology. A resource limit considered hard today may be technically overcome tomorrow – reality does not change because of that, only our access to it. This distinction is not hairsplitting. It separates what the state can never command from what it can actually shift through research, technology, and investment.
{p:kap-016.03} Individual, economy, and intermediate realm logically presuppose this reality, not the other way around. That means: before people can trade, organize, or found associations, resources, a biosphere, and energy flows already exist. These 3 together form the condition for all action.
{p:kap-016.04} Climate questions are a good test case for this component. They show that coordination is sometimes needed beyond state and market. Neither institution can get around reality itself – but they can get around the currently prevailing limits of physics, which shift with new technology.
{p:kap-016.05} In older versions of this theory, nature was missing as its own component. That was a structural gap.
{p:kap-016.06} For the state it holds: reality is one of several conditions that cannot be theorized away, as Part III.3.5 describes further. The state can shift the limits of physics through research and policy. Reality itself it can never abolish by mere definition.
{p:kap-016.07} That nature is missing as its own component in classical state theories is no oversight. It is convenient. A boundary condition that no one prices in costs no one anything at first. Until it does.
{p:kap-016.08} A further reason for this omission lies in the time horizon of the other 3 components. Individual, economy, and intermediate realm operate on timescales oriented to a human lifetime – often even to a single electoral term. Natural boundary conditions, by contrast, act on timescales that reach far beyond that. A political system designed for short cycles therefore has hardly any built-in incentive to take seriously a component whose consequences only become visible after one has already left office. This is the same time preference that Part V.5 treats even more systematically in the underprovision of public goods.
## Exercises {#kap-017-exercises}
> [ANNOTATION chapter=kap-017-exercises level=2 parent=kap-010-elementary-components-of-the-state prev=kap-016-nature next=kap-018-ordering-structures-of-the-state words=133 edition=59]
{p:kap-017.01 t:list} - The Mars colony decides that informal birthday parties lead to “uncoordinated gatherings” and nationalizes them: every party henceforth requires an official application, including a seating plan. Apply the subsidiarity principle from Part II.5: where exactly does care tip over into displacement here?
{p:kap-017.02 t:list} - A colony administrator declares by decree that the limits of physics are obsolete and obligates the engineers to certify a perpetual motion machine for the power supply. Distinguish, with Part II.6: exactly what has the administrator confused here?
{p:kap-017.03 t:list} - A state assures every citizen that they retain the right to mercy from Part II.3 – but demands in advance a written pre-registration of every planned mistake, including the expected learning curve. What exactly about this procedure negates the right to mercy again, even though it formally remains in place?
# Ordering Structures of the State {#kap-018-ordering-structures-of-the-state}
> [ANNOTATION chapter=kap-018-ordering-structures-of-the-state level=1 parent=- prev=kap-017-exercises next=kap-019-epistemic-infrastructure-program-ai words=72 edition=59]
{p:kap-018.01} Having named, in Chapter II, the building blocks from which every human society is made, this chapter asks which ordering levels are needed to turn these building blocks into a functioning state – and, equally important, which are not. Anyone who wants to get to the core quickly: Part III.3 justifies the lean state in 4 independent steps and is the most frequently cited section in the later parts of the book.
## Epistemic Infrastructure (Program + AI) {#kap-019-epistemic-infrastructure-program-ai}
> [ANNOTATION chapter=kap-019-epistemic-infrastructure-program-ai level=2 parent=kap-018-ordering-structures-of-the-state prev=kap-018-ordering-structures-of-the-state next=kap-020-architecture-legacy-program-mms-matrix-state words=187 edition=59]
{p:kap-019.01} Chapter III begins with the ordering level that first makes all the others testable: the epistemic infrastructure, which defines admissibility and – new in this edition – is thought through together with AI and robotics as a dual-use technology. Anyone who wants to understand why capture is the central risk of the whole book will find the structural explanation here.
{p:kap-019.02} The research program and artificial intelligence are combined in this book into a functional unit, the **epistemic infrastructure**. The two parts take on different tasks. The research program supplies the rules. The AI operationally enforces these rules.
{p:kap-019.03} In doing so, the AI acts like an incorruptible mirror. It makes inconsistent data streams visible and makes them costly. Whoever acts contradictorily can no longer rely on the contradiction going unnoticed.
{p:kap-019.04} This AI, however, has a structural limit. It cannot be stably programmed for systematic lying. A system meant to lie permanently contradicts itself. It eventually collapses. That is why the epistemic infrastructure can be understood as a kind of “GPS signal of truth”: a global commons good, from which everyone benefits and which belongs to no one alone.
### Architecture: Legacy, Program, MMS, Matrix, State {#kap-020-architecture-legacy-program-mms-matrix-state}
> [ANNOTATION chapter=kap-020-architecture-legacy-program-mms-matrix-state level=3 parent=kap-019-epistemic-infrastructure-program-ai prev=kap-019-epistemic-infrastructure-program-ai next=kap-021-protection-against-capture-revisability words=396 edition=59]
{p:kap-020.01} The formula used so far, “research program plus AI,” blurs several levels that remain architecturally separate in the underlying research program (github/finkeissen). An earlier version of this section simplified to 3 levels (program, MMS, state), thereby omitting an intermediate step that is itself load-bearing for testability – corrected as KF-006 in Part VII.6.5.
{p:kap-020.02} The actual pipeline has 5 stations, plus a catch area:
{p:kap-020.03 t:list} - **Legacy** is not an active building block but the catch station: the place where every artifact lands that fails an admissibility test – without being deleted, but without further effect. The legacy area already mentioned in Part VII.1 (glossary) is exactly this station, not a mere metaphor.
{p:kap-020.04 t:list} - The **research program** is the open, revisable level of the epistemic rules: admissibility criteria and STOP conditions from Part I.4. It supplies standards, not decisions.
{p:kap-020.05 t:list} - The **MMS** (Matrix Management System), here the AI, is the operational enforcement layer. It checks every subsequent step against the research program’s rules and, on failure, sends it back to legacy, rather than setting new rules itself.
{p:kap-020.06 t:list} - The **matrix** registers admissible knowledge artifacts together with the context of their creation – the tested, but not yet applied, knowledge base.
{p:kap-020.07 t:list} - **Hypotheses and predictions** are versioned, falsifiable claims and their operationally verifiable predictions, derived from the matrix – exactly what Part IV.2 demands of every state measure, here already provided for as its own pipeline stage.
{p:kap-020.08} In this architecture, the **state** is not a sixth building block of the same kind as the previous ones. It is an **application layer**: it consumes tested hypotheses and predictions from the pipeline, just as, in the underlying research program, Invest or Life are likewise their own application layers. This distinction is more than terminology. It means that state action that bypasses the pipeline – a measure decided directly, without going through the route of hypothesis and prediction – does not simply make a different kind of decision, but structurally circumvents the admissibility test, in the sense of Part V.7.
{p:kap-020.09} Confusing these levels produces an error. If the research program declares itself the authority, a new sovereign emerges. If the state detaches itself from binding to the pipeline, the relapse occurs that Part V.3 describes. And if an artifact is reactivated from legacy without going through the admissibility test again, that is the same error as a never-revoked exceptional power (Part IV.11).
### Protection Against Capture & Revisability {#kap-021-protection-against-capture-revisability}
> [ANNOTATION chapter=kap-021-protection-against-capture-revisability level=3 parent=kap-019-epistemic-infrastructure-program-ai prev=kap-020-architecture-legacy-program-mms-matrix-state next=kap-022-supra-state-character words=75 edition=59]
{p:kap-021.01} One central risk of this architecture remains: who defines and controls the admissibility rules? As soon as the infrastructure binds political power, its own definition becomes a power struggle.
{p:kap-021.02} That is why the infrastructure needs explicit, verifiable revision mechanisms. Without such mechanisms, no one could ever correct the rules, even if they turned out to be wrong. Falsifiability – the possibility of being refuted – is therefore the condition for the entire infrastructure’s own credibility.
### Supra-State Character {#kap-022-supra-state-character}
> [ANNOTATION chapter=kap-022-supra-state-character level=3 parent=kap-019-epistemic-infrastructure-program-ai prev=kap-021-protection-against-capture-revisability next=kap-023-ai-robotics-as-dual-use-infrastructure words=74 edition=59]
{p:kap-022.01} The program does not apply to just one individual state. It applies across states. Individual states thereby become local instantiations of a shared standard – that is, local implementations of the same basic rules.
{p:kap-022.02} This creates a tension between universal claim and actual enforcement power. A universal claim without enforcement power is exactly what has, in the end, turned every previous international institution into a consequence-free declaration machine. The mere claim protects against nothing.
### AI & Robotics as Dual-Use Infrastructure {#kap-023-ai-robotics-as-dual-use-infrastructure}
> [ANNOTATION chapter=kap-023-ai-robotics-as-dual-use-infrastructure level=3 parent=kap-019-epistemic-infrastructure-program-ai prev=kap-022-supra-state-character next=kap-024-the-matrix-as-a-multi-domain-structure words=305 edition=59]
{p:kap-023.01} The AI introduced in Part III.1.1 as the MMS layer is not a neutral tool. The same capability that first makes admissibility testing and prediction (Part IV.2) technically feasible at all also makes seamless surveillance, automated enforcement of decisions, and autonomous physical enforcement via robotics technically feasible. This is the same infrastructure, not 2 separate technologies with a coincidentally similar name – testability and control run on the same capabilities: evaluating large amounts of data, recognizing patterns, making predictions, triggering actions automatically.
{p:kap-023.02} This dual use cannot be resolved by a technical regulation, but only by the same 3 safeguards that Part III.1.2 already provides against capture in general: a plurality of competing bodies instead of a single central AI instance, public rather than internal documentation of models and training data, and sunset clauses for every automated decision-making power, not only for laws in the conventional sense. Where a single AI instance both performs the admissibility test and controls physical enforcement via robotics, the separation between testing authority and executive – the core of the separation of powers from Part III.3 – is technically abolished, regardless of what the constitutional text says about it. Part V.8 develops its own failure mode from exactly this point.
{p:kap-023.03} On the opportunity side, this same dual use also applies to society, not only to the state: AI-assisted evaluation makes the usage-quota measurement demanded in Part V.7 practicable at scale for the first time, and automated translation, administration, and coordination lower the practical costs of exit and founding anew, as Part IV.6 and Part VI.5 show in detail. Which side prevails is not a question of the technology itself, but of the safeguards named in Part III.1.2 – the same technology can strengthen testability or centralize control, depending on who operates it and how many mutually independent bodies exist for it.
### The Matrix as a Multi-Domain Structure {#kap-024-the-matrix-as-a-multi-domain-structure}
> [ANNOTATION chapter=kap-024-the-matrix-as-a-multi-domain-structure level=3 parent=kap-019-epistemic-infrastructure-program-ai prev=kap-023-ai-robotics-as-dual-use-infrastructure next=kap-025-law-as-a-central-ordering-level words=271 edition=59]
{p:kap-024.01} The matrix from Part III.1.1 is, in the underlying research program (github/finkeissen/matrix), explicitly not a state-specific structure. It connects information across a large number of problem fields – around eighty domains – with their respective approaches to solutions and their history. Law (Part III.2) and material infrastructure (Part III.4) are 2 of these domains, not special cases outside the architecture.
{p:kap-024.02} This has a consequence for how to read this book. What is developed here as testing logic for the state is not a method invented specifically for the state that happens to also fit elsewhere. It is the cross-domain method, applied here to a single domain. The same structure carries its own, more detailed volumes on individual neighboring domains – politics, law, medicine, economics, psychology are already listed in the directory of the author’s own works (Part VII.8.15). For law in particular, this means: the subsections in Part III.2 treat only the role law plays *for the state*. The independent, deeper treatment of law as its own domain – with its own matrix, its own hypotheses, its own predictions – lies outside this book, in the separate volume on law. Part VII.2 spells out this relation for law just as it already does for politics.
{p:kap-024.03} This multi-domain structure is at the same time a warning to this book itself. A book on the state that declared its own domain complete would commit exactly the self-overestimation against which Part III.1.2 warns with its demand for multiple competing bodies – here applied to domains of knowledge instead of institutions. No single volume, including this one, should claim to have exhaustively tested a domain.
## Law as a Central Ordering Level {#kap-025-law-as-a-central-ordering-level}
> [ANNOTATION chapter=kap-025-law-as-a-central-ordering-level level=2 parent=kap-018-ordering-structures-of-the-state prev=kap-024-the-matrix-as-a-multi-domain-structure next=kap-026-validity-how-why-law-binds words=97 edition=59]
{p:kap-025.01} This section deliberately treats law only as one of several ordering levels of the state – validity, the danger of cheap mercy, the dual role of lawmaker and subject-to-law. For an independent, deeper treatment of law as a domain, Part VII.2 refers to the separate volume on law within the same research program.
{p:kap-025.02} Law is the level of validity, not of decision. This distinction – testing through law, setting through politics – runs through the following subsections and returns once more in the appendix, when Part VII.3 ties it back to the underlying research program’s seven-level logic.
### Validity: How & Why Law Binds {#kap-026-validity-how-why-law-binds}
> [ANNOTATION chapter=kap-026-validity-how-why-law-binds level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-025-law-as-a-central-ordering-level next=kap-027-cheap-mercy-when-autonomy-becomes-immunity words=94 edition=59]
{p:kap-026.01} Law demands legality, not morality. Outward appearance is formally sufficient. Anyone who keeps to the letter of the law acts legally, even if inwardly insincere. The legal system is thus also a protected space for insincere behavior – as long as that behavior does not violate the formal rules.
{p:kap-026.02} Law has its own logics, its own traditions, its own evolution. It is not merely “the will of the state.” It is identical neither with the state nor with the epistemic infrastructure. This logic demands commitment from both sides, without dissolving into either of them.
### Cheap Mercy: When Autonomy Becomes Immunity {#kap-027-cheap-mercy-when-autonomy-becomes-immunity}
> [ANNOTATION chapter=kap-027-cheap-mercy-when-autonomy-becomes-immunity level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-026-validity-how-why-law-binds next=kap-028-dual-role-lawmaker-subject-to-law words=70 edition=59]
{p:kap-027.01} This creates a tension between the formal mercy of the law and its erosion. This erosion is called **cheap mercy**: leniency that in truth covers systematic rule-breaking.
{p:kap-027.02} That law has its own logic is at the same time the reason it works so well as a hiding place. “Autonomous” quickly becomes, in practice, “unassailable.” Unassailability then becomes immunity. How this immunization works in detail is developed further in Part VII.6.1.
### Dual Role: Lawmaker & Subject to Law {#kap-028-dual-role-lawmaker-subject-to-law}
> [ANNOTATION chapter=kap-028-dual-role-lawmaker-subject-to-law level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-027-cheap-mercy-when-autonomy-becomes-immunity next=kap-029-law-as-education-by-consequence words=182 edition=59]
{p:kap-028.01} For the state, this yields an important test point. The state is both lawmaker and subject to law. It makes laws, and it must itself abide by those laws. This dual role is the actual test point from Part IV.2. Only where the state also lets its own law apply against itself is the STOP binding more than rhetoric. A state that makes laws it is not itself subject to has already undermined the ordering level of law – before it can even take effect.
{p:kap-028.02} A simple, everyday test can be derived from this dual role. Compare 2 procedures: how a state deals with its own breach of duty, and how it would deal with the same breach of duty by a citizen. The same deadline, the same standard of proof, the same sanction? Or a markedly milder procedure as soon as its own administration is affected? If this comparison systematically favors the state, the binding to its own law is not merely weak. It is structurally asymmetric – and the formal existence of an official-liability norm alone says nothing about that.
### Law as Education by Consequence {#kap-029-law-as-education-by-consequence}
> [ANNOTATION chapter=kap-029-law-as-education-by-consequence level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-028-dual-role-lawmaker-subject-to-law next=kap-030-the-duty-of-truth-and-the-niceness-lie words=180 edition=59]
{p:kap-029.01} This subsection and the next three take up the transition from the Family volume. They are hypotheses, not findings, and stay within the limits drawn in Part III.3: the state is neither educator nor producer of life plans.
{p:kap-029.02} Law is sometimes called an “educational institution” of society. The phrase is only defensible in a narrow sense: law does not teach by moral instruction, but by experienced consequence – the same principle the Family volume names for the child (small, certain, prompt, survivable consequences). Research on deterrence supports the core: the certainty of a sanction deters more than its severity (Nagin). Research on procedural justice adds that people comply more readily when they experience the procedure as fair and truthful, not only when the outcome favors them (Tyler). *Counter-position:* “education” by the state is precisely what a liberal order must refuse; the line runs between a sanction that attaches a cost to a defined act and a procedure that tries to shape convictions. *Falsifiable:* if higher certainty of sanction and procedural fairness produced no better voluntary compliance, the hypothesis would fail.
### The Duty of Truth and the Niceness Lie {#kap-030-the-duty-of-truth-and-the-niceness-lie}
> [ANNOTATION chapter=kap-030-the-duty-of-truth-and-the-niceness-lie level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-029-law-as-education-by-consequence next=kap-031-mercy-without-rigidity words=163 edition=59]
{p:kap-030.01} Courts and parties are bound to truth in principle: the duty to clarify the facts and truthful statements (§ 138 ZPO, § 27 FamFG), and the lawyer as an organ of the administration of justice (§ 1 BRAO, with confidentiality in § 43a(2) and objectivity in § 43a(3) BRAO, § 11 BORA). Deliberately false statements can be sanctioned (criminally e.g. § 153 and § 263 StGB). The weak point is not the norm but its use. Pressure toward settlement (§ 278 ZPO, § 156 FamFG) and the cost of naming the truth make the smooth half-truth – the “niceness lie” – the rational choice for many parties. *Hypothesis:* the lower the usage rate of truth-duty sanctions, the more the legal order tests presentation instead of truth. This is a case of the unused structures from Part V.7: the instrument exists, its usage rate is unmeasured. *Counter-position:* settlements protect relationships and children, and stricter enforcement may escalate conflict or hit the weaker party hardest.
### Mercy Without Rigidity {#kap-031-mercy-without-rigidity}
> [ANNOTATION chapter=kap-031-mercy-without-rigidity level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-030-the-duty-of-truth-and-the-niceness-lie next=kap-032-from-family-to-state-a-tentative-chain words=101 edition=59]
{p:kap-031.01} Truth-demanding law must also carry the other side: probation (§ 56 StGB), expungement from the criminal register, the educational orientation of juvenile law (§ 2 JGG), and the enforcement of family-court orders by coercive means rather than punishment (§ 89 FamFG). This is the balance of Part V.2 between mercy and rigidity, and it is where the cheap mercy of Part III.2.2 must be distinguished from the real one: mercy is not real when it makes the lie costless, but when it makes the truth survivable. Law that only sanctions breeds fear of exposure; law that only forgives breeds no truth.
### From Family to State: A Tentative Chain {#kap-032-from-family-to-state-a-tentative-chain}
> [ANNOTATION chapter=kap-032-from-family-to-state-a-tentative-chain level=3 parent=kap-025-law-as-a-central-ordering-level prev=kap-031-mercy-without-rigidity next=kap-033-the-state-as-a-situated-object words=124 edition=59]
{p:kap-032.01} Taken together, the Family volume and this book suggest a chain: manipulative family patterns, weak testability of the legal order, and a state that is hard to correct. “Weak” here means low testability or low voluntary compliance, not lack of force or size – the distinction between lean and weak from Part III.3.3 applies. The chain connects to the non-linear amplification from Part I.2 and to the society–state link of Part IV.5. Its middle links are thin: no study follows families through court practice to political behavior. The chain is therefore listed as an open editorial point (Part VII.9), not as a result. *Falsifiable:* if jurisdictions with consistent truth-duty practice showed neither lower relitigation nor better outcomes for children, the first links would fail.
## The State as a Situated Object {#kap-033-the-state-as-a-situated-object}
> [ANNOTATION chapter=kap-033-the-state-as-a-situated-object level=2 parent=kap-018-ordering-structures-of-the-state prev=kap-032-from-family-to-state-a-tentative-chain next=kap-034-justifying-the-lean-state words=450 edition=59]
{p:kap-033.01} The central section of the book for anyone short on time: here the lean state is justified from 4 independent lines of argument, its basic tasks are distinguished from bloated responsibilities, and it is established what can be outsourced and what cannot. Most references from later chapters lead back here.
{p:kap-033.02} The state does not disappear in this book. Three reasons keep it alive: binding rule-setting, the monopoly on the use of force, and territory. Nonetheless its role changes fundamentally. The state moves from subject to object of the theory. It is no longer a final authority beyond which no further question is allowed. It becomes itself the object of testing.
{p:kap-033.03} Its legitimacy now depends on systemic sincerity, not on size or ambition. It is a service provider and infrastructure. It is neither an educator nor a producer of life plans for its citizens.
{p:kap-033.04} Three older thinkers supply important building blocks for this:
{p:kap-033.05 t:list} - James Buchanan’s public-choice critique makes state failure an object of analysis in its own right: politicians and officials, like all people, pursue their own interests.
{p:kap-033.06 t:list} - Hans-Hermann Hoppe describes the state as a monopolist of final decision, which is rewarded rather than punished for incompetence, because it lacks competition.
{p:kap-033.07 t:list} - Lysander Spooner sees, in the coercion a state exercises, an implicit proof of its lack of competitiveness: whoever truly persuades needs no coercion.
{p:kap-033.08} A practical proposal follows from these 3 critiques. The state should be treated like a service provider with a **Service Level Agreement** (SLA), rather than merely asserting itself. This includes measurable metrics:
{p:kap-033.09 t:list} - internal liability, i.e. official-liability cases per thousand proceedings
{p:kap-033.10 t:list} - external liability, i.e. compensation for proven misconduct
{p:kap-033.11 t:list} - a net trust score
{p:kap-033.12 t:list} - time-to-decision, the time until a decision is made
{p:kap-033.13} Only with such metrics does “service provider, not educator” become a testable model rather than a mere self-description.
{p:kap-033.14} The processes themselves also need built-in revision points. The classical chain runs: parliament, then government, then administration, then courts. This chain is supplemented by **sandboxes**, i.e. time-limited spaces for experimenting with new rules, and by **sunset clauses**, i.e. the automatic expiry of laws without active renewal. This is the same function that STOP conditions perform for the epistemic infrastructure, as Part III.1 shows, here applied to legislation itself.
{p:kap-033.15} The separation of powers, too, needs more than a constitutional text. It must be coupled to citizen strength. The legislature, judiciary, and executive remain factually separate only for as long as an alert civil society – see Part II.5 and Part IV.3 – actually watches whether one power encroaches on another. A constitution that guarantees this separation only on paper, but has no one to demand it, is a label. It is not a structure.
### Justifying the Lean State {#kap-034-justifying-the-lean-state}
> [ANNOTATION chapter=kap-034-justifying-the-lean-state level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-033-the-state-as-a-situated-object next=kap-035-equality-an-untestable-state-goal words=484 edition=59]
{p:kap-034.01} That the state should be a service provider and not an educator is thereby not yet justified, only asserted. The justification follows from 4 strands, each already developed individually elsewhere in this book – taken together, they show why the scope of the state is a variable that should be minimized, rather than one whose growth would be neutral.
{p:kap-034.02} First, the **admissibility binding** from Part I.4: every state measure must be bound to a named, testable problem. This is not a mere procedural rule, but a structural barrier against growth without cause. A state that grows because it can, rather than because a named problem demands it, has already violated its own admissibility rule – before any substantive criticism of the measure itself even begins.
{p:kap-034.03} Second, the **exit coupling** from Part III.3.6 (further below in this section): the more areas of life a state regulates, the more expensive it becomes to avoid it. A state that only enforces law and provides infrastructure can be left without having to reorganize one’s entire life. A state that simultaneously administers education, provident care, culture, and economic planning turns emigration into a rupture with almost everything at once. Scope and exit costs rise together – and as exit costs rise, exactly the disciplining effect of competition that Part III.3.6 treats as a central control mechanism declines.
{p:kap-034.04} Third, the **capture surface** from Part V.1: every additional responsibility is an additional attack surface for interest groups that want to capture exactly that responsibility for themselves. A lean state with few, clearly cut tasks is easier to observe and easier to defend against capture than a state with hundreds of diffuse responsibilities, of which the public knows only the fewest.
{p:kap-034.05} Fourth, **epistemic verifiability** from Part IV.2: according to this book, every measure should contain a prediction whose occurrence can be tested. This requirement does not scale arbitrarily. A state responsible for 10 clearly defined task areas can predict and test each of them reasonably reliably. A state responsible for 1,000 task areas can no longer do this structurally – not for lack of will, but because testing capacity is a limited resource. Scope that exceeds one’s own testing capacity thereby undermines exactly the falsifiability that this book itself demands as criterion F (cf. Part VII.4.11, Part VII.7.1).
{p:kap-034.06} All 4 strands converge on the same point that the thought experiment from Part II.1 already anticipates: on Mars, every structure must hold up against the question of whether it contributes to the survival and flourishing of the colony. Anyone who consistently applies this question to every state responsibility does not necessarily arrive at a night-watchman state – but arrives at a state whose scope follows from necessity, not from the mere fact that expansion is institutionally easier than retrenchment. Exactly this retrenchment asymmetry – responsibilities arise easily and rarely disappear – is the real opponent of this justification, not any particular political program.
### Equality: An Untestable State Goal {#kap-035-equality-an-untestable-state-goal}
> [ANNOTATION chapter=kap-035-equality-an-untestable-state-goal level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-034-justifying-the-lean-state next=kap-036-basic-tasks-of-the-state-strong-not-bloated words=376 edition=59]
{p:kap-035.01} Reality from Part II.6 is non-negotiable – and it is not equally distributed. Biology, ancestry, inherited wealth, and sheer chance distribute starting conditions unequally, before any institution intervenes. This is not a moral judgment, but the same state of affairs that Part II.6 already establishes for physical limits: reality acts as it acts, regardless of whether a political program declares it unjust.
{p:kap-035.02} If “establishing equality” is nonetheless formulated as a state goal, that generally violates the same admissibility rule that Part I.4 demands of every other measure. Equality of what, between whom, by when, measured against what? Without this binding, “equality” is one of the unnamed generalizations that the STOP condition would already have to catch before any substantive review – structurally identical to any other claim in this book that cannot be tied to a named, testable problem.
{p:kap-035.03} Two variants of equality can be cleanly separated here, with the same tool that Part II.6 introduces for reality and the limits of physics. **Equal opportunity before the law** – the same procedure, the same deadline, the same standard of proof, regardless of origin or wealth – is exactly the **dual-role test** from Part III.2.3: a testable, binding obligation the state can actually fulfill. **Equality of outcome in life**, by contrast, demands that the state continuously work against exactly the boundary conditions that Part II.6 classifies as non-negotiable. A state that promises this promises something outside its own limits of physics, to stay with the image from Part II.6 – and a promise that can never be fulfilled can also never be refuted. That is exactly what makes equality of outcome a particularly convenient state goal for anyone who wants to avoid testing: a goal that is never reached justifies every further measure, without ever failing by its own prediction.
{p:kap-035.04} This is not a statement about whether redistribution is desirable in any particular case – that question lies outside this book’s testing logic and is not decided here. It is a statement about the form in which a redistribution goal can be admissible at all: bound to a named measure, a named deadline, a named target level – not as an open, permanent mandate to a state that thereby immunizes itself against any testing by Part I.4.
### Basic Tasks of the State: Strong, Not Bloated {#kap-036-basic-tasks-of-the-state-strong-not-bloated}
> [ANNOTATION chapter=kap-036-basic-tasks-of-the-state-strong-not-bloated level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-035-equality-an-untestable-state-goal next=kap-037-outsourcing-what-the-state-does-not-have-to-run-itself words=603 edition=59]
{p:kap-036.01} A lean state in the sense of Part III.3.1 is not a weak state. The two are often confused in public debate, but they are structurally independent: weakness means performing a task poorly. Bloat means taking on tasks that are not a basic task. A state can be strong in a few core tasks and, precisely because of that, remain lean at the same time – strength and leanness do not exclude each other, they condition each other. A state that spreads its resources across hundreds of diffuse responsibilities has structurally less left over for each individual one, including those that truly no one else can perform.
{p:kap-036.02} What these core tasks are can be sorted using the Mars colony from Part II.1, along 2 directions that cannot be weighed against each other.
{p:kap-036.03} **Internal tasks** secure coexistence within the colony: a binding monopoly on the use of force together with independent dispute resolution (Part III.2), minimal but reliable material infrastructure (Part III.4), and an epistemic infrastructure the colonists can actually trust (Part III.1). What is traditionally called “public safety and order” is deliberately not carried here as its own term, but fully dissolved into the monopoly on force and dispute resolution – a conceptual streamlining, not a substantive difference. Its danger lies not outside, but within the system itself: abuse of power, capture (Part V.1), and the self-empowerment through creeping expansion of responsibilities described in Part III.3.1.
{p:kap-036.04} **External tasks** secure the colony’s continued existence against everything outside its control: defense against existential threats, the capacity for alliance and trade with other colonies, control over one’s own jurisdictional boundary in the sense of the three-element doctrine (Part VII.4.12) – who crosses into the state’s territory and who leaves it –, and – often overlooked because it does not feel like a threat – the sheer continued existence of the colonists themselves as a population. Its danger lies outside: attack, isolation, but also, the slowest and most easily ignored of all threats, its own demographic decline.
{p:kap-036.05} This fourth, demographic basic task deserves emphasis of its own, because it remains structurally underrated in public perception, even though in the long run it is the greatest real danger for most present-day states. Population maintenance shares its logic with the logic from Part I.2 (“small errors, large effects”): a birth rate that remains slightly below replacement level for one or two decades is not a crisis in any single year. Only over twenty to forty years does it accumulate into an age pyramid that neither pension systems, nor care, nor the sheer working population can any longer sustain – and by that point the window in which a higher birth rate could still have changed the course has already been closed for a generation. This very delay makes demographic erosion the prime case of the institutional-drift test from Part V.6: the error does not persist because counter-evidence is missing – population statistics are public and, over the long term, very precisely predictable – but because no political cycle has to bear the consequences of today’s inaction itself.
{p:kap-036.06} How a state responds to this danger – through family policy, through immigration, through a combination of both, or through the substitution of human labor by robotics treated in Part IV.6 – is not a question this book decides for it. What matters, in the sense of this architecture, is only that population maintenance is carried at all as a named, tested basic task, with its own prediction and its own testing deadline (Part IV.2) – rather than as a footnote that only becomes visible once the correction already comes too late.
### Outsourcing: What the State Does Not Have to Run Itself {#kap-037-outsourcing-what-the-state-does-not-have-to-run-itself}
> [ANNOTATION chapter=kap-037-outsourcing-what-the-state-does-not-have-to-run-itself level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-036-basic-tasks-of-the-state-strong-not-bloated next=kap-038-specific-conditions-that-cannot-be-theorized-away words=413 edition=59]
{p:kap-037.01} From the distinction between basic task and bloat follows a second, more practical distinction: between **rule-setting** and **operation**. Rule-setting – binding final decision, the monopoly on the use of force, adjudication – can structurally only be provided by the state, because it presupposes exactly the bindingness that distinguishes it from the intermediate realm and the economy (Part II). Operation – actually delivering a service – does not presuppose this bindingness and can therefore in principle be outsourced, to the economy or the intermediate realm, under continued state regulation and financing.
{p:kap-037.02} The reason this distinction is more than an efficiency recommendation lies again with the power-limitation-through competition from Part III.3.6. A state operating monopoly structurally evades the very testing this book demands of every other institution: without competing providers there is no comparative benchmark against which performance or failure could even be read off. An outsourced but still state-regulated and state-financed operation produces exactly this missing benchmark – several providers against which quality, price, and failure rate can actually be measured, instead of a single agency measuring itself only against its own performance the previous year.
{p:kap-037.03} Three criteria decide whether a task is a candidate for outsourcing, independent of the political program that speaks for or against it in any particular case:
{p:kap-037.04} **Core arguments:**
{p:kap-037.05 t:list} - First: does the task require the state’s unique, binding final decision-making power, or can it be delivered without that power? National defense and adjudication require it. Road operation, energy supply, or health services do not – the state can finance and regulate them without operating them itself
{p:kap-037.06 t:list} - Second: does outsourcing actually produce competition among several providers, or would it merely create a private monopoly instead of a state one? An outsourced monopoly is no improvement. It only exchanges the capture attack surface from Part III.3.1 for a different one, without fixing the missing benchmark
{p:kap-037.07 t:list} - Third: does the state retain an effective oversight and sanction function, based on the same service-provider metrics already introduced in Part III.3 – time-to-decision, documented failure rate, net trust score – or does it, along with the operation, also lose the ability to judge its quality at all?
{p:kap-037.08} If all 3 criteria are met, outsourcing is not merely admissible, but consistent with the service-provider role from Part III.3: the state remains client and controller, no longer operator – and that is exactly the role that, according to this book, grounds its actual legitimacy, not the sheer amount it holds in its own hands.
### Specific Conditions That Cannot Be Theorized Away {#kap-038-specific-conditions-that-cannot-be-theorized-away}
> [ANNOTATION chapter=kap-038-specific-conditions-that-cannot-be-theorized-away level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-037-outsourcing-what-the-state-does-not-have-to-run-itself next=kap-039-power-limitation-through-competition words=75 edition=59]
{p:kap-038.01} Every state is subject to conditions that cannot be theorized away:
{p:kap-038.02 t:list} - the geopolitical situation and the security environment
{p:kap-038.03 t:list} - the territory, geography, and natural resources
{p:kap-038.04 t:list} - demographics and population structure
{p:kap-038.05 t:list} - culture, language, and historical path dependency
{p:kap-038.06} These very conditions are, at the same time, the preferred refuge of every excuse. “Geopolitical constraints” strikingly often, in political practice, explains decisions that would have been made the same way even without any constraint at all.
### Power Limitation Through Competition {#kap-039-power-limitation-through-competition}
> [ANNOTATION chapter=kap-039-power-limitation-through-competition level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-038-specific-conditions-that-cannot-be-theorized-away next=kap-040-immigration-the-entry-side-of-exit words=274 edition=59]
{p:kap-039.01} Three intellectual traditions show how competition among states can limit power:
{p:kap-039.02 t:list} - The small-states thesis of Leopold Kohr as well as of Alesina and Spolaore holds: smaller units maximize citizen benefit better than large ones.
{p:kap-039.03 t:list} - The sovereign-individual thesis of Davidson and Rees-Mogg holds: mobility disciplines the state, because citizens and capital can leave.
{p:kap-039.04 t:list} - Albert Hirschman’s exit-voice model describes emigration as an evolutionary filter between states.
{p:kap-039.05} From these 3 approaches a dilemma follows. A single global final authority, a world state, tends toward totalitarianism. Without an alternative, there is no longer any refuge where a different practice could even show itself.
{p:kap-039.06} At the same time, a handful of competing states is not enough. A few states can coordinate informally, just as a few competing companies can. Or they already share the same geographic and cultural starting conditions and therefore the same blind spots. Only a minimum number of systems – as a rule of thumb, around 100, with differing geographic, climatic, and cultural preconditions – produces genuine diversity of solutions. Without this minimum number, only the same answer repeats itself under different flags.
{p:kap-039.07} A collapse mechanism kicks in under tyranny. A state that oppresses its citizens gradually loses them to the remaining competing systems. Capital and human capital emigrate first, because they are the most mobile. This is not a separate category of failure. It is the same non-linear amplification of small insincerities that Part I.2 describes and that Part IV.8 formalizes as the chaos theory of the state. Competition among states is the mechanism through which this accumulation shows itself to the outside world, before it blows the system apart from within.
### Immigration: The Entry Side of Exit {#kap-040-immigration-the-entry-side-of-exit}
> [ANNOTATION chapter=kap-040-immigration-the-entry-side-of-exit level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-039-power-limitation-through-competition next=kap-041-necessity-test-for-state-functions words=261 edition=59]
{p:kap-040.01} So far only one side of this mechanism has been discussed: who leaves. **Exit** – Hirschman’s own model, already cited here, is in fact conceived symmetrically. Anyone who emigrates from one system almost always immigrates into another. Exit for one state is entry for another, and a competition that describes only the losers, without asking who wins and why, tells half a story.
{p:kap-040.02} Immigration is therefore not a separate policy field alongside the competition among states discussed in this section, but its other half. If emigration disciplines a system by depriving it of citizens and capital, then immigration confirms the receiving system to exactly the degree that people voluntarily prefer it to another. A state measured exclusively by its emigration rate, without accounting for its attractiveness to others, is only half tested.
{p:kap-040.03} This symmetry has a limit, and it lies with the basic tasks from Part III.3.3. Unrestricted immigration would maximize the competition mechanism from this section – the more open the borders, the purer the competition for the most attractive systems. But it runs into the real capacity limit of the internal tasks: a state whose intake capacity exceeds the ability to provide the monopoly on force, dispute resolution, and material infrastructure (Part III.2, Part III.4) equally for everyone arriving violates, at this point, the same admissibility binding it has already undertaken toward its existing citizens. The question is therefore not “open or closed,” but a test question like any other in this book: does intake capacity grow along with immigration, or is it tacitly presupposed, without itself being tested?
### Necessity Test for State Functions {#kap-041-necessity-test-for-state-functions}
> [ANNOTATION chapter=kap-041-necessity-test-for-state-functions level=3 parent=kap-033-the-state-as-a-situated-object prev=kap-040-immigration-the-entry-side-of-exit next=kap-042-material-infrastructure words=639 edition=59]
{p:kap-041.01} The previous sections of this part establish why the scope of the state should be minimized (Part III.3.1), what counts as a basic task (Part III.3.3), and by which 3 criteria the *operation* of a task can be outsourced (Part III.3.4). What has been missing so far is the prior question, in a form that can actually be applied, not merely asserted: is a concrete, newly proposed or already existing state function necessary at all – regardless of who ultimately operates it? This section does not answer this question for a specific case, but lays out the test protocol for it. It is the **basic-task test** already referenced by the STOP-criteria catalog in Part VII.9 – here spelled out in full for the first time, not merely named.
{p:kap-041.02} The test consists of 5 questions, each built from a criterion already introduced elsewhere in this book, here assembled for the first time into a single, sequentially applicable test procedure:
{p:kap-041.03 t:list} 1. **Problem binding** (Part I.4): can the function be bound to a named, concrete problem – or is it justified by a sweeping claim against which the admissibility rule already applies on its own?
{p:kap-041.04 t:list} 2. **Subsidiarity question** (Part II.3–II.5): could the individual, the economy, or the intermediate realm solve this problem even without state bindingness? Only if this question is answered no is the next step needed at all.
{p:kap-041.05 t:list} 3. **Bindingness question** (Part III.3.4, first outsourcing criterion): does the solution actually require the state’s unique, binding final decision-making power – monopoly on force, binding rule-setting – or could it be delivered without that power?
{p:kap-041.06 t:list} 4. **Testability question** (Part IV.2): can a prediction be formulated for this function whose occurrence can be tested within a named deadline – or does the function evade any success measurement from the outset?
{p:kap-041.07 t:list} 5. **Reversibility question** (Part III.3.1, retrenchment asymmetry): could the function, should it prove unnecessary or oversized, actually be taken back – or does it create, from day one, a dependency that structurally hinders a later correction?
{p:kap-041.08} If a function fails question 1, it is inadmissible, regardless of everything else. If question 2 is answered yes, the state is not the right level – the problem belongs in the intermediate realm or the economy, not in this chapter. If a function fails question 3, it may still be a legitimate state task, but is no reason for the state to operate it itself, rather a case for the outsourcing criteria from Part III.3.4. Questions 4 and 5 are ongoing tests, not one-time decisions: a function that passes both at the time of its introduction can nonetheless fail them years later, if circumstances change without the testing deadline being renewed.
{p:kap-041.09} This test has a deliberately limited scope, which this book does not conceal. It tests whether an *individual function* is necessary within an already existing state. It does not answer the prior, more fundamental question of whether a state as an institution is necessary at all, as against pure market and intermediate-realm coordination – the question that Part VII.4.5 only references via the anarcho-capitalist critique, without testing it with this book’s own instruments. This deeper test is deliberately not carried out here, but marked as a structural gap: a complete necessity test for the state as such would need its own test protocol, applied to many cases, not a single section. That is a task for the ongoing work at github/finkeissen, not for this minimum entry point – here only the starting point for it – here only the starting point is set, for the same reason Part I.5 makes testing instead of theory the program of this book in the first place: a claim without an applicable test protocol is exactly the kind of unnamed generalization that Part I.4 rejects – even when it reads “the state is necessary” or “the state is unnecessary.”
## Material Infrastructure {#kap-042-material-infrastructure}
> [ANNOTATION chapter=kap-042-material-infrastructure level=2 parent=kap-018-ordering-structures-of-the-state prev=kap-041-necessity-test-for-state-functions next=kap-043-concession-instead-of-self-operation words=160 edition=59]
{p:kap-042.01} Alongside epistemic infrastructure and law, a state also needs physical infrastructure – energy, communication, information. This section supplies a simple test for it, the **leverage test**: how much damage results if a single physical channel is controlled or switched off?
{p:kap-042.02} Energy, transport, communication, water, and digital networks form the **material infrastructure**. It is the physical precondition on which all the other ordering levels can even operate. Without electricity, without roads, and without functioning networks, neither an economy nor an epistemic infrastructure can work.
{p:kap-042.03} Its relationship to nature is clearly ordered. Nature is the non-negotiable given: resources, thermodynamics, geography. Material infrastructure is humanity’s specific, historically grown response to it. It is clearly distinguished from epistemic infrastructure: one is material, the other informational.
{p:kap-042.04} This distinction has an important consequence. Whoever controls material infrastructure also controls the epistemic one, in an emergency. Switching off energy and communication networks needs no admissibility rule, only a switch. This dependency is regularly underestimated in security debates.
### Concession Instead of Self-Operation {#kap-043-concession-instead-of-self-operation}
> [ANNOTATION chapter=kap-043-concession-instead-of-self-operation level=3 parent=kap-042-material-infrastructure prev=kap-042-material-infrastructure next=kap-044-the-leverage-test words=178 edition=59]
{p:kap-043.01} Material infrastructure is the domain where the outsourcing criteria from Part III.3.4 are most frequently actually applied – energy providers, rail operators, network operators are, in many states, long since run under concession, not by the state itself. The 3 criteria apply directly here. First: operating a power line does not require state final decision-making power, unlike regulating it. Second: real competition arises only where several independent operators actually compete for the same service – a concessioned monopoly is no improvement over a state one. Third: the state must retain the oversight function, otherwise, along with the operation, it also loses the ability to judge its quality.
{p:kap-043.02} Precisely with the third of the 3 criteria, a peculiarity of this domain shows up that Part III.3.4 does not capture in its general form: oversight of material infrastructure is only as good as the physical access it retains. A regulator allowed to inspect a network operator’s books, but unable, in an emergency, to access redundant lines of its own, does not hold effective oversight. It holds only a formal one.
### The Leverage Test {#kap-044-the-leverage-test}
> [ANNOTATION chapter=kap-044-the-leverage-test level=3 parent=kap-042-material-infrastructure prev=kap-043-concession-instead-of-self-operation next=kap-045-moderation-as-a-principle words=182 edition=59]
{p:kap-044.01} For the state, therefore: whether it operates material infrastructure itself or only concessions it changes little about the actual diagnosis. In both cases it holds the de facto leverage over technical enforcement that Part IV.2 demands. This holds regardless of what the admissibility rules formally prescribe. Whoever owns the line, in the end, also owns the veto.
{p:kap-044.02} This insight has an uncomfortable consequence for any reform debate that focuses solely on rules and institutions. Even the most careful admissibility architecture remains ineffective if a single actor controls the physical channels through which that architecture is even communicated and enforced. From this follows a simple test, parallel to the one developed in Part III.2.3 for the dual role of law: anyone who wants to be robust against abuse of power must ask not only what the written rules provide. They must also ask how many mutually independent physical routes exist through which information, energy, and communication can actually flow. A single channel is always also a single point of attack – regardless of how good the rules are that formally watch over it.
## Moderation as a Principle {#kap-045-moderation-as-a-principle}
> [ANNOTATION chapter=kap-045-moderation-as-a-principle level=2 parent=kap-018-ordering-structures-of-the-state prev=kap-044-the-leverage-test next=kap-046-exercises words=427 edition=59]
{p:kap-045.01} Chapter III closes with a principle that cuts across all the ordering levels treated so far: moderation not as weakness, but as an independent steering principle against extremes in both directions – the same balance that Part V.2 takes up again as a failure mode.
{p:kap-045.02} This section names a pattern that recurs repeatedly in the preceding sections but was never itself made the subject: almost every mechanism in this book has 2 opposite failure modes, not one. The admissible zone lies between them.
{p:kap-045.03} The lean state from Part III.3.1 is one example: too much state leads to bloat, too little state to underprovision of public goods (Part V.5). The minimum number of competing systems from Part III.3.6 is a second example: too few states coordinate informally and effectively cancel out competition. Infinitely many tiny units, by contrast, would no longer be logistically capable of acting. The relationship between mercy and rigidity from Part V.2 is a third: cheap mercy covers rule-breaking. Pure rigidity without any mercy breaks on its own inability to recognize exceptions. The outsourcing criteria from Part III.3.4 belong here too: operating everything through the state loses the competitive advantage from Part III.3.6. Outsourcing everything loses the final decision-making power that these same criteria specifically do not allow the state to give up.
{p:kap-045.04} This recurrence is not a coincidence. It can be formulated as its own testing rule: wherever a mechanism in this book has 2 opposite failure modes, the admissible zone lies between them – never at either extreme. Moderation, in this sense, is not a virtue in the classical, Aristotelian sense, not an inner disposition of the right middle. It is a structural finding: extreme values, at the margins of almost every mechanism treated here, are already flawed by construction – regardless of who advocates them or how well intentioned they are.
{p:kap-045.05} Honestly, this rule also applies to the book itself, not only to its subject matter. Testing, too, can be overdone: an institution that tests every decision until none is ever made any longer has not taken testing more seriously than one that does not test at all. It has merely achieved a new form of underprovision (Part V.5), this time through paralysis rather than inaction. Exit, too, can be overdone: an individual who avoids every commitment solely because it hampers exit loses exactly the intermediate-realm structures (Part II.5) that make commitment valuable in the first place. Moderation is thus not a compromise between this book’s principles and a more moderate alternative. It is the consistent application of these principles to themselves.
## Exercises {#kap-046-exercises}
> [ANNOTATION chapter=kap-046-exercises level=2 parent=kap-018-ordering-structures-of-the-state prev=kap-045-moderation-as-a-principle next=kap-047-interactions-within-society words=140 edition=59]
{p:kap-046.01 t:list} - A parliament passes a law that explicitly applies only to citizens whose surname begins with A through M – officeholders are by definition exempt from the regulation. Apply the dual-role test from Part III.2.3: exactly what does this law fail on, even though it formally applies to “everyone”?
{p:kap-046.02 t:list} - A ministry declares chess clubs, breathing exercises, and static electricity to be basic tasks of the state and sets up its own federal agency for each. Apply the necessity test from Part III.3.8: which of the 5 questions does it fail first?
{p:kap-046.03 t:list} - A country privatizes its only power line to a company owned by the head of government’s cousin and calls this “concession instead of self-operation.” Apply the leverage test from Part III.4.2: exactly what has changed about the actual risk through the privatization – and what has not?
# Interactions Within Society {#kap-047-interactions-within-society}
> [ANNOTATION chapter=kap-047-interactions-within-society level=1 parent=- prev=kap-046-exercises next=kap-048-individual-leftrightarrow-economy words=161 edition=59]
{p:kap-047.01} The previous chapters treated components and ordering structures individually. In reality they never act individually. This chapter shows what happens when 2 or more building blocks meet – often with consequences that none of the building blocks alone would have produced. For advisors and staffs, this chapter is the book’s actual working tool, because here it becomes visible where a measure plausible in one domain acts unintentionally in another.
{p:kap-047.02} This part is the actual heart of the volume. It shows how the components introduced in Part II and the ordering structures introduced in Part III act upon one another. None of the following interactions is meant purely additively – each describes its own field of tension that goes beyond merely naming the two poles. Among these 12 interactions, Part IV.2 (state $\leftrightarrow$ research program) is structurally the most important: it is the point at which the book’s title – testing instead of theory – must be redeemed concretely, not merely asserted.
## Individual $\leftrightarrow$ Economy {#kap-048-individual-leftrightarrow-economy}
> [ANNOTATION chapter=kap-048-individual-leftrightarrow-economy level=2 parent=kap-047-interactions-within-society prev=kap-047-interactions-within-society next=kap-049-state-leftrightarrow-research-program words=405 edition=59]
> [ANNOTATION gap: R5-STA-04 Digital capital flight added to individual-economy interaction. (ed. 67)]
> [ANNOTATION gap: R6-STA-04 Capital-flight hedge shortened to 'a tendency'. (ed. 70)]
{p:kap-048.01} Chapter IV begins with probably the best-researched interaction: how individual decisions and economic structures shape each other. It also serves here as a model example of how the following, less familiar interactions are to be read.
{p:kap-048.02} This interaction is the engine of the capacity to exit. Without it, the disciplining of the state through competition claimed in Part III.3.6 remains unfounded, because exit presupposes economic capacity to act.
{p:kap-048.03} Individual productivity is the precondition for real, not merely formal, capacity to exit. Anyone who produces nothing also cannot freely choose a different place or a different community. This raises an important question: how does the economy prevent the state from becoming the sole provider? This avoidance of dependency is the counterpart to Part III.3. Property and earning capacity form the material basis of individual sovereignty here.
{p:kap-048.04} A good small-scale test is consumer sovereignty. Anyone who cannot freely choose what they buy certainly cannot freely choose where they live. Economic disenfranchisement usually precedes political disenfranchisement, not the other way around.
{p:kap-048.05} Division of labor and specialization increase the material basis of sovereignty. At the same time they create dependence on trading partners. This interaction can therefore structurally never be resolved one-sidedly. It can only be balanced.
{p:kap-048.06} Economic productivity is more here than merely a means to the capacity to exit. It is an independent expression of the coherence of thinking, feeling, saying, and doing that Part I.1 describes. Anyone who produces what they believe is right lives sincerity economically, not only morally. One might call this “individual fulfillment.”
{p:kap-048.07} This interaction also has a failure case. An economy that rewards dependence instead of productivity – welfare benefits without an activation logic, subsidy chains with no end date – undermines exactly the capacity to exit it is supposed to support. This is not a marginal consequence of bad policy. It is the economic mirror of the paternalism trap that Part II.3 describes.
{p:kap-048.08} A simple indicator helps recognize this failure case early, before it shows up in statistics. Consider the share of a welfare benefit that is tied to a counter-performance, a time limit, or a means test, against the share that continues indefinitely and untested. If the latter systematically rises over time, the economy shifts from activation to provision, without this shift ever having been named as its own political decision. It happens additively, budget year by budget year, and precisely for that reason it remains invisible for so long.
## State $\leftrightarrow$ Research Program {#kap-049-state-leftrightarrow-research-program}
> [ANNOTATION chapter=kap-049-state-leftrightarrow-research-program level=2 parent=kap-047-interactions-within-society prev=kap-048-individual-leftrightarrow-economy next=kap-050-individual-leftrightarrow-state words=428 edition=59]
{p:kap-049.01} This interaction is not just one of 12 equally ranked ones – it is the most important in the whole book, as the preface already announces. It decides whether classical state theory can actually be replaced by testing, or fails on a remainder of normativity.
{p:kap-049.02} This is the central interaction of the volume. Here what Part I.5 only announces becomes concrete. It is not the epistemic infrastructure in general that binds the state, but the research program with its 2 operational instruments, the admissibility rules and the STOP conditions. The AI enforces this binding technically as an MMS-like layer, as Part III.1.1 describes.
{p:kap-049.03} State action is bound to admissibility and STOP conditions. This means: every state measure must be traceable back to a tested, publicly inspectable body of data. This binding becomes concrete. Every state measure, every law, and every intervention must be bound to a named, testable problem, as Part I.4 requires. If this binding is missing, STOP applies, regardless of how the measure later turns out.
{p:kap-049.04} From this follows a concrete function test in place of a legitimation theory. The question is no longer: was this government lawfully installed? The question is: does this concrete action comply with the STOP conditions, or is it actually aborted upon a rule violation?
{p:kap-049.05} State measures are thereby treated like tested hypotheses. Every state intervention is formulated as a hypothesis with an explicit, expected prediction, a **prediction**. If this prediction fails to materialize, or the opposite occurs, revision or STOP applies. This makes “testing instead of theory” concretely measurable, rather than merely asserted.
{p:kap-049.06} A duty of transparency becomes a precondition for legitimacy. It replaces the classical legitimation myth from Part I.5. An intervention is legitimate only within a tested body of data.
{p:kap-049.07} If the state detaches itself from this binding, the systemic error occurs that Part V.3 describes. This interaction thus also describes *what* Part V.3 is measured against.
{p:kap-049.08} A particularly revealing test case of this interaction is how a government handles its own refuted policy. A government that introduces a measure with an explicit prediction and later publicly, unprompted, and without embellishment acknowledges that this prediction has been refuted fulfills the STOP binding in the full sense. A government that lets the same measure quietly expire, without ever mentioning the original prediction again, may never formally have broken the binding to the epistemic infrastructure, but has factually undermined it. The difference lies not in the outcome of the measure, but in the willingness to treat one’s own failure in the same public arena in which success was previously promised.
## Individual $\leftrightarrow$ State {#kap-050-individual-leftrightarrow-state}
> [ANNOTATION chapter=kap-050-individual-leftrightarrow-state level=2 parent=kap-047-interactions-within-society prev=kap-049-state-leftrightarrow-research-program next=kap-051-intermediate-realm-leftrightarrow-state words=329 edition=59]
> [ANNOTATION gap: R5-STA-05 Balanced classification of victim culture, flagged as hypothesis/tendency. (ed. 67)]
> [ANNOTATION gap: R6-STA-03 Victim-culture hedging condensed; tendencies, not evidence. (ed. 70)]
{p:kap-050.01} This section makes concrete what Part II.3 justified abstractly: the relationship between the individual citizen and the state, now considered as an interaction rather than a one-sided list of duties.
{p:kap-050.02} A tension exists between individual mercy and the state’s duty to protect. The state can enable the individual, or it can create dependency in them. Education should be understood here as a tool for self-orientation, not as an educational mandate.
{p:kap-050.03} “Duty to protect” is the most frequently abused formula of this interaction. In practice it justifies more paternalism than actual protection, because no one demands that the success of that protection also be measured.
{p:kap-050.04} As the counterpart to the mercy from Part II.3, this book describes **incapacitation structures**: overregulation, nanny-state overprotection, moral rather than functional education, victim-identity politics as covert disenfranchisement. Mercy grants the individual room for their own mistakes. Incapacitation takes away, in the name of care, the opportunity to learn from those mistakes.
{p:kap-050.05} This interaction can be described as a **citizen-strength cycle**, a loop of 7 steps:
{p:kap-050.06 t:list} 1. Prosperity produces passivity.
{p:kap-050.07 t:list} 2. Passivity weakens civil-society participation.
{p:kap-050.08 t:list} 3. Weakened participation weakens control over the state.
{p:kap-050.09 t:list} 4. Weakened control allows state overreach.
{p:kap-050.10 t:list} 5. State overreach eventually produces a crisis.
{p:kap-050.11 t:list} 6. Only this crisis reactivates civic resistance, and the cycle settles into a new, usually narrower, equilibrium.
{p:kap-050.12 t:list} 7. The new equilibrium is nearly never identical to the starting point before the state’s overreach. As a rule, a remainder of the additional powers persists, because taking them back itself again requires active, organized participation, while their continuation requires only passivity. The cycle is therefore not a closed curve that returns to its starting point, but a spiral with a structural tendency outward, toward more state.
{p:kap-050.13} This cycle does not, however, close itself automatically. Without the connection to the state that Part II.5 describes, the civil-society stage of the loop is the first to atrophy. Citizen strength and the intermediate realm are structurally the same resource, only viewed from 2 different interactions.
## Intermediate Realm $\leftrightarrow$ State {#kap-051-intermediate-realm-leftrightarrow-state}
> [ANNOTATION chapter=kap-051-intermediate-realm-leftrightarrow-state level=2 parent=kap-047-interactions-within-society prev=kap-050-individual-leftrightarrow-state next=kap-052-society-leftrightarrow-state words=302 edition=59]
{p:kap-051.01} Here the subsidiarity principle from Part II.5 becomes a concrete interaction: exactly where does state action displace civil-society structures, and where does it actually complement them?
{p:kap-051.02} This interaction is the practical touchstone for the problem binding that Part II.5 claims. Every state takeover of a function carried by civil society must name a problem that the intermediate realm itself could not solve, not merely one that the state could solve.
{p:kap-051.03} The rule here is: intermediate realm first, state only subsidiarily. There is, however, a danger that civil-society structures are displaced by state expansion. Subsidiarity is praised in Sunday speeches and sacrificed first in budget negotiations. The test of this interaction is therefore not the rhetoric. It is the question of which institution loses its budget when in doubt.
{p:kap-051.04} A telling indicator is the direction of financing. If the state funds the intermediate realm, say through grants or tax advantages, subsidiarity remains intact. If, by contrast, it obligates it, say through requirements, certifications, or reporting duties, funding tips over into control. On the budget itself, visibly, nothing changes.
{p:kap-051.05} A second, more subtle indicator lies in the language of the reporting duty itself. As long as a funded organization reports on *its own* effect, subsidiarity remains fundamentally preserved. If, however, the funding demands a report in the categories and metrics the state itself prescribes, interpretive authority over the success of one’s own work migrates from the intermediate realm to the state, even before a single euro of funding is ever withheld. Control thus does not begin only with sanction, but already with the language in which success is allowed to be discussed. So the creeping nationalization from Part II.5 becomes measurable. It is no longer an abstract danger, but can be read off the share of civil-society tasks that persist only against state requirements.
## Society $\leftrightarrow$ State {#kap-052-society-leftrightarrow-state}
> [ANNOTATION chapter=kap-052-society-leftrightarrow-state level=2 parent=kap-047-interactions-within-society prev=kap-051-intermediate-realm-leftrightarrow-state next=kap-053-ai-robotics-leftrightarrow-state words=436 edition=59]
{p:kap-052.01} A broader perspective than the previous sections: not only the individual or the intermediate realm, but society as a whole in exchange with the state – with all the feedback loops that individual building blocks alone do not make visible.
{p:kap-052.02} The 3 preceding dyads – individual, intermediate realm, and implicitly also economy, each in relation to the state – are conceived pairwise. This section considers the 3 components from Part II together, as *society*, and asks what shows up at the aggregate level that cannot be read off from the individual relationships alone.
{p:kap-052.03} Society, in this book, is not an additional building block alongside individual, economy, and intermediate realm, but their emergent sum – the same hierarchy Part II.1 introduces, here considered at the aggregate level. The difference from the individual dyads is not merely quantitative. A state can act correctly toward every individual citizen and nonetheless become illegitimate toward society as a whole, if the sum of its individual decisions undermines a trust that forms and is lost not individually but only collectively.
{p:kap-052.04} This interaction runs in both directions. The state shapes society through law, material infrastructure (Part III.4), and epistemic infrastructure (Part III.1) – it lays the tracks along which societal action takes place at all. Conversely, society disciplines the state, but not through the sum of individual exit decisions alone, rather through something that exists only collectively: an alert public that actually watches whether one power encroaches on another (Part III.3), and a shared expectation that rule violations have consequences.
{p:kap-052.05} Exactly here lies an aggregation problem that the individual dyads do not make visible. Collective observation of state action is a public good in Olson’s sense (Part VII.8.13): every individual benefits from a vigilant society, but no one individually has a sufficient incentive to bear the costs of vigilance themselves. A society made up entirely of individuals capable of exiting is therefore not yet a vigilant society. Capacity to exit is a necessary but not a sufficient condition for the citizen strength to which Part III.3 ties the separation of powers.
{p:kap-052.06} From this aggregation problem follows a warning that goes beyond the individual dyads: structures that formally apply to every individual can nonetheless atrophy at the societal level – not because they are abolished, but because their collective use fails to occur, or because a tacit practice establishes itself of deliberately circumventing them. This erosion is hard to distinguish from outside from formal continuity: the law stands unchanged in the statute book, while society, in everyday practice, has long since stopped demanding it. Part V.7 turns this pattern into its own failure mode.
## AI & Robotics $\leftrightarrow$ State {#kap-053-ai-robotics-leftrightarrow-state}
> [ANNOTATION chapter=kap-053-ai-robotics-leftrightarrow-state level=2 parent=kap-047-interactions-within-society prev=kap-052-society-leftrightarrow-state next=kap-054-economy-leftrightarrow-nature-leftrightarrow-epistemic-infra words=509 edition=59]
{p:kap-053.01} New in this edition: a dedicated interaction for technologies that simultaneously strengthen testability and enable control. Which side prevails is decided by the same safeguards against capture that Part III.1 and Part V.1 already introduce – not by the technology itself.
{p:kap-053.02} This dyad is not an additional topic, but a sharpening of the dual-use tension from Part III.1.4: the same capability that enables testability also enables control. 5 concrete consequences – two opportunities, three risks – show how closely the two are linked.
{p:kap-053.03} On the opportunity side, AI first strengthens the verifiability that Part IV.2 demands of every state measure. Prediction and admissibility testing were previously often a claim without a technical means of redeeming it. Automated evaluation makes them practicable at scale for the first time – including the usage-quota measurement demanded in Part V.7, which would be barely feasible by hand. Second, AI lowers the cost of exit. Automated translation, administration, and coordination make both individual emigration and the network states mentioned in Part VI.5 practically more realistic than they would be without these tools – a concrete, technical strengthening of the competition mechanism from Part III.3.6.
{p:kap-053.04} On the risk side stands, first, exactly the flip side of the same capability: surveillance without friction loss. Historically, abuse of power was always also limited by the cost of its own enforcement – officials had to be persuaded, soldiers had to be commanded, and people could refuse. Autonomous enforcement through robotics no longer needs this persuasion. It removes a brake that was never written into any constitution, but that nonetheless worked historically.
{p:kap-053.05} Second, robotics changes the economic basis on which the capacity to exit from Part IV.1 rests. If machines take over a growing share of value creation, what economic productivity as an expression of individual coherence can even mean changes as well. A state-distributed basic income from a robot tax may become necessary, but it reproduces, on a civilizational scale, exactly the paternalism trap from Part II.3: whoever depends economically on the state instead of producing themselves gradually loses the very capacity to exit that this dependency was supposed to offset.
{p:kap-053.06} Third, AI capabilities scale with capital and data to a degree that can undermine the competition among states itself. The minimum-number thesis from Part III.3.6 – genuine diversity needs at least around 100 competing systems – presupposes that the decisive infrastructure remains accessible to a sufficient number of actors. If frontier AI can only be operated by a handful of actors at all, the situation structurally approaches the world-state dilemma from Part III.3.6 – a few AI powers instead of many competing states, regardless of how many states formally continue to exist.
{p:kap-053.07} All 5 points share the same structure: they are not separate opportunities and risks, but 2 sides of the same underlying capability. Which side prevails is not decided by the technology, but by the same 3 safeguards that Part III.1.4 already names – plurality of bodies, public documentation, sunset clauses – here applied to the societal level as a whole, not only the intra-state level.
## Economy $\leftrightarrow$ Nature $\leftrightarrow$ Epistemic Infrastructure {#kap-054-economy-leftrightarrow-nature-leftrightarrow-epistemic-infra}
> [ANNOTATION chapter=kap-054-economy-leftrightarrow-nature-leftrightarrow-epistemic-infra level=2 parent=kap-047-interactions-within-society prev=kap-053-ai-robotics-leftrightarrow-state next=kap-055-competition-among-states-leftrightarrow-global-commons words=304 edition=59]
{p:kap-054.01} An interaction with 3 rather than 2 participants: how economic action, physical boundary conditions, and the admissibility rules from Part III.1 limit one another – especially relevant for climate and resource questions.
{p:kap-054.02} The order of the 3 poles in this interaction is not arbitrary. Nature is the given. Material infrastructure from Part III.4 is the response to it. Economy is the subsequent use. This section describes where this given-response-use relationship remains visible or invisible.
{p:kap-054.03} Market prices are an incomplete signal for ecological limits. The epistemic infrastructure plays an important role in making visible external effects that the market alone does not show. Public goods such as climate, pandemics, or large-scale risks remain, to this day, an unresolved hard case.
{p:kap-054.04} That market prices only incompletely signal ecological limits is not a market failure. It is a politically willed omission. Every externality that is not priced in is a subsidy to whoever causes it.
{p:kap-054.05} The given-response-use chain has a fourth, often overlooked point. Whoever controls the material infrastructure between nature and economy, as Part III.4 describes, factually also controls which external effects become visible at all. The veto does not sit with market price formation. It sits one level earlier, with the conduit.
{p:kap-054.06} This shift of the veto has a practical consequence for any climate policy that relies solely on pricing instruments. A CO$_2$ price can only make external effects visible to the extent that the underlying measurement data are themselves freely accessible, unmanipulated, and complete. Where the material infrastructure through which this data is collected lies in the hands of a single actor, state or private, every price remains only as honest as the measurement basis it rests on. Pricing external effects without independent measurement authority is therefore not a complete mechanism, but only half the answer to the control problem described in Part III.4.
## Competition Among States $\leftrightarrow$ Global Commons {#kap-055-competition-among-states-leftrightarrow-global-commons}
> [ANNOTATION chapter=kap-055-competition-among-states-leftrightarrow-global-commons level=2 parent=kap-047-interactions-within-society prev=kap-054-economy-leftrightarrow-nature-leftrightarrow-epistemic-infra next=kap-056-chaos-theory-of-the-state words=214 edition=59]
{p:kap-055.01} This section leaves the level of the individual state and asks what happens when several states compete with one another, while some problems – climate, pandemics, the open seas – can only be solved jointly.
{p:kap-055.02} Competition disciplines individual states. But it does not automatically solve global coordination problems. For genuine commons goods, a supra-state authority is therefore needed, without that authority itself tipping over into a world state.
{p:kap-055.03} Exactly here lies a circularity problem. The supra-state authority meant to manage genuine commons goods is controlled by exactly the states it is supposed to discipline. This book does not resolve this circularity problem. It states it openly in Part VI.4.
{p:kap-055.04} One possible, if incomplete, way out lies in nesting several, each limited, supra-state authorities instead of a single global final authority. A regime responsible exclusively for a single commons good, say for climate stability or for early warning of pandemics, can be tested more easily against a single, clearly measurable prediction than an institution with universal jurisdiction. If this narrow authority fails its own prediction, its mandate is also more easily revoked, because it was narrowly enough defined from the start to be capable of failing at all. This does not resolve the circularity problem, it only shrinks the area on which it can act.
## Chaos Theory of the State {#kap-056-chaos-theory-of-the-state}
> [ANNOTATION chapter=kap-056-chaos-theory-of-the-state level=2 parent=kap-047-interactions-within-society prev=kap-055-competition-among-states-leftrightarrow-global-commons next=kap-057-evolution-path-dependency-decay words=213 edition=59]
{p:kap-056.01} The non-linear amplification of small deviations from Part I.2 is transferred here to entire states: why small institutional errors can act not proportionally but abruptly.
{p:kap-056.02} Small systemic insincerities amplify non-linearly, just as with a single person. Part I.2 describes this error-accumulation model for individuals. It can be transferred to state actors.
{p:kap-056.03} One decisive difference remains, however. A state can shift the costs of its micro-errors onto citizens who did not cause them. State error accumulation is therefore structurally more consequence-free for those responsible than individual error accumulation.
{p:kap-056.04} This consequence-freedom, however, has an outer limit. Shifting costs onto those affected only works for as long as they cannot avoid it. Competition among states from Part III.3.6 is the mechanism through which accumulated micro-errors do eventually get visible, external consequences, even if no one is liable internally.
{p:kap-056.05} This external visibility, however, has a time lag that can itself become a problem. Capital and mobile citizens often react only once error accumulation has already reached a late stage, because emigration itself incurs costs that presuppose a certain threshold of dissatisfaction. Competition among states therefore does not act like an early smoke detector, but more like a late fire alarm: it reliably goes off, but often only once a significant part of the damage has already occurred.
## Evolution, Path Dependency & Decay {#kap-057-evolution-path-dependency-decay}
> [ANNOTATION chapter=kap-057-evolution-path-dependency-decay level=2 parent=kap-047-interactions-within-society prev=kap-056-chaos-theory-of-the-state next=kap-058-crises-as-test-cases words=227 edition=59]
{p:kap-057.01} States rarely change through a single major rupture, but through many small, path-dependent steps. This section shows why earlier decisions constrain later options – even once the original reasons have long since ceased to apply.
{p:kap-057.02} In his “theory of decay,” Leopold Kohr formulates a radical thought: size itself is a cause of institutional decline. The larger a system becomes, the more vulnerable it becomes. Path dependency limits the reach of every reform. Earlier decisions determine which later decisions are even still possible.
{p:kap-057.03} Decay is therefore the normal case, not the exceptional state, of systems. The language involved is striking. Decay is almost never named as decay by those decaying. Instead it is called “adaptation,” “reform,” or “modernization.” This renaming is itself part of the decay mechanism. It is not merely a description of it from outside.
{p:kap-057.04} One reason for this linguistic concealment lies in the structure of responsibility itself. Anyone who names decay must also name who is responsible for it. Anyone who instead speaks of adaptation or reform can present the same development as an active accomplishment, even if it is in truth a mere reaction to prior failure. The renaming is therefore no accident of political rhetoric, but a predictable consequence of the moral language described in Part I.3 as the preferred escape route from testing, here transferred from the individual to the institutional level.
## Crises as Test Cases {#kap-058-crises-as-test-cases}
> [ANNOTATION chapter=kap-058-crises-as-test-cases level=2 parent=kap-047-interactions-within-society prev=kap-057-evolution-path-dependency-decay next=kap-059-individual-rightarrow-local-rightarrow-regional-rightarrow-n words=378 edition=59]
> [ANNOTATION gap: R5-STA-06 Black swans added as crisis test cases. (ed. 67)]
{p:kap-058.01} A core idea that recurs throughout the book: a system’s true maturity shows not in normal operation, but under pressure. This section turns that observation into a testing instrument rather than merely stating it.
{p:kap-058.02} Whether a crisis actually marks a change of system or merely a reshuffling of the same posts cannot be read off the self-description of those involved. For that, a test question is needed that works independently of the actors’ rhetoric.
{p:kap-058.03} Pandemics, wars, and economic shocks are a stress test for this book’s entire architecture. Crises reveal whether epistemic infrastructure and state actually remain separate. Does the system lie when it is under pressure?
{p:kap-058.04} In practically every major crisis of the last 100 years, exceptional powers were granted that outlived the crisis. The real test is therefore not whether a crisis justifies exceptions. The test is whether those exceptions were ever taken back again.
{p:kap-058.05} For everyday use, a 3-question test can be derived from this:
{p:kap-058.06 t:list} 1. Was there actually a nameable anomaly, i.e. visible contradictions that had accumulated beforehand? Or is an event simply called a “turning point” without such a problem context being present?
{p:kap-058.07 t:list} 2. Has the category by which judgment is made actually changed? Or has only who occupies the top post changed, while the same standards continue to apply? A mere personnel change is not crisis management, even if it calls itself that.
{p:kap-058.08 t:list} 3. Can a genuine STOP condition for the old practice be named, i.e. the point at which it recognizably ceases to apply? Or is the old practice simply declared invalid, without naming exactly what it failed on?
{p:kap-058.09} Anyone who can answer all 3 questions with yes has good reason to speak of genuine crisis management. In purely personnel reshuffles without a demonstrable change of category, the second question usually already fails.
{p:kap-058.10} The value of this 3-question test lies precisely in its simplicity. It requires no deeper ideological positioning to be applied. It can be applied to any crisis, regardless of which political direction benefits from it. That is exactly what makes it a rare example of a genuinely neutral testing instrument in the sense of Part I.5: it does not ask whether a crisis response benefits a sympathetic or unsympathetic actor, only whether it satisfies the 3 named conditions.
## Individual $\rightarrow$ Local $\rightarrow$ Regional $\rightarrow$ National $\rightarrow$ Global {#kap-059-individual-rightarrow-local-rightarrow-regional-rightarrow-n}
> [ANNOTATION chapter=kap-059-individual-rightarrow-local-rightarrow-regional-rightarrow-n level=2 parent=kap-047-interactions-within-society prev=kap-058-crises-as-test-cases next=kap-060-exercises words=225 edition=59]
{p:kap-059.01} Chapter IV closes with the question of whether the same interactions work the same way at every scale – or whether new effects emerge in the transition from local to global that were not visible at any smaller scale.
{p:kap-059.02} The mechanisms described in this book act differently at different levels, starting with the individual – a single exit decision, a single admissibility test – up to the global level. No level may unreflectively take over the state’s role as final authority.
{p:kap-059.03} When in doubt, every level claims for itself to be the final authority. Local politics invokes closeness to citizens. National politics invokes sovereignty. Global politics invokes universality. None of these invocations, however, is a test. All are claims of competence.
{p:kap-059.04} A possible testing standard therefore does not lie in the level itself, but in the fit between the size of the problem and the level of decision. A problem whose causes and effects play out entirely within a municipality belongs at the local level, regardless of how convincingly the national level justifies its own jurisdiction. A problem whose effects reach across state borders, such as climate or pandemics, structurally belongs at a higher level, even if the local level makes the strongest closeness argument. Fit, not the rhetoric of the respective level, is the only standard compatible with the problem binding from Part I.4.
## Exercises {#kap-060-exercises}
> [ANNOTATION chapter=kap-060-exercises level=2 parent=kap-047-interactions-within-society prev=kap-059-individual-rightarrow-local-rightarrow-regional-rightarrow-n next=kap-061-failure-modes-in-the-state words=135 edition=59]
{p:kap-060.01 t:list} - An agency deploys the same AI instance to draft a new tax law, to check compliance with it, and to enforce violations directly – “everything from a single source, for efficiency.” Apply Part IV.6: which of the separations named there falls away here, and what concretely follows from that?
{p:kap-060.02 t:list} - A state builds a single, central “exit door” for the whole country – and staffs it with exactly the ministry that decides who is allowed to use it. Where, in Part IV.3 and Part V.4, does this construction’s design flaw lie?
{p:kap-060.03 t:list} - During a flood, a government suspends all term limits “until the water recedes again” – without naming a water level at which that applies. Apply the three-question test for genuine crises from Part IV.11: which of the 3 questions remains unanswered here?
# Failure Modes in the State {#kap-061-failure-modes-in-the-state}
> [ANNOTATION chapter=kap-061-failure-modes-in-the-state level=1 parent=- prev=kap-060-exercises next=kap-062-capture-of-epistemic-infrastructure words=72 edition=59]
{p:kap-061.01} After 3 chapters on architecture, the counter-check follows here: what do states actually fail on? The 9 following failure modes are not an exhaustive list of every conceivable state failure, but the patterns that follow most directly from the architecture developed in Chapters I–III. Anyone who reads only one of these chapters should read this one – it is the fastest way to understand the architecture through real examples rather than definitions.
## Capture of Epistemic Infrastructure {#kap-062-capture-of-epistemic-infrastructure}
> [ANNOTATION chapter=kap-062-capture-of-epistemic-infrastructure level=2 parent=kap-061-failure-modes-in-the-state prev=kap-061-failure-modes-in-the-state next=kap-063-dual-failure-mercy-vs-rigidity words=336 edition=59]
{p:kap-062.01} The first and most important of the 9 failure modes, already announced in Part I.4: whoever hijacks the admissibility rules controls the definition of truth itself. This section names 6 concrete sources of power through which capture actually occurs.
{p:kap-062.02} This is the central risk of the entire architecture. Part I.4 already marks it as the architectural starting point. Whoever hijacks the rules thereby controls the definition of truth itself.
{p:kap-062.03} Capture resistance should therefore consist of structural refusal, not merely a warning. The admissibility rules should explicitly reject typical illegitimate transfers, such as structure as proof of truth or success as after-the-fact justification. This way capture can be prevented, rather than being recognized only afterward, through its consequences.
{p:kap-062.04} **Capture** operates concretely through 6 sources of power, not only abstractly:
{p:kap-062.05 t:list} - mandate – formal jurisdiction
{p:kap-062.06 t:list} - money – funding and dependency
{p:kap-062.07 t:list} - knowledge – interpretive authority over technical questions
{p:kap-062.08 t:list} - networks – informal access and patronage in appointments
{p:kap-062.09 t:list} - threat of force – sanctioning power
{p:kap-062.10 t:list} - charisma – personal persuasiveness beyond the substantive question
{p:kap-062.11} A capture resistance that secures only one of these 6 sources leaves the remaining 5 open. A consequence follows from this for the admissibility rules: a testing architecture that controls only formal jurisdiction, but leaves funding sources, network dependencies, or charismatic individuals unregulated, has not prevented capture. It has only shifted it to the cheapest remaining channels.
{p:kap-062.12} A practical consequence follows from this for the design of every admissibility architecture. It should be tested and documented separately for all 6 sources of power from the start, not only for formal jurisdiction, which is the easiest to regulate. Anyone who wants to protect an institution from capture should therefore regularly ask: through which of the 6 channels – mandate, money, knowledge, networks, threat of force, charisma – would a hostile actor gain influence most cheaply today? This question is uncomfortable, because it rarely allows an unambiguous answer. That is exactly what makes it a useful testing instrument, precisely because it can never be conclusively closed.
## Dual Failure: Mercy vs. Rigidity {#kap-063-dual-failure-mercy-vs-rigidity}
> [ANNOTATION chapter=kap-063-dual-failure-mercy-vs-rigidity level=2 parent=kap-061-failure-modes-in-the-state prev=kap-062-capture-of-epistemic-infrastructure next=kap-064-state-detaches-from-infrastructure words=218 edition=59]
{p:kap-063.01} A failure mode with 2 opposite collapses at once: too much leniency tips into cheap mercy, too little into the surveillance state. This section shows why this balance can never be fixed once and for all.
{p:kap-063.02} Mercy as a point of breakdown is only half the problem. A system that attends exclusively to mercy becomes soft. A system that abolishes mercy becomes totalitarian. Both poles are abort conditions, not just one:
{p:kap-063.03 t:list} - **Cheap mercy**: tolerance becomes a cover for systematic rule-breaking here. This is the erosion of mercy.
{p:kap-063.04 t:list} - **Rigidity**: zero tolerance for human immaturity tips over into the surveillance state here. This is the abolition of mercy.
{p:kap-063.05} The balance between both poles is the central, permanently unresolved task of the meta-theory. It is not a point that can be fixed once and for all. That is why a clear, operationalized mercy boundary is needed, as Part VI.6 shows in more detail.
{p:kap-063.06} The difficulty of this task should not be underestimated. Unlike most of the other failure modes in this chapter, dual failure cannot be avoided by a single rule or institution. It demands ongoing, never finally completed calibration that must be readjusted case by case. Anyone who fixes this calibration once and for all has thereby already chosen one of the two poles, usually without noticing it.
## State Detaches from Infrastructure {#kap-064-state-detaches-from-infrastructure}
> [ANNOTATION chapter=kap-064-state-detaches-from-infrastructure level=2 parent=kap-061-failure-modes-in-the-state prev=kap-063-dual-failure-mercy-vs-rigidity next=kap-065-the-tragedy-of-those-unable-to-exit words=321 edition=59]
{p:kap-064.01} This failure mode occurs when the state declares itself the highest epistemic power – a relapse into pre-state, unbound rule, only with more modern means.
{p:kap-064.02} This failure mode occurs when the state declares itself the highest epistemic power. It is a relapse into the classical, unbound sovereignty that Part I.5 was actually meant to overcome.
{p:kap-064.03} For failed measures or hijacked rule sets, however, a repair model applies, not total rejection. They need not discredit the entire system. Instead they regress into a **legacy area**. There they are archived and flagged, but remain revisable, rather than being completely discarded.
{p:kap-064.04} For the case that this repair mechanism has itself been hijacked, there is a further, more concrete mechanism: the **right of resistance**. It is not meant merely rhetorically. The right of self-defense against tyranny applies where a state unilaterally cancels its binding to the epistemic infrastructure from Part III.1, without regular avenues of correction such as elections, courts, or courts of audit still functioning. It is the historical alternative to the mere repair model.
{p:kap-064.05} The threshold for this right of resistance should deliberately be set high, markedly higher than the threshold for ordinary political criticism. A right that can be triggered too easily loses its disciplining effect against genuine tyranny and instead itself becomes a tool of destabilization. The 3 named avenues of correction – elections, courts, courts of audit – must therefore be demonstrably blocked, not merely inconvenient or slow, before the right of resistance can even be considered applicable at all.
{p:kap-064.06} This right of resistance must be clearly distinguished from arbitrariness. A right of resistance that could classify every inconvenient measure as tyranny would itself again be an inadmissible self-empowerment. It therefore applies only where the detachment from the epistemic infrastructure can be demonstrated according to the same admissibility criteria that otherwise decide the admissibility of state action, as Part III.1 describes. It does not apply to subjective feelings of discontent.
## The Tragedy of Those Unable to Exit {#kap-065-the-tragedy-of-those-unable-to-exit}
> [ANNOTATION chapter=kap-065-the-tragedy-of-those-unable-to-exit level=2 parent=kap-061-failure-modes-in-the-state prev=kap-064-state-detaches-from-infrastructure next=kap-066-underprovision-of-public-goods words=204 edition=59]
{p:kap-065.01} Whoever can leave a state disciplines it merely by that fact. This section asks what happens to those who – for economic, legal, or health reasons – do not have this option at all.
{p:kap-065.02} Mobility as a disciplining mechanism works only for the wealthy and the qualified. Children, those in need of care, and the structurally bound remain structurally excluded from the exit logic of Part III.3.6 and Part IV.1. They cannot simply go elsewhere.
{p:kap-065.03} This is a structural blind spot of the theory, and this book does not want to explain it away. That this group finds the least political hearing is no coincidence. It is a direct consequence of this same inability to exit. Whoever cannot leave also has the weakest voice in staying.
{p:kap-065.04} No finished solution follows from this diagnosis, but at least a direction for testing. Every state measure that invokes competition and exit discipline as a source of legitimacy should be separately asked how it affects those who factually do not possess this exit option. A policy that works for mobile, wealthy citizens but leaves the structurally bound unprovided for has passed the test from Part I.4 only for part of those affected. For the rest, it remains unanswered.
## Underprovision of Public Goods {#kap-066-underprovision-of-public-goods}
> [ANNOTATION chapter=kap-066-underprovision-of-public-goods level=2 parent=kap-061-failure-modes-in-the-state prev=kap-065-the-tragedy-of-those-unable-to-exit next=kap-067-self-referential-rigidity words=193 edition=59]
{p:kap-066.01} A failure mode that rarely stands out as abuse of power, because it shows up as omission: tasks a state would actually have to take on, but does not, out of short-term calculation.
{p:kap-066.02} Competition logic does not reliably solve coordination problems with large-scale risk character. There is a danger that goods which are non-exclusive and non-rivalrous – that is, belong to everyone and are not consumed – are systematically neglected.
{p:kap-066.03} This neglect is rarely incapacity. It is a time-preference decision. Politicians with 4-year election cycles have no structural incentive to invest in risks that only fall due in twenty years. This is not individual short-sightedness. It is an institutionally built-in short-sightedness.
{p:kap-066.04} One possible countermechanism lies in institutionally decoupling decision from election cycle, for instance through independent, long-term mandated bodies with a clearly limited but multi-year mandate. Such bodies do not fully solve the problem, because they themselves are again subject to the question of who controls them, as Part VI.4 shows in principle. But they at least shift the time-preference distortion from the level of the individual decision to the level of institutional design, where it can be more easily observed and corrected.
## Self-Referential Rigidity {#kap-067-self-referential-rigidity}
> [ANNOTATION chapter=kap-067-self-referential-rigidity level=2 parent=kap-061-failure-modes-in-the-state prev=kap-066-underprovision-of-public-goods next=kap-068-unused-circumvented-structures words=278 edition=59]
> [ANNOTATION gap: R5-STA-07 Feedback capping added to self-referential rigidity. (ed. 67)]
> [ANNOTATION gap: R6-STA-05 Closing sentence on structure versus emphasis deleted from rigidity section. (ed. 70)]
{p:kap-067.01} This section describes a system that secures itself so thoroughly that it can structurally no longer recognize its own errors – not out of ill intent, but as a side effect of self-protection mechanisms.
{p:kap-067.02} This failure mode occurs when the research program can no longer correct itself. It is to be distinguished from the self-reference problem in Part VI.4. Here it concerns the observable system error. There it concerns the methodological basic question behind it.
{p:kap-067.03} The surest sign of rigidity is not the absence of criticism. It is the existence of a procedure that classifies every criticism as illegitimate in advance, before it is even tested. Rigidity always disguises itself as diligence.
{p:kap-067.04} A helpful tool for this is the **institutional-drift test**. It does not ask how an error arose. It asks why the error persisted even though counter-evidence had long been available. Which institution – a curriculum, an admissions procedure, a disciplinary boundary, an office routine – has cast a once-set reading into an institutionally entrenched form that a correction first had to fight against? In such cases, it is not the missing proof that brakes. It is an institution carried by the old reading itself.
{p:kap-067.05} The institutional-drift test can also be applied prospectively, not only for retrospective diagnosis. When setting up a new institution, it is worth asking which of its current basic assumptions will most likely be considered outdated in twenty years, and what mechanism should then apply to revise that assumption, without the institution losing its overall reason to exist. An institution that cannot answer this question at its own founding has already built in the rigidity, long before it even begins to take effect.
## Unused & Circumvented Structures {#kap-068-unused-circumvented-structures}
> [ANNOTATION chapter=kap-068-unused-circumvented-structures level=2 parent=kap-061-failure-modes-in-the-state prev=kap-067-self-referential-rigidity next=kap-069-ai-assisted-self-empowerment words=451 edition=59]
{p:kap-068.01} Sometimes a state fails not because a rule is missing, but because an existing rule is simply not applied. This section distinguishes the two cases, which are often conflated in public debate.
{p:kap-068.02} This failure mode differs from capture (Part V.1) and from self-referential rigidity (Part V.6), even though it resembles them. With capture, a structure is substantively taken over. With rigidity, it can no longer correct itself. Here the error lies elsewhere: the structure is correctly designed, formally intact, and still available – it simply is not needed, because no one actually applies it, or it is deliberately circumvented, while it continues to exist unchanged on paper.
{p:kap-068.03} The basic idea is simple and yet constantly ignored in practice: it makes no sense to build a control structure and then not use it, or to deliberately circumvent it. An oversight duty that is never enforced, a right of appeal that is never exercised, a reporting duty that no one reads – these structures cost effort to set up and yet provide no protection. Worse still: they provide *false* security, because their mere existence can be cited as evidence of control, without that control ever taking place. An unused structure is therefore not neutral. It is worse than no structure at all, because it additionally feigns legitimacy.
{p:kap-068.04} Two variants can be distinguished. The first is simple non-use: a procedure exists but, out of convenience, time pressure, or informal collegiality among the offices involved, is factually never triggered. The second is active circumvention: a project is sized so that it formally stays just below a testing threshold, or a procedure is routed through a different, less controlled jurisdiction, even though the actually responsible control authority continues to exist unchanged. Both variants leave no trace in the statute book. They become visible only through a single metric: the actual usage rate of the structure, not its mere existence.
{p:kap-068.05} This metric is therefore not a side issue, but belongs alongside the criteria from Part VII.7.1 as its own test point: a structure for which no usage rate, or a strikingly declining one, can be demonstrated should be carried in the review matrix as $\times$ rather than as – regardless of how cleanly it is worded in the constitutional text. At the societal level, this is the same erosion that Part IV.5 describes as a collective aggregation problem: a structure that formally applies to everyone but is demanded by no one is, in the long run, indistinguishable from an abolished structure. Part VI.5 returns to this pattern when it comes to the danger of committing exactly the same error anew when transforming existing structures: creating a new, correctly designed structure without ensuring that it is actually used.
## AI-Assisted Self-Empowerment {#kap-069-ai-assisted-self-empowerment}
> [ANNOTATION chapter=kap-069-ai-assisted-self-empowerment level=2 parent=kap-061-failure-modes-in-the-state prev=kap-068-unused-circumvented-structures next=kap-070-asymmetric-protective-duty words=387 edition=59]
{p:kap-069.01} The most recent of the 9 failure modes: the same technology that Part IV.6 describes as an opportunity for more testability can also be used for self-empowerment, when a single instance both tests and enforces at once.
{p:kap-069.02} This failure mode is the technical sharpening of Part V.3 (state detaches from infrastructure), not a new, independent case. It still deserves its own mention, because it breaks a historical constant that this book implicitly relies on at several points: that the exercise of power by humans has always also depended on their willingness to cooperate.
{p:kap-069.03} Every previous form of self-empowerment – from Schmitt’s state of exception (Part VII.4.2) to the historical cases in Part VII.5 – had to work through an apparatus of people: officials who carry out instructions, soldiers who follow orders, citizens who observe regulations. This necessity was never a constitutionally anchored brake. It was nonetheless an effective one, because people can refuse – out of conscience, out of inertia, out of sheer being overwhelmed by the execution. Civil courage, conscientious objection, whistleblowing, and simply bureaucratic friction have all historically been real instances of this brake.
{p:kap-069.04} Autonomous, AI-assisted enforcement – whether in surveillance, in automated sanctioning, or in physical form through robotics – no longer needs this cooperation. The dual use from Part III.1.4 shows why this is not a hypothetical risk: the same infrastructure that technically enforces the admissibility test can equally technically enforce any other directive, regardless of whether that directive is itself still bound to a named, tested problem. Once a rule is embedded in an autonomous enforcement chain, exactly the point at which human cooperation – and thus human refusal – could previously intervene disappears.
{p:kap-069.05} The test for this failure mode can be derived from the institutional-drift test (Part V.6), with one decisive addition: it is not enough to ask whether a rule persists against available counter-evidence. It must additionally be asked whether its enforcement still depends, at some point, on a human who could, in doubt, refuse it – or whether that point has already been automated. Sunset clauses and plurality of bodies (Part III.1.4) are necessary safeguards against this failure mode, but not sufficient ones: an autonomous enforcement chain that is formally time-limited still remains, until its expiry, without the informal brake that human enforcement has always historically brought with it.
## Asymmetric Protective Duty {#kap-070-asymmetric-protective-duty}
> [ANNOTATION chapter=kap-070-asymmetric-protective-duty level=2 parent=kap-061-failure-modes-in-the-state prev=kap-069-ai-assisted-self-empowerment next=kap-071-exercises words=566 edition=59]
{p:kap-070.01} Chapter V closes with a failure mode that concerns the state’s classical protective duty itself: when protection is exercised not evenly, but in favor of particular groups.
{p:kap-070.02} Protection is among the basic tasks that Part III.3.3 assigns to the state – internally as well as externally. Exactly on this task a failure mode shows itself that can be captured with the same testing logic as the dual role of law in Part III.2.3: it is not the task itself that is the problem, but a systematic gap between what the state claims legitimacy for and who actually bears the concrete cost burden of that task.
{p:kap-070.03} The historically clearest case is conscription. The state claims legitimacy from protecting “its citizens” – undivided, phrased as a collective. The concrete enforcement of this protection, in an emergency with one’s own life, was and is, in most historical and many present-day conscription systems, imposed almost exclusively on one group, not on everyone for whom the protection is claimed. Applying the same test that Part III.2.3 develops for the state’s dual role – who bears the duty, toward whom is legitimacy claimed – the same gap opens up here. A protective promise whose costs are structurally asymmetrically distributed, while its benefit is claimed as universal, does not fully pass the admissibility test from Part I.4: the binding to a named problem – “protection of citizens” – then does not apply to everyone it is addressed to.
{p:kap-070.04} This diagnosis cannot be narrowed to a single reading, and the book does not attempt to do so. The same asymmetry is interpreted differently from different sides – as a historically grown division of labor, as an independent disadvantage, or as part of a larger pattern of unequally distributed burdens and rights between the sexes, which Part VII.4.10 treats from a different angle. For this book, what matters is not which reading ultimately convinces. What matters is that a structural gap between claimed legitimacy and actual cost distribution is a testing failure, regardless of which group it affects.
{p:kap-070.05} For the exit logic from Part III.3.6 this has its own, previously untreated consequence. Part V.4 describes those who are structurally unable to exit. Here the case is different: conscripts are formally able to exit, but only within a time window the state itself can close, precisely at the moment when exit would matter most. Mobilization has historically almost always gone hand in hand with travel restrictions for exactly the group affected by it. The escape route exists, but it exists only before the crisis, not within it. A sober consequence follows from this for anyone who takes this asymmetry seriously: capacity to exit, in the sense of this book, here does not mean being able to leave in an emergency, but having already left before the emergency is declared. A residence outside one’s own jurisdiction is, under this asymmetry, not an expression of a lack of commitment, but a rational reaction to a risk whose due date the state determines unilaterally.
{p:kap-070.06} A state that wants to pass this failure mode in the sense of this book would have to do one of 3 things: actually design the burden distribution symmetrically, keep the exit window open even in an emergency, or openly name the asymmetry, instead of hiding it behind universal protection rhetoric. Silence amid a persisting asymmetry is not neutral. It is the testing failure itself.
## Exercises {#kap-071-exercises}
> [ANNOTATION chapter=kap-071-exercises level=2 parent=kap-061-failure-modes-in-the-state prev=kap-070-asymmetric-protective-duty next=kap-072-transformation-of-existing-structures words=152 edition=59]
{p:kap-071.01 t:list} - A regulatory authority finances its entire budget from fines it imposes on the one company it is actually supposed to supervise. Apply Part V.1: through which of the 6 sources of power named there does the capture run here – and why is it not enough to reform only the fining practice?
{p:kap-071.02 t:list} - A state makes emigration illegal – and simultaneously makes it illegal to publicly complain about not being allowed to emigrate. To soothe things, a “Ministry for Voluntary Happiness” is founded. Classify this with Part V.4: exactly what does the ministry accomplish here structurally – and what does it not?
{p:kap-071.03 t:list} - A “temporary” state-of-emergency law from 1958 is still in force, because in 67 years a vote on its end was never scheduled – motions to that effect are routinely postponed for lack of time. Apply Part V.6: exactly how do you recognize that this is not simple forgetfulness?
# Transformation of Existing Structures {#kap-072-transformation-of-existing-structures}
> [ANNOTATION chapter=kap-072-transformation-of-existing-structures level=1 parent=- prev=kap-071-exercises next=kap-073-ideal-structure-mars-as-the-target-reference words=134 edition=59]
{p:kap-072.01} The chapters so far describe an ideal architecture, as if it could be built on open ground – as on the Mars from Part II.1. But most states already stand, with their own history, their own interest groups, their own path dependencies. This chapter asks how one can get from a real current state to a justified target state – and shows, with a single, fully worked-out case (Part VI.5.1, the Berlin rent cap), that this transfer can not only be asserted but actually be calculated.
{p:kap-072.02} No real state can start from zero. Nonetheless every transformation needs a reference point against which to measure how far a grown structure has drifted from its own functional necessity. This chapter therefore proceeds in 4 steps: ideal structure, current-state determination, target-state determination, routing from current to target.
## Ideal Structure: Mars as the Target Reference {#kap-073-ideal-structure-mars-as-the-target-reference}
> [ANNOTATION chapter=kap-073-ideal-structure-mars-as-the-target-reference level=2 parent=kap-072-transformation-of-existing-structures prev=kap-072-transformation-of-existing-structures next=kap-074-real-structure-determining-the-current-state words=266 edition=59]
{p:kap-073.01} Chapter VI begins where Chapter II left off: with the Mars colony as a pure, historically unburdened reference architecture – but now no longer as a thought experiment, but as a standard for real transformation.
{p:kap-073.02} The Mars colony from Part II.1 is this chapter’s target reference point. There, a single, incorruptible test question applied: does a structure contribute to the survival and flourishing of the colony, or is it dispensable ballast? Parts II and III of this book – elementary components, ordering structures, the justification of the lean state in Part III.3 – are the result of this test, applied to every conceivable state function.
{p:kap-073.03} This ideal structure is not a place any real state will ever arrive at. It is a standard, not a destination. Its value lies in being free of the two distortions that every discussion of real states immediately brings with it: historical path dependency and the vested interests of existing institutions. Anyone who asks whether an existing agency is necessary almost always gets the answer that it grew historically and is therefore worth protecting. The Mars colony does not know this answer – there, every structure must justify itself exclusively by its function, not by its history of origin.
{p:kap-073.04} The following 3 sections use this reference point first to determine the current state of real states (Part VI.2), then to establish what a target architecture must even accomplish for real, historically grown states (Part VI.3), and finally to ask how the path from one to the other can actually be covered, without betraying one’s own principles along the way (Part VI.5).
## Real Structure: Determining the Current State {#kap-074-real-structure-determining-the-current-state}
> [ANNOTATION chapter=kap-074-real-structure-determining-the-current-state level=2 parent=kap-072-transformation-of-existing-structures prev=kap-073-ideal-structure-mars-as-the-target-reference next=kap-075-determining-the-target-state-requirements words=339 edition=59]
> [ANNOTATION gap: R5-STA-08 Model decision made explicit at current-state determination. (ed. 67)]
> [ANNOTATION gap: R6-STA-08 Current-state wording sharpened. (ed. 70)]
{p:kap-074.01} Before a transition can be planned, the starting point must be honestly described. This section shows how the actual state of a real, historically grown state can be captured – without whitewashing assumptions.
{p:kap-074.02} No real state resembles the Mars colony. Each carries its own history: grown institutions, old compromises, vested rights that cannot simply be dissolved by decree. Determining the current state does not ask whether this history was good or bad, but simply how large the gap actually is between what has grown historically and what is functionally necessary – and by what this gap can be read off, rather than merely asserted.
{p:kap-074.03} A first indicator of this gap lies not with this program itself, but with its predecessors. This research program does not stand in a vacuum. Four thinkers are especially important for comparison:
{p:kap-074.04 t:list} - **Friedrich Hayek** warns against the pretense of knowledge and emphasizes the importance of decentralized information.
{p:kap-074.05 t:list} - **Niklas Luhmann** supplies systems theory and the concept of functional differentiation.
{p:kap-074.06 t:list} - **Elinor Ostrom** examines the governance of commons goods beyond state and market.
{p:kap-074.07 t:list} - **John Rawls** serves, with his theory of justice, as a point of contrast.
{p:kap-074.08} None of these 4 thinkers was seriously implemented in political practice. That is not because their theories were refuted. It is because they are structurally inconvenient for the practitioners who would have had to implement them. Reception rarely follows the better theory. It follows the path of least resistance.
{p:kap-074.09} This observation is itself a warning to the present book, not merely an explanation for the fate of its 4 predecessors. This research program too demands of its potential implementers that they act against their own short-term advantage: establishing transparency where opacity would be more convenient, and allowing testability where immunity would be easier to obtain. There is no reason to assume that this program of all things would be exempt from the historical rule that has already befallen Hayek, Luhmann, Ostrom, and Rawls. Part VI.6 returns to this uncomfortable parallel once more at the end of the chapter.
## Determining the Target State: Requirements {#kap-075-determining-the-target-state-requirements}
> [ANNOTATION chapter=kap-075-determining-the-target-state-requirements level=2 parent=kap-072-transformation-of-existing-structures prev=kap-074-real-structure-determining-the-current-state next=kap-076-the-self-reference-problem words=503 edition=59]
{p:kap-075.01} Between the current state and the ideal architecture lies a third quantity: the concretely achievable target state for a particular state at a particular time. This section establishes what such a target-state determination must accomplish.
{p:kap-075.02} Determining the target state does not mean describing the ideal structure from Part VI.1 a second time. It means establishing which property *every* target architecture must possess that is meant to be achievable at all from a real, historically burdened starting position. The most important of these properties is correctability: a target architecture that considers itself final can, by definition, no longer be readjusted through current-state determination once the starting position changes, or once the architecture itself proves flawed.
{p:kap-075.03} The claim to correctability is the condition of this research program’s own consistency. Ultimate claims would contradict the program’s own logic. A program that demands constant testing of everyone else, but considers itself irrefutable, would be self-contradictory.
{p:kap-075.04} The actual test of this claim lies elsewhere. It is not about whether the program claims to be correctable. It is about whether it has ever actually been corrected on a point inconvenient for its own originators. This proof is still outstanding.
{p:kap-075.05} Reproducibility, in this context, is not proof but a testing path. It reduces the probability of undetected artifacts, without fully ruling them out. A research program without this testing path is not a program. It is a dogma with an update date.
{p:kap-075.06} Reproducibility demands more than the mere possibility of reading the same text a second time. It demands that the admissibility criteria be formulated precisely enough that 2 independent reviewers measuring the same state measure against them arrive, as a rule, at the same result. Where this agreement systematically fails to occur, the error does not necessarily lie with the reviewers. It may lie in the vagueness of the criteria themselves, and this very vagueness would then have to be entered as its own, named deficiency into the **known-failure register** from Part VII.6.5.
{p:kap-075.07} Misapplications are the normal case, not the exception. Most arise unconsciously, from unexplained degrees of compression: one applies a rule without becoming clear about the assumptions made in doing so. Rarer, but weightier, are deliberate misapplications. They are at once an epistemic and an ethical problem.
{p:kap-075.08} The epistemic infrastructure is itself a factor of power. Whoever decides what counts as legacy also decides what is treated as outdated. The most important countermechanism to this is constructive competition among theories. Pluralism, in this picture, is a strength, not a weakness, precisely because it prevents a single instance from deciding the legacy status alone.
{p:kap-075.09} Constructive competition among theories expressly does not mean that any arbitrary opposing position could claim the same right to resources and attention as an established one. Pluralism as a principle differs from arbitrariness as a practice. The distinction again lies in the problem binding from Part I.4: an opposing position deserves a hearing if it points out a concrete, named problem with the existing reading, not merely by virtue of being an opposing position.
## The Self-Reference Problem {#kap-076-the-self-reference-problem}
> [ANNOTATION chapter=kap-076-the-self-reference-problem level=2 parent=kap-072-transformation-of-existing-structures prev=kap-075-determining-the-target-state-requirements next=kap-077-routing-from-current-to-target-state-bootstrapping words=228 edition=59]
> [ANNOTATION gap: R5-STA-09 Bridge status, self-examination, counter-case, distinctions as positings, research-assignment sentence. (ed. 67)]
{p:kap-076.01} A methodological problem the book does not conceal: whoever determines the target state stands themselves within the system being evaluated. This section makes this problem explicit, rather than sidestepping it.
{p:kap-076.02} Who controls the controllers of the epistemic infrastructure? This is the most vulnerable point of the entire theory. This book deliberately places this question prominently. It does not hide it.
{p:kap-076.03} This calls for historical humility: every previous “final” state theory was time-bound. None has proven truly final.
{p:kap-076.04} Every answer to the question “who controls the controllers” ultimately amounts to one of 2 things. Either an infinite regress chain arises: every control authority again needs its own control authority. Or one reaches a point at which control simply stops. This program is not exempt from this problem. It merely names the problem earlier than its predecessors did.
{p:kap-076.05} One possible, if incomplete, answer to this dilemma lies in multiplying, rather than dissolving, the control authority. Where a single final control authority necessarily remains uncontrolled, several mutually independent control authorities can observe one another, without any of them claiming the rank of the absolute final authority. This does not resolve the regress chain, it transforms a vertical regress into a horizontal network of mutual observation. Whether such a network is, in the long run, more stable than a single final authority is itself one of the open questions Part VI.6 lists.
## Routing from Current to Target State (Bootstrapping) {#kap-077-routing-from-current-to-target-state-bootstrapping}
> [ANNOTATION chapter=kap-077-routing-from-current-to-target-state-bootstrapping level=2 parent=kap-072-transformation-of-existing-structures prev=kap-076-the-self-reference-problem next=kap-078-the-transition-as-a-pipeline-run words=170 edition=59]
{p:kap-077.01} The most practical section of the whole book: how does one actually get from a real current state to a justified target state? The worked-out example of the Berlin rent cap in Part VI.5.1 makes this otherwise abstract transition tangible through a concrete case.
{p:kap-077.02} This section answers the actual transformation question: how does one get from the current state diagnosed in Part VI.2 to the target architecture demanded in Part VI.3, without either getting stuck along the way or betraying one’s own principles? The transition from today’s state to the target system is the greatest weak point of every theory of revolution. It therefore deserves its own methodological section, not merely an open question on the margin.
{p:kap-077.03} The central question is: how does the first trustworthy network arise, without using the old power structures one rejects? Possible starting points are parallel spaces for experimentation or **network states**, i.e. independent, digitally organized communities. Cryptographic pre-commitments can serve here as a mechanism for credible self-binding, even before the program is fully enforced.
### The Transition as a Pipeline Run {#kap-078-the-transition-as-a-pipeline-run}
> [ANNOTATION chapter=kap-078-the-transition-as-a-pipeline-run level=3 parent=kap-077-routing-from-current-to-target-state-bootstrapping prev=kap-077-routing-from-current-to-target-state-bootstrapping next=kap-079-worked-out-example-the-berlin-rent-cap-through-the-pipeline words=322 edition=59]
{p:kap-078.01} Routing becomes more concrete if one does not describe it as a vague “change,” but as the same run that the architecture from Part III.1.1 provides for every knowledge artifact – here applied to a single state measure, not to an entire system transformation:
{p:kap-078.02 t:list} 1. **Legacy.** An existing measure, law, or administrative practice is initially treated like any other inherited artifact: neither automatically valid nor automatically discarded, but a candidate that still has the test ahead of it.
{p:kap-078.03 t:list} 2. **Admissibility test.** The measure must be bound to a named, testable problem (Part I.4). If this binding is missing, it remains in legacy – STOP, before any resource expenditure arises.
{p:kap-078.04 t:list} 3. **MMS enforcement.** The epistemic infrastructure (Part III.1.4) technically tests the binding and makes deviations visible, rather than leaving them to informal observation.
{p:kap-078.05 t:list} 4. **Matrix and hypothesis.** If the measure passes the test, it is registered as a versioned, falsifiable claim – not as a given, but as something that could be refuted.
{p:kap-078.06 t:list} 5. **Prediction.** The expected effect is recorded as a testable prediction with a deadline, as Part IV.2 demands.
{p:kap-078.07 t:list} 6. **Application and responsibility.** The state – as an application layer, not as a replacement for the pipeline – makes the decision and bears responsibility for it. The pipeline binds it but does not replace it, as Part III.1.1 emphasizes.
{p:kap-078.08 t:list} 7. **Evaluation and regression.** If the prediction fails to materialize, the measure moves back to legacy – documented, not quietly, in the sense of the known-failure register from Part VII.6.5.
{p:kap-078.09} Up through the previous edition of this volume, this run was a description without a fully worked-out example – a point KF-007 (Part VII.6.5) recorded based on external feedback. The following subsection provides a first run through a real case. A single case does not replace systematic testing – but it is the strongest available evidence that this architecture is more than its own announcement, rather than remaining just another unrefuted claim.
### Worked-Out Example: The Berlin Rent Cap Through the Pipeline {#kap-079-worked-out-example-the-berlin-rent-cap-through-the-pipeline}
> [ANNOTATION chapter=kap-079-worked-out-example-the-berlin-rent-cap-through-the-pipeline level=3 parent=kap-077-routing-from-current-to-target-state-bootstrapping prev=kap-078-the-transition-as-a-pipeline-run next=kap-080-problems-dangers-in-routing words=1127 edition=59]
{p:kap-079.01} This case was not chosen because it is especially favorable to this book’s program, but because it is public, well documented, and already concluded in its outcome – all 3 conditions an example needs to be actually testable, rather than merely illustrative. The figures come from a DIW study (Hahn, Kholodilin, Waltl, DIW Wochenbericht 8/2021), an ifo study (Dolls, Neumeier et al.), and market data from ImmoScout24; the legal outcome from the decision of the Federal Constitutional Court of 25 March 2021 (case nos. 2 BvF 1/20, 2 BvL 4/20, 2 BvL 5/20). This is at the same time a first, targeted answer to the criticism noted in Part VII.2, that many claims in this volume lack evidence: here the source stands directly next to each figure.
{p:kap-079.02 t:list} 1. **Legacy.** Berlin’s existing-lease rents rose by around 64 percent between 2010 and 2019, new-lease rents by around 51 percent – markedly above the nationwide average of around 35 percent. The red-red-green Senate responded with the “Act on the Limitation of Rents in Housing in Berlin” (MietenWoG Bln): a rent freeze as of the reference date 18 June 2019, a rent ceiling on re-letting, a ban on excessive rents, entering into force on 23 February 2020, designed to last five years.
{p:kap-079.03 t:list} 2. **Admissibility test.** Here the first, most consequential gap shows itself. The named problem – rising rents – formally satisfies the problem binding from Part I.4. What was not tested, however, was a second, equally hard admissibility condition: legislative competence. Rent-price law falls under concurrent federal legislation and had already been conclusively regulated by the nationwide rent brake – a preemption effect that constitutional lawyers pointed out already during the legislative process. By the logic of this book, the law would have remained in legacy at this point – STOP, before any resource expenditure arose at all. Admissibility, in this book, means more than “the goal is legitimate”; a goal can be admissible while the chosen form is not.
{p:kap-079.04 t:list} 3. **MMS enforcement.** There was no ongoing authority comparable to the MMS from Part III.1.4 that tests the binding technically and in advance. Its place was taken, 14 months later, by the Federal Constitutional Court – the same function, but ex post rather than ex ante, and exclusively on the question of competence, not on the effect.
{p:kap-079.05 t:list} 4. **Matrix and hypothesis.** A versioned, falsifiable hypothesis with an explicit reservation of refutation was not formally recorded. 2 competing hypotheses can be reconstructed: proponents expected falling or frozen existing-lease rents; critics expected a shrinking of supply and a split of the market between regulated and unregulated apartments.
{p:kap-079.06 t:list} 5. **Prediction.** Both hypotheses were in fact testable – and both came true, not exclusively: regulated rents fell, according to the DIW, by around 11 percent relative to unregulated ones, while at the same time the supply of listed rental apartments, according to the DIW, collapsed by more than half, according to the later ifo study by up to 60 percent, a level that persisted even after the law was struck down. Only around a quarter of listings complied with the cap. At ImmoScout24, the number of applicants per listing rose within a year from 128 to 214. Both sides were thus right – a finding that a one-sided advance prognosis would have obscured, but that the separate prediction from Part IV.2 makes visible.
{p:kap-079.07 t:list} 6. **Application and responsibility.** The Senate made the decision and bore the political, but not the individual, cost burden: after the law was declared void, according to Senate estimates, around 340,000 to 420,000 households had to repay saved rent portions, around 40,000 of them thereby, by the Senate’s own assessment, ran into financial difficulties. Precisely the group the law was meant to protect ultimately bore its failed prediction – a case of the decision-cost separation from Part VII.2.2, here stretched not across generations, but across a single legislative term.
{p:kap-079.08 t:list} 7. **Evaluation and regression.** A STOP condition with a threshold value fixed in advance – for instance: withdrawal if supply falls by more than a certain amount – did not exist. The actual STOP came from outside, late, and exclusively formally: the court declared the law void from the outset, without evaluating its supply and distributional effects at all. The measure thus did not migrate back to legacy in a documented and orderly fashion, as Part III.1.1 provides for, but retroactively and with repayment obligations for around 1.5 million affected apartments.
{p:kap-079.09} **Core arguments:**
{p:kap-079.10 t:list} - The case confirms this book’s central thesis empirically, not merely by assertion: the actual source of error lay not in a wrong prediction – both competing predictions came true – but in a skipped admissibility test, years before any effect could even be measured
{p:kap-079.11 t:list} - The difference between ex-ante and ex-post testing is not an academic nicety here: an admissibility test run in advance would have clarified the competence question before entry into force and avoided the 14-month interim state – with all its repayment consequences for households that had trusted the regulation. That is exactly what a court structurally does not deliver, because it only acts after a lawsuit
{p:kap-079.12 t:list} - That a formal STOP (competence violation) can occur independently of a substantive STOP (failed effect) is itself a finding: both testing levels from Part I.4 – admissibility and effect – can be violated independently of one another, and a real system here tested only the first, never the second
{p:kap-079.13 t:list} - Limits of this example, openly stated: a single case does not prove the general superiority of the architecture, and the interpretation of the figures, like any economic-policy assessment, remains not entirely value-free – whoever weighs a rent reduction more heavily than a shrunken supply will weigh the same numerical material differently. What this example shows is exclusively that the pipeline from Part VI.5.1 can actually be run through on a real, concluded case – not that every run would arrive at the same result
{p:kap-079.14} Historical experience with such transitions is, however, sobering. Every movement that promises to avoid old power structures ends, in practice, either powerless, or it lands at exactly the compromises with old power it actually meant to reject. The transition itself is the place where most reform programs first betray their own principles.
{p:kap-079.15} A realistic bootstrapping path must therefore factor in this betrayal, rather than merely lament it. Instead of a single, large transitional moment, a sequence of small, individually revocable steps seems more plausible: individual sandboxes in individual areas of law, voluntary self-binding of individual institutions to admissibility rules, before any legal obligation to do so exists. Each of these steps remains, on its own, small enough not to frontally challenge the old power structures, and precisely this modesty is the price to be paid for a realistic, rather than merely asserted, transition.
### Problems & Dangers in Routing {#kap-080-problems-dangers-in-routing}
> [ANNOTATION chapter=kap-080-problems-dangers-in-routing level=3 parent=kap-077-routing-from-current-to-target-state-bootstrapping prev=kap-079-worked-out-example-the-berlin-rent-cap-through-the-pipeline next=kap-081-open-questions-outlook words=413 edition=59]
{p:kap-080.01} Not every starting point on the path from current to target state actually leads to the goal. Three patterns on which a transition can get stuck deserve their own mention, because they keep showing up in practice and can hardly be distinguished on the surface from genuine progress.
{p:kap-080.02} The first pattern is **structure without use**: a transitional step is formally decided – a sandbox is set up, an admissibility rule is passed – but never actually applied. Part V.7 describes this pattern as an independent failure mode for existing structures; during the transition itself the danger is even greater, because a new, unused structure can immediately be booked as a success, without anyone even demanding the usage rate. A transition measured by unused structures rather than used ones measures itself wrongly.
{p:kap-080.03} The second pattern is **capture during the transition**: precisely the small, revocable steps – the modesty demanded by Part VI.5 – are especially easy to capture, because they do not yet have an established public or seasoned observation by third parties behind them. A sandbox whose rules are, in practice, co-shaped only by the actors who profit from it is capture (Part V.1) in its earliest and hardest-to-recognize form. AI-assisted tools (Part III.1.4) sharpen exactly this pattern, because during the transition they are often deployed first precisely where no established oversight yet exists – the same dual use meant to ease the transition can just as easily hijack it early, before the modesty demanded in Part VI.5 can even take effect.
{p:kap-080.04} The third pattern is **goal drift**: the originally named target state is gradually redefined over the course of the transition, until the state reached counts as a success but has hardly anything left to do with the target architecture from Part VI.3. The only reliable protection against this is to name the target state, before the transition begins, precisely enough that a later redefinition itself stands out and can be named – the same admissibility logic from Part I.4, here applied not to a single measure, but to the entire transition.
{p:kap-080.05} All 3 patterns share a common property: they can hardly be distinguished from outside from genuine progress, as long as one looks only at announcements and passages. They become visible only through usage rates, through the composition of the actors actually involved, and through the gap between the original and the current definition of the goal – three metrics a transition should disclose just as much as the measures themselves.
## Open Questions & Outlook {#kap-081-open-questions-outlook}
> [ANNOTATION chapter=kap-081-open-questions-outlook level=2 parent=kap-072-transformation-of-existing-structures prev=kap-080-problems-dangers-in-routing next=kap-082-exercises words=255 edition=59]
> [ANNOTATION gap: R6-STA-11 Outlook counter-case rephrased as direct refutation condition for core thesis. (ed. 70)]
{p:kap-081.01} Chapter VI closes with an honest inventory of what the routing procedure does not yet accomplish – a first transition to the catalog of open points that the appendix continues in Part VII.9.
{p:kap-081.02} Several questions remain open at the end of this book:
{p:kap-081.03 t:list} - Where exactly does the mercy boundary run, measurably? This operationalization is addressed in Part V.2, but not fully resolved.
{p:kap-081.04 t:list} - How can the rules be kept adaptable without losing their bindingness?
{p:kap-081.05 t:list} - Who first puts the research program into force, and how is it protected from hijacking in doing so, as Part III.1.2 and Part VI.5 suggest?
{p:kap-081.06 t:list} - How does one deal with “rogue states,” i.e. states that actively sabotage the program?
{p:kap-081.07} The most uncomfortable open question of all stands at the end: why should this research program of all things escape the one historical rule that every institution that promises to remain incorruptible is eventually measured against exactly that – and is usually caught falling short?
{p:kap-081.08} This book does not answer the question with a promise, but with an obligation: the proof that this program actually escapes the historical rule cannot be delivered in advance. It can only be delivered afterward, on concrete cases in which the program was corrected against the advantage of its own originators. Part VII.6.5 lays out, with the known-failure register, a first, modest beginning for such proof. Whether this beginning is sufficient, this book cannot judge for itself. Only the continued, public testing that it demands of every other institution as well can do that.
## Exercises {#kap-082-exercises}
> [ANNOTATION chapter=kap-082-exercises level=2 parent=kap-072-transformation-of-existing-structures prev=kap-081-open-questions-outlook next=kap-083-appendix words=125 edition=59]
{p:kap-082.01 t:list} - A reform commission consists exclusively of people whose salary flows for exactly as long as the reform remains unfinished. Apply the self-reference problem from Part VI.4: why is it not enough to give the commission more time?
{p:kap-082.02 t:list} - A city announces that its housing reform has been successfully concluded, because the law was changed – without checking whether a single new apartment has resulted from it. Apply the 3 metrics from Part VI.5: which of them is quite obviously missing here?
{p:kap-082.03 t:list} - A current state is declared “essentially already the target state,” even before the target state has been formulated at all. Where in the sequence from Part VI.1–VI.3 was this step skipped – and what can be predicted from that about the outcome?
# Appendix {#kap-083-appendix}
> [ANNOTATION chapter=kap-083-appendix level=1 parent=- prev=kap-082-exercises next=kap-084-glossary-of-core-terms words=247 edition=59]
{p:kap-083.01} The appendix is not an afterthought, but the empirical and intellectual-historical foundation the previous chapters repeatedly refer back to. It deliberately begins with the glossary, not at the end, because many terms – capture, STOP condition, dual role – already appear in Chapter I, long before they are defined here. Anyone who encounters an unclear term in the main text will find it here first. Right at the end of this appendix, in Part VII.10, there is also a dedicated guide to what to pay particular attention to in the appendix.
{p:kap-083.02} The preceding 6 parts carry the actual architecture and its justification. This appendix puts it to the test – against the history of ideas, against historical cases, and, most unrelentingly, against the two professional groups that have always produced legitimation most professionally: lawyers and politicians. This is deliberately an appendix, not a main part: history and the history of ideas here supply counter-check and validation, not the justification itself – pulling too much of this into the main part would obscure rather than sharpen the focus on the essentials. Where the main part builds, this appendix digs. This is not an afterthought out of politeness, but the consistent application of what Part I.4 demands: ongoing, public testability – also and especially retrospectively. The glossary comes first, not last: anyone who, while reading the main part, encounters one of the many bespoke terms should be able to look it up without first working through the entire appendix.
## Glossary of Core Terms {#kap-084-glossary-of-core-terms}
> [ANNOTATION chapter=kap-084-glossary-of-core-terms level=2 parent=kap-083-appendix prev=kap-083-appendix next=kap-085-relation-to-politics-law words=921 edition=59]
{p:kap-084.01} The appendix begins here, not at the end, for good reason: terms such as capture, STOP condition, or dual role already appear in Chapter I. Anyone stumbling over an unclear term while reading the main text will find it here first.
{p:kap-084.02} This book introduces its central terms where they are first needed, not collected in one place. For quick access and reference, this glossary summarizes the most important terms once more, with a reference to their first detailed derivation in the main text. It does not replace reading the book, it only shortens the way back to it.
{p:kap-084.03 t:list} - **Admissibility rules:** rules that determine what counts as a valid basis for data and argument and what does not. Central operational instrument of the epistemic infrastructure, see Part I.4.
{p:kap-084.04 t:list} - **Sincerity:** inner coherence of thinking, feeling, saying, and doing. Its opposite, insincerity, is understood as a data error, not a character flaw, see Part I.1.
{p:kap-084.05 t:list} - **Citizen-strength cycle:** a 7-step loop in which prosperity leads, via passivity and weakened control, to state overreach and eventually to crisis, from which new, usually narrower, resistance arises, see Part IV.3.
{p:kap-084.06 t:list} - **Capture:** the hijacking of the admissibility rules by a single actor, who thereby controls the definition of truth itself. Operates through 6 sources of power: mandate, money, knowledge, networks, threat of force, charisma, see Part V.1.
{p:kap-084.07 t:list} - **Niceness lie:** the smooth half-truth rewarded by settlement pressure and weak enforcement of truth duties, see Part III.2.5.
{p:kap-084.08 t:list} - **Education by consequence:** the narrow sense in which law may be called educational – through certain, prompt, proportionate and survivable consequences, not moral instruction, see Part III.2.4.
{p:kap-084.09 t:list} - **Revolving-door economy:** the structural movement of people between regulatory agency, politics, and regulated industry as a vehicle for capture, see Part VII.6.3.
{p:kap-084.10 t:list} - **Epistemic infrastructure:** the functional unit of research program and artificial intelligence. The program supplies the rules, the AI operationally enforces them, see Part III.1.
{p:kap-084.11 t:list} - **Capacity to exit:** an individual’s ability to change a relationship, an employer, or a place of residence. Precondition of individual sovereignty and basis for the disciplining of the state through competition, see Part II.3 and Part III.3.6.
{p:kap-084.12 t:list} - **Forum internum:** a protected inner space of the individual that no one may control from outside, see Part II.3.
{p:kap-084.13 t:list} - **Mercy boundary:** the balance between cheap mercy (tolerance as a cover for rule-breaking) and rigidity (zero tolerance, which tips into surveillance). A central, permanently unresolved task, not a point that can be fixed once and for all, see Part V.2.
{p:kap-084.14 t:list} - **Incapacitation structures:** overregulation, nanny-state overprotection, and other forms that, in the name of care, take from the individual the opportunity to learn from their own mistakes. Counterpart to mercy, see Part IV.3.
{p:kap-084.15 t:list} - **Institutional-drift test:** testing tool that does not ask how an error arose, but why it institutionally persisted despite available counter-evidence, see Part V.6.
{p:kap-084.16 t:list} - **Known-failure register:** a register that openly documents this book’s own confirmed errors, as evidence of actual, not merely claimed, self-correction, see Part VII.6.5.
{p:kap-084.17 t:list} - **Corporatism:** an economy in which lobbying power, rather than free competition, determines decisions, often linguistically disguised as industrial policy or strategic partnership, see Part II.4.
{p:kap-084.18 t:list} - **Legacy area:** the place into which failed measures or hijacked rule sets regress: archived, flagged, but revisable, rather than fully discarded, see Part V.3.
{p:kap-084.19 t:list} - **Net trust score:** one of the proposed metrics for a state service level agreement, alongside internal and external liability and time-to-decision, see Part III.3.
{p:kap-084.20 t:list} - **Network states:** independent, digitally organized communities as a possible starting point for the transition to the target system, without depending on old power structures, see Part VI.5.
{p:kap-084.21 t:list} - **Problem binding:** hard admissibility condition: any claim and any measure not bound to a concrete, named problem is deemed inadmissible, see Part I.4.
{p:kap-084.22 t:list} - **Right to mercy:** the right to private immaturity, as long as no one else is harmed by it, because maturity arises through experienced consequences, not through coercion, see Part II.3.
{p:kap-084.23 t:list} - **Rogue states:** states that actively sabotage the research program, instead of binding themselves to its admissibility and STOP conditions, see Part VI.6.
{p:kap-084.24 t:list} - **Sandboxes:** time-limited spaces for experimenting with new rules, as a built-in revision point in the classical chain of parliament, government, administration, and courts, see Part III.3.
{p:kap-084.25 t:list} - **Service Level Agreement (SLA):** the proposal to treat the state like a service provider with measurable metrics, rather than merely asserting itself, see Part III.3.
{p:kap-084.26 t:list} - **STOP conditions:** abort criteria whose violation requires a measure, a claim, or a procedure to be stopped, see Part I.4.
{p:kap-084.27 t:list} - **Subsidiarity:** the principle that a task should first be taken on by the smallest, nearest unit; the state becomes active only subsidiarily, see Part II.5.
{p:kap-084.28 t:list} - **Sunset clauses:** the automatic expiry of laws without active renewal, as the counterpart to the STOP conditions of the epistemic infrastructure, applied to legislation itself, see Part III.3.
{p:kap-084.29 t:list} - **Time-to-decision:** the time until a state decision is made, one of the proposed metrics of a state SLA, see Part III.3.
{p:kap-084.30 t:list} - **Tragedy of those unable to exit:** the theory’s structural blind spot: children, those in need of care, and the structurally bound are excluded from the discipline exerted through the capacity to exit, see Part V.4.
{p:kap-084.31 t:list} - **Right of resistance:** the right of self-defense against tyranny, when a state unilaterally cancels its binding to the epistemic infrastructure and regular avenues of correction no longer function, see Part V.3.
{p:kap-084.32 t:list} - **Intermediate realm:** family, associations, cooperatives, neighborhoods, and networks; neither individual nor state, organized by the principle of subsidiarity, see Part II.5.
## Relation to Politics & Law {#kap-085-relation-to-politics-law}
> [ANNOTATION chapter=kap-085-relation-to-politics-law level=2 parent=kap-083-appendix prev=kap-084-glossary-of-core-terms next=kap-086-projection-the-7-levels-of-thought words=640 edition=59]
{p:kap-085.01} This book is part of a larger research program with its own volumes on politics and on law. This section explicitly draws the boundary: what belongs here, what belongs in the respective other volumes – and why this division of labor is not competition.
{p:kap-085.02} different relations deserve clarification, because this book has so far only touched on them at the margin: the relation to classical political theory, the relation to the volume *Research Program Politics – The Power of Humility*, and the relation to the volume *Research Program Law – Knowledge and Artificial Intelligence in the Service of Justice*.
{p:kap-085.03} The relation to classical political theory – Aristotle, the theory of forms of rule, the question of the best constitution – is already clarified elsewhere, in Part VII.4.6. This book replaces the classical question of which form of government is best with the test question: does a given form, right now, meet the admissibility conditions? Regime typology is replaced by ongoing testing, not by a better typology.
{p:kap-085.04} The relation to the politics volume is a different one, and it has so far only been cited in this book, not spelled out. *The Power of Humility* does not ask which structure makes power testable – that is this book’s question. It asks how a holder of power behaves within any given structure: mature or immature, capable of learning or immunized against feedback. The two books work at different levels. This book designs the architecture. The politics volume describes how actors behave under pressure within any architecture – even a well-tested one. A perfectly tested admissibility rule binds no one who does not also want to carry it psychologically; exactly this gap is treated by the politics volume, not this book.
{p:kap-085.05} 3 concrete points of contact can be named. First: “power relapses under stress” from the politics volume is the behavioral counterpart to crises as test cases (Part IV.11) – both diagnose that a system’s true maturity shows only under pressure, not in normal operation. Second: “political systems fail because of themselves” describes, at the behavioral level, the same self-immunization that Part V.3 captures at the structural level as a failure mode. Third, and least exploited so far: the politics volume introduces **legitimacy as an energy currency** – a scarce, consumable resource built up through trust and depleted through disappointment. This book uses “legitimacy” throughout, but never formalizes why it behaves like a scarce resource, rather than like a binary state a state either possesses or does not possess. This is an open gap, not one already closed: a future edition could adopt the energy-currency concept from the politics volume, to underpin the review matrix from Part VII.7.1 not merely with symbols, but with an actual consumption model.
{p:kap-085.06} The relation to the law volume follows the same pattern as to the politics volume, with a different division of labor. Law is treated in this book only as an ordering level *for the state* – validity, dual role, the danger of cheap mercy (Part III.2). How law itself functions as its own domain – its own testing paths, its own matrix, its own cases of capture within the judiciary rather than only between state and law – is the question of the law volume, not this book. The relationship is therefore not a competition between two books on the same subject, but a division of domains in the sense of Part III.1.5: this book treats law from outside, as one of several ordering levels of the state. The law volume treats law from inside, as an autonomous domain with its own testing logic. Anyone seeking an answer to the dual-role question from Part III.2.3 that goes beyond the state – for instance, how courts protect themselves against capture, regardless of whether the state captures them or not – will find it there, not here.
## Projection: The 7 Levels of Thought {#kap-086-projection-the-7-levels-of-thought}
> [ANNOTATION chapter=kap-086-projection-the-7-levels-of-thought level=2 parent=kap-083-appendix prev=kap-085-relation-to-politics-law next=kap-087-history-of-ideas-cross-examined words=636 edition=59]
{p:kap-086.01} This section places the entire book within an overarching thought scheme of the research program and shows how the state appears as one case among several treated subjects.
{p:kap-086.02} This section translates the architecture of this book into a second, independently developed model of the same research program: the seven-level model from *Research Program in 7 Levels of Thought* (github/finkeissen). Like the rest of the appendix, this section supplies translation, not justification – it adds no new premise to the architecture, but shows that it can be carried over into a second, independently tested vocabulary without breaking. This very act of translation is, within the levels-of-thought model itself, assigned to level 6 – the appendix performs, for this book, the same function it here describes.
{p:kap-086.03} The levels-of-thought model divides every process of cognition and action into 7 layers, analogous to the OSI reference model of network technology: 6 mandatory levels (L1–L6), which build on one another, and a normative overlay level (L7), called **discretionary form** – room for design that is admissible only once a mandatory structure is stably fulfilled. The following table maps this book’s building blocks to the 7 levels:
{p:kap-086.04} @>
{p:kap-086.05} p3.4cm>
{p:kap-086.06} X@
{p:kap-086.07} **Level of Thought** & **Correspondence in the State Book**
{p:kap-086.08} L1 Carrier layer & Nature (Part II.6), material infrastructure (Part III.4)
{p:kap-086.09 t:thead} L2 Logic | language | Concept formation, admissibility language (Part I.4)
{p:kap-086.10 t:table} L3 Models | address spaces | The matrix – registered knowledge artifacts (Part III.1.1)
{p:kap-086.11 t:table} L4 Validity | testing paths | Admissibility test, falsifiability, law (Part III.2)
{p:kap-086.12 t:table} L5 Coordination | MMS, separation of powers, procedural chains (Part III.1.1, Part III.3)
{p:kap-086.13 t:table} L6 Interpretation | translation | The appendix itself (Part VII) – history of ideas, historical cases
{p:kap-086.14 t:table} L7 Application (discretionary form) | The state (Part III.3)
{p:kap-086.15} The last row is the actual payoff of this projection. The levels-of-thought glossary defines discretionary form as follows: “the room for design opened up at level 7 [...], freedom under conditions: creative application, possible only once a mandatory structure is stably fulfilled. Discretionary form without the mandatory structure becomes arbitrariness.” That is, translated word for word into a different vocabulary, the same sentence as the central point from this book’s preface: an effective but untested state can still grow without limit. A tested state cannot – even if every one of its measures works. Arbitrariness and effectiveness-without-testing are, in 2 independently developed models of the same research program, the same error under 2 names.
{p:kap-086.16} 2 further correspondences deserve mention. First, the zone of conflict between L4 and L7, which the levels-of-thought model names “validity vs. norm-setting”: science and law often implicitly claim normative authority, even though their jurisdiction lies in testing, not in decision – while politics frequently sets norms that do not rest on tested structures of validity. This is exactly the dual role from Part III.2.3: the state as lawmaker, which must at the same time remain subject to law, otherwise the separation of L4 and L7 collapses into a single, uncontrolled instance. Second, the role of the coordination level L5, described in the levels-of-thought model as governance: “the deliberate negotiation of rules, interfaces, and escalation mechanisms.” That is, word for word, the function this book assigns to the MMS (Part III.1.1) – an enforcement layer with no substantive authority of its own, which makes handoffs between levels technically binding.
{p:kap-086.17} This correspondence is no coincidence, but also no proof. Both models come from the same research program and share the same basic assumptions – that testability precedes authority, that levels must remain cleanly separated, that mixing is the actual failure mode. Two books built from the same premises should be compatible. This does not independently confirm the premises. It only shows that the state book does not contradict itself when translated into the larger program’s language – a consistency test, not a proof of truth.
## History of Ideas Cross-Examined {#kap-087-history-of-ideas-cross-examined}
> [ANNOTATION chapter=kap-087-history-of-ideas-cross-examined level=2 parent=kap-083-appendix prev=kap-086-projection-the-7-levels-of-thought next=kap-088-legitimation-of-rule-from-antiquity-to-the-enlightenment words=101 edition=59]
{p:kap-087.01} This section holds the research program up against the great state theories of history – not to replace them, but to show at which points they answer the same questions differently, or leave them out entirely.
{p:kap-087.02} No thought in this book is new. What is meant to be new is the rigor with which older offers of legitimation are questioned for their testability – not summarized, but cross-examined. The following 5 lines of thought are not prepared as a history of ideas in the neutral sense, but as a genealogy of the immunization techniques that Part V describes as systemic errors.
### Legitimation of Rule from Antiquity to the Enlightenment {#kap-088-legitimation-of-rule-from-antiquity-to-the-enlightenment}
> [ANNOTATION chapter=kap-088-legitimation-of-rule-from-antiquity-to-the-enlightenment level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-087-history-of-ideas-cross-examined next=kap-089-sovereignty-state-of-exception words=132 edition=59]
{p:kap-088.01} **Core arguments:**
{p:kap-088.02 t:list} - Divine right: legitimation through an attribution that is, by construction, unverifiable – the historical archetype of every immunization against testing
{p:kap-088.03 t:list} - Social contract (Hobbes, Locke, Rousseau): a fictional founding moment replaces ongoing testability with one-time consent that never actually took place
{p:kap-088.04 t:list} - Natural law as purported objectivity: shifts the justification into an authority no one can question
{p:kap-088.05 t:list} - Common pattern across all 3 traditions: the justification is relocated into an inaccessible origin – God, contract, or nature – and thereby withdrawn from ongoing testing. Exactly this relocation is what this research program replaces with the test question from Part I.5
{p:kap-088.06 t:list} - Locke, at least, with an opening: the right of resistance upon the ruler’s breach of contract – an early, incomplete precursor to the STOP conditions from Part I.4
### Sovereignty & State of Exception {#kap-089-sovereignty-state-of-exception}
> [ANNOTATION chapter=kap-089-sovereignty-state-of-exception level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-088-legitimation-of-rule-from-antiquity-to-the-enlightenment next=kap-090-bureaucracy-theory-its-blind-spots words=200 edition=59]
{p:kap-089.01} This line of thought leads directly to the historical core of what Part V.3 describes as a systemic error: the state that detaches itself from its own binding. Here lies the legal blueprint for that, formulated by thinkers who sold exactly this as progress.
{p:kap-089.02} **Core arguments:**
{p:kap-089.03 t:list} - Bodin: indivisible sovereignty as the founding principle of the state – the origin of the idea that there must be a level that is itself no longer subject to any test
{p:kap-089.04 t:list} - Hobbes’s Leviathan: security in exchange for unconditional obedience – a trade that preemptively contracts away any further testability
{p:kap-089.05 t:list} - Carl Schmitt: “sovereign is he who decides on the state of exception” – the most precise, most honest formulation of what this book opposes, precisely because it is so blunt
{p:kap-089.06 t:list} - Schmitt’s friend-enemy distinction as an additional instrument: it replaces test questions (“does this measure comply with the STOP conditions?”) with questions of belonging (“who is for it, who against?”) – a mechanism that structurally makes admissibility testing impossible
{p:kap-089.07 t:list} - This line of tradition is not a marginal phenomenon, but a blueprint: what Part V.3 describes as a failure mode was, for Schmitt, not a malfunction, but the actual definition of sovereignty
### Bureaucracy Theory & Its Blind Spots {#kap-090-bureaucracy-theory-its-blind-spots}
> [ANNOTATION chapter=kap-090-bureaucracy-theory-its-blind-spots level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-089-sovereignty-state-of-exception next=kap-091-public-choice-theory-its-reception words=109 edition=59]
{p:kap-090.01} **Core arguments:**
{p:kap-090.02 t:list} - Weber: rational bureaucracy as civilizational progress over arbitrary rule – correct in diagnosis, blind to the flip side
{p:kap-090.03 t:list} - The flip side: adherence to procedure itself becomes a mechanism for avoiding responsibility – “I was only following the rules” replaces substantive review with formal conformity
{p:kap-090.04 t:list} - Luhmann: systems primarily preserve themselves, their purpose only secondarily – descriptively precise, but without a normative consequence, the description factually becomes a justification of the status quo
{p:kap-090.05 t:list} - What remains mere description in Weber and Luhmann, Part V of this volume turns into a named, tested category of error: self-preservation is not a neutral system state, but a STOP-relevant finding
### Public-Choice Theory & Its Reception {#kap-091-public-choice-theory-its-reception}
> [ANNOTATION chapter=kap-091-public-choice-theory-its-reception level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-090-bureaucracy-theory-its-blind-spots next=kap-092-anarcho-capitalist-critique words=102 edition=59]
{p:kap-091.01} **Core arguments:**
{p:kap-091.02 t:list} - Public choice (Buchanan, Tullock): state failure as a structural, not accidental, result of rational actors within political institutions
{p:kap-091.03 t:list} - Core finding: politicians and bureaucrats pursue self-interest like any other market participant – the fiction of the selfless officeholder falls
{p:kap-091.04 t:list} - Reception blockage: the theory is systematically underweighted in political and legal education, even though it is Nobel-Prize-winning – an example of capture of the academic attention economy itself (cf. Part V.1)
{p:kap-091.05 t:list} - Olson: concentrated interests organize more easily than diffuse ones – structurally explains why lobbying power systematically, not accidentally, undermines the provision of public goods (cf. Part V.5)
### Anarcho-Capitalist Critique {#kap-092-anarcho-capitalist-critique}
> [ANNOTATION chapter=kap-092-anarcho-capitalist-critique level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-091-public-choice-theory-its-reception next=kap-093-classical-order-theory-aristotle-to-hegel words=93 edition=59]
{p:kap-092.01} **Core arguments:**
{p:kap-092.02 t:list} - Hoppe, Rothbard, Spooner: the most radical, consistent rejection of every claim to legitimacy – already cited in Part III.3
{p:kap-092.03 t:list} - Merit: forces every milder state theory to disclose its own premises, rather than tacitly presupposing them
{p:kap-092.04 t:list} - Blind spot: structurally underestimates the conditions named in Part III.3.5 that cannot be theorized away – geopolitics, security environment, territory do not disappear by definition
{p:kap-092.05 t:list} - Consequence for this program: radical critique is taken seriously, without the abolition of the state following from it – testing instead of theory means binding, not dissolution
### Classical Order Theory: Aristotle to Hegel {#kap-093-classical-order-theory-aristotle-to-hegel}
> [ANNOTATION chapter=kap-093-classical-order-theory-aristotle-to-hegel level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-092-anarcho-capitalist-critique next=kap-094-marxist-critique-of-the-state words=288 edition=59]
{p:kap-093.01} The preceding subsection treats traditions, this section treats the names every later state theory – approvingly or critically – traces back to. Their absence would have been this appendix’s most conspicuous gap.
{p:kap-093.02} **Core arguments:**
{p:kap-093.03 t:list} - Aristotle: the human being as *zoon politikon* – the state not as an apparatus of coercion, but as the natural completion of the human being. This is exactly the premise Part I.1 disputes, which describes the human being as a navigating system, not one in need of political completion
{p:kap-093.04 t:list} - Machiavelli: *The Prince* describes the preservation of power without justifying it – an early de facto separation of legitimation and function that this program, in Part I.5, turns into an explicit method
{p:kap-093.05 t:list} - Montesquieu: separation of powers as institutionalized mistrust toward every single source of power – the historical precursor to the admissibility test from Part III.1, only without its epistemic layer
{p:kap-093.06 t:list} - Kant: perpetual peace through republican constitutions and publicity – transparency as a condition for peace, the same basic intuition that Part IV.2 translates into freedom of information, but here without a testing mechanism, formulated only as an expectation
{p:kap-093.07 t:list} - Hegel: the state as reason become objective, to which the individual subordinates itself in its highest freedom – the sharpest conceivable counter-pole to this book. Where Hegel elevates the state above testing, because it is itself the final standard of that testing, Part I.5 demands exactly the reverse: no standard is exempt from its own testing
{p:kap-093.08 t:list} - Commonality despite opposition: all 5 thinkers describe the state from its inside perspective – as what it ought to be or actually does, never as what should be testable about it. Exactly this shift from description to testing is this research program’s methodological break
### Marxist Critique of the State {#kap-094-marxist-critique-of-the-state}
> [ANNOTATION chapter=kap-094-marxist-critique-of-the-state level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-093-classical-order-theory-aristotle-to-hegel next=kap-095-institutional-economics-state-formation words=245 edition=59]
{p:kap-094.01} One of the most influential critiques of the state in the history of ideas – and the gap whose absence, in a book devoted to the concentration of state power, would have weighed most heavily.
{p:kap-094.02} **Core arguments:**
{p:kap-094.03 t:list} - Marx/Engels: the state as an instrument of the ruling class, not a neutral ordering power – a critique of power that is structurally closer to public choice (Part VII.4.4) than either camp grants the other: both dispute the fiction of the selfless officeholder, only with a different diagnosis of the cause
{p:kap-094.04 t:list} - The withering away of the state after the abolition of class relations: a telos that is itself unfalsifiable – no observable condition was ever named whose absence would refute the thesis. This prediction thus falls under the same critique Part VII.5 levels at other ultimate justifications
{p:kap-094.05 t:list} - Historical finding rather than theoretical error: every really existing attempt to abolish the state via the dictatorship of the proletariat has instead concentrated it maximally – an empirical counterexample to its own prediction, which the theory itself has never acknowledged as falsification. This very non-acknowledgment is the case of self-immunization, not the original critique of class rule
{p:kap-094.06 t:list} - What remains: the diagnosis (the state as an instrument of concentrated interests) is robust and reappears several times in this book (Part V.1, Part VI.3) – only the solution (abolition through appropriation) is replaced by function-instead-of-theory: not who holds state power, but whether its exercise can be tested, decides legitimacy
### Institutional Economics & State Formation {#kap-095-institutional-economics-state-formation}
> [ANNOTATION chapter=kap-095-institutional-economics-state-formation level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-094-marxist-critique-of-the-state next=kap-096-critical-gaps-in-reception-popper-tocqueville-habermas words=246 edition=59]
{p:kap-095.01} **Core arguments:**
{p:kap-095.02 t:list} - Tilly: state formation as organized violence that retroactively attributes legitimacy to itself (“war making and state making as organized crime”) – an uncomfortable but empirically well-supported genealogy that relativizes every later narrative of legitimation
{p:kap-095.03 t:list} - Michael Mann: the distinction between infrastructural and despotic power – infrastructural power (the ability to act through society) and despotic power (the ability to act without consultation) are independent axes. This distinction matches the architecture from Part III.1.1 almost word for word: the research program aims at maximal infrastructural, minimal despotic power
{p:kap-095.04 t:list} - North: institutions as rules of the game that lower transaction costs – descriptively close to the epistemic infrastructure from Part III.1, but without its normative claim to testing
{p:kap-095.05 t:list} - Acemoglu/Robinson: extractive vs. inclusive institutions as an explanation for the prosperity or decline of nations – empirically broadly supported, but without a mechanism that continuously distinguishes between the two before decline has already occurred. Exactly this gap is what the admissibility test from Part III.1 is meant to close
{p:kap-095.06 t:list} - James C. Scott: *Seeing Like a State* – legibility (making society measurable for administration) as both a precondition and a danger of state access. Scott’s critique of “high modernism” hits a weak point of this program itself: the epistemic infrastructure demanded here (Part III.1) also makes society legible. The difference lies not in legibility itself, but in who controls the criteria of legibility – a distinction only as good as the capture resistance from Part V.1
### Critical Gaps in Reception: Popper, Tocqueville, Habermas {#kap-096-critical-gaps-in-reception-popper-tocqueville-habermas}
> [ANNOTATION chapter=kap-096-critical-gaps-in-reception-popper-tocqueville-habermas level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-095-institutional-economics-state-formation next=kap-097-feminist-postcolonial-critique-of-the-state words=307 edition=59]
> [ANNOTATION gap: R5-STA-11 Popper as political forefather; tribalism as hypothesis. (ed. 67)]
{p:kap-096.01} Three thinkers whose absence from the original draft weighed most heavily – not because they are unknown, but because they stand closest to this program methodologically or substantively.
{p:kap-096.02} **Core arguments:**
{p:kap-096.03 t:list} - Popper: *The Open Society and Its Enemies* – falsifiability as a criterion of scientific as well as political rationality, and the open society as the one that can correct errors, rather than cover them up. This book takes Popper’s basic operation (Part VII.5) directly from the philosophy of science into state theory, without having so far explicitly named this – an uncited methodological ancestor of its own
{p:kap-096.04 t:list} - Popper’s list of adversaries – Plato, Hegel, Marx as “enemies of the open society” – strikingly matches the subsections newly added to this appendix on classical order theory and on the Marxist critique of the state. This is no coincidental correspondence, but the same break, described from 2 different starting points
{p:kap-096.05 t:list} - Tocqueville: *Democracy in America* – associations as a school of freedom and a counterweight to central-state leveling. Practically the classical source for what Part II.5 calls the “intermediate realm” – their absence would have been the most conspicuous individual gap in Part II
{p:kap-096.06 t:list} - Tocqueville’s warning against “soft despotism” – a state that does not oppress, but patronizes, until no one wants to act independently any longer – is the historical long form of what Part II.3 describes as the paternalism trap in a single sentence
{p:kap-096.07 t:list} - Habermas: deliberative legitimation through discourse free of domination – a counter-design to Schmitt’s line of sovereignty (Part VII.4.2), which relocates legitimation not into an inaccessible origin, but into an ongoing procedure. Closer to this program than any other tradition assembled here, with one qualification: discourse free of domination itself remains a regulative ideal without an admissibility criterion by which its own absence could be established in the concrete case
### Feminist & Postcolonial Critique of the State {#kap-097-feminist-postcolonial-critique-of-the-state}
> [ANNOTATION chapter=kap-097-feminist-postcolonial-critique-of-the-state level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-096-critical-gaps-in-reception-popper-tocqueville-habermas next=kap-098-review-matrix-state-theories-compared words=242 edition=59]
{p:kap-097.01} Two perspectives entirely absent from the selection so far – not added for the sake of completeness, but because both challenge a premise the rest of the canon tacitly shares.
{p:kap-097.02} **Core arguments:**
{p:kap-097.03 t:list} - Pateman: *The Sexual Contract* – the classical social contract (Part VII.4.1) already presupposes ordered, equal contracting parties and blanks out that this order itself was preceded by an unnegotiated exclusion. A critique that does not improve the contract, but exposes its founding fiction itself as an untested stipulation – exactly the pattern Part VII.4.1 already criticizes in divine right and natural law, here applied to the contract itself
{p:kap-097.04 t:list} - Chatterjee, Mamdani: the postcolonial state adopts the form of European statehood, without sharing its tacit social preconditions – institutions without the historical substructure on which they grew elsewhere. A warning relevant to the transferability of this research program itself: an architecture that works in one context is not automatically applicable in every other
{p:kap-097.05 t:list} - Shared objection of both lines: the rest of this appendix’s canon – from Hobbes to public choice – treats the state largely as if its problems affected everyone concerned equally. Both critiques insist that access to testability itself can be unequally distributed – whoever stands structurally outside an order claimed to be neutral has more difficulty invoking it as an affected party. This is not a refutation of the test question from Part I.5, but a reminder that its practical application can itself be unequally distributed
### Review Matrix: State Theories Compared {#kap-098-review-matrix-state-theories-compared}
> [ANNOTATION chapter=kap-098-review-matrix-state-theories-compared level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-097-feminist-postcolonial-critique-of-the-state next=kap-099-state-territory-the-three-element-doctrine words=878 edition=59]
{p:kap-098.01} The preceding subsections treat each tradition individually and in its own terms. This matrix applies to all of them the same five criteria this book uses throughout – the same standards by which it also measures its own architecture (cf. Part III.1, Part IV.1, Part V, Part VII.5). The columns: **F** (falsifiability – does the theory name what would refute it?), **P** (problem binding – does it bind rule to a named, testable problem rather than a sweeping claim?), **E** (exit consideration – does capacity to exit have a place in the theory?), **M** (power limitation – does it contain a mechanism against the concentration of power, not merely a warning about it?), **K** (self-correction – does it provide for a revision of its own premises?). Symbols: fulfilled, $\sim$ partially or only formulated as an ideal, $\times$ missing.
{p:kap-098.02 t:thead} **Theory / Tradition** | **F** | **P** | **E** | **M** | **K**
{p:kap-098.04 t:table} Divine right & natural law | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-098.05 t:table} Social contract (Hobbes, Locke, Rousseau) | $\times$ | $\sim$ | $\sim$ | $\sim$ | $\times$
{p:kap-098.06 t:table} Sovereignty (Bodin, Schmitt, Agamben) | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-098.07 t:table} Classical order theory (Aristotle–Hegel) | $\times$ | $\times$ | $\times$ | $\sim$ | $\times$
{p:kap-098.08 t:table} Marxist critique of the state | $\times$ | $\sim$ | $\times$ | $\sim$ | $\times$
{p:kap-098.09 t:table} Bureaucracy & systems theory (Weber, Luhmann) | $\sim$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-098.10 t:table} Public choice (Buchanan, Tullock, Olson) | | $\times$ | $\times$ | $\sim$ | $\times$
{p:kap-098.11 t:table} Anarcho-capitalism (Hoppe, Rothbard, Nozick) | $\sim$ | $\times$ | | | $\times$
{p:kap-098.12 t:table} Institutional economics (Tilly, Mann, North, Acemoglu/Robinson) | $\sim$ | $\sim$ | $\times$ | $\sim$ | $\times$
{p:kap-098.13 t:table} Legibility critique (Scott) | $\times$ | $\times$ | $\times$ | $\sim$ | $\times$
{p:kap-098.14 t:table} Critical rationalism (Popper) | | $\times$ | $\times$ | $\sim$ |
{p:kap-098.15 t:table} Civil society (Tocqueville) | $\times$ | $\times$ | $\sim$ | $\sim$ | $\times$
{p:kap-098.16 t:table} Deliberative legitimation (Habermas) | $\times$ | $\sim$ | $\times$ | $\sim$ | $\sim$
{p:kap-098.17 t:table} Commons (Ostrom, Hardin) | $\sim$ | | $\times$ | $\sim$ |
{p:kap-098.18 t:table} Exit/mobility (Hirschman, Kohr) | $\times$ | $\times$ | | $\sim$ | $\times$
{p:kap-098.19 t:table} Totalitarianism research (Arendt, Friedrich/Brzezinski) | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-098.20 t:table} Feminist & postcolonial critique (Pateman, Chatterjee) | $\times$ | $\sim$ | $\times$ | $\sim$ | $\times$
{p:kap-098.21 t:table} Legal positivism & critique of power (Kelsen, Foucault) | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-098.22 t:table} Three-element doctrine (Jellinek) | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-098.23 t:table} **This research program (self-application)** | $\sim$ | | | | $\sim$
{p:kap-098.24} **Core arguments:**
{p:kap-098.25 t:list} - Most conspicuous pattern: almost no tradition satisfies falsifiability (F) – Popper and, with qualifications, public choice are the only exceptions. This confirms the basic thesis formulated in Part I.5: state theory has historically, almost throughout, not been designed to be capable of failing by its own predictions
{p:kap-098.26 t:list} - A missing F is more than a gap in a table column. It literally means: the theory hangs in the air – it names no condition under which it would prove itself wrong, and can therefore not be forced into correction by even the clearest counter-finding from reality (Part II.6). This distinguishes “hard to test” from “not designed to be tested”: divine right and the doctrine of sovereignty are not simply incomplete precursors of this program. They answer a different question – legitimation instead of testing – which is why nowhere in reality is there a ground they could have lost
{p:kap-098.27 t:list} - Second most conspicuous pattern: self-correction (K) is missing almost everywhere – only Popper (by definition) and Ostrom (through empirical openness to counterexamples) satisfy it. Most traditions describe their subject without providing a mechanism that revises their own description
{p:kap-098.28 t:list} - No single theory satisfies all 5 criteria – not even the traditions substantively closest to this program (Popper, Ostrom, anarcho-capitalism). This is no coincidence, but exactly the gap testing instead of theory claims to close: not a new position alongside the existing ones, but one that wants to be measured by the criteria the others fail on
{p:kap-098.29 t:list} - The last row is not entered neutrally, but follows the same self-application as the known-failure register in Part VII.6.5: problem binding (P), exit consideration (E), and power limitation (M) are structurally anchored through the architecture described in Part III.1.1, the capacity to exit as a testing criterion (Part IV.1), and the admissibility rules (Part III.1) – entered as because they are anchored in the design, not because they have already proven themselves empirically
{p:kap-098.30 t:list} - Falsifiability (F) is only $\sim$: the program names criteria on which it would fail (Part VII.5), and the known-failure register has, since KF-006 (Part VII.6.5), also contained a first substantive-theoretical, not merely editorial, correction – the three-stage architecture from Part III.1.1 was simplified relative to its own source. A single corrected case does not yet justify a : the proof requires repeated, not merely one-time, correction at inconvenient points
{p:kap-098.31 t:list} - Self-correction (K) is likewise only $\sim$, for the same reason Part VII.5 states openly: possessing a correction mechanism is different from having tested it on one’s own inconvenient case. This matrix itself becomes part of the test – its next revision is the first place where it will show whether F and K become or remain $\sim$
### State Territory: The Three-Element Doctrine {#kap-099-state-territory-the-three-element-doctrine}
> [ANNOTATION chapter=kap-099-state-territory-the-three-element-doctrine level=3 parent=kap-087-history-of-ideas-cross-examined prev=kap-098-review-matrix-state-theories-compared next=kap-100-historical-case-studies-systemic-errors words=365 edition=59]
{p:kap-099.01} Georg Jellinek defined the state in 1900 via 3 elements: state people, state territory, state power. Only where all 3 come together – a population, a delimited territory, an effective power of rule – does a state exist in the legal sense. This doctrine remains standard in international law to this day and has not appeared in this book so far, even though it is the most obvious classical counterpart to the elementary components from Part II.
{p:kap-099.02} The comparison is worthwhile, because it exposes a confusion that otherwise easily creeps in. In Jellinek, state territory is not a natural boundary, but a jurisdictional boundary – a politically drawn, historically grown line, not one given by resources or geography. Part II.6 (nature) treats physical limits as a non-negotiable boundary condition. State territory in Jellinek’s sense is the exact opposite: negotiable, historically shifted, often arbitrarily drawn. Whoever takes the two to be the same confuses a resource question with a jurisdictional question.
{p:kap-099.03} The review matrix shows why the three-element doctrine is entered throughout with $\times$, despite its unbroken practical significance to this day. It is a doctrine of definition, not of testing: it establishes what makes a state recognizable as a state, but says nothing about whether its exercise of rule over that territory is legitimate. A state that controls its territory with the most brutal violence satisfies the 3 elements just as fully as a state that administers it testably in the sense of the admissibility rules from Part I.4. Jellinek answers the question of what a state *is*. This book places beside it the question of whether it can also *justify* its rule over that territory – and exactly this second question is entirely missing from the three-element doctrine.
{p:kap-099.04} For the exit logic from Part III.3.6, the concept of territory nonetheless supplies a useful building block: jurisdictional boundaries are the place where exit and entry happen at all. Without a delimited state territory there would be no competition among systems, only a single, undifferentiated field. In this sense the three-element doctrine is not a superfluous relic, but the conceptual precondition for the mechanism Part III.3.6 describes – even if it does not itself justify it.
## Historical Case Studies: Systemic Errors {#kap-100-historical-case-studies-systemic-errors}
> [ANNOTATION chapter=kap-100-historical-case-studies-systemic-errors level=2 parent=kap-083-appendix prev=kap-099-state-territory-the-three-element-doctrine next=kap-101-capture-of-epistemic-infrastructure-case-examples words=91 edition=59]
{p:kap-100.01} For each of the 9 failure modes from Chapter V, this section supplies at least one historical example – as a counter-check, not as proof: the architecture is meant to be able to fail against reality, not only against itself.
{p:kap-100.02} Part V has documented 6 of these systemic errors here historically. None of them is a theoretical possibility – each has already occurred, repeatedly, documented. These case studies are not illustration for the sake of variety, but proof that the architecture was developed on real cases, not at the drawing board.
### Capture of Epistemic Infrastructure: Case Examples {#kap-101-capture-of-epistemic-infrastructure-case-examples}
> [ANNOTATION chapter=kap-101-capture-of-epistemic-infrastructure-case-examples level=3 parent=kap-100-historical-case-studies-systemic-errors prev=kap-100-historical-case-studies-systemic-errors next=kap-102-mercy-vs-rigidity-historical-pendulum-swings words=139 edition=59]
{p:kap-101.01} **Core arguments:**
{p:kap-101.02 t:list} - Court historiography: the systematic rewriting of the past on behalf of power, from the Roman *damnatio memoriae* to modern archive purges
{p:kap-101.03 t:list} - State churches as an early, institutionalized form of the monopolization of truth – heresy as a category protects not truth, but interpretive authority
{p:kap-101.04 t:list} - Lysenkoism: politically enforced pseudoscience in the Soviet Union as a blueprint for the complete hijacking of epistemic institutions – scientists who objected lost not the argument, but their position
{p:kap-101.05 t:list} - The forced conformity (*Gleichschaltung*) of press, judiciary, and science in 1933–1945 as an extreme case of complete infrastructure capture within a few months – the speed refutes any assumption that such a thing needs decades
{p:kap-101.06 t:list} - Milder, more contemporary forms: commissioned studies with a predetermined result, the revolving door between regulatory agency and regulated industry (treated further in Part VII.6.3)
### Mercy vs. Rigidity: Historical Pendulum Swings {#kap-102-mercy-vs-rigidity-historical-pendulum-swings}
> [ANNOTATION chapter=kap-102-mercy-vs-rigidity-historical-pendulum-swings level=3 parent=kap-100-historical-case-studies-systemic-errors prev=kap-101-capture-of-epistemic-infrastructure-case-examples next=kap-103-state-detaches-from-infrastructure-historical-self-empowerme words=139 edition=59]
{p:kap-102.01} **Core arguments:**
{p:kap-102.02 t:list} - Weimar Republic: a principle of legality with no defensive capacity against its own enemies – mercy becomes self-abandonment, not virtue (cf. Part V.2)
{p:kap-102.03 t:list} - McCarthy era: rigidity as overcorrection – the logic of suspicion replaces the logic of proof, the mercy boundary tips into the opposite wrong direction
{p:kap-102.04 t:list} - Postwar denazification: inconsistently oscillating between both poles – “Persil certificates” for elites (cheap mercy) alongside excessive prosecution of individuals with no proximity to the system (rigidity without precision)
{p:kap-102.05 t:list} - Latin American amnesty laws for military dictatorships (among others Argentina, Chile, Brazil): “cheap mercy” in the literal sense – legally certified impunity for power elites alongside simultaneous rigidity toward the civilian population
{p:kap-102.06 t:list} - Shared finding: the balance almost never tips randomly, but systematically in favor of the powerful – mercy for those on top, rigidity for those below
### State Detaches from Infrastructure: Historical Self-Empowerment {#kap-103-state-detaches-from-infrastructure-historical-self-empowerme}
> [ANNOTATION chapter=kap-103-state-detaches-from-infrastructure-historical-self-empowerme level=3 parent=kap-100-historical-case-studies-systemic-errors prev=kap-102-mercy-vs-rigidity-historical-pendulum-swings next=kap-104-the-tragedy-of-those-unable-to-exit-historical-evidence words=132 edition=59]
{p:kap-103.01} These cases are the practical application of what Part VII.4.2 described as theory in Schmitt.
{p:kap-103.02} **Core arguments:**
{p:kap-103.03 t:list} - Enabling Act of 1933: the legally correct self-abolition of legal binding through a formally proper procedure – the historical extreme case of what Part V.3 describes, and the proof that adherence to procedure alone prevents nothing
{p:kap-103.04 t:list} - Reichstag Fire Decree: state of exception as a permanent state – the “temporary” was never taken back
{p:kap-103.05 t:list} - Roman office of dictator: originally strictly time-limited (6 months), historically the pattern for every later expansion of powers that became permanent (Sulla, Caesar) – the institution itself was orderly, its abuse systematic
{p:kap-103.06 t:list} - Self-amnestying constitutional amendments (various presidents who had their own term limits lifted via referendum or constitutional court): a modern, formally legal continuation of the same logic
### The Tragedy of Those Unable to Exit: Historical Evidence {#kap-104-the-tragedy-of-those-unable-to-exit-historical-evidence}
> [ANNOTATION chapter=kap-104-the-tragedy-of-those-unable-to-exit-historical-evidence level=3 parent=kap-100-historical-case-studies-systemic-errors prev=kap-103-state-detaches-from-infrastructure-historical-self-empowerme next=kap-105-underprovision-of-public-goods-historical-cases words=89 edition=59]
{p:kap-104.01} **Core arguments:**
{p:kap-104.02 t:list} - Serfdom and servant ordinances: legally certified immobility as a direct instrument for securing power, not a side effect
{p:kap-104.03 t:list} - Emigration bans in socialist states (East Germany, Soviet Union): exit is recognized as a systemic risk and therefore banned, rather than substantively refuted – an involuntary admission that the competition logic from Part III.3.6 would have worked
{p:kap-104.04 t:list} - Passport and registration systems, visa requirements, capital controls: modern, milder, but structurally related continuations of the same logic – exit is not banned, but made more expensive and slower
### Underprovision of Public Goods: Historical Cases {#kap-105-underprovision-of-public-goods-historical-cases}
> [ANNOTATION chapter=kap-105-underprovision-of-public-goods-historical-cases level=3 parent=kap-100-historical-case-studies-systemic-errors prev=kap-104-the-tragedy-of-those-unable-to-exit-historical-evidence next=kap-106-self-referential-rigidity-historical-cases words=101 edition=59]
{p:kap-105.01} **Core arguments:**
{p:kap-105.02 t:list} - The enclosure movement in 18th-century England: privatizing the commons solved the overuse problem, but created a new distribution problem – not clean evidence for a single solution, but for the complexity of the field
{p:kap-105.03 t:list} - Cholera conferences of the 19th century: an early, mostly failed attempt at international coordination on a classic cross-border public good – national reservations of sovereignty blocked effective measures for decades
{p:kap-105.04 t:list} - The ozone layer (Montreal Protocol) as a rare counterexample of a globally coordinated problem actually solved – shows that Part V.5 is not fatalism, but a describable spectrum between failure and success
### Self-Referential Rigidity: Historical Cases {#kap-106-self-referential-rigidity-historical-cases}
> [ANNOTATION chapter=kap-106-self-referential-rigidity-historical-cases level=3 parent=kap-100-historical-case-studies-systemic-errors prev=kap-105-underprovision-of-public-goods-historical-cases next=kap-107-lawyers-politicians-self-immunization-technique words=100 edition=59]
{p:kap-106.01} **Core arguments:**
{p:kap-106.02 t:list} - Scholasticism after Aquinas: appeal to authority increasingly replaces independent testing – a centuries-long, self-inflicted rigidification of an originally testing system of thought
{p:kap-106.03 t:list} - Soviet party doctrine: criticism of the system is defined as counter-revolution – the system can no longer correct itself, by the logic of its own concepts, because every correction already counts as an attack
{p:kap-106.04 t:list} - Shared mechanism of both cases: self-referential rigidity does not occur because testing is missing, but because testing itself is declared a forbidden category – the subtlest of the 6 systemic errors treated here, because it disguises itself as vigilance
## Lawyers & Politicians: Self-Immunization Technique {#kap-107-lawyers-politicians-self-immunization-technique}
> [ANNOTATION chapter=kap-107-lawyers-politicians-self-immunization-technique level=2 parent=kap-083-appendix prev=kap-106-self-referential-rigidity-historical-cases next=kap-108-legal-immunization-techniques words=106 edition=59]
> [ANNOTATION gap: R5-STA-12 Attitude marketing treated as self-immunization. (ed. 67)]
> [ANNOTATION gap: R6-STA-09 Attitude-marketing wording sharpened. (ed. 70)]
{p:kap-107.01} An especially relevant section for constitutional lawyers and political observers: a systematic collection of the techniques by which law and politics traditionally immunize themselves against exactly the testing this book demands.
{p:kap-107.02} This section is deliberately the most detailed in the appendix. If sincerity is inner coherence (Part I.1) and insincerity a data error, then law and politics are the two professional fields that have cast this data error most professionally into procedures, formulas, and institutions. This is not a moral accusation against individual people, but a structural analysis of the technique itself – which is why the last subsection (Part VII.6.4) deliberately also shows the counterexample.
### Legal Immunization Techniques {#kap-108-legal-immunization-techniques}
> [ANNOTATION chapter=kap-108-legal-immunization-techniques level=3 parent=kap-107-lawyers-politicians-self-immunization-technique prev=kap-107-lawyers-politicians-self-immunization-technique next=kap-109-political-rhetoric-self-legitimation words=212 edition=59]
{p:kap-108.01} **Core arguments:**
{p:kap-108.02 t:list} - Legal positivism as a claim of neutrality: “the law is the law” formally exempts from substantive review – historically the central line of defense at the Nuremberg trials (“orders were orders,” “the law was the law”)
{p:kap-108.03 t:list} - The Radbruch formula as a late, incomplete correction: law that violates justice to an unbearable degree is not law – a testing criterion, but one formulated only after the catastrophe, not before
{p:kap-108.04 t:list} - Constitutional interpretation as covert empowerment: the claim that an interpretation is compelled conceals the political decision that was actually made
{p:kap-108.05 t:list} - Fetishization of procedure: correct procedure becomes a substitute for substantive testability – exactly the confusion Part I.1 names as a data error, here institutionalized and fitted with a robe
{p:kap-108.06 t:list} - Expert-opinion culture: purchasable expertise as formal acquisition of legitimacy without genuine testability – the opinion replaces the test instead of delivering it
{p:kap-108.07 t:list} - *Judicial restraint* as a cover: judicial restraint is invoked where testing would actually be called for, and abandoned where it would be inconvenient
{p:kap-108.08 t:list} - Legal-dogmatic complexity as an access barrier: a language intentionally or factually accessible only to insiders undermines the public traceability demanded in Part IV.2
{p:kap-108.09 t:list} - Settlement pressure as truth avoidance: the smooth half-truth is rewarded, truth-duty sanctions are rarely used (Part III.2.5)
### Political Rhetoric: Self-Legitimation {#kap-109-political-rhetoric-self-legitimation}
> [ANNOTATION chapter=kap-109-political-rhetoric-self-legitimation level=3 parent=kap-107-lawyers-politicians-self-immunization-technique prev=kap-108-legal-immunization-techniques next=kap-110-revolving-door-economy words=248 edition=59]
{p:kap-109.01} **Core arguments:**
{p:kap-109.02 t:list} - “The will of the people”: a formula that is, by construction, unfalsifiable – there is no procedure that could clearly refute it, and exactly that makes it so useful for whoever claims it
{p:kap-109.03 t:list} - The election-victory-as-blank-check fallacy: democratic legitimation of forming a government is tacitly reinterpreted as legitimation of every individual measure – a category error with a long tradition
{p:kap-109.04 t:list} - Rhetoric of no alternative: exclusion of testing by claiming that no alternatives exist, instead of naming and refuting the alternatives
{p:kap-109.05 t:list} - Reason of state: a term that explicitly cancels the problem binding from Part I.4 – the measure is no longer bound to a named problem, but to an unnamed, supposedly higher purpose
{p:kap-109.06 t:list} - Crisis rhetoric as a permanent state: the historically repeatedly observed transition from time-limited exception to permanent power (cf. Part VII.4.2 on Schmitt) – the crisis rarely ends where the power ends
{p:kap-109.07 t:list} - Externalizing responsibility through personalization: errors are attributed to predecessors, external circumstances, or “the system” – the same shifting of responsibility Part I.2 describes at the individual level, here institutionally organized
{p:kap-109.08 t:list} - Net-value-creation check as a countertool: what actual value creation remains for those affected once one subtracts a measure’s or an officeholder’s self-presentation – from appearance to substance? The test is deliberately simple to apply: rhetoric, ceremony, and announcement are mentally subtracted; what remains is either a demonstrable benefit or merely a change of who makes the decisions – the latter is not legitimation, but merely its showpiece
### Revolving-Door Economy {#kap-110-revolving-door-economy}
> [ANNOTATION chapter=kap-110-revolving-door-economy level=3 parent=kap-107-lawyers-politicians-self-immunization-technique prev=kap-109-political-rhetoric-self-legitimation next=kap-111-law-politics-in-the-service-of-testability words=113 edition=59]
{p:kap-110.01} **Core arguments:**
{p:kap-110.02 t:list} - Movement between regulatory agency, politics, and regulated industry as a structural vehicle for capture – not corruption in the narrow sense, but a legal, predictable shift of incentives
{p:kap-110.03 t:list} - Party financing by regulated industries as an institutionalized conflict of interest rarely named as such
{p:kap-110.04 t:list} - Delayed payment: pension claims, consulting contracts, and board seats after leaving office as retroactive compensation for regulatory leniency during the term of office – the benefit arises, but only after the testable phase
{p:kap-110.05 t:list} - Consequence for this program: admissibility rules would need to capture career paths, not only individual decisions – a gap Part III.1 has not yet closed, and which is openly named here
### Law & Politics in the Service of Testability {#kap-111-law-politics-in-the-service-of-testability}
> [ANNOTATION chapter=kap-111-law-politics-in-the-service-of-testability level=3 parent=kap-107-lawyers-politicians-self-immunization-technique prev=kap-110-revolving-door-economy next=kap-112-this-volume-s-known-failure-register words=453 edition=59]
{p:kap-111.01} Fairness requires showing the counterexample. The critique of the preceding 3 subsections does not hit the profession as such, but specific mechanisms of immunization. Law and politics can produce testability just as well as they can prevent it – the following examples show when they actually did so.
{p:kap-111.02} **Core arguments:**
{p:kap-111.03 t:list} - Constitutional adjudication with genuine power of judicial review: institutionalized testability against one’s own legislature – exactly the counter-model to the self-empowerment from Part VII.5.3
{p:kap-111.04 t:list} - *Youngstown Sheet & Tube Co. v. Sawyer* (US Supreme Court, 1952): one of the few decisions in which a court actually stopped an executive measure declared a wartime necessity – the nationalization of the steel industry during the Korean War – rather than adopting the reason-of-state rhetoric from Part VII.6.2
{p:kap-111.05 t:list} - The Watergate special prosecutor (1973/74): legal testing reached through to the highest executive level and forced resignation and accountability – rare enough to count as a historical exception, but real enough to refute the notion that immunization is a law of nature
{p:kap-111.06 t:list} - The Peaceful Revolution in East Germany in 1989: the narrative of an overwhelming, seamless security apparatus – the core of the reason-of-state rhetoric from Part VII.6.2 – lost its paralyzing effect long before anything about legitimation formally changed. Decisive was a fear filter: a critical mass of citizens tested the narrative not rhetorically, but through physical presence – and thereby refuted it more simply than any court could have. This is the same capacity to exit from Part III.3.6 and Part IV.1, only exercised collectively rather than individually
{p:kap-111.07 t:list} - Freedom-of-information laws: legal instruments that first technically enable public traceability (Part IV.2), rather than merely asserting it
{p:kap-111.08 t:list} - Legally anchored whistleblower protection: the recognition that internal review can matter more than institutional loyalty – a rare case in which law is deployed against its own hierarchy
{p:kap-111.09 t:list} - Independent courts of audit with genuine sanctioning powers: one of the few institutions that systematically bind state action to verifiable effect rather than to adherence to procedure
{p:kap-111.10 t:list} - Commonality of all 7 counterexamples: they did not arise because lawyers or politicians wanted, on their own, to become more testable, but because external pressure – press, the public, competing power, in the 1989 case the sheer physical presence of many citizens – forced the testing. This relativizes the optimism of this subsection without refuting it: testability rarely arises voluntarily, but it arises
{p:kap-111.11 t:list} - Consequence: this section’s diagnosis is not a rebuke of the professions, but an invitation – every legal and political technique can be asked whether it produces testability or prevents it. This is the same test question from Part I.5, only applied concretely to the two professional fields with the most practice in the opposite direction
### This Volume’s Known-Failure Register {#kap-112-this-volume-s-known-failure-register}
> [ANNOTATION chapter=kap-112-this-volume-s-known-failure-register level=3 parent=kap-107-lawyers-politicians-self-immunization-technique prev=kap-111-law-politics-in-the-service-of-testability next=kap-113-empirical-testing-states-compared words=805 edition=59]
{p:kap-112.01} A register that collected only confirmed cuts would itself commit exactly the self-immunization that Part VII.6.1–VII.6.3 warn against: it would never measure its own criteria against a case in which they themselves failed. Part VI.3 states that proof of actual self-correction – not merely the claim of being correctable – remains outstanding so far. This section supplies it, with 7 cases that actually occurred during this volume’s own creation. An entry here counts not as a blemish, but as evidence that the testing actually takes hold, rather than merely being claimed.
{p:kap-112.02} **Core arguments:**
{p:kap-112.03 t:list} - **KF-001 – Intermediate realm without a relation-to-the-state building block.** Individual, economy, and nature (Part II) each contained an explicit “relation to the state” point, tying the component back to Part III/IV. The intermediate realm broke off after the subsidiarity point, without this building block. *Cause:* the 4 components were not formulated in one pass, but one after another; the symmetry check between sibling sections was omitted. *Correction:* the intermediate realm received the missing building block, with a back-reference to Part IV.4. *Status:* corrected.
{p:kap-112.04 t:list} - **KF-002 – Dyad intermediate realm $\leftrightarrow$ state structurally underprovided.** Of the 12 interactions in Part IV, intermediate realm $\leftrightarrow$ state was the only one with neither an introductory framing note nor a bullet depth comparable to the other dyads (3 instead of 4–8 points). *Cause:* the same missing symmetry check as in KF-001, here at the level of interactions rather than components. *Correction:* the framing note was added, expanded by 2 bullets (direction of financing as an indicator, feedback to the creeping nationalization from Part II.5). *Status:* corrected.
{p:kap-112.05 t:list} - **KF-003 – Announced interlocking not delivered.** The framing note for the dyad economy $\leftrightarrow$ nature $\leftrightarrow$ epistemic infrastructure (Part IV.5) announced the given-response-use chain from Part III.4 – but the bullets beneath it never took up its core statement (“whoever owns the line owns the veto”) again. The interlocking was claimed, not carried out. *Cause:* the framing note was added after the bullets, without retroactively adjusting the bullets – a consistency error between announcement and execution. *Correction:* a bullet was added that explicitly brings infrastructure control back into the dyad. *Status:* corrected.
{p:kap-112.06 t:list} - **KF-004 – Reference fragility across editions.** During several restructurings (including the insertion of new subsections in Part III.3 and Part II), existing cross-references were not systematically moved along with them. Over 20 references temporarily pointed to the wrong sections, unnoticed until a targeted full review. *Cause:* the book claims its cross-references are part of the argument, but has no automated check of these references – reproducibility (Part VI.3) was ensured manually, not structurally. *Correction:* all affected references were individually checked against a generated structure map and corrected. *Status:* corrected, but without permanent protection against recurrence at the next restructuring.
{p:kap-112.07 t:list} - **KF-005 – Additions-only growth without a retrenchment check.** Across several editions, only additions were made, never a check of whether existing sections could be shortened or removed. *Cause:* every expansion arose from a single, individually justified occasion, without an overall check of scope. *Finding:* this is exactly the retrenchment asymmetry described in Part III.3.1 – here applied to the book itself, not only to the state. *Status:* not corrected. A shortening review remains an open task.
{p:kap-112.08 t:list} - **KF-006 – Architecture simplified relative to its own source.** Part III.1.1 described the underlying pipeline as 3 levels (program, MMS, state) and thereby left out legacy, matrix, hypotheses, and predictions as their own stations. *Cause:* the simplification arose before the actual structure of github/finkeissen was available in detail, and was never checked against the source afterward. *Correction:* Part III.1.1 was expanded with the missing stations, the state was reclassified as an application layer rather than a third basic level, and Part VI.5 was supplemented with a concrete pipeline run. *Status:* corrected – the first substantive-theoretical, not merely editorial, correction in this register.
{p:kap-112.09 t:list} - **KF-007 – Operationalization gap confirmed by external review.** 3 independent external models, asked to assess this volume, independently arrived at the same finding: the empirical review matrices (Part VII.7) remain illustrative rather than evidenced, and a single, fully worked-out example of an admissibility test on a real case is missing. *Cause:* the architecture had so far been tested against itself and against historical cases (Part VII.4), never against a single, current, fully worked-through case. *Correction:* Part VI.5.1 now carries out a complete pipeline run on the Berlin rent cap, with named, evidenced figures rather than mere illustration. *Status:* partially corrected – a single case does not fully close the gap, since the review matrices from Part VII.7 remain unevidenced and a broader, systematic case base remains an outstanding task.
{p:kap-112.11} All 7 cases remain openly viewable here, even after their correction – a register that subsequently made its own errors disappear would itself again be a case of self-immunization, of the kind Part VII.6.1–VII.6.3 diagnose elsewhere.
## Empirical Testing: States Compared {#kap-113-empirical-testing-states-compared}
> [ANNOTATION chapter=kap-113-empirical-testing-states-compared level=2 parent=kap-083-appendix prev=kap-112-this-volume-s-known-failure-register next=kap-114-codebook-how-the-symbols-come-about words=263 edition=59]
{p:kap-113.01} Here the review matrix is applied for the first time not to theories, but to real states and their organs – with a temporal dimension added: not only the current state, but direction, pace, and reversibility of the development.
{p:kap-113.02} The preceding matrix (VII.4.11) assesses theories. This section applies the same testing logic to really existing states and their organs – and adds a temporal dimension that is naturally missing from the theory comparison. The shift from comparing ideas to comparing countries is a change of register, not a category error: if testing instead of theory is meant to be more than a claim (preface, Part I.5), the testing architecture must also be shown to work on concrete, nameable cases – not only on its intellectual-historical precursors. This matrix is explicitly a first, revisable pass, not a final finding: it condenses publicly accessible, broadly documented assessments (for instance from constitutional comparison, rule-of-law, and state-capacity research) onto this book’s 5 criteria, but does not replace any of the specialized indices it orients itself by. Like the known-failure register (VII.6.5), this matrix too understands itself as something that wants to be measured against its own next revision. What is condensed here for 10 states into 5 symbols is fully worked out for a single, real case in Part VI.5.1 – the Berlin rent cap as first evidence that this condensation can actually be traced back to concrete figures. Before the symbols themselves appear, the following subsection discloses how they come about – otherwise the obvious objection would remain that the matrix is illustration rather than testing.
### Codebook: How the Symbols Come About {#kap-114-codebook-how-the-symbols-come-about}
> [ANNOTATION chapter=kap-114-codebook-how-the-symbols-come-about level=3 parent=kap-113-empirical-testing-states-compared prev=kap-113-empirical-testing-states-compared next=kap-115-review-matrix-states-their-organs words=752 edition=59]
{p:kap-114.01} A matrix that demands admissibility, falsifiability, and self-correction of others must not assign its own symbols by gut feeling. This subsection makes the so-far-implicit attribution logic explicit – not as a finished methodology, but as a first, testable version of one, building on this volume’s already existing components rather than replacing them.
{p:kap-114.02} The symbols follow a uniform decision rule that carries over the distinction demanded in Part V.7 between the *existence* and the *use* of a structure:
{p:kap-114.03 t:list} - – the criterion is institutionally anchored *and* demonstrably used in practice, not merely formally kept on the books
{p:kap-114.04 t:list} - $\sim$ – the criterion is anchored, but applied only patchily, rarely, or without consequence
{p:kap-114.05 t:list} - $\times$ – the criterion is institutionally missing, or an existing rule is systematically circumvented
{p:kap-114.06} For each column, a dedicated guiding indicator applies, oriented on quantities already named in this book:
{p:kap-114.07 t:list} - **F (falsifiability)**: does a *binding* evaluation duty with an actual consequence exist – for instance a sunset clause that has actually once really lapsed rather than being routinely extended (institutional discriminating power, Part VII.7.3)? A mere reporting duty without consequence does not count, even if it is regularly fulfilled
{p:kap-114.08 t:list} - **P (problem binding in practice)**: official-liability rate, time-to-decision in administrative decisions, and net trust score from citizen surveys (service-provider metrics, Part VII.7.3) as a proxy for whether administrative action is demonstrably tied to a named problem rather than to itself
{p:kap-114.09 t:list} - **E (exit consideration)**: factual exit costs – capital controls, citizenship law, effective taxation upon emigration (Part VII.7.3) – not merely the constitutionally guaranteed freedom to leave
{p:kap-114.10 t:list} - **M (power limitation)**: the 5-column breakdown by executive, legislature, judiciary, epistemic infrastructure, and civil society (Part VII.7.2) – an overall M below requires at least 3 of 5 organs with effective, not merely formal, binding
{p:kap-114.11 t:list} - **K (self-correction)**: the result of the three-question test from Part IV.3 applied to the respective most recent major crisis – were exceptional powers actually taken back, not merely formally time-limited?
{p:kap-114.12} As a calibration reference, not as a substitute, established, broadly collected indices serve here: the V-Dem dataset for horizontal accountability and power limitation, the Rule of Law Index of the World Justice Project for admissibility and procedural questions, the World Bank’s Worldwide Governance Indicators for administrative quality, and the OECD surveys on regulatory policy and budget transparency for evaluation duties. None of these indices directly maps F/P/E/M/K from this book – they supply raw data from which the 5 guiding indicators above can be derived, not finished values to copy.
{p:kap-114.13} Three cells, worked out as examples rather than merely entered:
{p:kap-114.14} **Core arguments:**
{p:kap-114.15 t:list} - **Switzerland – E:** . No capital controls, free capital and largely free personal mobility within the European environment, no general exit taxation for private individuals. The strongest evidence, however, lies below the national border: cantonal tax competition permits exit *within* the state, without a change of country being necessary – the same logic Part III.3.6 describes as power limitation through competition, here carried over to column E
{p:kap-114.16 t:list} - **Singapore – F:** . The Auditor-General’s Office publicly audits annually, performance budgeting ties fund allocation to KPIs, a Pro-Enterprise Panel continuously reviews existing regulation for currency. Exactly for this reason the symbol in Part VII.7.1 carries the addendum that this happens “out of efficiency logic, not power limitation” – the codebook confirms F without delivering M along with it; the two columns are especially clearly decoupled here
{p:kap-114.17 t:list} - **Venezuela – M:** $\times$. Repeated enabling laws (Ley Habilitante) allowed rule by decree bypassing the legislature, the 2004 reshuffling of the Supreme Court largely disabled the judiciary as a control authority, and the constituent assembly convened in 2017, superior to the National Assembly, effectively stripped jurisdiction from the one organ still under opposition control. Under the 5-column rule above, a single intact organ (the weakened, but not entirely vanished, civil society from Part VII.7.2) is not enough for more than $\times$
{p:kap-114.18} What this codebook does not accomplish: an evidenced attribution for all 50 cells of the matrix. That would, taken consistently to its conclusion, not be a task for a book page, but for an accompanying, versioned data sheet in the sense of the pipeline described in Part III.1.1 – the same matrix level already provided there for other knowledge artifacts, here carried over to the states matrix. The “specialized indices” VII.7.3 refers to would, in it, not be a footnote but a machine-readable source per cell. Until then, this matrix remains what its own framing note above has long since admitted: a first, revisable pass.
### Review Matrix: States & Their Organs {#kap-115-review-matrix-states-their-organs}
> [ANNOTATION chapter=kap-115-review-matrix-states-their-organs level=3 parent=kap-113-empirical-testing-states-compared prev=kap-114-codebook-how-the-symbols-come-about next=kap-116-organs-in-detail-power-limitation-by-branch words=451 edition=59]
{p:kap-115.01} The selection of the 10 states follows no claim to completeness, but a deliberate spread: established democracies of different design (federal/direct-democratic, presidential, parliamentary with strong constitutional adjudication), highly efficient systems with weak political power limitation, an example of rapid postcolonial institution-building, a documented case of institutional decay, and the extreme case of complete capture with no exit option. The criteria F/P/E/M/K are the same as in VII.4.11, but here applied to actual practice rather than to the theoretical claim:
{p:kap-115.02 t:thead} **State** | **F** | **P** | **E** | **M** | **K**
{p:kap-115.04 t:table} Switzerland | $\sim$ | | | |
{p:kap-115.05 t:table} Estonia | $\sim$ | | $\sim$ | $\sim$ |
{p:kap-115.06 t:table} Germany | $\sim$ | $\sim$ | $\sim$ | | $\sim$
{p:kap-115.07 t:table} USA | $\sim$ | $\times$ | $\sim$ | | $\sim$
{p:kap-115.08 t:table} Botswana | $\times$ | $\sim$ | $\sim$ | $\sim$ | $\sim$
{p:kap-115.09 t:table} Singapore | | | $\sim$ | $\times$ | $\sim$
{p:kap-115.10 t:table} Rwanda | $\times$ | $\sim$ | $\times$ | $\times$ | $\sim$
{p:kap-115.11 t:table} Venezuela | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-115.12 t:table} China | $\times$ | $\sim$ | $\times$ | $\times$ | $\times$
{p:kap-115.13 t:table} North Korea | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-115.14} **Core arguments:**
{p:kap-115.15 t:list} - Most conspicuous pattern, as already with the theories: falsifiability (F) is rarely more than $\sim$ even in established democracies – courts of audit and evaluation duties exist almost everywhere, but rarely actually bind future decisions. Singapore satisfies F most consistently in formal terms, but out of efficiency logic, not power limitation – an indication that F and M can vary independently, as the theory matrix in VII.4.11 already suggests
{p:kap-115.16 t:list} - Power limitation (M) separates the cases most sharply and correlates most strongly with exit consideration (E): states with a functioning separation of powers also tend to permit capital and personal mobility, while states with weak M actively suppress this mobility – empirical evidence for the coupling of power limitation through competition claimed in Part III.3.6
{p:kap-115.17 t:list} - Botswana and Rwanda show that institutional quality does not coincide with the speed of economic development: Rwanda’s administrative efficiency after 1994 is considerable (P: $\sim$), yet M and E remain weak – a case Part VII.5.6 would classify as the pattern “efficiency without self-correction”
{p:kap-115.18 t:list} - Venezuela is, in this selection, the only case that moved over a longer period from a $\sim$ profile to an $\times$ profile over a longer period (see VII.4.14) – this makes it the most instructive example of self-referential rigidity (Part V.6) under real conditions, not merely as a historical case as in VII.5
{p:kap-115.19 t:list} - No state in this selection achieves a consistent – the same gap VII.4.11 finds for theories thus also shows up empirically: no really existing system fully satisfies this book’s own testing architecture
### Organs in Detail: Power Limitation by Branch {#kap-116-organs-in-detail-power-limitation-by-branch}
> [ANNOTATION chapter=kap-116-organs-in-detail-power-limitation-by-branch level=3 parent=kap-113-empirical-testing-states-compared prev=kap-115-review-matrix-states-their-organs next=kap-117-further-metrics words=268 edition=59]
{p:kap-116.01} Column M of the preceding matrix condenses 5 organs into a single symbol. This conceals *where* exactly a separation of powers holds or breaks – and exactly this breakdown is demanded by the architecture from Part III.1.1 when applied to real states. The following table breaks down M for 5 contrasting cases by executive, legislature, judiciary, epistemic infrastructure (media and regulatory agencies), and civil society:
{p:kap-116.02 t:thead} **State** | **Exec.** | **Legis.** | **Judic.** | **Epist. Infr.** | **Civ. Soc.**
{p:kap-116.04 t:table} Switzerland | $\sim$ | | | |
{p:kap-116.05 t:table} Germany | $\sim$ | | | $\sim$ |
{p:kap-116.06 t:table} Singapore | $\times$ | $\times$ | $\sim$ | $\times$ | $\sim$
{p:kap-116.07 t:table} Venezuela | $\times$ | $\times$ | $\times$ | $\times$ | $\sim$
{p:kap-116.08 t:table} North Korea | $\times$ | $\times$ | $\times$ | $\times$ | $\times$
{p:kap-116.09} **Core arguments:**
{p:kap-116.10 t:list} - The executive is, in practically every case, the weakest column, even in Switzerland and Germany – evidence for the thesis formulated in Part III.1 that self-binding of the executive branch is the structurally least stable part of any separation of powers, because it most directly controls material enforcement (Part III.4)
{p:kap-116.11 t:list} - Venezuela differs from North Korea above all in one column: civil society ($\sim$ instead of $\times$). Exactly this difference explains why, in Venezuela – unlike in North Korea – observable resistance and exit movement still take place, even though all other organs have already collapsed
{p:kap-116.12 t:list} - This 5-column breakdown is transferable to all 10 states from VII.4.12, but is limited here to the most contrasting cases to keep the matrix readable. A complete 50-cell version belongs in an ongoing, revisable data basis, not in the printed text
### Further Metrics {#kap-117-further-metrics}
> [ANNOTATION chapter=kap-117-further-metrics level=3 parent=kap-113-empirical-testing-states-compared prev=kap-116-organs-in-detail-power-limitation-by-branch next=kap-118-development-over-time-trend-pace-reversibility words=250 edition=59]
{p:kap-117.01} Beyond F/P/E/M/K, further metrics, some already laid out elsewhere in this book, can be drawn on to calibrate and deepen the matrix:
{p:kap-117.02} **Core arguments:**
{p:kap-117.03 t:list} - **Institutional discriminating power**: share of sunset clauses (Part III.3) that actually took effect – law lapsed rather than routinely extended – measured against the total number of time-limited regulations
{p:kap-117.04 t:list} - **Exit costs**: factual emigration and capital-mobility friction (capital controls, citizenship law, effective taxation upon emigration) as a direct, quantifiable counterpart to column E
{p:kap-117.05 t:list} - **Capture indicators**: revolving-door rate between politics and regulated industry (Part VII.6.3), media concentration index, share of state-funded versus independently funded oversight bodies
{p:kap-117.06 t:list} - **Service-provider metrics** (Part III.3): official-liability cases per 1000 proceedings, time-to-decision in administrative decisions, net trust score from citizen surveys – the SLA metrics only postulated there, here as a concrete data source for columns P and K
{p:kap-117.07 t:list} - **Crisis response**: result of the three-question test from Part IV.3, applied to each state’s most recent major crisis – supplies the most direct data source for column K, because it directly tests whether exceptional powers were taken back
{p:kap-117.08 t:list} - **External indices as calibration reference**, not as a substitute: constitutional comparison, rule-of-law, and state-capacity research have for decades supplied broadly collected time series on separation of powers, legal certainty, and government quality. This matrix adopts none of their individual values, but uses them, where available, to cross-check its own 5 symbols – an instance of the revisability demanded in Part VI.3, here applied to the empirical rather than the theoretical level
### Development Over Time: Trend, Pace & Reversibility {#kap-118-development-over-time-trend-pace-reversibility}
> [ANNOTATION chapter=kap-118-development-over-time-trend-pace-reversibility level=3 parent=kap-113-empirical-testing-states-compared prev=kap-117-further-metrics next=kap-119-literature-references words=497 edition=59]
{p:kap-118.01} A snapshot answers only *where* a state stands, not *where* it is moving or *how fast*. Exactly this gap is closed by the following delta view – it carries over the logic from Part I.2 (“small errors, large effects”) and the dynamics from Part IV.8–IV.9 from abstract description to a concretely measurable time series.
{p:kap-118.02} Three dimensions supplement the static matrix:
{p:kap-118.03 t:list} - **Direction** – does a criterion improve ($\uparrow$), worsen ($\downarrow$), or remain stable ($\rightarrow$) over a comparison period of roughly fifteen to twenty years?
{p:kap-118.04 t:list} - **Pace** – does this change occur gradually or abruptly? By Part I.2, this is not a side question: the same non-linear amplification that sums small individual deviations into loss of control typically acts faster, not slower, in institutions
{p:kap-118.05 t:list} - **Reversibility** – was a deterioration ever taken back, or did it become the new normal? This is exactly the third question of the three-question test from Part IV.3, here applied not to a single crisis, but to a state’s entire time series
{p:kap-118.06 t:thead} **State** | **Trend** | **Pace** | **Reversibility – Example**
{p:kap-118.08 t:table} Estonia | $\uparrow$ | gradual | Epistemic infrastructure (e-government, Part III.1) continuously expanded since the 1990s, no documented rollback
{p:kap-118.09 t:table} Switzerland | $\rightarrow$ | stable | No criterion shows a significant change of direction over the comparison period; the system rather confirms its existing position
{p:kap-118.10 t:table} USA | $\downarrow$ | gradual, with surges | Exceptional powers from crisis periods (Part IV.3) were repeatedly only partially taken back – passes the test’s questions 1 and 2, regularly fails question 3
{p:kap-118.11 t:table} Venezuela | $\downarrow$ | abrupt | Mixed but stable profile before a recognizable turning point; afterward self-reinforcement following the pattern from Part V.6 – none of the exceptional regulations enacted since then has been revised
{p:kap-118.12 t:table} Rwanda | $\uparrow/\rightarrow$ | gradual | P and, partly, E grow continuously ($\uparrow$), M remains nearly constant ($\rightarrow$) – an example of diverging rather than parallel criteria
{p:kap-118.13} **Core arguments:**
{p:kap-118.14 t:list} - The most conspicuous finding is not the level, but the pace: Venezuela’s downward movement is not the continuation of a slow trend, but a break with a recognizable turning point – exactly the pattern Part I.2 predicts for institutional self-reinforcement: what takes an individual decades often takes an institution only a single legislative term
{p:kap-118.15 t:list} - Reversibility and pace are independent dimensions: Estonia’s slow but so-far-unbroken upward development and the USA’s gradual but not-taken-back downward trend show that “gradual” means neither automatically reversible nor automatically stable
{p:kap-118.16 t:list} - Rwanda refutes the assumption that all 5 criteria develop in parallel – capacity and power limitation can grow or stagnate decoupled from each other, which the matrix from VII.4.12 alone, without a temporal dimension, would not make visible
{p:kap-118.17 t:list} - This delta view is expressly exemplary, not complete – a transfer to all 10 states from VII.4.12, as well as calibration against the external time series named in VII.4.13, is the next, still-open step and belongs, like the known-failure register (VII.6.5), among the places where this book wants to be measured against its own standards
## Literature & References {#kap-119-literature-references}
> [ANNOTATION chapter=kap-119-literature-references level=2 parent=kap-083-appendix prev=kap-118-development-over-time-trend-pace-reversibility next=kap-120-classical-state-theory words=73 edition=59]
{p:kap-119.01} A classical bibliography, here organized by subject area rather than alphabetically – so a particular line of argument’s origin can be looked up specifically.
{p:kap-119.02} As in the main part, this appendix does not evidence its theses sentence by sentence with footnotes. What follows is an expanded map of the traditions treated in this appendix – supplementing Part VI.2 (relation to existing theories), with a focus on the lines of thought newly introduced here.
### Classical State Theory {#kap-120-classical-state-theory}
> [ANNOTATION chapter=kap-120-classical-state-theory level=3 parent=kap-119-literature-references prev=kap-119-literature-references next=kap-121-classical-order-theory-aristotle-to-hegel words=116 edition=59]
{p:kap-120.01 t:list} - Hobbes, Thomas: *Leviathan*. London: Andrew Crooke, 1651. — The founding text of the exchange of security for unconditional obedience, against which the test question from Part I.5 is directed.
{p:kap-120.02 t:list} - Locke, John: *Two Treatises of Government*. London: Awnsham Churchill, 1689. — The right of resistance upon breach of contract as an early, incomplete precursor to the STOP conditions.
{p:kap-120.03 t:list} - Rousseau, Jean-Jacques: *Du contrat social*. Amsterdam: Marc Michel Rey, 1762. — The social contract as a fictional founding moment that replaces ongoing testability with one-time consent.
{p:kap-120.04 t:list} - Bodin, Jean: *Les six livres de la République*. Paris: Jacques du Puys, 1576. — Indivisible sovereignty as the origin of the idea of a level itself no longer testable.
### Classical Order Theory: Aristotle to Hegel {#kap-121-classical-order-theory-aristotle-to-hegel}
> [ANNOTATION chapter=kap-121-classical-order-theory-aristotle-to-hegel level=3 parent=kap-119-literature-references prev=kap-120-classical-state-theory next=kap-122-sovereignty-state-of-exception words=127 edition=59]
{p:kap-121.01 t:list} - Aristotle: *Politics*. Athens, c. 330 BC. — The human being as *zoon politikon*, the premise Part I.1 is directed against.
{p:kap-121.02 t:list} - Machiavelli, Niccolò: *Il Principe*. Florence, 1532 (posthumous). — An early de facto separation of legitimation and function, without turning it into an explicit method.
{p:kap-121.03 t:list} - Montesquieu, Charles de: *De l’esprit des lois*. Geneva: Barrillot & Fils, 1748. — Separation of powers as institutionalized mistrust, historical precursor to the admissibility test from Part III.1.
{p:kap-121.04 t:list} - Kant, Immanuel: *Zum ewigen Frieden*. Königsberg: Friedrich Nicolovius, 1795. — Publicity as a condition for peace, without a testing mechanism.
{p:kap-121.05 t:list} - Hegel, Georg Wilhelm Friedrich: *Grundlinien der Philosophie des Rechts*. Berlin: Nicolaische Buchhandlung, 1821. — The state as reason become objective; the sharpest counter-pole to the test question from Part I.5.
### Sovereignty & State of Exception {#kap-122-sovereignty-state-of-exception}
> [ANNOTATION chapter=kap-122-sovereignty-state-of-exception level=3 parent=kap-119-literature-references prev=kap-121-classical-order-theory-aristotle-to-hegel next=kap-123-bureaucracy-systems-theory words=80 edition=59]
{p:kap-122.01 t:list} - Schmitt, Carl: *Politische Theologie: Vier Kapitel zur Lehre von der Souveränität*. Munich: Duncker & Humblot, 1922. — The most precise formulation of what Part V.3 describes as a systemic error.
{p:kap-122.02 t:list} - Schmitt, Carl: *Der Begriff des Politischen*. Berlin: Duncker & Humblot, 1932. — The friend-enemy distinction as an instrument that structurally prevents admissibility testing.
{p:kap-122.03 t:list} - Agamben, Giorgio: *Stato di eccezione*. Turin: Bollati Boringhieri, 2003. — Contemporary continuation of the state-of- exception problem, with a view to its becoming permanent.
### Bureaucracy & Systems Theory {#kap-123-bureaucracy-systems-theory}
> [ANNOTATION chapter=kap-123-bureaucracy-systems-theory level=3 parent=kap-119-literature-references prev=kap-122-sovereignty-state-of-exception next=kap-124-public-choice-state-failure words=60 edition=59]
{p:kap-123.01 t:list} - Weber, Max: *Wirtschaft und Gesellschaft*. Tübingen: Mohr Siebeck, 1922. — Already cited in Part VII.4.3; deepened here with the flip side of adherence to procedure as avoidance of responsibility.
{p:kap-123.02 t:list} - Luhmann, Niklas: *Soziale Systeme*. Frankfurt a. M.: Suhrkamp, 1984. — Self-preservation as a descriptive finding that this program is the first to cast normatively as a category of error.
### Public Choice & State Failure {#kap-124-public-choice-state-failure}
> [ANNOTATION chapter=kap-124-public-choice-state-failure level=3 parent=kap-119-literature-references prev=kap-123-bureaucracy-systems-theory next=kap-125-marxist-critique-of-the-state words=62 edition=59]
{p:kap-124.01 t:list} - Buchanan, James M., and Tullock, Gordon: *The Calculus of Consent: Logical Foundations of Constitutional Democracy*. Ann Arbor: University of Michigan Press, 1962. — State failure as a structural, not accidental, result.
{p:kap-124.02 t:list} - Olson, Mancur: *The Logic of Collective Action: Public Goods and the Theory of Groups*. Cambridge, MA: Harvard University Press, 1965. — Explains why concentrated interests systematically undermine public goods.
### Marxist Critique of the State {#kap-125-marxist-critique-of-the-state}
> [ANNOTATION chapter=kap-125-marxist-critique-of-the-state level=3 parent=kap-119-literature-references prev=kap-124-public-choice-state-failure next=kap-126-anarcho-capitalist-libertarian-critique words=61 edition=59]
{p:kap-125.01 t:list} - Marx, Karl, and Engels, Friedrich: *Die deutsche Ideologie*. Written 1845/46, first published Moscow: Marx-Engels-Verlag, 1932. — The state as an instrument of the ruling class, a critique of power structurally close to public choice.
{p:kap-125.02 t:list} - Engels, Friedrich: *Der Ursprung der Familie, des Privateigentums und des Staats*. Zurich: Hottingen-Zürich, 1884. — The withering away of the state as an unfalsifiable telos.
### Anarcho-Capitalist & Libertarian Critique {#kap-126-anarcho-capitalist-libertarian-critique}
> [ANNOTATION chapter=kap-126-anarcho-capitalist-libertarian-critique level=3 parent=kap-119-literature-references prev=kap-125-marxist-critique-of-the-state next=kap-127-institutional-economics-state-formation words=84 edition=59]
{p:kap-126.01 t:list} - Hoppe, Hans-Hermann: *Democracy: The God That Failed*. New Brunswick: Transaction Publishers, 2001. — Already cited in Part III.3; classified here as the most radical, consistent rejection of the claim to legitimacy.
{p:kap-126.02 t:list} - Rothbard, Murray N.: *For a New Liberty: The Libertarian Manifesto*. New York: Macmillan, 1973. — Systematic continuation of Spooner’s critique of state coercion.
{p:kap-126.03 t:list} - Nozick, Robert: *Anarchy, State, and Utopia*. New York: Basic Books, 1974. — The minimal state as a contrast to the more radical critique of Rothbard and Hoppe.
### Institutional Economics & State Formation {#kap-127-institutional-economics-state-formation}
> [ANNOTATION chapter=kap-127-institutional-economics-state-formation level=3 parent=kap-119-literature-references prev=kap-126-anarcho-capitalist-libertarian-critique next=kap-128-critical-rationalism-civil-society-deliberative-legitimation words=168 edition=59]
{p:kap-127.01 t:list} - Tilly, Charles: “War Making and State Making as Organized Crime”. In: Evans, Rueschemeyer, Skocpol (eds.), *Bringing the State Back In*. Cambridge: Cambridge University Press, 1985. — State formation as organized violence with retroactive attribution of legitimacy.
{p:kap-127.02 t:list} - Mann, Michael: *The Sources of Social Power, Vol. II*. Cambridge: Cambridge University Press, 1993. — Infrastructural vs. despotic power, the distinction behind the architecture from Part III.1.1.
{p:kap-127.03 t:list} - North, Douglass C.: *Institutions, Institutional Change and Economic Performance*. Cambridge: Cambridge University Press, 1990. — Institutions as rules of the game, descriptively close to the epistemic infrastructure.
{p:kap-127.04 t:list} - Acemoglu, Daron, and Robinson, James A.: *Why Nations Fail: The Origins of Power, Prosperity, and Poverty*. New York: Crown Business, 2012. — Extractive vs. inclusive institutions, without an ongoing mechanism of distinction.
{p:kap-127.05 t:list} - Scott, James C.: *Seeing Like a State: How Certain Schemes to Improve the Human Condition Have Failed*. New Haven: Yale University Press, 1998. — Legibility and the critique of high modernism, hits a weak point of this program itself as well.
### Critical Rationalism, Civil Society & Deliberative Legitimation {#kap-128-critical-rationalism-civil-society-deliberative-legitimation}
> [ANNOTATION chapter=kap-128-critical-rationalism-civil-society-deliberative-legitimation level=3 parent=kap-119-literature-references prev=kap-127-institutional-economics-state-formation next=kap-129-feminist-postcolonial-critique-of-the-state words=80 edition=59]
{p:kap-128.01 t:list} - Popper, Karl: *The Open Society and Its Enemies*. London: Routledge, 1945. — Falsifiability as a criterion of political rationality; an uncited methodological ancestor of this program.
{p:kap-128.02 t:list} - Tocqueville, Alexis de: *De la démocratie en Amérique*. Paris: Charles Gosselin, 1835/1840. — Associations as a school of freedom, the classical source for what Part II.5 calls the “intermediate realm.”
{p:kap-128.03 t:list} - Habermas, Jürgen: *Legitimationsprobleme im Spätkapitalismus*. Frankfurt a. M.: Suhrkamp, 1973. — Deliberative legitimation as a counter-design to Schmitt’s line of sovereignty.
### Feminist & Postcolonial Critique of the State {#kap-129-feminist-postcolonial-critique-of-the-state}
> [ANNOTATION chapter=kap-129-feminist-postcolonial-critique-of-the-state level=3 parent=kap-119-literature-references prev=kap-128-critical-rationalism-civil-society-deliberative-legitimation next=kap-130-law-power words=88 edition=59]
{p:kap-129.01 t:list} - Pateman, Carole: *The Sexual Contract*. Stanford: Stanford University Press, 1988. — The social contract already presupposes ordered, equal contracting parties.
{p:kap-129.02 t:list} - Chatterjee, Partha: *The Nation and Its Fragments: Colonial and Postcolonial Histories*. Princeton: Princeton University Press, 1993. — The postcolonial state adopts the form without the social preconditions of European statehood.
{p:kap-129.03 t:list} - Mamdani, Mahmood: *Citizen and Subject: Contemporary Africa and the Legacy of Late Colonialism*. Princeton: Princeton University Press, 1996. — Unequally distributed access to testability as a structural, not accidental, result of colonial forms of administration.
### Law & Power {#kap-130-law-power}
> [ANNOTATION chapter=kap-130-law-power level=3 parent=kap-119-literature-references prev=kap-129-feminist-postcolonial-critique-of-the-state next=kap-131-totalitarianism-research words=83 edition=59]
{p:kap-130.01 t:list} - Kelsen, Hans: *Reine Rechtslehre*. Vienna: Deuticke, 1934. — The classical formulation of legal positivism, against which Part VII.6.1 is directed.
{p:kap-130.02 t:list} - Radbruch, Gustav: “Gesetzliches Unrecht und übergesetzliches Recht”. *Süddeutsche Juristen-Zeitung*, 1946. — The late correction of his own positivism after 1945 – a testing criterion that came only after the catastrophe.
{p:kap-130.03 t:list} - Foucault, Michel: *Surveiller et punir*. Paris: Gallimard, 1975. — Law and administration as productive, not merely restrictive, power; supplements the immunization techniques from Part VII.6.1 with their productive flip side.
### Totalitarianism Research {#kap-131-totalitarianism-research}
> [ANNOTATION chapter=kap-131-totalitarianism-research level=3 parent=kap-119-literature-references prev=kap-130-law-power next=kap-132-commons-cooperation words=59 edition=59]
{p:kap-131.01 t:list} - Arendt, Hannah: *The Origins of Totalitarianism*. New York: Harcourt, Brace, 1951. — The structural analysis of how the rule of law can step by step abolish itself.
{p:kap-131.02 t:list} - Friedrich, Carl J., and Brzezinski, Zbigniew: *Totalitarian Dictatorship and Autocracy*. Cambridge, MA: Harvard University Press, 1956. — Catalog of the features against which Part V.3 (self-empowerment) can be empirically tested.
### Commons & Cooperation {#kap-132-commons-cooperation}
> [ANNOTATION chapter=kap-132-commons-cooperation level=3 parent=kap-119-literature-references prev=kap-131-totalitarianism-research next=kap-133-exit-mobility-competition-among-states words=55 edition=59]
{p:kap-132.01 t:list} - Ostrom, Elinor: *Governing the Commons: The Evolution of Institutions for Collective Action*. Cambridge: Cambridge University Press, 1990. — Already cited in Part VI.2; deepened here with historical counterexamples to Hardin’s pessimism.
{p:kap-132.02 t:list} - Hardin, Garrett: “The Tragedy of the Commons”. *Science*, vol. 162, 1968. — The initial finding that Ostrom’s empirical work differentiates, not refutes.
### Exit, Mobility & Competition Among States {#kap-133-exit-mobility-competition-among-states}
> [ANNOTATION chapter=kap-133-exit-mobility-competition-among-states level=3 parent=kap-119-literature-references prev=kap-132-commons-cooperation next=kap-134-own-works words=100 edition=59]
{p:kap-133.01 t:list} - Hirschman, Albert O.: *Exit, Voice, and Loyalty: Responses to Decline in Firms, Organizations, and States*. Cambridge, MA: Harvard University Press, 1970. — Already cited in Part III.3.6; the theoretical foundation of the tragedy of those unable to exit.
{p:kap-133.02 t:list} - Kohr, Leopold: *The Breakdown of Nations*. London: Routledge & Kegan Paul, 1957. — Size itself as a cause of institutional decline, already cited in Part IV.9.
{p:kap-133.03 t:list} - Davidson, James Dale, and Rees-Mogg, William: *The Sovereign Individual: Mastering the Transition to the Information Age*. New York: Simon & Schuster, 1997. — Mobility as disciplining the state, already cited in Part III.3.6.
### Own Works {#kap-134-own-works}
> [ANNOTATION chapter=kap-134-own-works level=3 parent=kap-119-literature-references prev=kap-133-exit-mobility-competition-among-states next=kap-135-catalog-further-imbalances-open-points words=148 edition=59]
{p:kap-134.01} Finkeissen, Ekkehard:
{p:kap-134.02 t:list} - github/finkeissen (repository of the research program)
{p:kap-134.03 t:list} - Bootloader for the Research Program
{p:kap-134.04 t:list} - The Physics Effect — Ur-Grammar for Knowledge, Philosophy & AI
{p:kap-134.05 t:list} - The Research Program in 7 Levels of Thought
{p:kap-134.06 t:list} - Research Program Life’s Lies — Architecture of Human Self-Deception
{p:kap-134.07 t:list} - Research Program Psychology — Integrity in the Service of Maturity
{p:kap-134.08 t:list} - Research Program Economics — Integrity in the Service of the Macro-Organism World
{p:kap-134.09 t:list} - Research Program Politics — The Power of Humility, there in particular legitimacy as an energy currency and the maturity-immaturity axis of power – treated further in Part VII.2
{p:kap-134.10 t:list} - Research Program Medicine — Knowledge and Artificial Intelligence in the Service of Health
{p:kap-134.11 t:list} - Research Program Law — Knowledge and Artificial Intelligence in the Service of Justice, there in particular law as an autonomous domain rather than an ordering level of the state – treated further in Part VII.2
## Catalog: Further Imbalances & Open Points {#kap-135-catalog-further-imbalances-open-points}
> [ANNOTATION chapter=kap-135-catalog-further-imbalances-open-points level=2 parent=kap-083-appendix prev=kap-134-own-works next=kap-136-external-failure-modes words=62 edition=59]
{p:kap-135.01} This section records imbalances and gaps that have been identified but deliberately not worked out into full failure modes. This is itself a consequence of KF-005 (Part VII.6.5): instead of immediately expanding every new observation into its own several-hundred-word section – the same additions reflex criticized there – they are kept here as a register. Brief, open, with no claim to completeness.
### External Failure Modes {#kap-136-external-failure-modes}
> [ANNOTATION chapter=kap-136-external-failure-modes level=3 parent=kap-135-catalog-further-imbalances-open-points prev=kap-135-catalog-further-imbalances-open-points next=kap-137-decision-cost-separation words=170 edition=59]
{p:kap-136.01} Chapter V assembles 9 failure modes, all directed inward. The external tasks from Part III.3.3 have so far had no counterpart:
{p:kap-136.02 t:list} - **War as a systemic test without retrenchment** – exceptional powers from wartime are historically rarely fully taken back; a special case of Part IV.11, never independently worked out
{p:kap-136.03 t:list} - **Economic war & sanctions** – exercise of power without an open declaration of war, and thus also without the STOP conditions tied to a formal declaration of war
{p:kap-136.04 t:list} - **Alliance automatisms** – mutual-assistance obligations entered into by an earlier government bind a present-day population to participation in war without renewed testing; its own generational-consent gap, related to III.3.1’s retrenchment asymmetry
{p:kap-136.05 t:list} - **Information asymmetry in security decisions** – secrecy withdraws war and security decisions from precisely the testability Part I.4 otherwise demands
{p:kap-136.06 t:list} - **Mercenaries & private military contractors** – a borderline case of the outsourcing criteria from Part III.3.4: operation outsourced, but the monopoly on the use of force itself is not outsourceable; exactly where the boundary lies remains open
### Decision-Cost Separation {#kap-137-decision-cost-separation}
> [ANNOTATION chapter=kap-137-decision-cost-separation level=3 parent=kap-135-catalog-further-imbalances-open-points prev=kap-136-external-failure-modes next=kap-138-further-asymmetries words=129 edition=59]
{p:kap-137.01} Whoever decides on a measure rarely bears the risk if the prediction from Part IV.2 fails to materialize. War decisions are the sharpest, but not the only case:
{p:kap-137.02 t:list} - **War decision** – the decision-maker practically never bears the risk of their own wrong forecast; the cost burden falls on a different, usually younger group (related to Part V.9)
{p:kap-137.03 t:list} - **State debt** – the same separation, stretched over time instead of acute
{p:kap-137.04 t:list} - **Climate policy** – the same separation, stretched across national borders instead of only over time
{p:kap-137.05 t:list} - **Pension systems** – the same separation, with demographic reinforcement (Part III.3.3)
{p:kap-137.06 t:list} - **Elite children vs. citizen children** – a concrete test, analogous to the dual-role test from Part III.2.3: do the children of decision-makers serve under the same conditions as others?
### Further Asymmetries {#kap-138-further-asymmetries}
> [ANNOTATION chapter=kap-138-further-asymmetries level=3 parent=kap-135-catalog-further-imbalances-open-points prev=kap-137-decision-cost-separation next=kap-139-stop-criteria-across-all-levels words=74 edition=59]
{p:kap-138.01 t:list} - **Spatial asymmetry** – border and frontier regions bear war costs disproportionately compared to the centers where decisions are made
{p:kap-138.02 t:list} - **War propaganda as a special case of capture** – when war justification deliberately bypasses the epistemic infrastructure (Part V.1) instead of going through it
{p:kap-138.03 t:list} - **Age-suffrage-time-horizon mismatch** – growing share of older voters in decisions whose consequences are predominantly borne by younger people over a longer period; demographic sharpening of the decision-cost separation
### STOP Criteria Across All Levels {#kap-139-stop-criteria-across-all-levels}
> [ANNOTATION chapter=kap-139-stop-criteria-across-all-levels level=3 parent=kap-135-catalog-further-imbalances-open-points prev=kap-138-further-asymmetries next=kap-140-limiting-state-power-as-a-system-property words=336 edition=59]
{p:kap-139.01} Part I.4 introduces STOP conditions as a basic mechanism, but applies them implicitly through the rest of the book, not as a consistently named list. This register closes the gap – per level, exactly where STOP applies:
{p:kap-139.02 t:list} - **Research program (Part I.4)**: STOP, if a claim is not bound to a named, testable problem
{p:kap-139.03 t:list} - **Elementary components (Part II)**: STOP, if one component overrides another without legitimation – for instance if the state declares reality negotiable by definition (Part II.6)
{p:kap-139.04 t:list} - **Epistemic infrastructure (Part III.1)**: STOP, if a single AI instance simultaneously tests admissibility and physically enforces – the separation from Part V.8
{p:kap-139.05 t:list} - **Law (Part III.2)**: STOP, if the state treats itself by different deadlines, standards of proof, or sanctions than its citizens – the dual-role test from Part III.2.3
{p:kap-139.06 t:list} - **The state as a situated object (Part III.3)**: STOP, if a jurisdiction grows without a named problem carrying it – the necessity test from Part III.3.8, which the **Material infrastructure (Part III.4)**: STOP, if only a single physical channel exists for energy, communication, or information – the leverage test
{p:kap-139.07 t:list} - **Interactions (Part IV)**: STOP, if an exit window closes at exactly the moment it would matter most – Part V.9
{p:kap-139.08 t:list} - **Failure modes (Part V)**: STOP is here usually the subject itself – each of the 9 failure modes describes a situation in which a STOP condition was due but did not apply
{p:kap-139.09 t:list} - **Transformation (Part VI)**: STOP, if the originally named target state shifts unnoticed during the transition – Part VI.5.2
{p:kap-139.10 t:list} - **This book itself (Part VII)**: STOP is the known-failure register (Part VII.6.5) – a finding that is not corrected, only cataloged, is a suspended, not a fulfilled, STOP condition
{p:kap-139.11} It is striking that not every level has the same kind of STOP: some stop a claim (research program), some an action (law, infrastructure), some a process (transformation). A unified STOP taxonomy across all levels has not yet been worked out – this register is its first draft, not a finished system.
### Limiting State Power as a System Property {#kap-140-limiting-state-power-as-a-system-property}
> [ANNOTATION chapter=kap-140-limiting-state-power-as-a-system-property level=3 parent=kap-135-catalog-further-imbalances-open-points prev=kap-139-stop-criteria-across-all-levels next=kap-141-open-editorial-points words=738 edition=59]
{p:kap-140.01} The previous list collects STOP criteria by level, without asking whether these criteria specifically limit state power or merely secure testability in general. This section answers exactly this narrower question: is the limitation of the state anchored at every level of the architecture – and what happens if one of these limits fails?
{p:kap-140.02} Part V.1 introduces a principle for capture that can be generalized to the whole book: a limit that secures only one of several possible channels leaves the rest open. There this applies to 6 sources of power within the epistemic infrastructure. The same logic applies to the book as a whole. There is no single mechanism that “limits state power” – neither elections nor the constitution nor the separation of powers alone. Instead there are independent limits at every level of the architecture, which do not replace but complement one another. If one fails, the others remain – ideally. The following overview tests whether it is actually built that way, or only claimed to be.
{p:kap-140.03 t:list} - **Epistemic infrastructure (Part III.1)**: limited by competing bodies that observe one another rather than a single instance, by public documentation, and by the separation of testing authority and executive (Part V.8). Residual risk: all 3 mechanisms presuppose that several independent bodies exist at all – in a state with only a single epistemic instance, none of them applies.
{p:kap-140.04 t:list} - **Law (Part III.2)**: limited by the dual-role test (III.2.3) – the state may not treat itself by different rules than its citizens. Residual risk: the test checks equal treatment, not the content of the rules themselves. A state that treats itself and its citizens equally strictly or equally leniently passes the test, even if the result is rigidity or cheap mercy – the failure mode from Part V.2 lies structurally outside this one test.
{p:kap-140.05 t:list} - **The state as a situated object (Part III.3)**: limited by the necessity test (III.3.8), by outsourcing criteria that separate self-operation from rule-setting (III.3.4), and by power limitation through competition – exit and immigration as external discipline (III.3.6–III.3.7). Residual risk: competition disciplines only if exit is actually possible. For those unable to exit from Part V.4, exactly this limit fails to apply, without another catching it.
{p:kap-140.06 t:list} - **Material infrastructure (Part III.4)**: limited by concession instead of self-operation and the leverage test – no single physical channel may remain without an alternative. Residual risk: the leverage test checks the existence of alternative channels, not whether they can actually be used in an emergency, for instance under the time pressure of a crisis (Part IV.11).
{p:kap-140.07 t:list} - **Interactions and time axis (Part IV, Part V.9)**: limited by the principle that exit windows must not close of all times at the moment they would be most needed. Residual risk: this principle names the error, but supplies no criterion of its own for *how far in advance* an exit window must be secured – one of the gaps Part VII.9.6 names openly.
{p:kap-140.08 t:list} - **Temporal self-limitation, cutting across all levels**: sunset clauses appear at several points (Part III.1.4, Part III.3, Part IV.6, Part V.8), but nowhere as their own, consistently carried level. Residual risk: exactly this inconsistency is itself an example of Part V.6, self-referential rigidity – a mechanism that applies only at some points does not protect at the others.
{p:kap-140.09} An important reading aid for Chapter V follows from this overview. Each of the 9 failure modes can now be read not only as an independent danger, but as the concrete failure of exactly one of the limits listed above – capture is the failure of the epistemic multi-body rule, the tragedy of those unable to exit is the failure of the competition limit, AI-assisted self-empowerment is the failure of the separation of testing authority and executive. Chapter V is thus, in retrospect, less a separate list than the failure side of the same limiting architecture this section describes from its working side.
{p:kap-140.10} One asymmetry remains unresolved here and should be named, not concealed: almost all mechanisms in this list limit state power against *too much* – bloat, capture, self-empowerment. Only Part V.5, underprovision of public goods, limits in the other direction, against *too little*. An architecture built predominantly against overreach, but hardly against inaction on its own basic tasks from Part III.3.3, is structurally not symmetric – and this imbalance itself would be an obvious next test point for the ongoing work at github/finkeissen, not for this minimum entry point.
### Open Editorial Points {#kap-141-open-editorial-points}
> [ANNOTATION chapter=kap-141-open-editorial-points level=3 parent=kap-135-catalog-further-imbalances-open-points prev=kap-140-limiting-state-power-as-a-system-property next=kap-142-guide-this-edition-within-the-overall-program words=516 edition=59]
{p:kap-141.01 t:list} - Family-to-state transmission chain (Part III.2.7): the middle links are thin; the usage rate of truth-duty sanctions is unmeasured and the chain is not tested as a whole
{p:kap-141.02 t:list} - Style overhaul (looser, more direct tone) so far implemented only in the preface and Part I, Parts II–VII still outstanding
{p:kap-141.03 t:list} - KF-005 (Part VII.6.5): additions-only growth, shortening review remains open – although “millions of micro-revolutions,” a concept from a related volume of the research program, describes ongoing small expansions themselves as the normal case, not as a deviation. This does not defuse KF-005, it reformulates the requirement: the goal is not fewer additions, but that every addition can be registered and, if needed, taken back again – a capacity for retrenchment this book demands of states (Part III.3.1), but has not yet delivered on for itself
{p:kap-141.04 t:list} - KF-007 (Part VII.6.5): a first, fully worked-out real example (Berlin rent cap, Part VI.5.1) is now available – a broader, systematic case base across several states and policy fields, as well as a transfer to the review matrices from Part VII.7, remain open
{p:kap-141.05 t:list} - **Density of evidence outside the rent-cap example**: numerous statements in this volume – for instance on historical patterns or on the empirical correlations in Part VII.7 – stand without an individual source, in deliberate contrast to footnote practice, but in tension with its own falsifiability requirement from Part I.4. Part VI.5.1 shows, on one case, what an evidenced version could look like; transferring this standard to further core claims has not been done
{p:kap-141.06 t:list} - **Operationalizing the mercy boundary**: the question named in Part V.2, confirmed as open in Part VI.6, of exactly where cheap mercy tips into rigidity, still has no measurable criterion – one candidate would be a threshold value modeled on the STOP condition missing here (Part VI.5.1, “evaluation and regression”), but that too remains unworked out
{p:kap-141.07 t:list} - **Necessity test for the state as such**: Part III.3.8 formulates a first, applicable 5-question test for whether an individual state function is necessary. The more fundamental question, named openly in Part I.5 – whether a state is necessary at all, as against pure market and intermediate-realm coordination – still has no test protocol of its own, only a reference to the anarcho-capitalist critique in Part VII.4.5. A complete test would have to confront this critique with the program’s own criteria F, P, E, M, K from Part VII.4.11, not merely reference it – an obvious next task for the repository
{p:kap-141.08 t:list} - **Asymmetry of power limitation**: Part VII.9.5 shows that almost all of this book’s limiting mechanisms are directed against state overreach, hardly any against inaction on its own basic tasks. A dedicated, symmetric STOP criterion against under-limitation – a counterpart to the leverage test or the necessity test, but for too little rather than too much state – has not yet been formulated
{p:kap-141.09 t:list} - **Exit-window lead time**: Part V.9 names the closing of exit windows at the wrong moment as a failure mode, without supplying a criterion for how far in advance an exit window must be kept open to still be usable in an emergency
## Guide: This Edition Within the Overall Program {#kap-142-guide-this-edition-within-the-overall-program}
> [ANNOTATION chapter=kap-142-guide-this-edition-within-the-overall-program level=2 parent=kap-083-appendix prev=kap-141-open-editorial-points next=kap-143-the-minimum-entry-point-taken-literally words=49 edition=59]
{p:kap-142.01} This final section summarizes what the preface and introduction have already laid out: who should use this book how, and why it nowhere claims to be the last word. It is meant as a reference point – for the second or third look, not only for the first reading.
### The Minimum Entry Point, Taken Literally {#kap-143-the-minimum-entry-point-taken-literally}
> [ANNOTATION chapter=kap-143-the-minimum-entry-point-taken-literally level=3 parent=kap-142-guide-this-edition-within-the-overall-program prev=kap-142-guide-this-edition-within-the-overall-program next=kap-144-target-groups-in-detail words=213 edition=59]
{p:kap-143.01} This book is deliberately short. Not because the subject could be exhaustively treated in a few hundred pages – state theory, legal philosophy, and administrative science have filled libraries for centuries – but because a book no one reads in one sitting fails its purpose as a testing instrument. Brevity is a decision, not a limitation from lack of subject matter. Every abridgment costs something: Chapter IV treats 12 interactions, where 30 or 40 could easily be found. Chapter V names 9 failure modes, not every conceivable one. The catalog in Part VII.9 makes these abridgments visible, rather than hiding them.
{p:kap-143.02} What is missing here is not missing because it was not thought through. It is missing because it is thought through further elsewhere: in the repository at github/finkeissen. There is no marketing page for this book there, but the research program itself – with all revisions, open construction sites, new case studies, and, where needed, corrections at points that have proven wrong or incomplete since printing. A printed book can no longer correct itself. A repository can. That is exactly why the repository is the ongoing, more comprehensive continuation – and this book nonetheless remains more than its excerpt: it is the independent, self-contained minimum entry point on which this continuation builds.
### Target Groups in Detail {#kap-144-target-groups-in-detail}
> [ANNOTATION chapter=kap-144-target-groups-in-detail level=3 parent=kap-142-guide-this-edition-within-the-overall-program prev=kap-143-the-minimum-entry-point-taken-literally next=kap-145-how-to-contribute words=324 edition=59]
{p:kap-144.01} The preface and introduction sketched 4 reading paths. This section goes one step further for the same 4 groups: not only what to read, but what should concretely follow from the reading.
{p:kap-144.02 t:list} - **Heads of state and government.** The value of this book does not lie in adopting every formulation, but in acquiring a vocabulary with which one’s own decision can be tested in doubtful cases: is it bound to a named problem? Does it carry a verifiable prediction? Can its effect actually be measured? Anyone who makes these 3 questions from Part I.4 a firm habit has read the book correctly, even without knowing every chapter in detail.
{p:kap-144.03 t:list} - **Advisors and staffs.** For this group, a second pass through Part IV is worthwhile, this time with a view to one’s own policy area: which of the 12 described interactions most affects one’s own department? Which is missing from the list and possibly belongs added to the repository? This feedback is not a formality – the catalog in Part VII.9 arose exactly this way, from observations first noted on the margin and only later worked out.
{p:kap-144.04 t:list} - **Constitutional lawyers and jurists.** The dual-role test from Part III.2.3 – does the state treat itself by different rules than its citizens? – reappears several times in this book, most recently as a STOP criterion in Part VII.9. Anyone who wants to test whether the operationalization proposed here withstands their own legal order will find, in the law volume of the same research program (reference in Part VII.2), the more detailed continuation responsible for that.
{p:kap-144.05 t:list} - **Administration, academia, interested citizens.** This group is most likely to read the book in full, and to them in particular it should be said: disagreement is explicitly welcome, not merely tolerated. A research program that demands testability from every state actor must submit itself to the same test. The repository is the place where this disagreement can actually make a difference.
### How to Contribute {#kap-145-how-to-contribute}
> [ANNOTATION chapter=kap-145-how-to-contribute level=3 parent=kap-142-guide-this-edition-within-the-overall-program prev=kap-144-target-groups-in-detail next=kap-146-collected-exercises words=105 edition=59]
{p:kap-145.01} Anyone who, via github/finkeissen, reports a gap, corrects an error, or contributes their own case study becomes part of the same testing architecture this book describes: contributions to the research program too count only if they are bound to a named problem, carry a traceable prediction, and let themselves be measured by their effect – the same 3 bindings from Part I.4, applied to the book itself. A contribution need not be complete to be welcome. The catalog of open points in Part VII.9 shows, at over a dozen points, where a single, well-evidenced observation is already enough to move the program forward a step.
## Collected Exercises {#kap-146-collected-exercises}
> [ANNOTATION chapter=kap-146-collected-exercises level=2 parent=kap-083-appendix prev=kap-145-how-to-contribute next=- words=226 edition=59]
{p:kap-146.01} This section collects the exercises from the 6 main chapters in one place, so they can be used independently of chapter order – for instance for readers who use the book as a tool rather than for continuous reading. The exercises themselves are not repeated here, only listed; the full text stands at the end of the named chapter in each case. All exercises are deliberately pushed to absurd extremes – a rule shows itself most clearly in the most extreme case, not the most plausible one.
{p:kap-146.02} **Epistemic Basic Norm** (3 exercises): lie detector at the city-hall entrance $\cdot$ self-trained testing AI $\cdot$ mandatory weekly outrage.
{p:kap-146.03} **Elementary Components of the State** (3 exercises): nationalized birthday parties $\cdot$ decreed perpetual motion machine $\cdot$ right to mercy with pre-registration.
{p:kap-146.04} **Ordering Structures of the State** (3 exercises): law only for the letters A through M $\cdot$ federal agency for chess clubs $\cdot$ power line owned by the family.
{p:kap-146.05} **Interactions Within Society** (3 exercises): AI as legislator, tester, and enforcer in one $\cdot$ the exit door with its own gatekeeper $\cdot$ state of emergency with no water level.
{p:kap-146.06} **Failure Modes in the State** (3 exercises): oversight funded by fines $\cdot$ Ministry for Voluntary Happiness $\cdot$ the 1958 emergency law.
{p:kap-146.07} **Transformation of Existing Structures** (3 exercises): the self-extending reform commission $\cdot$ reform without apartments $\cdot$ target state before the target-state determination.
<!-- FRP-CANARY-78ad98c7-87b6-4ea8-86d0-ee90c5331456 -->
