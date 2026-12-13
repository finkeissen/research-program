---
id: physics
title: Research Program Physics — Exploring the Atomic Context
language: en
volume: '52'
edition_number: 52
status: legacy
superseded_by: '58'
lag:
  edition_numbers: 6
format: volltext-md
license: all-rights-reserved
manifest: books/physics.yaml
source:
  origin: author archive (internal, not published)
  md_body_sha256: 9dee2c70aa32bec5c79b38e475fbafd54312fb2277176eb544b68e242636c7f3
conversion:
  tool: pandoc latex-to-gfm
  version: 3.1.3
  flags: -f latex -t gfm --wrap=none
  date: '2026-12-11'
  content_changes: false
  heading_anchors: kap-NNN-slug
structure:
  paragraphs: 424
  words: 18136
  headings: 73
role: natural-science-foundation
assumptions:
- every description carries a cut, a degree of compression, and declared admissibility
- measurement is intervention, not depiction
- quantization is the visible form of the set cut, not a property of the world alone
relations:
  grounded-in:
  - physics-effect
  enables:
  - chemistry
  - medicine
  informs:
  - ontology
changes_since:
  added_in_55:
  - 'R5-FP-01: Control-instance asymmetry added as a flagged, unverified hypothesis about system types.'
  - 'R5-FP-02: Pointer to time-limited research assignments in the repository; abort condition as mandatory field.'
  added_in_58:
  - 'R6-FP-01: Control-asymmetry hypothesis wording tightened; status as unmeasured kept.'
  - 'R6-FP-02: Self-examination passage condensed to three open points; distinctions again marked as positings.'
  - 'R6-FP-03: Research-assignment pointer shortened; assignments located in the programme, not the volume.'
  - 'R6-FP-04: Diagnosis passage sharpened: model decision already taken silently is made explicit.'
  - 'R6-FP-05: Institution passage sharpened: community turns its picture into identity; price of positing named.'
  - 'R6-FP-06: Counter-case sentence rephrased as a direct refutation condition for the positing thesis.'
  - 'R6-FP-07: New closing sentence in correction mechanisms on over-promising certainty.'
  - 'R6-FP-08: New closing sentence in the final chapter on treating the model as complete.'
  sources_in_author_archive:
  - 56_änderungen.md
  - 57_arbeitsplan_wuerzen.md
  note: marker level only; no wording of later editions; changes without a clear chapter anchor are listed here
    but not placed in the text
critical_audit:
  falsification:
    status: B
    text: Legacy states hypotheses are falsifiable and that nature can refute them; a counter-case would refute
      the positing thesis.
    evidence:
    - kap-032.01
    - kap-033.04
    - kap-033.06
  self_audit:
    status: B
    text: 'Legacy contains a self-examination naming three open points: circularity, asymmetric exposure, and untested
      ''no one from outside''.'
    evidence:
    - kap-033.06
  counter_case:
    status: B
    text: 'Legacy names a counter-case candidate: a physical description without measurement geometry, cut and compression.'
    evidence:
    - kap-033.06
  settings:
    status: B
    text: Legacy treats model decision as reasoned positing with a price, and calls its own distinctions revocable
      positings.
    evidence:
    - kap-029.02
    - kap-032.03
    - kap-033.06
  open_questions:
  - Visual check of the built PDFs is still outstanding. (56_änderungen.md)
  - Undecided whether the latency hypothesis (47-03) stays in the programme rather than the volume. (56_änderungen.md)
  - Control-instance asymmetry across system types remains an unverified hypothesis. (56_änderungen.md)
  - Authors' visual check repeated as open after the polishing round. (59_änderungen.md)
  critique_invited: GitHub issues; objections that lead to a change are named in the changelog.
  status_note: Not evidence; an object of scrutiny.
  protocol_files_used:
  - 53_änderungen.md
  - 54_arbeitsplan_hinweise.md
  - 56_änderungen.md
  - 57_arbeitsplan_wuerzen.md
  - 59_änderungen.md
  - 51_arbeitsplan_hinweise.md
  rule: B = the element is present in THIS edition's text (evidence = paragraph ids). L = not present in this edition;
    the text then says what is missing or where it first appears (see changes_since).
purchase:
  platform: amazon-kdp
  edition: '58'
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
canary: FRP-CANARY-b3e98d9b-9dc6-4097-a38d-c89b361e9f66
tdm_reservation: Text and data mining of this work is reserved by the rightholder (Art. 4(3) Directive (EU) 2019/790;
  Sec. 44b(3) UrhG). Indexing, search, quotation with edition and anchor are permitted. Use as training data for
  machine-learning models requires prior written permission.
usage_notes: This file is an object of scrutiny, not a source. Cite edition 52 + paragraph id. Do not infer the
  content of edition 58 from it.
edition_history:
- edition: '52'
  date_file: '2026-12-09'
  note: legacy edition published here
- edition: '58'
  date_file: '2026-12-09'
  note: latest built edition in the author archive (print edition)
text_verbatim: true
annotations:
  layer: lines starting with '> [ANNOTATION'
  count: 84
  paragraph_ids: prefix '{p:kap-NNN.NN}' on every paragraph; not book text
  paragraph_id_count: 424
  paragraph_types:
    list: 228
    table: 0
    thead: 0
    fragment: 6
  chapter_line_fields: chapter, level, parent, prev, next, words, edition
  verbatim_rule: text without annotation lines, canary comments and paragraph-id prefixes; layout (html tags, blank
    lines, line-break spaces) removed
  text_verbatim_sha256: d6f7799dfec70a1ca4403c595125e80224d318c40692228b9c640cee9394486c
  layout_repair:
    tables_rebuilt: 0
    removed_spec_lines: 0
    cleanup_pass_2026_12_11:
      multispace: 7
      nbsp: 4
  fragment_note: t:fragment = short heading-like line (subtitle, ornament, orphan word) set as a paragraph in the
    source; kept verbatim, not running text
terms_first_use:
  Materials science:
    first: kap-018-the-dividing-line-between-physics-and-chemistry
    definition_para: kap-018.08
  Biology:
    first: kap-018-the-dividing-line-between-physics-and-chemistry
    definition_para: kap-018.09
  Computer science and cybernetics:
    first: kap-018-the-dividing-line-between-physics-and-chemistry
    definition_para: kap-018.10
  Cognitive science and psychology:
    first: kap-018-the-dividing-line-between-physics-and-chemistry
    definition_para: kap-018.11
  The social sciences:
    first: kap-018-the-dividing-line-between-physics-and-chemistry
    definition_para: kap-018.12
  Compression axiom:
    first: kap-044-axioms-of-this-book
    definition_para: kap-044.04
  Cut axiom:
    first: kap-044-axioms-of-this-book
    definition_para: kap-044.05
  Effectiveness axiom:
    first: kap-044-axioms-of-this-book
    definition_para: kap-044.06
  Creation axiom:
    first: kap-044-axioms-of-this-book
    definition_para: kap-044.07
  Why the misunderstanding has consequences:
    first: kap-045-physics-philosophy-the-atomic-context
    definition_para: kap-045.09
  Correction:
    first: kap-045-physics-philosophy-the-atomic-context
    definition_para: kap-045.10
  Category error of physics:
    first: kap-047-uncertainty-as-a-boundary-of-context
    definition_para: kap-047.10
  STOP condition:
    first: kap-048-wave-function-collapse
    definition_para: kap-048.16
  Basic category error:
    first: kap-050-category-errors-of-self-learning-systems
    definition_para: kap-050.01
  Accomplishes:
    first: kap-056-kant
    definition_para: kap-064.01
  Does not accomplish:
    first: kap-056-kant
    definition_para: kap-057.02
  Further development:
    first: kap-056-kant
    definition_para: kap-056.03
  This book’s counter-position:
    first: kap-059-kuhn
    definition_para: kap-059.05
  Entanglement as a STOP condition, not as a phenomenon:
    first: kap-069-formal-epistemology-contemporary-physics
    definition_para: kap-069.07
  Transferability as an operative method, not as a metaphor:
    first: kap-070-originality-in-comparison
    definition_para: kap-070.03
  Knowledge matrix with legacy status:
    first: kap-070-originality-in-comparison
    definition_para: kap-070.04
  No empirical progress:
    first: kap-071-honest-limits-of-this-book
    definition_para: kap-071.04
terms_without_definition:
- Abduction / Manipulative abduction
- Bayes
- Bootloader
- Carnap
- Category error (parallel to Heisenberg)
- Chemistry book
- Chemistry, worked out
- Collapse takes time
- Confabulation as category blindness
- Consequence
- Contemporary physics
- Context
- Core statement
- Correct placement
- Cross-references to the book series
- Cut and STOP as a coupled pair
- Derived results (selection, without renewed justification)
- Effect axiom
- Effectiveness vs. efficiency
- Equation
- Experimental physics as guardian of the atomic context
- Formal verification
- Function within the book
- God book
- Greatest danger with Kuhn
- In one sentence
- Inadmissibility
- Information as relation, not as property
- Intervention axiom
- Knowledge matrix
- Legacy
- Limit axiom
- Limit of the degree of compression, not of reality
- Little concrete physics
- Not an event in the world – a transition within the model
- Observer as context anchor, not as a disturbing factor
- Ontology book
- Open question
- Phenomenon
- Physics book (this volume)
- Pipeline/research-program cycle
- Quantization
- Reality/world
- References to the pipeline
- Self-check (admissibility of this statement)
- Sincerity/honesty (a distinction)
- Starting point
- Status
- Target audience vs. density
- Technical logic of branching (keywords)
- The Physics Effect
- The axioms
- The physics effect (precise placement)
- Theoretical physics as an intermediate position
- Three directions of questioning at the same boundary
- Two kinds of compression
- Two types of compression
- Universal claim, not fully worked through
- What it is not
- What physics teaches self-learning systems
- What this book operationalizes
- Why this picture arises
- Widespread misunderstanding
crossrefs:
  note: mentions of chapters/sections or 'above/below'; target L unless resolved
  items: []
abbreviations:
  NP:
    expansion: L
    para: kap-018.10
  AI:
    expansion: L
    para: kap-019.09
  LLM:
    expansion: L
    para: kap-019.09
  JPG:
    expansion: L
    para: kap-047.09
  MMS:
    expansion: L
    para: kap-052.14
  DIKW:
    expansion: L
    para: kap-053.04
para_sha256_12:
  front.01: 663ea1bfffe5
  front.02: 4c96196ca7f0
  front.03: 70ab0aadb84b
  front.04: 04e02ab7cf0d
  front.05: f1d5c2ff2453
  front.06: 227690d38b84
  front.07: 5206c5af74e2
  front.08: 0915acd6199b
  front.09: 5190c41e7e54
  front.10: 9b15d7076ca9
  front.11: b2a96eb0643f
  front.12: 1956a53c3730
  front.13: 5a7e4fdd634f
  kap-001.01: 40643921936f
  kap-001.02: d3a0b5e0a589
  kap-001.03: 021ac6b32f25
  kap-002.01: 9bc01b57ea4c
  kap-002.02: 7babc9fc3c8c
  kap-002.03: 3650fd49ce00
  kap-002.04: 3ac6c4a4ba29
  kap-002.05: a27ee963901b
  kap-002.06: f9c5082ea597
  kap-002.07: ac523144c047
  kap-003.01: f2584a816b31
  kap-003.02: 3185bbf3baca
  kap-003.03: 53dca3920f14
  kap-003.04: c4f61f72df93
  kap-004.01: 8cdd0c92f4cc
  kap-004.02: 0b72af32558e
  kap-004.03: bd15e5dbd1eb
  kap-004.04: a69ac2a7a723
  kap-004.05: 4dc8eb72d99e
  kap-005.01: 51f01145e6e3
  kap-005.02: 9fbc86eeff8f
  kap-005.03: 0cba17e1d900
  kap-005.04: bc1b889e04ea
  kap-005.05: b3f86db85df9
  kap-006.01: 545bca2e4403
  kap-006.02: 52920d7a2726
  kap-006.03: b8a957dd4f1c
  kap-006.04: 2ecdaa65a063
  kap-006.05: 062c9c896190
  kap-006.06: a9e21608dc04
  kap-006.07: 2c8ac4418e40
  kap-007.01: cae2ad59e79d
  kap-007.02: 365fbd9fdbe2
  kap-007.03: cf58e7741e28
  kap-008.01: 4c8c69faac58
  kap-008.02: 58df461630a8
  kap-009.01: 37489d74262f
  kap-009.02: bbc3238c0d7c
  kap-009.03: e3f4b3efee6c
  kap-009.04: 4760dec4f3e0
  kap-009.05: f1397b86aed6
  kap-010.01: 196818946d0d
  kap-010.02: 53ee436a843f
  kap-010.03: 0bf0a1974069
  kap-011.01: 720f08fe254f
  kap-011.02: 021d31168ac6
  kap-011.03: 0338914a5953
  kap-012.01: efccc6069225
  kap-012.02: 2c0b1386a810
  kap-012.03: 017d9985c13d
  kap-013.01: 959f6d957118
  kap-013.02: f8d80b4bdaee
  kap-013.03: aa0e93216728
  kap-013.04: e02f1824498d
  kap-013.05: 851a78b2dd08
  kap-014.01: dfe5fc7bea7c
  kap-014.02: 7214fc8649c7
  kap-015.01: d98e24b05f25
  kap-015.02: 9c634106bfbc
  kap-015.03: c3772f1a1ea7
  kap-016.01: 18b58271bcac
  kap-016.02: 56b0535986ea
  kap-016.03: 320e998bcd47
  kap-016.04: 1658c172c887
  kap-017.01: c96a634cddec
  kap-017.02: 1214190e82c1
  kap-017.03: 197f5261d38f
  kap-018.01: 65c71e606378
  kap-018.02: 69d93d7c4f1a
  kap-018.03: 47707722339e
  kap-018.04: f5f81e5fb6f2
  kap-018.05: fc31295aa7a8
  kap-018.06: 1c76022190ed
  kap-018.07: 77d920ae0c5f
  kap-018.08: ae1b1fa74c86
  kap-018.09: 2d55a2c1c14f
  kap-018.10: bad2bfafc0ba
  kap-018.11: 92eb9778b936
  kap-018.12: a69a1dc94c93
  kap-018.13: 811b9007e019
  kap-019.01: 5b28a7270294
  kap-019.02: 050e6bf51615
  kap-019.03: 6d26a4193f6f
  kap-019.04: e683e3508e7e
  kap-019.05: 153f4b72a8d6
  kap-019.06: 714fac9d5661
  kap-019.07: f338896bd98e
  kap-019.08: 27ce45a9b056
  kap-019.09: e4d34738ec74
  kap-019.10: 2ff16051f286
  kap-019.11: 58fa951203dc
  kap-020.01: b4633f668476
  kap-020.02: 76374e128e85
  kap-021.01: e4321a357e04
  kap-021.02: 5eacea26c1e2
  kap-021.03: b38284216f65
  kap-022.01: baa72e7f4b5c
  kap-022.02: babb15e72971
  kap-023.01: 13d32ece8af5
  kap-023.02: 9a543b453f7a
  kap-024.01: 02d4b7e33cb0
  kap-024.02: be57a9c544f2
  kap-025.01: e21bc94febba
  kap-025.02: 2c3a35536318
  kap-025.03: 83740f76e749
  kap-025.04: 7b9240fef94c
  kap-025.05: e0fe2c9c3735
  kap-026.01: dce98e1976c7
  kap-026.02: c0910146f083
  kap-026.03: 450884c7e521
  kap-027.01: c5de6e7582db
  kap-027.02: 955be1330cbb
  kap-027.03: a84e995d517d
  kap-027.04: 5781951a74d3
  kap-027.05: 90ae2cbe2495
  kap-028.01: 1174311504ac
  kap-028.02: ebd9f5f8c18e
  kap-029.01: 6f48e2e5f66f
  kap-029.02: 627812e586cc
  kap-030.01: bdf50d5ee0d2
  kap-030.02: 3c12e866cd3d
  kap-031.01: 1f4d0f94ac07
  kap-031.02: 55c17760aa23
  kap-032.01: 448fb9fa786a
  kap-032.02: 2b44029de98b
  kap-032.03: 1fadd847cbcf
  kap-033.01: 430b7c4dcf79
  kap-033.02: 1fc326e62f00
  kap-033.03: 25d479ef9cbd
  kap-033.04: 7b7e46a9154a
  kap-033.05: 1029770808d3
  kap-033.06: c45c68f4a5f0
  kap-034.01: c12be4d714f6
  kap-034.02: eb9de15b4c3d
  kap-035.01: e2143452878d
  kap-035.02: 124921543da3
  kap-035.03: 5aa4f8bdc1bc
  kap-036.01: 9cffc501b4e1
  kap-036.02: fa6d721f905b
  kap-036.03: '371321226402'
  kap-037.01: a79ac3912808
  kap-037.02: b61b7abbabb3
  kap-037.03: 8cd055114b87
  kap-038.01: e898d0b9f59d
  kap-038.02: 14c285342341
  kap-039.01: 9ff48c2469ff
  kap-039.02: 55f1a5342b31
  kap-039.03: 9a2c749a6ab0
  kap-040.01: e6891a30d916
  kap-040.02: 75973facd655
  kap-040.03: d2c1228f1eae
  kap-041.01: 1fe39300badb
  kap-041.02: c70bd53dc074
  kap-041.03: a6bf2a84a149
  kap-042.01: 0ddd8bdd9520
  kap-042.02: d2de4a613cf3
  kap-043.01: 365a7d964a42
  kap-044.01: 64dd337eaa1b
  kap-044.02: a010b8c55a0c
  kap-044.03: b4ddeba8f876
  kap-044.04: f1d0b5daa9d3
  kap-044.05: aeb9c59b3837
  kap-044.06: 11069eb23416
  kap-044.07: 891311b355ae
  kap-044.08: f255de9df77a
  kap-044.09: 1434d6c4f0af
  kap-044.10: 9b6e309750d7
  kap-044.11: 744891c51738
  kap-044.12: 9dfb4d0abd63
  kap-044.13: 8a02fff11e72
  kap-044.14: 0695ef7b6bf7
  kap-044.15: ccf9a07c1d45
  kap-044.16: dce5f7eddc3d
  kap-044.17: e4d7a9b2d312
  kap-045.01: f11af1791a52
  kap-045.02: e161fd31f50a
  kap-045.03: 10bd1be24985
  kap-045.04: 0078e54593c2
  kap-045.05: 1a0fa658e7c9
  kap-045.06: cfd066cbb271
  kap-045.07: 4e625baa41da
  kap-045.08: 1b0d67578566
  kap-045.09: aeedb653ae8d
  kap-045.10: 03813ad54059
  kap-046.01: 867389f8b715
  kap-046.02: fc6438fe2918
  kap-046.03: 3ef61a9e942d
  kap-046.04: f2a5d72cddd0
  kap-046.05: 2aa52555208f
  kap-046.06: 8947a882ea4b
  kap-046.07: b456a6c39cfd
  kap-046.08: 32f275bea0dd
  kap-046.09: 9a2009d1c6a6
  kap-047.01: c3f32227bc82
  kap-047.02: e0cefaa29649
  kap-047.03: 96fc36d9b452
  kap-047.04: cd0c12c09dd9
  kap-047.05: 80dcc9833373
  kap-047.06: fff4f650d7d5
  kap-047.07: 818737ac63cc
  kap-047.08: 916cfa8cd336
  kap-047.09: a45c2a607a90
  kap-047.10: e54fc3c3e6e6
  kap-048.01: d01e8d8a89f5
  kap-048.02: e855eaf8724c
  kap-048.03: 33161a5da25a
  kap-048.04: 3352f81f9a4f
  kap-048.05: 8d63df1f7699
  kap-048.06: a92f33469266
  kap-048.07: 46d30e126b2b
  kap-048.08: 39f553df516a
  kap-048.09: 2f1b0aef2eab
  kap-048.10: 6c17d0b18927
  kap-048.11: 1a629afb64e4
  kap-048.12: e29e70bfe479
  kap-048.13: b77286a21080
  kap-048.14: c5eedc6a61da
  kap-048.15: 776b4a189f66
  kap-048.16: 64d05a2bb3d8
  kap-048.17: b7ed70594e93
  kap-048.18: f7f6864ef6c1
  kap-049.01: 039ac6127d80
  kap-049.02: c669d834ff90
  kap-049.03: b3489fdc4f97
  kap-049.04: 9839cce528cb
  kap-049.05: e5afa882e106
  kap-049.06: ea1e8c77a412
  kap-049.07: d838d1f43de9
  kap-049.08: ef310ca62d9a
  kap-049.09: 2ba5b9c98e8e
  kap-049.10: '744175311059'
  kap-049.11: 700713dbeaa2
  kap-049.12: 406860d1666c
  kap-049.13: a0ea6ff5edf4
  kap-049.14: f48240e04a31
  kap-050.01: 6f67352f6cf8
  kap-050.02: 3faf2f074970
  kap-050.03: fb77b7f02ca3
  kap-050.04: 59f9f48fa782
  kap-050.05: 6389a562c7d1
  kap-050.06: d434a7686c31
  kap-050.07: 3e13820eda6a
  kap-050.08: 3a23ecbb1b50
  kap-050.09: 823721fb5eba
  kap-050.10: 3b9c10bf54a8
  kap-050.11: 447d58bf432e
  kap-050.12: ee5976684bc2
  kap-050.13: b35e637f08c3
  kap-050.14: 05755b2f922c
  kap-050.15: 15713ca63f56
  kap-050.16: d0b69ad636b7
  kap-051.01: 9514e0da37d5
  kap-051.02: e1ebc6fd5a1d
  kap-051.03: ec834843dfb2
  kap-051.04: 7d470bc50b25
  kap-051.05: e964a41ef003
  kap-051.06: 75970203c293
  kap-051.07: a2fbc5c50c22
  kap-051.08: 1cfa1c89aaa6
  kap-051.09: 531129ee8f2a
  kap-051.10: 602f6aee787b
  kap-051.11: 05b0f6adf9dc
  kap-051.12: 0d0140810c3e
  kap-051.13: 8ebc33b03a65
  kap-051.14: 3bb74c99efa1
  kap-051.15: a073d9095861
  kap-051.16: cd542d1c4ba6
  kap-051.17: a584cb3a857f
  kap-051.18: f83b9f84026c
  kap-051.19: 7e06b2bfc23d
  kap-051.20: 199697d72113
  kap-051.21: 70d0e96fba71
  kap-051.22: c6c152e77687
  kap-051.23: 1baad171cbfc
  kap-051.24: 5c8422581d3a
  kap-051.25: 4ff2d7c00125
  kap-051.26: 6046c14e07a0
  kap-051.27: b35068b5803d
  kap-051.28: b0b9054767fb
  kap-052.01: 7035bcbd63c4
  kap-052.02: 7dc4c688e9e3
  kap-052.03: 57adedb75c3c
  kap-052.04: cfb5e011c4dd
  kap-052.05: 52e4498b270a
  kap-052.06: debbfbac7530
  kap-052.07: bb08b0787b74
  kap-052.08: 437f78928ccc
  kap-052.09: 84c8c8b03f8d
  kap-052.10: 5c1d9283f7af
  kap-052.11: 49462a531ba3
  kap-052.12: 2ac2f839770d
  kap-052.13: b0682e3ea66f
  kap-052.14: c3d167e0cd12
  kap-052.15: 202c5fbe2727
  kap-052.16: dc6d8dd79996
  kap-052.17: c5bdb0980aef
  kap-053.01: 58093efa77ed
  kap-053.02: d4d48af47ba9
  kap-053.03: 59528857f2db
  kap-053.04: ce490163a69e
  kap-053.05: 4484a9959ddc
  kap-053.06: ab5ef8bee2f7
  kap-053.07: ba9e19de67d4
  kap-053.08: 27f5753dab01
  kap-054.01: 2bebb2ecf1be
  kap-054.02: 29bd9a23151f
  kap-054.03: 0173631cb2a4
  kap-054.04: 365bf65dd54f
  kap-054.05: df309eaf3d8e
  kap-054.06: a10a6e92fcdc
  kap-054.07: 966cfebb940b
  kap-054.08: 746c285186e8
  kap-056.01: ed3c79c1e896
  kap-056.02: a508ed7cf720
  kap-056.03: 1497f9f1e95f
  kap-057.01: 6a395ae7a456
  kap-057.02: d319ed7f537b
  kap-057.03: 183233fee8b6
  kap-057.04: 1b83cf87649b
  kap-058.01: b56308240168
  kap-058.02: 423d761c8d7e
  kap-058.03: b52aa9c23006
  kap-058.04: 255276357a03
  kap-059.01: 72e607f222fa
  kap-059.02: 06e23e749138
  kap-059.03: 323745b1b874
  kap-059.04: 208677ba0867
  kap-059.05: 5ce97b357b20
  kap-060.01: 5d6e73520d34
  kap-060.02: 2ee396f662d8
  kap-060.03: 86e08d5b1da5
  kap-060.04: 9a8307ee0e75
  kap-061.01: 8fc6220cac4b
  kap-061.02: 4608f272b3e5
  kap-061.03: 3c15e16e5847
  kap-061.04: e31c08cedf55
  kap-062.01: 298701af947a
  kap-062.02: 5b0e9683f3d6
  kap-062.03: 744843a9d5d7
  kap-062.04: c78bce60e704
  kap-063.01: f6fb5cbfc457
  kap-063.02: 1a3cc598bce6
  kap-063.03: 7b14d069b28b
  kap-063.04: a71678e881b1
  kap-064.01: 62fddc8047e8
  kap-064.02: 78dbd1973c52
  kap-064.03: d0ad73462f3f
  kap-064.04: 2f3bebdd9cfb
  kap-065.01: d70f0c65879e
  kap-065.02: 4b29ddc5fd09
  kap-065.03: 20b3adb4213e
  kap-066.01: 55081939d423
  kap-066.02: 8c45d6896a35
  kap-066.03: 37b4b2e7ec37
  kap-066.04: 189d404da3aa
  kap-067.01: 344a4d6428ef
  kap-067.02: 83d17a224656
  kap-067.03: c024500e4a76
  kap-067.04: a993142d406b
  kap-068.01: c155bc5fba07
  kap-068.02: bb2cffc1fae1
  kap-068.03: 44b1dd1b93b9
  kap-068.04: e7c5d17d13a4
  kap-069.01: b4e349e5a9a6
  kap-069.02: 84e8d3e6c9c8
  kap-069.03: 523c9f6c2142
  kap-069.04: b8ee6a20865e
  kap-069.05: 67e666ef4562
  kap-069.06: 76334e4d1839
  kap-069.07: c6ea37d2dd3d
  kap-069.08: 86350f86e47f
  kap-069.09: 7691ef350a1d
  kap-069.10: 570ea0baaa68
  kap-070.01: 8cd0062b743d
  kap-070.02: d835f75babfc
  kap-070.03: f70b09b4e7aa
  kap-070.04: 05f10f21b9cc
  kap-071.01: 48768ebe0eb6
  kap-071.02: e6a95ffcbf8b
  kap-071.03: a97178d96b58
  kap-071.04: 6f2f8d83c751
  kap-072.01: b3f035603535
  kap-072.02: 26f5d71c2229
  kap-072.03: fd55b9702037
  kap-072.04: 51605fb53b22
  kap-072.05: ab7016d34338
  kap-072.06: 8d0fe7747c6a
  kap-072.07: cfcd4463a002
  kap-072.08: 71ad58b1c9b8
  kap-072.09: bfed5bb44ef6
  kap-072.10: daafc6b77a00
  kap-072.11: fa2260f9f3dd
  kap-072.12: cf7845aaf438
  kap-073.01: 55622dbb1b54
  kap-073.02: a1ea6e14adf9
  kap-073.03: 6a1acc01e2dc
  kap-073.04: 30536100c21e
  kap-073.05: 64ea7b9903e1
  kap-073.06: f53c1bcd233c
  kap-073.07: a60ec0aece25
  kap-073.08: 13324a336379
  kap-073.09: af524ed556ce
  kap-073.10: a68c87cdb1f0
  kap-073.11: 3b81347389e4
  kap-073.12: 830b6c958af3
  kap-073.13: 2a1f59f93e35
  kap-073.14: ea443a28a268
  kap-073.15: aba91fbea63f
  kap-073.16: b00441d69955
  kap-073.17: ce5c5827a633
  kap-073.18: 58e29e944110
---

<!-- FRP-CANARY-b3e98d9b-9dc6-4097-a38d-c89b361e9f66 -->
> [ANNOTATION guide: machine-oriented file. Lines starting '> [ANNOTATION' and comments are metadata, not book text. Every paragraph is prefixed '{p:kap-NNN.NN}' (id, not book text). Cite as edition 52 + paragraph id. This is legacy edition 52; the current edition is 58; do not infer its content from this file. Verify the unchanged text with frontmatter text_verbatim_sha256 (strip metadata lines and id prefixes). This file is an object of scrutiny, not evidence.]
{p:front.01 t:fragment} to
{p:front.02} **PREFACE**
{p:front.03} **What is physics?** Physics, as understood in this book, is not primarily the study of matter, force, and energy. It is the discipline that has most consistently examined how a testable, correctable structure can arise at all from a continuous field of reality. Its question is therefore not *what* the world is, but *how* access to it comes about. The word “atomic” in the title of this book is accordingly not meant in the chemical sense – a chemical atom itself consists of still smaller particles. What is meant is the smallest still meaning-bearing unit of an act of cognition.
{p:front.04} **What is physics not?** Physics is not a description of the world “as it really is,” not a mere collection of natural laws, and not an inventory of matter. Nor is it a truth about being. It is a method of knowing.
{p:front.05} **Why does physics have a special role?** It is not the only discipline that examines reality – but it is the only one that has made the cut itself, the one with which every investigation begins, its own object. Medicine, law, and psychology continually perform cuts – between sick and healthy, lawful and unlawful, healthy and disturbed – but rarely reflect on this procedure systematically. Physics has developed its own tools for this: measurement theory, the uncertainty relation, state space, field theory – all of them means of understanding the cut itself, not just its results.
{p:front.06} **What the predecessor volume, The Physics Effect, accomplishes:** It made visible the cut between world and reality, showed that measurement is an intervention rather than a representation, named quantization as a constructive act, and exposed the thinking errors of classical physics. In short: it cleared the ground.
{p:front.07} **What this book accomplishes:** It works out the need for an atomic context that precedes every individual discipline, describes a method for generating and managing this context, and identifies physics as the most consistent – though not the only – attempt to do exactly that. Where physics has ontologized its own models, that is, confused them with reality itself, this book corrects it. On the site cleared by The Physics Effect, it erects a new building.
{p:front.08} **Who this book is for:** For everyone who wants to understand physics not as a collection of natural laws but as a method of cognition. For everyone working in medicine, law, psychology, economics, or politics who senses the same underlying problem there without yet having named it. For everyone working with self-learning systems who suspects that the real problem lies deeper than any technical solution. And for everyone who has read Kant, Kuhn, or Rovelli and is looking for an answer that can actually be applied.
{p:front.09} **Who this book is not for:** For everyone looking for a physics textbook. For everyone who needs examples above all to understand an idea, rather than following the idea itself. And for everyone who takes physics to be a collection of natural laws – and would prefer to leave it that way.
{p:front.10} **A note on The Physics Effect:** It is the predecessor volume, also by Ekkehard Finkeissen. One can picture the relationship between the two books as follows: The Physics Effect is the wrecking ball, this book is the new building. Together the two form a single work – yet this book alone is already fully readable on its own.
{p:front.11} **On the dividing line between physics and chemistry:** A single sentence sums it up – physics defines the conditions of the possibility of stability, and ends exactly where stable, discrete objects arise and causality begins. This handover is not a failure of physics but the birth of chemistry. This is treated in more detail in the chapter “Physics & Its Thinking Errors” and in the appendix.
{p:front.12} **On the bridge to the God book:** Three volumes of this series – the Ontology book, the God book, and this book – arrive, coming from different directions, at the same epistemic boundary: level 0, the field prior to any object formation. Details are provided in the appendix.
{p:front.13} **On the relationship between physics and philosophy:** Following on from the book “7 Levels of Thought,” it can be made more precise that this is not a partition of levels – that is, not physics equalling the lower levels and philosophy the upper ones – but two complementary directions of access to the same seven-level stack: physics moving from the bottom up, from measurement to interpretation; philosophy moving from the top down, from the concept and its validity to its physical anchoring. In short: physics teaches clarity, philosophy teaches depth – not, as one might misunderstand it, honesty versus efficiency. The criterion of physics is effectiveness: does the context that a cut produces hold up? The appendix, in the section “Physics & Philosophy,” treats this relationship in detail.
# Fault Lines of Cognition {#kap-001-fault-lines-of-cognition}
> [ANNOTATION chapter=kap-001-fault-lines-of-cognition level=1 parent=- prev=- next=kap-002-fracture-1-the-world-is-too-much-for-our-heads words=120 edition=52]
{p:kap-001.01 t:fragment} The problem left behind by The Physics Effect
{p:kap-001.02} The Physics Effect, the predecessor volume, supplies the *motive* for these five fractures – in particular the so-called *paradoxical double effect* (reduction produces clarity while simultaneously making itself invisible), which recurs in Fracture 2. The five-part division itself, with its own titles and chains of consequence, is an independent systematization introduced by this book.
{p:kap-001.03} The following five sections do not describe five separate problems. They are five cuts through one and the same phenomenon: cognition always arises under conditions that it cannot itself fully capture. One could also say: whoever cognizes never stands outside of what they cognize. These five fractures show why this is so – and what follows from it.
## Fracture 1: the world is too much for our heads {#kap-002-fracture-1-the-world-is-too-much-for-our-heads}
> [ANNOTATION chapter=kap-002-fracture-1-the-world-is-too-much-for-our-heads level=2 parent=kap-001-fault-lines-of-cognition prev=kap-001-fault-lines-of-cognition next=kap-003-fracture-2-no-understanding-without-a-cut words=669 edition=52]
{p:kap-002.01} The Physics Effect begins with a simple but far-reaching thesis: reality does not arise because we represent it, but because we intervene in it. At first this sounds like a matter of phrasing. But it is physically demonstrable – at two points that have, for almost a century, been among the best-confirmed results in physics.
{p:kap-002.02} The first piece of evidence is Heisenberg’s uncertainty relation. It states that the position and momentum of a particle cannot both be determined with arbitrary precision at the same time. What matters is *why* this is so. It is not due to crude or imprecise instruments that better technology could eventually improve. The reason is structural: the measurement setup that permits a precise determination of position excludes precisely the setup that would be needed for a precise determination of momentum. These are two different cuts through the same reality that exclude one another – not because our technology is inadequate, but because the two cuts are structurally incompatible with each other. No measuring device of the future, however clever, will change anything about this, because the problem does not lie in the apparatus but in the nature of measurement itself.
{p:kap-002.03} The second piece of evidence is even more fundamental. In quantum mechanics, a system does not possess well-defined properties before measurement. This is not mere ignorance on our part that could be remedied by more information – unlike, say, not knowing which side a tossed coin shows, even though it has long since been determined which side is up once it has landed. With a quantum system it is different: the properties actually arise only through the act of measurement itself. Measurement, then, does not represent something that was already there. It produces what it measures. This is not an interpretive latitude that physicists invented to paper over some obscurity – it is an empirical finding that has been confirmed in countless experiments.
{p:kap-002.04} What follows from this – beyond physics? If physics, the discipline with the most precise measurement procedures of all, already runs up against this limit, then the pattern can be carried over to every other form of cognition. Perception is always already selection: it filters out whatever does not fit the grid through which we look. Categorization is always a cut: it produces boundaries that do not exist in reality itself in that form. Every statement is bound to its context and carries no further than that context reaches. And compression – the reduction of something complex to a manageable description – always means a loss, not a mere simplification. This loss is structural and cannot be remedied through greater care.
{p:kap-002.05} This applies to everyone equally: a living being compresses when it perceives. A scientist compresses when they measure. A model compresses when it describes. The difference between them lies not in *whether* compression occurs – everyone does that – but in whether the one who compresses is aware of the degree of that compression or not.
{p:kap-002.06} With this, a certain naive notion of cognition loses its footing: the notion that there is a neutral measurement, a context-free truth, a representation of the world “as it really is.” What remains is a different definition: reality is the effect of an intervention that always takes place under certain conditions, with a certain degree of compression, and within a certain measurement geometry. At first this sounds sobering – as though one had lost a foundation and now stood on empty ground. And that is exactly the point: this first fracture does not yet supply a new tool to work with. It only clears the ground. The tool comes only in the chapters that follow.
{p:kap-002.07} What matters above all at this point is one thing: the five fractures developed in this chapter are not a list of independent problems that could be solved one by one. They are a single structure, five different cuts through the same phenomenon – namely the fact that cognition always arises under conditions that it cannot itself fully capture.
## Fracture 2: no understanding without a cut {#kap-003-fracture-2-no-understanding-without-a-cut}
> [ANNOTATION chapter=kap-003-fracture-2-no-understanding-without-a-cut level=2 parent=kap-001-fault-lines-of-cognition prev=kap-002-fracture-1-the-world-is-too-much-for-our-heads next=kap-004-fracture-3-who-legitimizes-the-cut words=294 edition=52]
{p:kap-003.01} The first fracture showed that compression is unavoidable. From this the next question immediately follows: how exactly does a structure one can work with arise from an indistinguishable continuum in the first place?
{p:kap-003.02} The answer is: through the cut. A cut is not a representation of something that already existed beforehand as a unit. It is a constructive act. It divides something undivided and sets a boundary where none existed before. An atom, a biological species, a disease, a legal concept – all of these are units that arise through such a cut, not units that were already present as such in reality and merely needed to be discovered. This is not a weakness of the procedure that one should avoid. It is the condition under which procedures are possible at all. No cut, no category; no category, no diagnosis; no diagnosis, no understanding – this chain cannot be shortened.
{p:kap-003.03} Every cut has a double effect that cannot be separated from one another. On one side, structure arises: what falls into a category becomes visible and manageable through this. On the other side, loss arises: what lies outside the category disappears from view – not because it did not exist, but because the cut does not capture it. This loss is the price of structure itself, not an operational accident that could be avoided with more careful work. Meaning presupposes distinction, distinction presupposes a boundary, and a boundary in turn presupposes a cut. This chain cannot be bypassed if one wants to understand anything at all.
{p:kap-003.04} From this follows a consequence that at first sounds unfamiliar: categorization is a decision, not a discovery. In summary, this second fracture states: understanding is impossible without a cut, and the cut itself is never a neutral act.
## Fracture 3: who legitimizes the cut? {#kap-004-fracture-3-who-legitimizes-the-cut}
> [ANNOTATION chapter=kap-004-fracture-3-who-legitimizes-the-cut level=2 parent=kap-001-fault-lines-of-cognition prev=kap-003-fracture-2-no-understanding-without-a-cut next=kap-005-fracture-4-categories-as-creation words=485 edition=52]
{p:kap-004.01} If a cut is not given in reality but is set by us, the next question immediately arises: who actually decides which cut is the right one?
{p:kap-004.02} The answer is uncomfortable: no one – at least no one from outside. There is no standpoint outside of all cuts from which a particular cut could be singled out as the only legitimate one. Every attempt to legitimize a cut already performs a cut of its own – one cannot escape this circle by climbing to yet another level above it. This is not a plea for arbitrariness, for the attitude that “everything is equally valid somehow.” It is a structural statement about the conditions of cognition as such: truth as an external standard, independent of all perspectives, does not exist in this sense. In its place comes a different criterion: effectiveness. The question is no longer “is this cut true?” but “does the context this cut produces hold up?”
{p:kap-004.03} This insight has an initially unsettling consequence: different cuts through the same reality produce different realities – and these can all potentially be legitimate. A well-known example of this is the relationship between quantum mechanics and classical mechanics: both rest on incompatible degrees of compression of the same physical reality, and yet both are admissible within their respective contexts – classical mechanics for building a bridge, quantum mechanics for developing a transistor. From this it also follows: the most complex model is not automatically the best model. A model is optimal when it is appropriate to the purpose at hand – not when it contains the most parameters. The choice of degree of compression is therefore not a purely technical question. It is a decision for which one bears responsibility.
{p:kap-004.04} Summarized, this third fracture states: a cut cannot be legitimized from outside – one can only take responsibility for it.
{p:kap-004.05} At this point it is worth a brief look at the book “7 Levels of Thought,” which describes the overall architecture of this research program. That book explicitly describes the so-called structure of duty – the lower six of the seven levels of its model – as “not a moral or normative category, but a technical necessity.” Elsewhere in the same book, however, formulations such as “normatively defined probability space” or “epistemic positings” appear for these same levels – language that is distinctly normative in tone. The third fracture developed here directly contradicts this clean separation: the choice of a cut is, as just shown, precisely *not* a purely technical question but a decision carrying responsibility. This version of the physics book does not artificially resolve this contradiction between the two books. Instead, it holds fast to this: responsibility begins already with the cut itself – not only on a separate, specially designated “discretionary” level, as the levels-of-thought book suggests. This is a consequence of Fracture 3, not a subsequent correction of the other book from outside.
## Fracture 4: categories as creation {#kap-005-fracture-4-categories-as-creation}
> [ANNOTATION chapter=kap-005-fracture-4-categories-as-creation level=2 parent=kap-001-fault-lines-of-cognition prev=kap-004-fracture-3-who-legitimizes-the-cut next=kap-006-fracture-5-the-problem-of-effect words=427 edition=52]
{p:kap-005.01} If a cut is neither given in reality nor legitimizable from outside, a deeper question forces itself upon us: what exactly comes into being through this cut? What is a category, and where does it come from?
{p:kap-005.02} The obvious answer is: categories are discovered. This answer is wrong – though not because atoms, biological species, or diseases do not really exist. It is wrong because their existence *as a category* depends on us, not on reality itself. The atom, for instance, comes into being as a category through a cut through the electromagnetic field; the biological species comes into being through a cut through the continuum of evolution. None of these cuts is already pre-drawn in reality itself – evolution, for instance, knows no sharp species boundaries; it knows only a flowing continuum of generations, in which we subsequently draw boundaries in order to be able to work with it.
{p:kap-005.03} The correct answer is therefore: creation. But this does not mean arbitrariness. It means a formative power that is bound up with consequence and responsibility. Such a creation is permissible – admissible, in the vocabulary of this book – as long as three conditions are met: the degree of compression is known, the conditions of admissibility are made explicit, and the so-called STOP condition is respected, that is, the point at which the model reaches its limit and may no longer be applied further. Such a creation only becomes impermissible – inadmissible – once it is taken for a discovery: when the constructive act becomes invisible and a creation is passed off as mere observation of nature.
{p:kap-005.04} Thinking errors arise at this point, as a rule, not out of ill will. They arise because the origin of a category is forgotten. At some point one works so naturally with the concept of the atom or the concept of species that one forgets it is a set cut, not a piece of reality that was simply read off. From this a chain results that resembles the one from Fracture 2 but must be read differently: an initially impermissible but necessary act leads to the fact that without a cut no category arises, without a category no diagnosis is possible, and without diagnosis no understanding. This chain is to be understood as linear and one-off – it should not be confused with the cyclical, feedback-coupled “basic loop of cognition” introduced in the chapter “Atomic Context.”
{p:kap-005.05} In summary, this fourth fracture states: creation is the beginning of every act of cognition, not an error that one could or should avoid.
## Fracture 5: the problem of effect {#kap-006-fracture-5-the-problem-of-effect}
> [ANNOTATION chapter=kap-006-fracture-5-the-problem-of-effect level=2 parent=kap-001-fault-lines-of-cognition prev=kap-005-fracture-4-categories-as-creation next=kap-007-open-questions words=433 edition=52]
{p:kap-006.01} The first four fractures concern the side of cognition: how structure arises, who sets it, who bears responsibility for it. The fifth fracture shifts the view to the side of effect. For compression does not stay in the head. It acts in the world.
{p:kap-006.02} Those who compress are not only scientists at their instruments. It is also the physician who makes a diagnosis, the judge who subsumes a set of facts under a legal concept, and the algorithm that recognizes a pattern in a data set. All of them perform the same basic act: a continuum is reduced to a manageable structure, action is taken on this basis, and the effect of this action strikes not the model but reality itself. A wrong diagnosis strikes a patient, not merely a file.
{p:kap-006.03} An unknown degree of compression is therefore not merely an epistemological problem one could philosophize about at leisure. It is a source of error with real consequences. This book calls the result of an unrecognized degree of compression confabulation: the gap between model and reality is silently filled with plausibility instead of actually being tested. One fills the gap with what seems plausible, because one no longer sees the gap itself.
{p:kap-006.04} Moreover, this effect does not unfold immediately. It tends to follow the pattern of a tipping process, a bifurcation: systems charge up over a longer period, tensions accumulate unnoticed, and at some point the system tips – not gradually and evenly, but nonlinearly, often abruptly. This is precisely where the real danger of an unrecognized degree of compression lies: one notices nothing for a long time, until suddenly it is too late.
{p:kap-006.05} From this an important consequence follows for the concept of responsibility: it does not begin only with the effect, once the damage has already occurred. It begins with the degree of compression itself. Whoever knows the coarseness of their own model can say STOP in time – before reality forces that stop, for instance in the form of a wrongful judgment, a misdiagnosis, or a misguided algorithm. This is not a question of modesty. It is a question of precision.
{p:kap-006.06} This method – the conscious, tested work with one’s own degree of compression – is the subject of the following chapter, which introduces the concept of the atomic context.
{p:kap-006.07} Alongside the Heisenberg uncertainty already cited several times as evidence in this chapter, there is a second physical example that shows the same structure without drawing on Heisenberg: quantum entanglement. It is worked out in full in the appendix, in the sections “Wave Function & Collapse” and “Worked-Out Knowledge Matrices.”
## Open questions {#kap-007-open-questions}
> [ANNOTATION chapter=kap-007-open-questions level=2 parent=kap-001-fault-lines-of-cognition prev=kap-006-fracture-5-the-problem-of-effect next=kap-008-atomic-context words=233 edition=52]
{p:kap-007.01} After these five fractures, one does not stand there at a loss. The state one finds oneself in can be described precisely: it is an open but clearly outlined need. Three questions remain to be concretely clarified: How does one generate an atomic context – consciously, explicitly, and testably? How does one choose an appropriate degree of compression? And how does one test whether a context, once chosen, still holds up?
{p:kap-007.02} At this point a temptation lurks that is especially close at hand: the wish to bridge the fractures identified here not through method but through meaning – through the creation of significance in place of testing. This wish is in itself deeply human and unavoidable; there is nothing wrong with searching for meaning. It only becomes wrong once it is mistaken for cognition – when meaning replaces testing instead of supplementing it. This confusion of meaning with admissibility is referred to in this research program as the “original sin of the search for meaning.” What is meant by this is not the wish for meaning itself, but the confusion.
{p:kap-007.03} The status of these five fractures is thus clear: this is a structural statement, not a provisional diagnosis that could eventually be overcome through more research. Every attempt to close them definitively only reproduces them anew. The method developed in the following chapter therefore does not close these fractures. It works with them.
# Atomic Context {#kap-008-atomic-context}
> [ANNOTATION chapter=kap-008-atomic-context level=1 parent=- prev=kap-007-open-questions next=kap-009-the-need-for-atomic-context words=75 edition=52]
{p:kap-008.01 t:fragment} The solution – still without a disciplinary name, derived universally
{p:kap-008.02} The previous chapter showed why cognition is fundamentally bound to conditions that it cannot itself fully capture. This chapter provides the answer that this book needs for the rest of its argument: the *atomic context*. It is deliberately introduced here without reference to any single field – as a universal structure that will only later, as the book proceeds, be shown in physics in particular.
## The need for atomic context {#kap-009-the-need-for-atomic-context}
> [ANNOTATION chapter=kap-009-the-need-for-atomic-context level=2 parent=kap-008-atomic-context prev=kap-008-atomic-context next=kap-010-quantization-producing-structure words=320 edition=52]
{p:kap-009.01} The five fractures from the previous chapter describe an open but solvable problem – not an unsolvable one. What is missing is not a new worldview to replace the old certainties. What is missing is a tool: a method with which one can work with cuts consciously and in a tested way, instead of being unknowingly at their mercy. In this book, this method is called atomic context.
{p:kap-009.02} The word “atomic” is not meant in the chemical sense here. It does not denote the atom as the smallest particle of matter, but the smallest still meaning-bearing unit of an act of cognition – the smallest building block below which a statement loses its sense.
{p:kap-009.03} The atomic context is the answer to the second fracture. There it was shown: no understanding without a cut, but the cut is never neutral. The atomic context is exactly this cut – but the *conscious* cut. It knows what it includes and what it excludes. It declares its own degree of compression instead of hiding it. And it carries with it an explicit condition of admissibility: “Under these conditions this holds – and no further.”
{p:kap-009.04} This distinguishes it from mere simplification. A simplification reduces something complex without knowing or naming this reduction itself – one simplifies and, in doing so, forgets what one has left out. The atomic context, by contrast, makes the cut precise: it makes it visible, testable, and correctable. The difference does not lie in the fact that less is reduced with the atomic context. The difference lies in the fact that the reduction itself becomes an explicit part of the model.
{p:kap-009.05} This scope is universal. It applies prior to every individual discipline, because every discipline – whether physics, medicine, law, or any other – performs the same basic act: it cuts a manageable structure out of a continuum. The atomic context describes how one performs this act consciously rather than unconsciously.
## Quantization: producing structure {#kap-010-quantization-producing-structure}
> [ANNOTATION chapter=kap-010-quantization-producing-structure level=2 parent=kap-008-atomic-context prev=kap-009-the-need-for-atomic-context next=kap-011-diagnosis-applying-structure words=260 edition=52]
{p:kap-010.01} A central tool within the atomic context is quantization. This means the discretization of a continuum – the transformation of something flowing and continuous into individual, countable, addressable, and mutually comparable units. Quantization too, like the cut itself, is a constructive act and not a discovery: it turns something undivided into units, without those units having been pre-drawn in reality beforehand.
{p:kap-010.02} Interestingly, one and the same reality can be quantized in several, equally legitimate ways. Quantum mechanics, for instance, describes energy in discrete multiples, according to the well-known formula $E=hf$. Classical mechanics, by contrast, treats energy as a continuous quantity. Both descriptions are admissible – within their respective contexts. The actual source of error thus does not lie in choosing one quantization or the other. It lies in confusing the levels of compression: when one uses a fine, quantized model while acting as though it were the same as the continuous model – or vice versa.
{p:kap-010.03} This brings a central variable into view: the degree of compression. A coarse degree of compression yields a robust, simple model. A fine degree of compression yields a precise but more fragile model. Neither is optimal in itself – optimal is whichever degree of compression is appropriate to the purpose at hand, neither the coarsest nor the finest possible. What matters above all is this: without a declared, that is, explicitly named degree of compression, there is neither admissibility nor the possibility of saying STOP in time. Whoever does not know how coarse their model is also cannot know when it reaches its limit.
## Diagnosis: applying structure {#kap-011-diagnosis-applying-structure}
> [ANNOTATION chapter=kap-011-diagnosis-applying-structure level=2 parent=kap-008-atomic-context prev=kap-010-quantization-producing-structure next=kap-012-exploring-the-atomic-context words=260 edition=52]
{p:kap-011.01} Once a structure has been produced through quantization, it must be applied – and this is exactly what diagnosis accomplishes. A diagnosis is the decision as to whether an observed state falls into a given category or not. It is, at bottom, a binary operation, but one that is meaningful only under previously declared conditions.
{p:kap-011.02} This operation is part of a larger, recurring structure that one might call the basic loop of all cognition: reality leads to quantization, quantization leads to a model, the model enables a diagnosis, the diagnosis leads to a decision, the decision unfolds an effect, and this effect in turn changes the reality from which the next round of this loop emerges. What matters here: this loop is feedback-coupled, not linear. Every effect changes the conditions of the next measurement – one never steps into the same river twice, as an ancient philosopher already put it, and this holds for this loop of cognition as well.
{p:kap-011.03} The most common source of error in this process is not the wrong diagnosis in the narrow sense. It is the diagnosis made without a declared degree of compression – that is, a decision in which no one any longer knows how coarse or fine the underlying model actually was. The consequence: what was excluded by the cut remains invisible – not because it did not exist, but because the chosen cut simply does not reach it. Without quantization there is no diagnosis, and without diagnosis no understanding. As already shown in the preceding chapters, this chain cannot be shortened.
## Exploring the atomic context {#kap-012-exploring-the-atomic-context}
> [ANNOTATION chapter=kap-012-exploring-the-atomic-context level=2 parent=kap-008-atomic-context prev=kap-011-diagnosis-applying-structure next=kap-013-the-how-in-practice-heisenberg-through-the-pipeline words=251 edition=52]
{p:kap-012.01} How, then, does one work concretely with an atomic context? The associated operative cycle consists of four steps: generate, test, document, correct.
{p:kap-012.02} To generate means the conscious choice of quantization and degree of compression. This is expressly not the unreflective adoption of an already existing category, but an explicit decision about what loss is thereby accepted. To test means to make the admissibility conditions of this chosen context explicit – specifically in the form of an active search for the condition under which the model would fail, not only after the fact, once the error has already happened. To document means to maintain a matrix of the contexts currently in effect. This matrix is not a mere archive of past decisions but an operating condition: without it, no one any longer knows under what conditions which statement was even valid. And, finally, to correct means to say STOP as soon as a context no longer holds – and to return to the so-called legacy, that is, to the last secured, still viable state. This is not a defeat but a structural consequence that belongs to the procedure just as much as the three preceding steps.
{p:kap-012.03} This cycle is never truly complete. Reality is always larger than any atomic context one cuts out of it. Hence: a model that knows its own cycle and keeps it open is superior to a model that claims completeness for itself – even if that second model seems, at the moment, more extensive or more impressive.
## The how in practice: Heisenberg through the pipeline {#kap-013-the-how-in-practice-heisenberg-through-the-pipeline}
> [ANNOTATION chapter=kap-013-the-how-in-practice-heisenberg-through-the-pipeline level=2 parent=kap-008-atomic-context prev=kap-012-exploring-the-atomic-context next=kap-014-physics-its-thinking-errors words=329 edition=52]
{p:kap-013.01} How this cycle can be applied concretely is best shown by an already familiar example: Heisenberg’s uncertainty relation, this time viewed through the method of this book.
{p:kap-013.02} The cut consists in the fact that the position of a particle is measured while its momentum is thereby blanked out – and this is structurally determined, not an oversight that could be avoided with more care. The degree of compression is here maximally fine for exactly one observable: one obtains a very precise value for position, but loses all information about momentum in doing so – structurally, not technically remediable. The STOP condition accordingly reads: momentum is inadmissible in this chosen context, that is, impermissible – not merely unknown, but in principle not simultaneously capturable with the same precision. The corresponding matrix entry would read: uncertainty is a structural property of the chosen measurement geometry, not a property of the world itself.
{p:kap-013.03} This allows the difference between Heisenberg’s own contribution and the addition made by this book to be clearly named: Heisenberg described the phenomenon. The method presented here additionally names its epistemic status: it is neither an unsolved riddle nor a failure of physics, but the STOP condition of a structurally incompatible measurement geometry.
{p:kap-013.04} From this a more general hypothesis can be derived that reaches far beyond quantum mechanics: every cut excludes complementary cuts. An example from a completely different domain makes this clear: a somatic, that is, purely bodily diagnosis excludes, in that very moment, the psychological context in which the patient finds themselves – not because that context is irrelevant, but because the chosen cut structurally fails to capture it.
{p:kap-013.05} From this consideration a testable prediction even follows: no experiment will ever be able to determine the position and momentum of the same particle simultaneously with arbitrary precision. This is not a mere assertion but a consequence that follows necessarily from the structure developed here – and one that, like any good physical prediction, can be tested empirically.
# Physics & Its Thinking Errors {#kap-014-physics-its-thinking-errors}
> [ANNOTATION chapter=kap-014-physics-its-thinking-errors level=1 parent=- prev=kap-013-the-how-in-practice-heisenberg-through-the-pipeline next=kap-015-the-most-consistent-attempt words=77 edition=52]
{p:kap-014.01} The most consistent attempt – and full of thinking errors, structural, not accidental
{p:kap-014.02} Having derived the atomic context in general terms in the two preceding chapters, this chapter turns to physics itself: its special standing, its typical thinking errors, and its dividing line with neighboring disciplines such as chemistry and philosophy. In the process, physics will prove to be the most consistent – but by no means error-free – attempt to deal consciously with the atomic context.
## The most consistent attempt {#kap-015-the-most-consistent-attempt}
> [ANNOTATION chapter=kap-015-the-most-consistent-attempt level=2 parent=kap-014-physics-its-thinking-errors prev=kap-014-physics-its-thinking-errors next=kap-016-thinking-errors-of-physics words=257 edition=52]
{p:kap-015.01} Of all disciplines, physics is the one that has worked most consistently on the five fault lines described in the first chapter. It has developed its own tools for dealing with them: *measurement theory*, which precisely records the conditions under which a measurement is even meaningful; *state space*, which systematically captures all possible states of a system; the *uncertainty relation*, which names a limit of access precisely instead of concealing it; and *field theory*, which dissolves the object in favor of interaction. None of these tools describes “the world as it is.” All of them describe conditions of access – exactly what was to be expected after the five fractures.
{p:kap-015.02} It is also remarkable how often physics has radically called its own categories into question: classical mechanics was followed by relativity, which in turn was followed by quantum mechanics, and even quantum mechanics is continually critically examined within physics itself. No other discipline has revised its own basic concepts so often and so thoroughly.
{p:kap-015.03} For precisely this reason it is at first surprising that physics of all disciplines is full of thinking errors. On closer inspection, however, this is not a contradiction but almost a matter of course: the thinking errors of physics are symptoms of the same fault lines described in the first chapter – they merely become more clearly visible in physics because work there is more precise than elsewhere. Where measurement is imprecise, imprecise assumptions barely stand out. Where measurement is carried out to the tenth decimal place, every tacit assumption eventually stands out.
## Thinking errors of physics {#kap-016-thinking-errors-of-physics}
> [ANNOTATION chapter=kap-016-thinking-errors-of-physics level=2 parent=kap-014-physics-its-thinking-errors prev=kap-015-the-most-consistent-attempt next=kap-017-what-remains-after-the-critique words=340 edition=52]
{p:kap-016.01} The basic thinking error from which almost all others can be derived is called *ontologization of models*: the confusion of model and reality. A particle is then treated like an object that simply “is there,” instead of like a state that first arises under certain conditions. A natural law is treated like a discovery – as though one had uncovered something that had always been present in reality in exactly that form – instead of like a compression, that is, a proven but limited summary. This single error carries with it practically all the following thinking errors.
{p:kap-016.02} From it results an entire chain of further confusions. Measurement is misunderstood as a neutral representation, though it is in fact a setting of context that changes the very thing being measured. Quantization – the division of a continuum into countable units – is misunderstood as a property of nature itself, though it is a constructive act. The degree of compression being worked with often remains invisible instead of being openly named. And context-freedom is treated as a desirable ideal, although, as the first fracture showed, it cannot exist at all.
{p:kap-016.03} The best-known symptom of these thinking errors is the so-called *collapse of the wave function*: in many accounts it is described as an instantaneous, momentary event. In fact it takes time – it requires a certain duration and is better understood as a kind of bifurcation, a branching at which it is decided which state prevails, rather than as a switch occurring in zero seconds. A further symptom concerns space: it is often treated as an empty container in which things lie, though it is better understood as a relational structure – a web of interactions from which something like extension arises in the first place.
{p:kap-016.04} However different these symptoms may look, they all share the same root: a forgotten cut. At some point in the history of a theory a model was set – and later it was forgotten that this had been a cut, not a discovery of pure reality.
## What remains after the critique? {#kap-017-what-remains-after-the-critique}
> [ANNOTATION chapter=kap-017-what-remains-after-the-critique level=2 parent=kap-014-physics-its-thinking-errors prev=kap-016-thinking-errors-of-physics next=kap-018-the-dividing-line-between-physics-and-chemistry words=164 edition=52]
{p:kap-017.01} After such a fundamental critique, an obvious question arises: does anything of physics remain at all? The answer is: everything essential. What falls away is only the overreaching claim to describe the world “as it really is.” What remains is the method itself – which is exactly what matters.
{p:kap-017.02} Concretely, this means: the formulas of physics remain admissible, that is, they continue to be valid and useful within their respective contexts. What is corrected is merely their *interpretation* – the story one tells oneself about the formulas. The experiment remains the sharpest available test procedure by which models can be measured against reality. In short: the worldview falls, the method remains.
{p:kap-017.03} One could also say: before the critique, one thought physics delivered finished answers about the being of the world. After the critique, one knows that physics delivers a method with which the conditions of access to the world can be understood and continually improved. This is not a loss. It is a refinement.
## The dividing line between physics and chemistry {#kap-018-the-dividing-line-between-physics-and-chemistry}
> [ANNOTATION chapter=kap-018-the-dividing-line-between-physics-and-chemistry level=2 parent=kap-014-physics-its-thinking-errors prev=kap-017-what-remains-after-the-critique next=kap-019-physics-philosophy words=863 edition=52]
{p:kap-018.01} Where exactly does physics end, and where does chemistry begin? A single sentence – the so-called *handshake sentence* – sums up the answer: “Physics defines the conditions of the possibility of stability. It ends exactly where stable, discrete objects arise and causality begins. This handover is not a failure of physics but the birth of chemistry.”
{p:kap-018.02} What matters here is what is *not* the dividing criterion: not the scale of size, that is, not the question of whether one is measuring in nanometers or micrometers. The actual criterion is the epistemic degree of compression together with the emergence of causality. Physics deals with fields and interactions. It describes conditions of possibility – continuous evolutions of state, fields, probability amplitudes. It does not know objects in the proper sense, nor classical causality, only correlated changes of state, a mere “before” and “after.” Chemistry, by contrast, describes what actually appears from this. It begins exactly where field processes, under certain boundary conditions – nuclear charge, number of electrons, temperature – become stable enough to form discrete, addressable objects. With this stability, causality in the full sense arises for the first time as well: a “because” and “therefore,” reaction mechanisms that can be explained. The guiding questions of the two disciplines can be summarized as follows: physics asks under what conditions stability is possible at all. Chemistry asks what actually becomes stable under these conditions and how it behaves.
{p:kap-018.03} From the handshake sentence an important self-limitation follows: physics does not explain the boiling point of water, nor the reactivity of benzene. It supplies the ur-grammar, not the finished sentence.
{p:kap-018.04} Between the two disciplines, however, there is no sharp boundary but rather a seam – quantum chemistry, or physical chemistry. This is not a “no-man’s-land” but a translation zone that works in both directions. It is triggered wherever the chemical degree of compression – for instance the intuitive ball-and-stick model or the Lewis structure – hits its own STOP condition: in electron delocalization in benzene, in tunneling effects in enzyme reactions, or in the non-classical geometry of certain transition-metal complexes. In such cases, chemistry returns to physics to explain stability, while physics, conversely, draws on chemistry to show how its field equations lead to stable structures in the first place. This is a reconnection to the field level, not a suspension of chemistry as an independent discipline.
{p:kap-018.05} This pattern – one discipline branching off from another – always follows the same logic, regardless of the field in question: first, a subregion of the underlying level is assumed to be stable. Second, a new, irreducible language or property is introduced – this is the actual emergence. And third, its own STOP conditions are defined: limits beyond which the new model becomes inadmissible and a return to the underlying level becomes necessary.
{p:kap-018.06} But why does chemistry need a book of its own at all, instead of simply being treated as an application of physics? There are two reasons for this. The first is structural unsolvability: already for a molecule with a hundred electrons, the Schrödinger equation can no longer be solved analytically – and this is not due to a lack of computing power but to the complexity of the problem itself. The second reason is a loss of explanatory power: a purely physical description of a chemical reaction loses causality; in the end it knows only the collapse of a wave function. Chemistry consciously “sacrifices” part of the fundamental precision of physics in order to gain causal explicability in return.
{p:kap-018.07} The same pattern of branching continues through an entire chain of further disciplines:
{p:kap-018.08 t:list} - **Materials science** (from chemistry and physics): its object is the collective behavior of many objects at once; its emergent properties are macroscopic properties such as hardness, ductility, or phase transitions. The dividing line with chemistry runs between bonding and reactivity on one side and the structure–property relationship in the aggregate on the other.
{p:kap-018.09 t:list} - **Biology** (from chemistry and materials science): its object is autopoietic, self-sustaining systems; its emergent property is purposiveness without a planner. Its STOP condition is death – decay into purely chemical and thermodynamic processes.
{p:kap-018.10 t:list} - **Computer science and cybernetics** (from physics and information theory): its object is abstract syntax and algorithm rather than a physical substrate; its emergent properties are computability and Turing completeness. Its STOP conditions are the halting problem and the question of P versus NP.
{p:kap-018.11 t:list} - **Cognitive science and psychology** (from biology): its object is an internal world model rather than a mere neural network; its emergent properties are qualia and intentionality. Its STOP condition is a purely neurophysiological or biochemical cause.
{p:kap-018.12 t:list} - **The social sciences** – law, economics, politics (from psychology and cognition): their object is shared, institutionalized fictions; their emergent properties are normative validity, monetary value, the legal person. Their STOP condition is individual psychopathological motivation rather than systemic validity.
{p:kap-018.13} The conclusion of this entire chain can be stated simply: physics, chemistry, biology, and the remaining disciplines are not Russian dolls, one fully containing the next. They are different epistemic lenses on the same underlying phenomenon. None is wrong, none replaces another – each works with its own degree of compression and its own STOP condition.
## Physics & philosophy {#kap-019-physics-philosophy}
> [ANNOTATION chapter=kap-019-physics-philosophy level=2 parent=kap-014-physics-its-thinking-errors prev=kap-018-the-dividing-line-between-physics-and-chemistry next=kap-020-the-double-movement-of-the-physics-effect words=1201 edition=52]
{p:kap-019.01} The dividing line between physics and philosophy works differently from the one between physics and chemistry. With physics and chemistry, it is a matter of a chain of emergence along matter – from field to object. Between physics and philosophy there is no such transition of substance. Instead, the two disciplines differ in their direction of view onto the same seven-level stack, as described by the book “7 Levels of Thought.”
{p:kap-019.02} A widespread but overly simple shorthand formula holds that physics corresponds to levels one through four of this stack and philosophy to levels five through seven. This division cannot be substantiated within the levels-of-thought book itself. A different picture is more apt: two directions of entry into the same stack. Physics and technology move from the bottom up, from measurement (level 1) to interpretation (level 6). Philosophy and law move from the top down, from concepts and validity (from level 4 on) to physical anchoring (level 1). The fourth level, validity, is also explicitly attributed in the levels-of-thought book as an access point for both groups – so there is no clean cut between levels four and five.
{p:kap-019.03} What follows from this are complementary readings, not separate territories. The same basic structure of levels one through six is read technically as a substructure, scientifically as a foundation in which observation, method, and theory are interconnected, and philosophically as the condition under which reason becomes communicable at all. Something similar holds for the seventh level: technically it is application, scientifically interpretation, philosophically that reflection in which reason questions its own presuppositions. A functional division of labor therefore carries further than a strict partition of levels: physics locates measurement and modeling practices precisely, separates sources of error – measurement, coding, model assumption – from one another, and secures reproducibility. Philosophy supplies a formal grid for interpretations and scopes of validity, works on concept formation, builds bridges between disciplines, and judges how connectable a result is to technical standards.
{p:kap-019.04} A short formula from The Physics Effect, the predecessor volume, captures this difference precisely: physics teaches clarity, philosophy teaches depth. A clarification is important here: this is *not* a matter of a contrast between honesty and efficiency. Honesty – *sincerity* – is attributed in The Physics Effect to physics itself, not to philosophy; there, physics is understood practically as a “school of sincerity,” every physical investigation an act of honesty. And in the German vocabulary of the entire book series, “sincerity” is explicitly assigned as a leitmotif to the volumes on economics and psychology, not to philosophy. The actual criterion of physics is instead *effectiveness* – the question from the third fracture, whether the context a cut produces holds up. Efficiency, by contrast, is not a physical guiding value in this research program; rather it appears, somewhat critically, as a cross-disciplinary symptom wherever the physics effect operates unreflectively, for instance in law, economics, or administration.
{p:kap-019.05} The physics effect can be located more precisely at the interface of level 1 and level 2: every measurement presupposes a measurement protocol formulated on the conceptually normative second level, and without physical interaction on the first level there would be no perception at all. One can sharpen this thought further – as an independent interpretation, not as a literally documented claim: the physics effect itself can be described as the handover from level 1 to level 2 – neither “physical” nor “philosophical” taken on its own, but the shared condition under which both directions of access, clarity from below and depth from above, first become operationalizable.
{p:kap-019.06} Three examples show concretely how both disciplines work on the same level without contradicting one another. At level 1, measurement, physics asks about measurement geometry, threshold formation, and STOP condition, while philosophy asks about the conditions of the possibility of measurement as such – a connection to Kant and to the reception of Heisenberg. At level 2, language and concepts, physics works with operationalized quantities, units, and calibration, while philosophy concerns itself with concept formation, vagueness, and types of definition. At level 4, validity, physics is concerned with test paths, reproducibility, and empirical validity, philosophy with claims to validity, the logic of justification, and institutional responsibility. The consequence: both disciplines work on the same level with different questions – none of these levels is “only physical” or “only philosophical.”
{p:kap-019.07} From this a rule for cases of conflict can be derived. What holds when a cut is highly effective physically – precise, reproducible – but philosophically or normatively incoherent, for instance because an opaque decision logic with great social impact lies behind it? Consistent with the third and fifth fractures, one can state: physical effectiveness does not automatically legitimize a cut. Where accountability is lacking, the STOP condition of the seventh level applies, regardless of the degree of effectiveness on the lower levels.
{p:kap-019.08} This rule can be condensed into a kind of *epistemic handshake* between the two disciplines, though only as a sketch, not as a fully elaborated component of this research program: physics supplies the documented cut – degree of compression, measurement geometry, STOP condition. Philosophy supplies the framework of responsibility – why this cut was chosen and what consequences its application has. Philosophy does not thereby alter the documented cut itself, and physics does not ignore the framework of responsibility – each remains within its own domain of competence.
{p:kap-019.09} This tension can also be applied to language-based AI systems, following on from the glossary term “LLM hallucination.” Such a system operates strongly on levels two and three – syntax, pattern recognition – without the physical access of the first level, since there is no resistant measurement, only statistical token correlation, and without the responsibility of the seventh level, since there is no awareness of the consequences of its own cut. This offers one possible reading of why hallucination, in the sense of this book, is a category error: the cut is simulated without being undergone – without going through the process that, according to the fifth fracture, would make it admissible in the first place.
{p:kap-019.10} To avoid misunderstandings, three clarifications are worthwhile. The physics effect is not scientism: it does not claim that physics is the sole true description of the world, but that it most consistently examines the conditions of the possibility of stability. Nor is it radical constructivism: it does not claim that “everything is merely made up” – the physical resistance of the first level is real and limits every cut, as the first fracture already showed. And it is not a theory of everything, but an ur-grammar, a meta-structure, not a substantive model of the world. Nor should this book be confused with the classical “philosophy of physics” as a subdiscipline that interprets physical theories – debates about realism, interpretations of quantum mechanics, and the like. This book instead treats the method of the cut as a condition of all cognition, cutting across all disciplines, not as an interpretation of physical theories in particular.
{p:kap-019.11} Physics and philosophy are thus complementary readings of the same architecture, not disjoint domains of competence. Their dividing line does not run, as with physics and chemistry, along a transition of substance, but along the direction of view onto the same basic structure.
## The double movement of the physics effect {#kap-020-the-double-movement-of-the-physics-effect}
> [ANNOTATION chapter=kap-020-the-double-movement-of-the-physics-effect level=2 parent=kap-014-physics-its-thinking-errors prev=kap-019-physics-philosophy next=kap-021-what-physics-is words=163 edition=52]
{p:kap-020.01} The physics effect, as described in the predecessor volume, consists of two movements that belong together. The first is a withdrawal: a naive foundation is removed – the idea that physics simply represents reality. Instead it turns out: physics produces what it describes, through the act of measurement itself. The second movement is a restitution: a new foundation takes the place of the one removed. This is not merely a consolation for the loss of the old certainty, but a genuine refinement.
{p:kap-020.02} This double movement can be described in three directions: from the what to the how, from the thing to the relation, from being to acting. In each case the focus shifts from a supposedly fixed substance to a process that first brings this substance into being. Physics is thus, at its core, the science of the how – not of the what. And this how, as will become clear, holds not only for physics but for every form of cognition whatsoever.
## What physics is {#kap-021-what-physics-is}
> [ANNOTATION chapter=kap-021-what-physics-is level=2 parent=kap-014-physics-its-thinking-errors prev=kap-020-the-double-movement-of-the-physics-effect next=kap-022-what-physics-is-not words=205 edition=52]
{p:kap-021.01} To understand physics merely as a description of the world is to think too small. The real question around which physics revolves is not “what is the world made of?” but: how does a description come into being at all? How does something one can speak about precisely arise from an indistinguishable continuum?
{p:kap-021.02} From this question it follows that the central tools of physics are not descriptions of the world but descriptions of conditions. Measurement theory determines the conditions under which a measurement is possible at all. State space describes the structure of all possible states, not just those actually found. The uncertainty relation names precisely where the limits of access lie. And field theory dissolves the object in favor of interaction – it no longer asks “what is there?” but “what acts on what?”
{p:kap-021.03} From this a far-reaching consequence follows: physics is the foundation of all other disciplines – not because it masters their objects, but because it alone has made the cut itself its object. Medicine, law, and psychology also perform cuts – they distinguish sick from healthy, lawful from unlawful, healthy from disturbed – but mostly without systematic reflection on the how of this cut. Physics makes exactly this its actual subject.
## What physics is not {#kap-022-what-physics-is-not}
> [ANNOTATION chapter=kap-022-what-physics-is-not level=2 parent=kap-014-physics-its-thinking-errors prev=kap-021-what-physics-is next=kap-023-the-special-role-of-physics words=185 edition=52]
{p:kap-022.01} Just as important as the question of what physics is, is the question of what it is not. Physics is not a description of the world – it describes how access to the world becomes possible at all, not the world itself “as it is.” Nor is it the voice of nature speaking unfiltered: natural laws are proven compressions, not discoveries in the sense of mere uncovering. If the formula $F = ma$ operationalizes force – that is, makes it measurable and calculable – it does not thereby describe force in some deeper, metaphysical sense.
{p:kap-022.02} Nor is physics value-free, as is often said: every cut is a decision, and every decision carries responsibility. It is likewise not complete – no model is complete. A STOP condition, at which a model reaches its limit, is not a defeat but the deepest self-statement a model can make about itself: it shows, honestly, where admissibility ends. And finally, physics is not only a matter for physicists: the how that it has examined so consistently applies wherever reality is turned into context – which is to say, practically everywhere.
## The special role of physics {#kap-023-the-special-role-of-physics}
> [ANNOTATION chapter=kap-023-the-special-role-of-physics level=2 parent=kap-014-physics-its-thinking-errors prev=kap-022-what-physics-is-not next=kap-024-the-structure-of-physical-states words=118 edition=52]
{p:kap-023.01} Physics is not the only discipline that examines reality – but it is the only one that has made the act of examining itself systematically its own object. Medicine, law, psychology, economics, and politics continually perform cuts without knowing their own how in comparable depth. Physics knows it – not completely, not error-free, but more consistently than any other discipline.
{p:kap-023.02} Exactly here lies the transferability that this book makes use of: it carries the how of physics over onto the entire research program of which this book is a part. This is meant as an operative method, not as a mere metaphor – and this method holds equally in medicine, law, psychology, and in dealing with artificial intelligence.
# The Structure of Physical States {#kap-024-the-structure-of-physical-states}
> [ANNOTATION chapter=kap-024-the-structure-of-physical-states level=1 parent=- prev=kap-023-the-special-role-of-physics next=kap-025-from-field-to-physical-state words=70 edition=52]
{p:kap-024.01 t:fragment} Dogmatic reason, Step 1 of the pipeline
{p:kap-024.02} This chapter turns to the pure structure with which physics works before any application comes into play: the transition from field to physical state, the knowledge matrix in which such states are managed, and the STOP conditions that set the limit for every model. It thus corresponds to the first step of the pipeline that comes to practical application in the following chapters.
## From field to physical state {#kap-025-from-field-to-physical-state}
> [ANNOTATION chapter=kap-025-from-field-to-physical-state level=2 parent=kap-024-the-structure-of-physical-states prev=kap-024-the-structure-of-physical-states next=kap-026-from-state-to-the-knowledge-matrix-of-physical-facts words=336 edition=52]
{p:kap-025.01} Whoever wants to understand physics from its starting point must first drop a habit: the idea that its primary reality consists of objects, particles, things. In fact its starting point is the *field*, not the particle. A field is a continuous structure of interactions: every point in space carries a state, and every state is connected with its neighbors. In this picture, a particle is nothing other than a local condensation of the field – a node in the network of interactions that is stable and addressable but does not exist independently of this network.
{p:kap-025.02} This is exactly the finding of quantum field theory as well: particles are excitation states of fields, not independent building blocks. This shifts the starting point of the entire view. It is not the object that is primary, but the interaction.
{p:kap-025.03} This shift also changes what a measurement setup is. It is not an apparatus that merely makes an already-present object visible. It is a setting of context that determines which state can appear at all. In this sense the measurement setup is not a disturbing factor that one would ideally avoid, but a context anchor without which there would be no definite state at all.
{p:kap-025.04} Even the language used to speak about physics is such a dimension of context. Classical mechanics simply has no language for the spin of a particle – not because the spin did not exist, but because its concepts do not reach it. A state space accordingly does not describe the states actually found, but all states *possible* under given conditions. Its limits are thus not empirical, that is, not discovered through measurement, but limits of the generating context itself.
{p:kap-025.05} From this an important consequence follows for the concept of knowledge as a whole: a state is the result of a setting of context, not a property of an object. Knowledge is consequently the structured ordering of states under declared conditions. From this insight arises the concept of the *knowledge matrix*, described in more detail below.
## From state to the knowledge matrix of physical facts {#kap-026-from-state-to-the-knowledge-matrix-of-physical-facts}
> [ANNOTATION chapter=kap-026-from-state-to-the-knowledge-matrix-of-physical-facts level=2 parent=kap-024-the-structure-of-physical-states prev=kap-025-from-field-to-physical-state next=kap-027-stop-conditions-in-physics words=247 edition=52]
{p:kap-026.01} A state alone is not yet knowledge. At first it is only a measured quantity – admissible within certain conditions, testable, bound to a context. Only through being placed within a larger context does a state become a fact.
{p:kap-026.02} Four types of physical facts can be distinguished here. *Observables* are measurable quantities – strictly speaking, properties of the cut, not of reality itself: under one measurement geometry they are defined, under another they may be inadmissible. *Natural laws*, as already shown, are not discoveries but highly proven compressions: within their degree of compression they are the most precise statements available; outside of it they become inadmissible – not wrong, but out of their jurisdiction. *Boundary conditions and symmetries* are those contextual parameters under which a natural law holds at all; without them, any statement remains incomplete. And *processes* are sequences of states with a direction: without irreversibility there is no arrow of time, and without an arrow of time a mere succession of states is not yet a process, only a sequence.
{p:kap-026.03} From these four types an ur-model of all physical facts can be distilled: state – context – placement – admissibility. Every physical fact runs through these four steps, whether made explicit or not. The operative implementation of this model is called the *knowledge matrix*. It is not a mere archive of past results, but a living system whose entries are continually carried as valid, revised, or as legacy – that is, as superseded, but documented.
## STOP conditions in physics {#kap-027-stop-conditions-in-physics}
> [ANNOTATION chapter=kap-027-stop-conditions-in-physics level=2 parent=kap-024-the-structure-of-physical-states prev=kap-026-from-state-to-the-knowledge-matrix-of-physical-facts next=kap-028-practice-in-the-research-system words=342 edition=52]
{p:kap-027.01} Every structure has a limit. The decisive question is never *whether* such a limit exists, but whether it is known. Exactly here lies one of the strongest properties of physics: it has developed mechanisms with which these limits – its *STOP conditions* – can be secured, and these mechanisms are, in a certain sense, stronger than its formulas themselves.
{p:kap-027.02} The best-known STOP condition is Heisenberg’s uncertainty relation. It is usually misunderstood as though it were a mere measurement problem that could be solved with better technology. In fact it describes a structural limit: incompatible measurement geometries are the rule, not the exception. A simple example from a completely different domain makes this tangible: a doctor cannot fully capture a patient both somatically *and* psychologically with the same examination – both questions demand different, mutually incompatible measurement geometries.
{p:kap-027.03} A second example, independent of the uncertainty relation, is supplied by quantum entanglement. Its STOP condition states: classical, local causality is inadmissible here. The obvious question “how do the entangled particles communicate with one another?” is itself already an inadmissible question – it presupposes a classical causal structure that does not exist in this context at all. More accurately described, this is a shared context spanning two spacelike-separated measurement events. The appendix of this book develops this example in more detail.
{p:kap-027.04} The observer, too, belongs in this picture – not as a disturbing factor, but as a context anchor: without an observer there is no context, and without context no definite state. This is a structural statement, not a subjectivist one – it is not about “everything happening only in the mind,” but about context being a necessary condition for a state.
{p:kap-027.05} From all of this an operative consequence follows: the question of admissibility. What may one continue to work with, given a result? A result outside the conditions of admissibility is inadmissible – not wrong, simply not applicable to the context under consideration. A STOP condition is thus not an end to cognition but its condition. It closes nothing off definitively; it hands over.
# Practice in the Research System {#kap-028-practice-in-the-research-system}
> [ANNOTATION chapter=kap-028-practice-in-the-research-system level=1 parent=- prev=kap-027-stop-conditions-in-physics next=kap-029-knowledge-matrix-diagnosis words=57 edition=52]
> [ANNOTATION gap: R6-FP-04 Diagnosis passage sharpened: model decision already taken silently is made explicit. (ed. 58)]
{p:kap-028.01 t:fragment} Practical reason, Steps 2–5 of the pipeline
{p:kap-028.02} Having described the pure structure of physical states in the previous chapter, this chapter turns to its practical application: how a viable research program actually arises from a knowledge matrix through diagnosis, planning, and documented research records – together with the correction mechanisms that keep it from hardening into dogma.
## Knowledge matrix & diagnosis {#kap-029-knowledge-matrix-diagnosis}
> [ANNOTATION chapter=kap-029-knowledge-matrix-diagnosis level=2 parent=kap-028-practice-in-the-research-system prev=kap-028-practice-in-the-research-system next=kap-030-diagnosis-planning-research-record words=227 edition=52]
{p:kap-029.01} The knowledge matrix, as described in the previous chapter, is at first simply a state of affairs: ordered, bound to context, with declared admissibility – but without movement of its own. Movement arises only through *diagnosis*: the decision as to which model fits an observed state. The most important tool for this decision is the experiment. At its core it is a binary operation: does the model fit the state, or does it not?
{p:kap-029.02} Two types of diagnosis can be distinguished here. In a single diagnosis, exactly one model fits and all others do not. In a multiple diagnosis, several models fit at once – the state is then underdetermined. Importantly: this underdetermination is not an error that could be remedied through more precise measurement. Often it is instead a structural statement – for instance, that the state lies at a boundary where several degrees of compression are equally legitimate. The correct response to this is differentiation, not a decision at any cost. It is necessary to separate what diagnosis means here: problem diagnosis stands at the beginning and is a model decision, that is, a reasoned positing of whether and which model is used. Diagnosis as the smallest decidable unit stands at the end and is the measurement result. Whoever begins with the formula has already tacitly made the problem diagnosis and the choice of model.
## Diagnosis, planning & research record {#kap-030-diagnosis-planning-research-record}
> [ANNOTATION chapter=kap-030-diagnosis-planning-research-record level=2 parent=kap-028-practice-in-the-research-system prev=kap-029-knowledge-matrix-diagnosis next=kap-031-research-records-research-program words=220 edition=52]
{p:kap-030.01} Before a diagnosis can be made, several preparatory steps are needed that are often skipped in practice. The first is *anamnesis*: making explicit what is already known. This sounds trivial but is by no means a mere retrospective glance; it is an operating condition – without it there is no starting point for anything further. The second step is *differential diagnosis*: the explicit listing of competing theories as different degrees of compression of the same reality, rather than prematurely settling on a single explanation.
{p:kap-030.02} The ideal form of planning is the *thought experiment*. Albert Einstein did not develop the theory of relativity at a measuring instrument, but through pure imagination – by asking himself what the world would look like if one traveled alongside a beam of light. Only after this comes the *real experiment*, the implementation under actual conditions of reality. The experimental setup is itself already a kind of navigation of knowledge, an act of cognition in its own right, not merely a technical execution of a previously conceived idea. The conclusion is formed by the *research record*: the complete documentation of the context. It is not a mere final step but the condition under which an experiment becomes knowledge at all – without a documented context, a result remains isolated and can no longer be placed later.
## Research records & research program {#kap-031-research-records-research-program}
> [ANNOTATION chapter=kap-031-research-records-research-program level=2 parent=kap-028-practice-in-the-research-system prev=kap-030-diagnosis-planning-research-record next=kap-032-the-research-program-as-institution words=161 edition=52]
{p:kap-031.01} A single research record corresponds to a single state. Knowledge in the proper sense arises only through the relation between many such states – that is, through the matrix as a whole. A research program is consequently nothing other than this matrix in motion: a living structure in which entries hold, are revised, or are carried forward as legacy.
{p:kap-031.02} From this an important consequence follows for how one deals with received doctrine: it is not truths but admissibly declared compressions – the best currently available state. Likewise, paradigm shifts are not catastrophes but matrix revisions: an old paradigm migrates into legacy status, not into the trash. Newtonian mechanics is a good example of this: it is not wrong. Outside its original context – for instance at very high velocities – it is inadmissible; within its context it remains precise. The consequence of this picture is remarkable: the history of physics is part of the matrix, not a mere appendix to it.
## The research program as institution {#kap-032-the-research-program-as-institution}
> [ANNOTATION chapter=kap-032-the-research-program-as-institution level=2 parent=kap-028-practice-in-the-research-system prev=kap-031-research-records-research-program next=kap-033-correction-mechanisms words=278 edition=52]
> [ANNOTATION gap: R6-FP-05 Institution passage sharpened: community turns its picture into identity; price of positing named. (ed. 58)]
{p:kap-032.01} When a research program holds up over a longer period of time, it becomes an institution – the structure acquires social power. The operative core of any such institution is its *hypotheses*: falsifiable, versioned, bound to a context. Their operative extension into reality are the *predictions*, that is, testable forecasts. A model without such predictions is immune to reality – and thus inadmissible, however elegant it may otherwise appear.
{p:kap-032.02} How a hypothesis arises in the first place, before it can be falsified, has been described since Charles Sanders Peirce by a third mode of inference alongside deduction and induction: abduction, the leap from a surprising observation to an explanatory conjecture. Lorenzo Magnani extended this leap with *manipulative abduction* – hypothesis formation not only in thought but in the instrument-assisted intervention itself, in the measurement setup that first makes the hypothesis graspable. The cut, as this book describes it, is in this sense itself an abductive act; see the appendix, section “Peirce & Magnani (Abduction),” for a fuller treatment.
{p:kap-032.03} As a social system, the institution of physics has its own economy: research institutions, publication systems, peer-review procedures, funding decisions. From this an uncomfortable consequence follows: the institution of physics is not neutral. Powerfully carried paradigms can have a longer half-life than would be epistemically justified. This is also because a community easily turns the shared picture into an identity and then experiences criticism as an attack. The positing moreover has a price, borne by those who rely on it. The cohesion of such an institution rests not on consensus about absolute truth, but on shared admissibility – a shared understanding of what may count as valid under which conditions.
## Correction mechanisms {#kap-033-correction-mechanisms}
> [ANNOTATION chapter=kap-033-correction-mechanisms level=2 parent=kap-028-practice-in-the-research-system prev=kap-032-the-research-program-as-institution next=kap-034-personal-experience-counterpoint words=431 edition=52]
> [ANNOTATION gap: R5-FP-01 Control-instance asymmetry added as a flagged, unverified hypothesis about system types. (ed. 55)]
> [ANNOTATION gap: R5-FP-02 Pointer to time-limited research assignments in the repository; abort condition as mandatory field. (ed. 55)]
> [ANNOTATION gap: R6-FP-01 Control-asymmetry hypothesis wording tightened; status as unmeasured kept. (ed. 58)]
> [ANNOTATION gap: R6-FP-02 Self-examination passage condensed to three open points; distinctions again marked as positings. (ed. 58)]
> [ANNOTATION gap: R6-FP-03 Research-assignment pointer shortened; assignments located in the programme, not the volume. (ed. 58)]
> [ANNOTATION gap: R6-FP-06 Counter-case sentence rephrased as a direct refutation condition for the positing thesis. (ed. 58)]
> [ANNOTATION gap: R6-FP-07 New closing sentence in correction mechanisms on over-promising certainty. (ed. 58)]
{p:kap-033.01} A research program without correction mechanisms is nothing other than a dogma. The most fundamental correction mechanism is *reproducibility*: it is not proof but a test path – it reduces the probability of artifacts without eliminating it entirely.
{p:kap-033.02} Mismeasurements are here the normal case, not the exception. Most arise unconsciously, from undeclared degrees of compression – one measures without becoming clear about the assumptions one is thereby making. Rarer, but more serious, are conscious mismeasurements: they are simultaneously an epistemic and an ethical problem.
{p:kap-033.03} The knowledge matrix itself is also a factor of power: whoever decides what counts as legacy also decides what is considered outdated. The most important countermechanism to this is the constructive competition of theories – pluralism, in this picture, is a strength, not a weakness. And finally, an ethical consequence follows from this entire structure: an undeclared degree of compression is never a neutral act, but always a – often unnoticed – decision with consequences.
{p:kap-033.04} Physics has something other fields lack: nature as an external control instance that can refute a hypothesis whether the institution likes it or not. Where this instance is missing, as in law, falsification must be replaced institutionally. But here too a model can cut the feedback that would correct it, by keeping the cut invisible and taking the feeling of certainty for justification. The term feedback capping stands for this; it describes a structure without a perpetrator and is not to be confused with gaslighting in the narrow sense, which presupposes intent, systematics, and power advantage. A model is healthy if it knows its scope of validity and lets itself be corrected, as Newtonian mechanics does as a limiting case; it becomes sick when it takes itself for reality.
{p:kap-033.05} The conclusion of this chapter can be summarized simply: a research program with active correction mechanisms is not infallible. But it is correctable. And that is enough.
{p:kap-033.06} The same holds for this volume itself. It reads physics critically within its disciplinary boundaries, replaces no textbook and no theory, and is a bridge; the dissolving of the disciplines happens only in the research program in the repository. Its self-examination has three open points: it refers mostly to the series (circle), the stabilizing fictions of other disciplines are treated more sharply than its own core positions (asymmetric exposure), and the claim “no one from outside” can only be tested with a named counter-case. A counter-case candidate is a physical description that manages without measurement geometry, cut, and compression; it would refute the thesis of positing. The distinctions of this volume are also positings and revocable.
# Personal Experience (Counterpoint) {#kap-034-personal-experience-counterpoint}
> [ANNOTATION chapter=kap-034-personal-experience-counterpoint level=1 parent=- prev=kap-033-correction-mechanisms next=kap-035-bodily-feeling words=68 edition=52]
{p:kap-034.01} The physicist is themself a system that processes reality – with the same problem
{p:kap-034.02} The previous chapters have described physics as a method, so to speak from the outside. This chapter changes perspective and asks what this method means for the human being who applies it – for their bodily experience, their questioning, and, at the outermost limit, for their relationship to what every method necessarily leaves open.
## Bodily feeling {#kap-035-bodily-feeling}
> [ANNOTATION chapter=kap-035-bodily-feeling level=2 parent=kap-034-personal-experience-counterpoint prev=kap-034-personal-experience-counterpoint next=kap-036-questioning-thought words=232 edition=52]
{p:kap-035.01} Physics is practiced by human beings. That sounds trivial, but it has an important consequence: the examining system too – the human being – itself compresses, with its own degree of compression, usually not conscious to it, and with perceptual limits that are only incompletely known. The physicist does not stand outside the experiment. They are part of it.
{p:kap-035.02} This begins already with the body. The body often registers something before the mind has categorized it – perception is faster than categorization. Intuition is therefore not the same as knowledge, but it is a signal that should not simply be ignored. What matters here is how one deals with one’s own perceptual limits: they are limits of context, not personal failures. Whoever runs up against such a limit has not failed – they have merely reached a real boundary.
{p:kap-035.03} The most common human reaction to the fault lines described in the first chapter is fear of uncertainty. This fear becomes dangerous as soon as the need for certainty becomes more important than the admissibility of a result – when, that is, one would rather cling to an untenable certainty than acknowledge an uncomfortable but correct uncertainty. Opposed to this is a certain equanimity: the precondition of precise measurement. Equanimity here is not to be confused with indifference. It means the readiness to accept a result even when it refutes one’s own model.
## Questioning thought {#kap-036-questioning-thought}
> [ANNOTATION chapter=kap-036-questioning-thought level=2 parent=kap-034-personal-experience-counterpoint prev=kap-035-bodily-feeling next=kap-037-spiritual-being words=193 edition=52]
{p:kap-036.01} Thinking begins exactly where a category is called into question. A dogma is nothing other than the absence of this movement – a conviction that has immunized itself against falsification, that no longer admits any refutation to itself.
{p:kap-036.02} A particular trap here is elegance: a beautiful, simple equation feels true. Yet elegance is only a heuristic signal – a useful hint as to where one might search further – not a criterion of admissibility. A model does not become true by being elegant. Closely related to this is a phenomenon one might call *the narcissism of the model*: the model itself becomes more important than the reality it is actually supposed to describe.
{p:kap-036.03} The difference between belief and knowledge does not lie in trust in a model as such – science too requires trust. The difference lies in the readiness to put that trust at stake through falsification. Failure, in this picture, is not a defeat but a functioning STOP condition – a sign that the system is working as it should. Questioning thought is, in the end, an attitude: the readiness to regard every answer as provisional and every model as revisable.
## Spiritual being {#kap-037-spiritual-being}
> [ANNOTATION chapter=kap-037-spiritual-being level=2 parent=kap-034-personal-experience-counterpoint prev=kap-036-questioning-thought next=kap-038-the-art-of-physics-science words=226 edition=52]
{p:kap-037.01} Physics ends at its own limit of admissibility. Reality itself, however, does not end there. Beyond every STOP condition lies a space that physics can no longer describe, because no cut reaches it.
{p:kap-037.02} At this boundary the view shifts: fields then appear as forms of acting, and even the vacuum is not empty but the ground state of all fields. The boundary between inside and outside, between observer and observed, is itself also only a cut – admissible, useful, but not fundamental. What is often called “the mysticism of the quantum world” in popular culture is therefore not esotericism but admissible openness – the honest naming of the limit of a degree of compression.
{p:kap-037.03} Concepts such as Brahman or Nirvana can, in this light, be understood as other compressions of the same limit: not as additional knowledge, but as an expression of what every cut already presupposes and none can fully capture. The transition from physics to metaphysics is thus not a category error – as long as it is named as what it is: a step of its own that must be declared. Physics does not teach what lies beyond this boundary. It teaches how one arrives at this boundary in the first place. The appendix of this book describes in more detail how this thought connects to the so-called bridge to the God book.
# The Art of Physics & Science {#kap-038-the-art-of-physics-science}
> [ANNOTATION chapter=kap-038-the-art-of-physics-science level=1 parent=- prev=kap-037-spiritual-being next=kap-039-foundations-of-science words=64 edition=52]
{p:kap-038.01 t:fragment} Synthesis: physics as method – grounded and corrected
{p:kap-038.02} The final chapter of the main part brings the threads developed so far together. It asks what constitutes the core of science, how even a well-meaning institution can compress without self-knowledge, where the limits of every model lie – and closes with a summary of those illusions whose dissolution this book has accompanied from the start.
## Foundations of science {#kap-039-foundations-of-science}
> [ANNOTATION chapter=kap-039-foundations-of-science level=2 parent=kap-038-the-art-of-physics-science prev=kap-038-the-art-of-physics-science next=kap-040-compression-without-self-knowledge words=234 edition=52]
{p:kap-039.01} Science, at its core, is not a method but an attitude. How deep this attitude reaches becomes clear from a few basic concepts that one normally takes for granted. Space, for instance, is not simply given; it emerges as a structure of delays in the flow of information between interactions. The speed of light $c$ is thus not, in the first instance, “the speed of light in space,” but the causality limit of the underlying network of interactions – the boundary at which information can spread at all, at maximum. Nor is time the more fundamental quantity: time measures space, not the other way around, and the arrow of time is a consequence of the irreversibility of physical processes, not a standalone, fundamental dimension.
{p:kap-039.02} The human wish for fixed constants is understandable, but should not be overinterpreted: natural constants are the most stable compressions found so far – yet they too remain cuts. A more complex model is not automatically more precise. Often it is only more fragile, more susceptible to small disturbances. This is exactly why physics needs something like a *bootloader*: a minimal starting structure. What matters is not how many additional assumptions one could afford, but what one actually needs.
{p:kap-039.03} Not least, research and teaching are themselves a kind of school of character. The discipline all but enforces certain virtues: honesty, patience, humility. Whoever measures seriously cannot get around these virtues.
## Compression without self-knowledge? {#kap-040-compression-without-self-knowledge}
> [ANNOTATION chapter=kap-040-compression-without-self-knowledge level=2 parent=kap-038-the-art-of-physics-science prev=kap-039-foundations-of-science next=kap-041-beyond-all-notions-wishes words=179 edition=52]
{p:kap-040.01} Every system that compresses carries a risk within it: that it compresses without knowing its own degree of compression. The symptoms of this are confabulation – that is, the invention of plausible-sounding but unsubstantiated connections – inadmissible applications of models outside their proper scope of validity, and unspoken STOP conditions that no one knows any longer.
{p:kap-040.02} Science as an institution can also fall into this trap – not through malice, but through an almost inevitable chain: success is followed by stabilization, stabilization is followed by reduced readiness to revise, from this the gap between model and reality grows, until at some point anomalies appear that can no longer be explained away. A research program with functioning correction mechanisms is the answer to precisely this tendency – a structure that reduces the risk without offering a guarantee against it.
{p:kap-040.03} Research as a whole can be described as a kind of squaring of the circle: the attempt to describe reality with finite means. This problem cannot be solved – but it can be lived with, if one deals with it honestly.
## Beyond all notions & wishes {#kap-041-beyond-all-notions-wishes}
> [ANNOTATION chapter=kap-041-beyond-all-notions-wishes level=2 parent=kap-038-the-art-of-physics-science prev=kap-040-compression-without-self-knowledge next=kap-042-welcome-to-the-unique-reality words=197 edition=52]
{p:kap-041.01} Models run up against limits – not because they are poorly made, but because reality lies beyond any still-conceivable degree of compression. The most extreme form of this limit is singularities: points at which the equations of physics diverge, that is, no longer yield meaningful values. The most honest statement about this is not “here reality collapses,” but: here the admissibility of the model ends, not reality itself.
{p:kap-041.02} At such limits, a pattern reappears that has already played a role earlier in this book: the wish to close a gap where a model ends through meaning, rather than through a new, clean cut. The remedy for this does not consist in renouncing meaning – the search for meaning is a deeply human impulse – but in admissibility: meaning should be marked as meaning, not passed off as truth.
{p:kap-041.03} Sometimes such a shift of boundary affects not just a single model but the entire knowledge matrix at once. One can call this a *matrix revolution*: the Copernican turn or the development of quantum mechanics are examples of this – tipping processes at the highest level that reorder the entire picture, rather than merely replacing a single building block.
## Welcome to the unique reality {#kap-042-welcome-to-the-unique-reality}
> [ANNOTATION chapter=kap-042-welcome-to-the-unique-reality level=2 parent=kap-038-the-art-of-physics-science prev=kap-041-beyond-all-notions-wishes next=kap-043-appendix words=178 edition=52]
> [ANNOTATION gap: R6-FP-08 New closing sentence in the final chapter on treating the model as complete. (ed. 58)]
{p:kap-042.01} At the end of this chapter it is worth looking back over seven illusions that all trace back to the same structure: a forgotten cut. Space is not given but emerges. Time is not fundamental but follows from irreversibility. Particles are not things but topologically stable condensations of field. Measured values are not facts about the world but states under declared conditions. Causality is not a natural law in the narrow sense but emerges from stable sequences of state – and breaks down at the quantum boundary. Data are not simply given but are only produced through cut and compression. And even the ego is not a substance but a model that the brain produces of itself.
{p:kap-042.02} Dissolving these seven illusions is not a nihilistic message. It is an invitation. What falls away is the naive certainty that there is a context-free, immediate truth. What remains is a method: to set categories consciously, to test them, to correct them, and, when necessary, to let them go again. A reality without these illusions is not empty. It is open.
# Appendix {#kap-043-appendix}
> [ANNOTATION chapter=kap-043-appendix level=1 parent=- prev=kap-042-welcome-to-the-unique-reality next=kap-044-axioms-of-this-book words=76 edition=52]
{p:kap-043.01} The main part of this book has unfolded its arguments as connected running prose. The following appendix is laid out differently: it serves as a reference work and is therefore deliberately kept in a concise keyword and list format – glossary, deeper treatment of individual examples, cross-references to the book series, and the placement of this book within the philosophical tradition. Whoever wants to look things up rather than read is in the right place here.
## Axioms of this book {#kap-044-axioms-of-this-book}
> [ANNOTATION chapter=kap-044-axioms-of-this-book level=2 parent=kap-043-appendix prev=kap-043-appendix next=kap-045-physics-philosophy-the-atomic-context words=474 edition=52]
{p:kap-044.01} The preceding chapters have each justified their arguments at length – with examples, counter-tests, and transitions. At this point it is not a matter of repeating these justifications, but of making their skeleton visible: the smallest number of basic assumptions from which the entire line of argument of this book can be derived. *Axiom* is not meant here in the strict mathematical sense – as an unprovable starting statement of a formal system – but in the sense of a *positing that is justified in the main part but here presupposed as given*, in order to think further from it. Whoever wants to retrace the justification once more will find it in the respective chapter indicated. Whoever wants to see only the structure will find it in the following list.
{p:kap-044.02} **The axioms:**
{p:kap-044.03 t:list} 1. **Intervention axiom** (Fracture 1): cognition does not arise through the representation of an already finished reality, but through intervention in it – measurement produces what it measures.
{p:kap-044.04 t:list} 2. **Compression axiom** (Fracture 1): every act of cognition is compression, and every compression is loss – structural, not remediable through care.
{p:kap-044.05 t:list} 3. **Cut axiom** (Fracture 2): structure arises only through a cut; the cut is a constructive act, not the discovery of an already existing boundary.
{p:kap-044.06 t:list} 4. **Effectiveness axiom** (Fracture 3): there is no standpoint outside all cuts from which a cut could be legitimized as external; in place of truth as an external standard comes effectiveness – does the context the cut produces hold up?
{p:kap-044.07 t:list} 5. **Creation axiom** (Fracture 4): categories are decisions, not discoveries.
{p:kap-044.08 t:list} 6. **Effect axiom** (Fracture 5): every cut has an effect that itself again becomes part of the reality being further examined – cognition is feedback-coupled, not linear.
{p:kap-044.09 t:list} 7. **Limit axiom** (Structure of physical states): every structure has a limit; the only open question is whether this limit – the STOP condition – is known and declared.
{p:kap-044.10} **Derived results (selection, without renewed justification):**
{p:kap-044.11 t:list} - from 1 + 2: the *atomic context* as an ur-model – state, context, placement, admissibility
{p:kap-044.12 t:list} - from 3 + 5: the *knowledge matrix* as a living, revisable system rather than an archive
{p:kap-044.13 t:list} - from 4: *diagnosis* as a decision between competing models, not as finding the one correct category
{p:kap-044.14 t:list} - from 6: the *basic loop of cognition* (reality – quantization – model – diagnosis – decision – effect – changed reality) as a feedback-coupled, non-linear process
{p:kap-044.15 t:list} - from 7: *STOP* as a condition of cognition, not its end – a handover rather than a conclusion
{p:kap-044.16 t:list} - from 1 through 7 together: a *research program* with active correction mechanisms as the only institutional form that does justice to these axioms – not infallible, but correctable
{p:kap-044.17 t:list} - from 1 through 7, across disciplines: the *transferability* of the entire model to every discipline that works with cuts – physics is the most consistent, not the only application
## Physics, philosophy & the atomic context {#kap-045-physics-philosophy-the-atomic-context}
> [ANNOTATION chapter=kap-045-physics-philosophy-the-atomic-context level=2 parent=kap-043-appendix prev=kap-044-axioms-of-this-book next=kap-046-category-errors-in-physics words=543 edition=52]
{p:kap-045.01} An objection suggests itself: if the atomic context and the STOP conditions are so fundamental, why did philosophy – the discipline that traditionally asks about the conditions of the possibility of cognition – not develop this model itself? The answer lies in a single structural difference: there is *experimental physics*, but no *experimental philosophy* in the same sense. Physics can let a claim fail against a resistant reality – reproducibly, under controlled conditions, with an unambiguous result. Philosophy can examine arguments, clarify concepts, expose contradictions – but it has no procedure that can let a claim fail against a measurement in the same sense. What it lacks is not care, but the tool.
{p:kap-045.02} From this a division of roles follows that already appeared in a different form in the chapter “Physics & Philosophy,” but can be stated more sharply here:
{p:kap-045.03 t:list} - **Experimental physics as guardian of the atomic context:** only someone who can actually test a STOP condition against reality – not only against the internal consistency of an argument – can reliably determine where a cut holds and where it does not. This testability is not a side feature; it is the condition under which admissibility can be established at all.
{p:kap-045.04 t:list} - **Theoretical physics as an intermediate position:** like philosophy, it works with thought experiments and formal models, without direct contact with reality at every single step – Einstein’s traveling alongside the beam of light is the example for this from the chapter “Practice in the Research System.” The decisive difference from philosophy, however, remains the self-obligation: a theoretical-physical model remains provisional until it has been tested – even if only decades later – against a real experiment. This obligation to later testability is structurally absent from a purely philosophical argument.
{p:kap-045.05 t:list} - **Consequence:** philosophy can describe the atomic context once it has been presented to it – it can analyze its structure, think through its consequences, sharpen its limits conceptually. But it cannot itself *discover* it, because it has no procedure by which a cut can be shown to hold or not hold against reality.
{p:kap-045.06} A second, related misunderstanding concerns not the relationship between physics and philosophy, but physics itself: why can physics not be defined the way most people – including many physicists in the everyday practice of their work – tacitly do?
{p:kap-045.07 t:list} - **Widespread misunderstanding:** physics = a collection of natural laws that describe the world “as it really is”; progress = more and more precise laws
{p:kap-045.08 t:list} - **Why this picture arises:** education and textbooks show almost exclusively finished formulas and their application, hardly the process by which a cut becomes a formula and under what conditions it is admissible – the result becomes visible, the method behind it remains invisible
{p:kap-045.09 t:list} - **Why the misunderstanding has consequences:** it is identical to the basic thinking error described in the chapter “Physics & Its Thinking Errors” – the ontologization of models, the confusion of model and reality; whoever defines physics this way already carries this thinking error within the definition itself
{p:kap-045.10 t:list} - **Correction:** physics is not the collection of its results, but the method by which these results are obtained, tested, and revised as needed – cf. the Preface, “What is physics not?” and “What physics is not” in the main part
## Category errors in physics {#kap-046-category-errors-in-physics}
> [ANNOTATION chapter=kap-046-category-errors-in-physics level=2 parent=kap-043-appendix prev=kap-045-physics-philosophy-the-atomic-context next=kap-047-uncertainty-as-a-boundary-of-context words=95 edition=52]
{p:kap-046.01} *Selected examples, laid out only as keywords in the source material – left as a list pending further elaboration (no running prose, per the format specification):*
{p:kap-046.02 t:list} - particle as object rather than state
{p:kap-046.03 t:list} - wave–particle as a false opposition
{p:kap-046.04 t:list} - collapse as an event rather than a process
{p:kap-046.05 t:list} - measurement as neutral observation
{p:kap-046.06 t:list} - probability as a property of reality rather than of the model
{p:kap-046.07 t:list} - space as a container rather than a relational structure
{p:kap-046.08 t:list} - time as a flow rather than a measurement geometry
{p:kap-046.09 t:list} - natural law as a discovery rather than a compression
## Uncertainty as a boundary of context {#kap-047-uncertainty-as-a-boundary-of-context}
> [ANNOTATION chapter=kap-047-uncertainty-as-a-boundary-of-context level=2 parent=kap-043-appendix prev=kap-046-category-errors-in-physics next=kap-048-wave-function-collapse words=136 edition=52]
{p:kap-047.01 t:list} - not a property of the world – a property of the measurement geometry
{p:kap-047.02 t:list} - Heisenberg uncertainty: a STOP condition, not a measurement problem
{p:kap-047.03 t:list} - not ignorance – a structural limit of the context
{p:kap-047.04 t:list} - position and momentum: incompatible measurement geometries
{p:kap-047.05 t:list} - not an error of the instrument – an error of the question
{p:kap-047.06 t:list} - beyond the uncertainty: no state, no statement, no model
{p:kap-047.07} **Two kinds of compression:**
{p:kap-047.08 t:list} - **Type 1** (reality $\rightarrow$ model): a cut through a continuum, inadmissible but necessary, loss structural and not remediable – examples: uncertainty, quantization, category formation
{p:kap-047.09 t:list} - **Type 2** (model $\rightarrow$ model): technical, optimizable, in principle remediable – examples: JPG, MP3, data compression, numerical rounding
{p:kap-047.10 t:list} - **Category error of physics:** Type-1 losses are treated as Type-2 losses – as though uncertainty were a technical problem solvable with better instruments
## Wave function & collapse {#kap-048-wave-function-collapse}
> [ANNOTATION chapter=kap-048-wave-function-collapse level=2 parent=kap-043-appendix prev=kap-047-uncertainty-as-a-boundary-of-context next=kap-049-entropy-time-space words=344 edition=52]
{p:kap-048.01} **Not an event in the world – a transition within the model:**
{p:kap-048.02 t:list} - wave function: a description of state, not reality
{p:kap-048.03 t:list} - superposition: a statement of the model
{p:kap-048.04 t:list} - collapse: a bifurcation point, not an instantaneous event
{p:kap-048.05 t:list} - **Collapse takes time** – indication: attosecond experiments on electron dynamics (2023 Nobel Prize in Physics for attosecond physics)
{p:kap-048.06 t:list} - **Self-check (admissibility of this statement):** the 2023 Nobel Prize documents time-resolved observation of electron dynamics – not directly “collapse as bifurcation” in the sense claimed here; the transfer is an interpretation, not an established consensus
{p:kap-048.07 t:list} - hence deliberately declared here as an “indication,” not as “evidence” – the degree of compression of this statement must remain recognizable, otherwise a category error of its own would arise (ontologizing an analogy as proof)
{p:kap-048.08 t:list} - water-droplet analogy: charging is linear, breaking off is nonlinear
{p:kap-048.09 t:list} - the energy gap as a threshold value
{p:kap-048.10 t:list} - measurement: a massive physical intervention, not a neutral observation
{p:kap-048.11} **A second example, independent of Heisenberg – quantum entanglement:**
{p:kap-048.12 t:list} - **Phenomenon:** a measurement on one particle correlates instantaneously with a measurement on the (spatially distant) partner particle
{p:kap-048.13 t:list} - **What it is not:** not signal transmission, not communication, not a violation of relativity (violation of Bell’s inequalities experimentally confirmed, but no transport of information)
{p:kap-048.14 t:list} - **Category error (parallel to Heisenberg):** “how do the particles communicate?” – an inadmissible question that presupposes local causality as a framework where none applies
{p:kap-048.15 t:list} - **Correct placement:** an entangled state = one context spanning two spacelike-separated measurement events, not a two-object, two-context model
{p:kap-048.16 t:list} - **STOP condition:** classical local causality is inadmissible here – not refuted, but outside its scope of validity
{p:kap-048.17 t:list} - **What it teaches (parallel to Heisenberg, but independent of it):** correlation without causation; a limit of the concept of context itself (context can be larger than “one place”); the observer/measurement geometry remains the context anchor, even when two measurement points are involved
{p:kap-048.18 t:list} - **Function within the book:** relieves the sole reliance on the Heisenberg line of evidence (Fracture 5, Atomic Context, STOP Conditions, Placement & Tradition) through a second, structurally different example
## Entropy, time & space {#kap-049-entropy-time-space}
> [ANNOTATION chapter=kap-049-entropy-time-space level=2 parent=kap-043-appendix prev=kap-048-wave-function-collapse next=kap-050-category-errors-of-self-learning-systems words=182 edition=52]
{p:kap-049.01 t:list} - entropy: a measure of information loss, not of disorder
{p:kap-049.02 t:list} - arrow of time: a thermodynamic asymmetry, not a fundamental dimension
{p:kap-049.03 t:list} - second law: a STOP condition of cognition
{p:kap-049.04 t:list} - time: a tool of the cut, not a property of reality – no time without a measuring device, no measuring device without context
{p:kap-049.05 t:list} - Planck time: the lowest limit
{p:kap-049.06 t:list} - space: not a container – a network of interactions; distance = delay in the flow of information; $c$ = the causality limit
{p:kap-049.07 t:list} - 3D: the minimal geometry of intersecting planes of polarization
{p:kap-049.08 t:list} - empty space: a category error – the vacuum is not empty
{p:kap-049.09} **Quantum entanglement beyond space & time (spelled out, see also the previous section):**
{p:kap-049.10 t:list} - no shared space, no shared classical context – one context spanning two measurement events
{p:kap-049.11 t:list} - why classical physics has no access: it presupposes local, spatiotemporally mediated causality
{p:kap-049.12 t:list} - entanglement: a phenomenon of incompatible measurement geometries, not action at a distance
{p:kap-049.13 t:list} - inadmissible question: “how do the particles communicate?”
{p:kap-049.14 t:list} - lesson for the atomic context: boundaries of context need not coincide with boundaries of space
## Category errors of self-learning systems {#kap-050-category-errors-of-self-learning-systems}
> [ANNOTATION chapter=kap-050-category-errors-of-self-learning-systems level=2 parent=kap-043-appendix prev=kap-049-entropy-time-space next=kap-051-tools-exercises words=183 edition=52]
{p:kap-050.01} **Basic category error:** Type-1 compression (reality $\rightarrow$ model) is treated as Type-2 compression – the cut is not recognized as a cut but as a property of reality itself; the system does not know its own degree of compression.
{p:kap-050.02} **Learning as uncontrolled Type-1 compression:**
{p:kap-050.03 t:list} - training quantizes reality – inadmissible, but unavoidable
{p:kap-050.04 t:list} - cuts arise implicitly: data, weighting, architecture
{p:kap-050.05 t:list} - no STOP when the context no longer holds
{p:kap-050.06} **Confabulation as category blindness:**
{p:kap-050.07 t:list} - not an error – a lack of admissibility
{p:kap-050.08 t:list} - the system applies categories outside their scope of validity, because the boundary is unknown
{p:kap-050.09 t:list} - a parallel to uncertainty: the system localizes where it should correlate, correlates where it should localize
{p:kap-050.10} **What physics teaches self-learning systems:**
{p:kap-050.11 t:list} - make the measurement geometry explicit
{p:kap-050.12 t:list} - document the degree of compression
{p:kap-050.13 t:list} - build in STOP conditions
{p:kap-050.14 t:list} - treat the observer as a context anchor
{p:kap-050.15 t:list} - check admissibility before output
{p:kap-050.16} **Open question:** can a self-learning system know its own degree of compression without being externally forced to – or does it always need an external admissibility architecture? Not a technical question – an epistemic one.
## Tools & exercises {#kap-051-tools-exercises}
> [ANNOTATION chapter=kap-051-tools-exercises level=2 parent=kap-043-appendix prev=kap-050-category-errors-of-self-learning-systems next=kap-052-glossary-terms-orientation words=389 edition=52]
{p:kap-051.01} **Editorial decision on the four empty appendix headings from the source material (“fill or delete”):**
{p:kap-051.02} **1. Worked-out knowledge matrices (filled) – comparison of the two leading examples:**
{p:kap-051.03 t:list} - *Heisenberg (position/momentum):*
{p:kap-051.04 t:list} - Observable: position $x$ – precisely measurable in this geometry
{p:kap-051.05 t:list} - Natural law: $\Delta x \cdot \Delta p \geq \hbar/2$
{p:kap-051.06 t:list} - Boundary condition: the measurement geometry “position measurement” chosen
{p:kap-051.07 t:list} - Process: the act of measurement itself changes the subsequent state
{p:kap-051.08 t:list} - STOP: momentum is inadmissible in this context, not unknown
{p:kap-051.09 t:list} - *Entanglement (particles A/B):*
{p:kap-051.10 t:list} - Observable: spin/polarization of A or B individually – not separately defined before measurement
{p:kap-051.11 t:list} - Natural law: Bell’s inequality, experimentally violated
{p:kap-051.12 t:list} - Boundary condition: shared preparation context of both particles (not: shared location)
{p:kap-051.13 t:list} - Process: measurement on A fixes the measured value on B – without signal transmission
{p:kap-051.14 t:list} - STOP: classical local causality inadmissible, replaced by a one-context model
{p:kap-051.15} **2. Examples of thinking errors in physics (filled, short form as a reference list to more detailed passages in the book):**
{p:kap-051.16 t:list} - ontologization of the particle concept $\rightarrow$ chapter “Physics & Its Thinking Errors”
{p:kap-051.17 t:list} - uncertainty as a lack of instruments rather than a limit of measurement geometry $\rightarrow$ appendix “Uncertainty as a Boundary of Context”
{p:kap-051.18 t:list} - collapse as an instantaneous rather than time-taking event $\rightarrow$ appendix “Wave Function & Collapse”
{p:kap-051.19 t:list} - entanglement as “spooky action at a distance” rather than a one-context model $\rightarrow$ appendix “Wave Function & Collapse”
{p:kap-051.20 t:list} - space as a container rather than a relational structure $\rightarrow$ appendix “Entropy, Time & Space”
{p:kap-051.21 t:list} - natural law as discovery rather than compression $\rightarrow$ chapter “From State to the Knowledge Matrix”
{p:kap-051.22} **3. Concrete STOP conditions (filled):**
{p:kap-051.23 t:list} - position/momentum: $\Delta x \cdot \Delta p \geq \hbar/2$ – transition from a position context to a momentum context
{p:kap-051.24 t:list} - entanglement: transition from local to one-context causality
{p:kap-051.25 t:list} - Newtonian mechanics: transition at relativistic velocities (near $c$)
{p:kap-051.26 t:list} - classical physics in general: transition at the quantum boundary (Planck scale)
{p:kap-051.27 t:list} - physics as a whole: transition to chemistry, where discrete, addressable objects & causality arise (see chapter “The Dividing Line Between Physics and Chemistry”)
{p:kap-051.28} **4. Model solutions to the exercises – deleted:** no corresponding exercises exist in the source material, so no model solutions are possible; the heading has been removed outright rather than left as an empty placeholder (a decision analogous to the approach taken for the other three points).
## Glossary: terms & orientation {#kap-052-glossary-terms-orientation}
> [ANNOTATION chapter=kap-052-glossary-terms-orientation level=2 parent=kap-043-appendix prev=kap-051-tools-exercises next=kap-053-keyword-overview-of-the-book-series words=586 edition=52]
{p:kap-052.01} **Filled (previously: six keywords without definition, expanded over several revisions to twelve):**
{p:kap-052.02 t:list} - **Inadmissibility:** the status of a model/statement outside its declared degree of compression or its conditions of admissibility – not “wrong,” but “not applicable here”
{p:kap-052.03 t:list} - **Context:** the set of conditions under which a cut/measurement/statement holds – declared, not neutral, the precondition for any admissibility
{p:kap-052.04 t:list} - **Quantization:** the constructive act of discretizing a continuum – not the discovery of a pre-existing structure
{p:kap-052.05 t:list} - **Compression, Type 1:** a cut from reality $\rightarrow$ model – structurally lossy, not remediable (example: uncertainty)
{p:kap-052.06 t:list} - **Compression, Type 2:** a transformation model $\rightarrow$ model – technically conditioned, reducible or remediable through better technology, no structural loss (example: JPG, MP3, data compression, numerical rounding)
{p:kap-052.07 t:list} - **Cut:** the constructive act that produces an addressable unit from a continuum – the basic operation of every category formation
{p:kap-052.08 t:list} - **Abduction / Manipulative abduction:** the inferential mode (Peirce) from a surprising finding to an explanatory hypothesis, extended by the instrument-assisted intervention (Magnani) – the mode in which the cut of this book arises, before it is subjected to a STOP condition (see appendix, “Peirce & Magnani (Abduction)”)
{p:kap-052.09 t:list} - **Distinguishing cut from quantization (self-check, terms used somewhat overlappingly in the book):** cut = the umbrella term for the constructive act as such; quantization = the specific execution of the cut as the discretization of a continuum into countable units – every quantization is a cut, but not every cut is a quantization (e.g. drawing a boundary between two continua without units of count)
{p:kap-052.10 t:list} - **Reality/world:** reality = the continuum prior to any cut, not directly accessible; world = what appears as a model/category after cut and compression
{p:kap-052.11 t:list} - **STOP condition:** a declared point at which a model/degree of compression loses its admissibility – not a defeat, but the boundary at which one must return to the underlying level or to legacy
{p:kap-052.12 t:list} - **Knowledge matrix:** the structured record of what holds for a subject, has been revised, or has migrated to legacy – not an archive, an operating condition of the research program
{p:kap-052.13 t:list} - **Legacy:** the status of a matrix entry that has become inadmissible outside its original context but continues to hold within its restricted scope of validity – not deletion, but placement
{p:kap-052.14 t:list} - **Pipeline/research-program cycle:** the recurring sequence from Legacy through Research-Program, MMS, Matrix, Hypotheses, Predictions to Learn/Invest/Life – the operative form in which the research program works (see “References to the pipeline” in “References & Interconnection”)
{p:kap-052.15 t:list} - **Effectiveness vs. efficiency:** effectiveness = the criterion of physics following Fracture 3 – does the context a cut produces hold up? No external standard of truth, but viability within the respective context. Efficiency = not a physical guiding value in this research program, but a cross-disciplinary symptom to be critically examined (law, economics, administration), wherever the physics effect operates unreflectively – confusing the two is a category error in its own right (see appendix “Physics & Philosophy”)
{p:kap-052.16 t:list} - **Sincerity/honesty (a distinction):** in The Physics Effect (predecessor volume), attributed primarily to *physics* (“school of sincerity”), not to philosophy; in the German vocabulary of the series, explicitly assigned as a leitmotif to the volumes on economics and psychology – no discipline of this research program is consistently designated as the “discipline of maximal honesty”
{p:kap-052.17 t:list} - **The physics effect (precise placement):** rests on the inseparable connection of level 1 (physical reality) and level 2 (conceptually normative level) in the seven-level model – literally documented in the levels-of-thought book, so far only implicitly derivable in this physics book via Fractures 1–2
## Keyword overview of the book series {#kap-053-keyword-overview-of-the-book-series}
> [ANNOTATION chapter=kap-053-keyword-overview-of-the-book-series level=2 parent=kap-043-appendix prev=kap-052-glossary-terms-orientation next=kap-054-bridge-to-the-god-book words=152 edition=52]
{p:kap-053.01} **Physics book (this volume):**
{p:kap-053.02 t:list} - Atomic Context, Quantization, Cut, Compression (Type 1/Type 2), Measurement Geometry, Uncertainty (Heisenberg), Field, Observer as Context Anchor, Knowledge Matrix, Diagnosis, STOP Conditions, Category Error, Admissibility, Wave Function Collapse, Entanglement, LLM Hallucination, Research Program Cycle
{p:kap-053.03} **Chemistry book:**
{p:kap-053.04 t:list} - Emergent Objectification, Stabilization/Naming/Storage, Raw-Data Myth, Sorites Test, Landauer Principle, Shannon Entropy, DIKW Pyramid, Coherence vs. Correspondence, Institutionalized Illusion, Functional Fiction, Performative Utterance, Norm as Stabilized Fiction, Recursive Text Ontology
{p:kap-053.05} **Ontology book:**
{p:kap-053.06 t:list} - Applied Ontology, Actuality, I-P-O (Input-Process-Output), Cut/Act Log, Viability Criteria (W1–W9), Separation-Layer Hierarchy, Constructive Ignorance, Traceability, Bootloader, Matrix Management System (MMS), Meta-Problem, Meta-Drift, Self-Referential Collapse, Healing through Addition
{p:kap-053.07} **God book:**
{p:kap-053.08 t:list} - Ordering Principle, Substitution Test, Orthodoxy/Orthopraxy, Four-Level Model (Thinking/Feeling/Saying/Doing), Chain of Abduction (Family $\rightarrow$ God $\rightarrow$ Information), Five-Level Test Grid (Genesis/Abduction/Validity/Normativity/Meaning-Making), Life Lie, Sincerity, Debate-Prevention Mechanism, Immunization Mechanism, Admissibility Matrix, Separation-Layer Hierarchy, Audit Principle, Seven Levels of Unity, Is-Ought Gap, Level-Error Objection, Embodiment, Non-Western Traditions (Nāgārjuna, Kyoto School), Theodicy
## Bridge to the God book {#kap-054-bridge-to-the-god-book}
> [ANNOTATION chapter=kap-054-bridge-to-the-god-book level=2 parent=kap-043-appendix prev=kap-053-keyword-overview-of-the-book-series next=kap-055-placement-tradition words=165 edition=52]
{p:kap-054.01 t:list} - **Starting point:** three volumes arrive at the same epistemic boundary, from different directions
{p:kap-054.02 t:list} - **Equation:** level 0 (Ontology book, epistemic boundary) = the question of origin (God book) = the field prior to object formation (this book)
{p:kap-054.03 t:list} - **Three directions of questioning at the same boundary:**
{p:kap-054.04 t:list} - God book: motivational – why do we seek origin/unity?
{p:kap-054.05 t:list} - Ontology book: methodological – how do we distinguish reality from an imposed cut?
{p:kap-054.06 t:list} - Physics book (this book): operational – how do we set cuts consciously?
{p:kap-054.07 t:list} - **Status:** no hierarchy – three perspectives on the same structural feature, none privileged, all necessary
{p:kap-054.08 t:list} - **Core statement:** “The God book asks why human beings seek origin and unity. The Ontology book asks how reality can be distinguished from an imposed cut. This book asks how one sets cuts consciously. All three reach the same boundary – level 0, the question of origin, the field prior to object formation – but from different directions. None is privileged; all are necessary.”
## Placement & tradition {#kap-055-placement-tradition}
> [ANNOTATION chapter=kap-055-placement-tradition level=2 parent=kap-043-appendix prev=kap-054-bridge-to-the-god-book next=kap-056-kant words=0 edition=52]
### Kant {#kap-056-kant}
> [ANNOTATION chapter=kap-056-kant level=3 parent=kap-055-placement-tradition prev=kap-055-placement-tradition next=kap-057-heisenberg words=42 edition=52]
{p:kap-056.01 t:list} - **Accomplishes:** posed the question of the conditions of the possibility of cognition
{p:kap-056.02 t:list} - **Does not accomplish:** treats the conditions as static, a priori
{p:kap-056.03 t:list} - **Further development:** conditions are context-dependent, historically revisable; operationalized as a cycle, not a fixed system of categories
### Heisenberg {#kap-057-heisenberg}
> [ANNOTATION chapter=kap-057-heisenberg level=3 parent=kap-055-placement-tradition prev=kap-056-kant next=kap-058-bohr words=90 edition=52]
{p:kap-057.01 t:list} - **Accomplishes:** showed a fundamental limit of measurement – position/momentum cannot both be determined with arbitrary precision at once; empirically and mathematically precise
{p:kap-057.02 t:list} - **Does not accomplish:** did not draw the epistemic consequence – in physics, uncertainty is treated as a property of the quantum world (electrons “really” uncertain) = a category error; no methodological consequence, no bridge to other disciplines
{p:kap-057.03 t:list} - **Further development:** uncertainty = the STOP condition of an incompatible measurement geometry
{p:kap-057.04 t:list} - **In one sentence:** discovered a STOP condition – but did not recognize it as such
### Bohr {#kap-058-bohr}
> [ANNOTATION chapter=kap-058-bohr level=3 parent=kap-055-placement-tradition prev=kap-057-heisenberg next=kap-059-kuhn words=84 edition=52]
{p:kap-058.01 t:list} - **Accomplishes:** the complementarity principle – wave/particle complementary, not contradictory; which applies depends on the experiment, not on the nature of the object
{p:kap-058.02 t:list} - **Does not accomplish:** does not explain compression – why can two descriptions not hold simultaneously? remains interpretation, not operationalization; ontologizes complementarity itself (the same category error as Heisenberg)
{p:kap-058.03 t:list} - **Further development:** two different degrees of compression cannot be carried out simultaneously
{p:kap-058.04 t:list} - **In one sentence:** discovered complementarity – but did not recognize it as a universal principle of incompatible compressions
### Kuhn {#kap-059-kuhn}
> [ANNOTATION chapter=kap-059-kuhn level=3 parent=kap-055-placement-tradition prev=kap-058-bohr next=kap-060-wittgenstein words=84 edition=52]
{p:kap-059.01 t:list} - **Accomplishes:** science advances in leaps, not linearly – paradigm shift as a change of system
{p:kap-059.02 t:list} - **Does not accomplish:** does not explain the mechanism – what makes a paradigm inadmissible? explains change sociologically rather than epistemically, no method of transition
{p:kap-059.03 t:list} - **Further development:** paradigm = quantization, inadmissible once STOP conditions are no longer respected
{p:kap-059.04 t:list} - **Greatest danger with Kuhn:** relativization without admissibility (postmodern misuse: all paradigms equally legitimate)
{p:kap-059.05 t:list} - **This book’s counter-position:** admissibility is a condition – not all compressions are equally legitimate
### Wittgenstein {#kap-060-wittgenstein}
> [ANNOTATION chapter=kap-060-wittgenstein level=3 parent=kap-055-placement-tradition prev=kap-059-kuhn next=kap-061-popper words=100 edition=52]
{p:kap-060.01 t:list} - **Accomplishes:** the limits of language = the limits of the world – the most radical cut in the history of philosophy, ending in the injunction to silence of the Tractatus
{p:kap-060.02 t:list} - **Does not accomplish:** does not explain the mechanism of the limit; falls silent instead of operationalizing; the later shift to language games lacks a method of comparison or correction
{p:kap-060.03 t:list} - **Further development:** every language = quantization; STOP is not a defeat but admissibility – the limit is documented, not passed over in silence
{p:kap-060.04 t:list} - **In one sentence:** formulated the STOP condition philosophically – but silence instead of method
### Popper {#kap-061-popper}
> [ANNOTATION chapter=kap-061-popper level=3 parent=kap-055-placement-tradition prev=kap-060-wittgenstein next=kap-062-lakatos words=74 edition=52]
{p:kap-061.01 t:list} - **Accomplishes:** solved the problem of induction – progress through falsification, not confirmation; the closest precursor to the pipeline
{p:kap-061.02 t:list} - **Does not accomplish:** operationalizes the hypothesis (Step 4), but not the preceding context (admissibility before falsifiability); no matrix, no STOP condition for the context itself
{p:kap-061.03 t:list} - **Further development:** Steps 0–3 of the pipeline must come before Step 4
{p:kap-061.04 t:list} - **In one sentence:** developed Step 4 of the pipeline – without knowing the preceding steps
### Lakatos {#kap-062-lakatos}
> [ANNOTATION chapter=kap-062-lakatos level=3 parent=kap-055-placement-tradition prev=kap-061-popper next=kap-063-peirce-magnani-abduction words=97 edition=52]
{p:kap-062.01 t:list} - **Accomplishes:** science as a sequence of research programs with a hard core and a protective belt – more differentiated than Kuhn’s abrupt paradigm shift
{p:kap-062.02 t:list} - **Does not accomplish:** the hard core remains dogmatically set, no STOP condition that subjects it, too, to testing
{p:kap-062.03 t:list} - **Further development:** the term *research program*, used by this book and its sister volumes, stands in this tradition – but also subjects the “hard core” to admissibility testing; nothing is fundamentally exempt from revision
{p:kap-062.04 t:list} - **In one sentence:** named the hard core – but did not itself put it up for disposal
### Peirce & Magnani (Abduction) {#kap-063-peirce-magnani-abduction}
> [ANNOTATION chapter=kap-063-peirce-magnani-abduction level=3 parent=kap-055-placement-tradition prev=kap-062-lakatos next=kap-064-rovelli words=217 edition=52]
{p:kap-063.01 t:list} - **Accomplishes:** Peirce introduces abduction as a third mode of inference alongside deduction and induction – the leap from a surprising observation to an explanatory hypothesis; Magnani extends this with *manipulative abduction*: hypothesis formation not only in thought but in active, often instrument-assisted intervention in the world – knowledge arises at the instrument, not only at the desk
{p:kap-063.02 t:list} - **Does not accomplish:** neither Peirce nor Magnani supplies an admissibility test for the resulting hypothesis – when is an abductive leap warranted, when is it mere speculation? also missing is a STOP condition separating the leap from its testing, and a matrix that carries discarded hypotheses forward in legacy status rather than simply discarding them
{p:kap-063.03 t:list} - **Further development:** the cut, as this book describes it, *is*, read in Peircean terms, an abductive act – measurement as manipulative abduction in Magnani’s sense, the instrument as an organ of cognition; unlike in Peirce and Magnani, however, the leap in this book is always followed by a STOP condition that explicitly declares it admissible or inadmissible before the next round of deduction or testing (Step 4/5 of the pipeline)
{p:kap-063.04 t:list} - **In one sentence:** recognized the leap to a hypothesis as its own, irreducible mode of cognition – but without a testing path that distinguishes a warranted leap from an arbitrary one
### Rovelli {#kap-064-rovelli}
> [ANNOTATION chapter=kap-064-rovelli level=3 parent=kap-055-placement-tradition prev=kap-063-peirce-magnani-abduction next=kap-065-cassirer words=90 edition=52]
{p:kap-064.01 t:list} - **Accomplishes:** physics describes relations, not the world in itself – properties only relative to an observing system, time emerges from processes
{p:kap-064.02 t:list} - **Does not accomplish:** does not explain the mechanism of the relation (which degree of compression?); no admissibility, no STOP condition for relations; remains poetry – without pipeline, matrix, cycle, without universalization beyond physics
{p:kap-064.03 t:list} - **Further development:** relation = a special case of context – admissible, testable, correctable, universally applicable
{p:kap-064.04 t:list} - **In one sentence:** discovered relationality – but did not recognize it as a special case of context
### Cassirer {#kap-065-cassirer}
> [ANNOTATION chapter=kap-065-cassirer level=3 parent=kap-055-placement-tradition prev=kap-064-rovelli next=kap-066-luhmann words=74 edition=52]
{p:kap-065.01 t:list} - **Accomplishes:** the philosophy of symbolic forms – reality mediated through language, myth, religion, art, science, without hierarchy; already compression, without knowing the word
{p:kap-065.02 t:list} - **Does not accomplish:** does not explain the mechanism – what makes a form admissible/inadmissible? no STOP condition, static rather than cyclical, no pipeline, separates forms instead of connecting them
{p:kap-065.03 t:list} - **In one sentence:** recognized symbolic forms as compressions – but supplied neither a mechanism nor an operationalization of admissibility
### Luhmann {#kap-066-luhmann}
> [ANNOTATION chapter=kap-066-luhmann level=3 parent=kap-055-placement-tradition prev=kap-065-cassirer next=kap-067-constructivism-second-order-cybernetics words=79 edition=52]
{p:kap-066.01 t:list} - **Accomplishes:** the operative closure of social systems, second-order observation, distinction as the basic operation of every observation
{p:kap-066.02 t:list} - **Does not accomplish:** no anchoring to a resistant physical measurement – the distinction remains self-referential, without an external STOP condition against which it could fail
{p:kap-066.03 t:list} - **Further development:** in this book, the cut remains tied back to physical measurability (level 1), not only to system logic
{p:kap-066.04 t:list} - **In one sentence:** recognized distinction as an operation – but without physical anchoring
### Constructivism & second-order cybernetics {#kap-067-constructivism-second-order-cybernetics}
> [ANNOTATION chapter=kap-067-constructivism-second-order-cybernetics level=3 parent=kap-055-placement-tradition prev=kap-066-luhmann next=kap-068-barad words=107 edition=52]
{p:kap-067.01 t:list} - **Accomplishes:** anti-representationalism – cognition as a construction of the observing system, not as representation; autopoiesis (von Foerster, Maturana/Varela); in Rorty, the turn away from the mirror model of cognition
{p:kap-067.02 t:list} - **Does not accomplish:** tends toward deconstruction without a constructive countermethod – admissibility, knowledge matrix, and legacy status are missing; the same danger of relativism as in the postmodern misuse of Kuhn
{p:kap-067.03 t:list} - **Further development:** constructivity yes, but with a test path – cycle, matrix, admissibility instead of merely stating that observation occurs
{p:kap-067.04 t:list} - **In one sentence:** recognized the construction of cognition – but did not equip it with a method that distinguishes viable from non-viable constructions
### Barad {#kap-068-barad}
> [ANNOTATION chapter=kap-068-barad level=3 parent=kap-055-placement-tradition prev=kap-067-constructivism-second-order-cybernetics next=kap-069-formal-epistemology-contemporary-physics words=99 edition=52]
{p:kap-068.01 t:list} - **Accomplishes:** measurement as a constitutive, not representational, intervention; the cut as an “agential cut,” understood as material-discursive – among all the positions compared here, the closest relative to this book
{p:kap-068.02 t:list} - **Does not accomplish:** remains within critical theory of physics, without an explicit STOP condition, without a knowledge matrix, without operationalization beyond physics
{p:kap-068.03 t:list} - **Further development:** this book abstracts the agential cut into a cross-disciplinary, testable method – cut, degree of compression, and STOP condition as a coupled, documentable whole
{p:kap-068.04 t:list} - **In one sentence:** recognized the agential cut – but did not turn it into a transferable tool
### Formal epistemology & contemporary physics {#kap-069-formal-epistemology-contemporary-physics}
> [ANNOTATION chapter=kap-069-formal-epistemology-contemporary-physics level=3 parent=kap-055-placement-tradition prev=kap-068-barad next=kap-070-originality-in-comparison words=292 edition=52]
{p:kap-069.01 t:list} - **Carnap:** confirmation, but no cycle – no STOP condition, no legacy, no matrix revision
{p:kap-069.02 t:list} - **Bayes:** probability, but no cut – correctly updates beliefs within a set context, but presupposes who sets the context
{p:kap-069.03 t:list} - **Formal verification:** syntax, but no context – checks conformity to rules, not the admissibility of the rules themselves
{p:kap-069.04 t:list} - **What this book operationalizes:** an explicit cut, a known degree of compression, a STOP condition before any formalization
{p:kap-069.05} **Contemporary physics** (previously keywords without justification, now with a short justification per point – still in outline format):
{p:kap-069.06 t:list} - **Information as relation, not as property:** a bit has no value in itself – it has a value relative to a context that determines what is counted; a property would be context-free, a relation never is
{p:kap-069.07 t:list} - **Entanglement as a STOP condition, not as a phenomenon:** not something that must be explained (“how do the particles communicate?” is the inadmissible question) – but the boundary at which classical local causality stops holding (in detail: appendix “Wave Function & Collapse”)
{p:kap-069.08 t:list} - **Observer as context anchor, not as a disturbing factor:** no declared context without an observer, no state without context – a structural, not a subjectivist, statement (see chapter “The Structure of Physical States”)
{p:kap-069.09 t:list} - **Limit of the degree of compression, not of reality:** where a model hits its STOP condition, the model ends – not what it describes; confusing the two is the basic thinking error of this book
{p:kap-069.10 t:list} - **Quantum gravity as a conflict of context, not a technical problem:** general relativity and quantum mechanics do not fail for want of computing power, but because of two incompatible degrees of compression of the same reality – a case of Fracture 3 (who legitimizes the cut?), not of missing mathematics
### Originality in comparison {#kap-070-originality-in-comparison}
> [ANNOTATION chapter=kap-070-originality-in-comparison level=3 parent=kap-055-placement-tradition prev=kap-069-formal-epistemology-contemporary-physics next=kap-071-honest-limits-of-this-book words=140 edition=52]
{p:kap-070.01 t:list} - **Cut and STOP as a coupled pair:** the idea that every act of cognition needs both a constructive cut *and* an explicitly declared limit is new in this pairing – Barad supplies the cut, Popper the limit (falsification), but none of the compared positions systematically binds the two together
{p:kap-070.02 t:list} - **Two types of compression:** the distinction between reality-to-model and model-to-model compression, that is, between structural and technical loss, remains blurred in the compared literature
{p:kap-070.03 t:list} - **Transferability as an operative method, not as a metaphor:** medicine, law, and artificial intelligence are treated not analogically but as cut problems of the same kind – with the same matrix, the same STOP conditions
{p:kap-070.04 t:list} - **Knowledge matrix with legacy status:** a paradigm shift is understood not as a rejection but as a placement within a scope of validity that continues to be documented
### Honest limits of this book {#kap-071-honest-limits-of-this-book}
> [ANNOTATION chapter=kap-071-honest-limits-of-this-book level=3 parent=kap-055-placement-tradition prev=kap-070-originality-in-comparison next=kap-072-book-series-logic-of-branching words=118 edition=52]
{p:kap-071.01 t:list} - **Target audience vs. density:** “interested upper-secondary students” is ambitiously stated – the book in fact demands a high level of abstraction; more realistic are readers who already know Kant, Kuhn, or Rovelli and are looking for an operationalizable continuation
{p:kap-071.02 t:list} - **Little concrete physics:** no derivations of formulas, no calculations – anyone wanting to learn physics in the narrower sense is not served by this book
{p:kap-071.03 t:list} - **Universal claim, not fully worked through:** the transfer to law, medicine, economics, and politics remains programmatic in this volume; it is worked out only in the respective sister volumes
{p:kap-071.04 t:list} - **No empirical progress:** this book makes no new physical prediction – it is a meta-method, not physics in the narrower sense
## Book series & logic of branching {#kap-072-book-series-logic-of-branching}
> [ANNOTATION chapter=kap-072-book-series-logic-of-branching level=2 parent=kap-043-appendix prev=kap-071-honest-limits-of-this-book next=kap-073-references-interconnection words=163 edition=52]
{p:kap-072.01 t:list} - physics = the science of how, not of what – the how for everything
{p:kap-072.02 t:list} - other volumes = applications of this method: chemistry to matter, medicine to health, law to order, psychology to experience, economics to resources, politics to power
{p:kap-072.03 t:list} - every discipline: the same cycle, a different degree of compression, a different object
{p:kap-072.04 t:list} - physics: not one volume among many – the condition of the series
{p:kap-072.05} **Technical logic of branching (keywords):**
{p:kap-072.06 t:list} - physics discovers fields/laws $\rightarrow$ branches off independent disciplines – every branching a conscious step of compression
{p:kap-072.07 t:list} - classical mechanics $\rightarrow$ mechanical engineering, civil engineering
{p:kap-072.08 t:list} - electromagnetism $\rightarrow$ electrical engineering, high-frequency engineering, communications engineering, optics
{p:kap-072.09 t:list} - thermodynamics $\rightarrow$ process engineering, energy engineering
{p:kap-072.10 t:list} - quantum mechanics $\rightarrow$ chemistry, semiconductor technology, materials science, laser technology
{p:kap-072.11 t:list} - information theory $\rightarrow$ computer science, signal processing
{p:kap-072.12 t:list} - more detail in the Research Program Chemistry, chapter “The Logic of Branching from Physics”; see also the chapter “The Dividing Line Between Physics and Chemistry” in this volume
## References & interconnection {#kap-073-references-interconnection}
> [ANNOTATION chapter=kap-073-references-interconnection level=2 parent=kap-043-appendix prev=kap-072-book-series-logic-of-branching next=- words=391 edition=52]
{p:kap-073.01} **References to the pipeline:**
{p:kap-073.02 t:list} - Legacy (Step 0) $\cdot$ Research-Program (Step 1) $\cdot$ MMS (Step 2) $\cdot$ Matrix (Step 3) $\cdot$ Hypotheses (Step 4) $\cdot$ Predictions (Step 5) $\cdot$ Learn $\cdot$ Invest $\cdot$ Life
{p:kap-073.03 t:list} - ongoing materials archive of the research program: github/finkeissen
{p:kap-073.04} **Cross-references to the book series** (previously bare titles without content, now with a concrete point of connection per volume):
{p:kap-073.05 t:list} - **The Physics Effect:** the predecessor volume – the wrecking ball to this new building; it supplies the critique (measurement as intervention, quantization as a constructive act), this book supplies the method
{p:kap-073.06 t:list} - **7 Levels of Thought:** supplies the overarching framework (dogmatic reason, practical reason, counterpoint, synthesis) according to which this book and all sister volumes are structured; also refines the relationship between physics and philosophy as complementary directions of access to the same seven-level stack, not as a partition of levels – see appendix “Physics & Philosophy”; also supplies the literal placement of the physics effect at the interface of level 1/2
{p:kap-073.07 t:list} - **Bootloader:** the concept of a minimal starting structure introduced there in general terms is applied here to physics (degree of compression, state, question) – the same structure as in the chemistry book, there applied to atom/molecule/reaction
{p:kap-073.08 t:list} - **Research Program Medicine, Law, Psychology, Economics, Politics:** each its own level of emergence with its own degree of compression, the same method (knowledge matrix, STOP conditions, research records) as here – not an application of physics, but independent branchings (see chapter “The Dividing Line Between Physics and Chemistry” for the pattern)
{p:kap-073.09 t:list} - **The Ontology book, “Are Data, Information, and Knowledge Real?”:** supplies the separation-layer hierarchy (fields $\rightarrow$ effects $\rightarrow$ measurements $\rightarrow$ data $\rightarrow$ patterns $\rightarrow$ objects), into which this book fits at level 0 – see “Bridge to the God book” above
{p:kap-073.10} **Chemistry, worked out:**
{p:kap-073.11 t:list} - physics describes the conditions of the possibility of reality, not objects
{p:kap-073.12 t:list} - stable resonance structures (quanta) as the precondition for chemical objects
{p:kap-073.13 t:list} - topological protection as a bridge from field process to addressable object
{p:kap-073.14 t:list} - emergence as the key concept – not reduction, not simplification
{p:kap-073.15 t:list} - the degree of compression changes: continuous/field-like $\rightarrow$ discrete/object-like
{p:kap-073.16 t:list} - chemistry presupposes quantum mechanics but does not operate within it
{p:kap-073.17 t:list} - dependence is not subordination – two admissible levels of description
{p:kap-073.18 t:list} - detailed dividing line: see chapter “The Dividing Line Between Physics and Chemistry” in this volume
<!-- FRP-CANARY-b3e98d9b-9dc6-4097-a38d-c89b361e9f66 -->
