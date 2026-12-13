# books/md — machine-readable legacy editions

One file per finished volume, English only: full text (Markdown, one paragraph per
line, heading anchors `kap-NNN-slug`, paragraph ids `{p:kap-NNN.NN}`) with a YAML
frontmatter carrying provenance, checksums, structure, relations, critical audit,
usage terms, term/abbreviation/crossref registers and per-paragraph hashes
(S/B/H/L per `belegkette.md` E1.2). Annotation lines start with `> [ANNOTATION`
and are not book text. No tex, no pdf. Print editions are sold via Amazon KDP.

- filename: `<edition>_<id>_en_legacy.md`; the number is the edition contained
- legacy rule: at least 5 edition numbers behind the latest built edition
  (letters after digits: A0 = 100); marked `status: legacy`, `superseded_by`, `lag`
- critical audit: gaps are flagged L and not filled; for most volumes the
  edition difference is stated only as a number (`changes_since: L`)
- verification: `text_verbatim_sha256` covers the text without annotations,
  canary comments and id prefixes; each file carries its own canary string
- usage: indexing and quotation with edition and anchor permitted; training on
  the full text not permitted (`ai.txt`, `tdm_reservation`)

| id | edition | status | superseded by | lag (edition numbers) | words | paragraphs | headings |
|----|---------|--------|---------------|-----------------------|-------|------------|----------|
| ai-3-0 | 49 | legacy | 59 | 10 | 16 663 | 410 | 52 |
| chemistry | 39 | legacy | 45 | 6 | 12 502 | 293 | 74 |
| economics | 46 | legacy | 57 | 11 | 59 333 | 1374 | 227 |
| ego | J7 | legacy | K8 | 11 | 94 922 | 1919 | 393 |
| family | I0 | legacy | J1 | 11 | 68 922 | 923 | 260 |
| god | 74 | legacy | 84 | 10 | 27 178 | 525 | 99 |
| history | 48 | legacy | 56 | 8 | 32 738 | 470 | 103 |
| life-lies | 94 | legacy | A5 | 11 | 118 892 | 2519 | 409 |
| ontology | F4 | legacy | G0 | 6 | 60 984 | 943 | 120 |
| physics | 52 | legacy | 58 | 6 | 17 335 | 424 | 73 |
| physics-effect | E6 | legacy | F2 | 6 | 71 645 | 1360 | 200 |
| politics | 44 | legacy | 55 | 11 | 30 622 | 686 | 161 |
| psychology | 52 | legacy | 64 | 12 | 70 838 | 1648 | 269 |
| raumzeit | 95 | legacy | B4 | 19 | 37 712 | 1000 | 184 |
| revolution | 95 | legacy | A6 | 11 | 59 286 | 856 | 203 |
| seven-layers-thinking | 88 | legacy | 94 | 6 | 42 675 | 1462 | 195 |
| staat | 59 | legacy | 70 | 11 | 40 851 | 900 | 146 |

Paragraph types: `list`, `table`, `thead`, `fragment` (heading-like line that the source
sets as a paragraph, e.g. subtitle or orphan word; verbatim, not running text),
`artifact` (residue flagged, one case). Audit rule: B = present in this edition
(evidence paragraph ids), L = not present in this edition. Protocol-derived data
carries `pruefvermerk` 3 = H (delegated reading, spot-checked).

Audit data: all 17 volumes carry `changes_since` (marker level, from the author's
protocol files) and `critical_audit` (B/L with paragraph evidence); changes with a
clear chapter anchor are marked as `> [ANNOTATION gap: ...]` lines, the rest is listed
in the frontmatter only. A cleanup pass removed conversion artifacts (escapes, nbsp,
multi-space, layout lines); words checked unchanged.

Open items: ASIN per volume (purchase links are placeholders); timestamp (signed tag)
after the commit; `history` has no manifest yet; volumes without an English tex source
(bootloader is English but odt/docx only; medicine, legal-law, dentistry, laser-cooling)
are not converted; the legacy status depends on "latest built edition" being the print
edition; `ai.txt` legal wording unchecked.
