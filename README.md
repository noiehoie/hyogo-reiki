# hyogo-reiki

[日本語](README.ja.md)

Every Hyogo Prefectural law (兵庫県例規) as git history. One commit is one amending law
coming into force: `git log laws/ordinance/412/412-ord-006.md` is the amendment history of
the Information Disclosure Ordinance (情報公開条例), and `git show <commit>` is what one
amendment changed.

> **Commit SHAs are not stable.** The history is rebuilt from Hyogo Prefecture's official
> law data and force-pushed. Refer to a law by path, enforcement date and amending law
> number; see [Limits](#limits).

## Layout

- `laws/<law type>/<first 3 characters of the ID>/<law ID>.md`, with metadata in YAML
  frontmatter. The first 3 characters are the era and year of promulgation (`412` = 平成12年,
  `431` = 平成31年, `501` = 令和元年). Law IDs are clean-room public identifiers derived strictly
  from official promulgation era/year, issuer, kind, and number (never internal database IDs).
- Tables are HTML (merged cells kept). Figures and 様式 without inline text show
  `（図・様式省略）`.
- The table of contents (目次) is left out: it only repeats the headings.
- `main`: enforced revisions. `upcoming`: promulgated but not yet in force.
- Commit date = enforcement date (00:00 JST). Trailers: `Amendment-Law-Id`, `Enforced`.
  git cannot record dates before 1970, so earlier ones are recorded as 1970-01-02; the real
  date is in the `Enforced` trailer and the frontmatter.
- An amendment whose enforcement day is not fixed yet has `enforced: "undetermined"` and
  `Enforced: undetermined`, and is at the tip of `upcoming` (dated 2117-12-31).
  `enforcement_comment` in the frontmatter words the day as the amending law does (e.g.
  政令で定める日).
- A law published only in part (抄, an excerpt) has `　抄` after the title in its H1 and
  `extract: true` in the frontmatter.
- A repealed law's file is deleted in the repealing law's commit; its history stays in
  `git log -- <file>`.

## Limits

- **History starts in December 2026, not at enactment.** Hyogo Prefecture's online law
  database publishes only the current enforced revision and promulgated future revisions
  (`upcoming`); past superseded revisions are not served. Every law enters at its earliest
  collected revision, and amendments from December 2026 onward accumulate one commit per
  enforcement.
- **`git blame` dates the coverage, not the wording.** A law's oldest commit holds every
  line that existed before coverage began. Read it as "already there by then".
- **Many laws have little history.** Until new amendments take effect after December 2026,
  most laws have a single commit on `main`.
- **A law enters at its oldest collected revision.** Checking out an old date shows only
  laws enacted on or before that date, never future laws.
- **`verify --revision` is limited to served revisions.** Because Hyogo Prefecture's online
  law database does not serve past superseded revisions, live verification against the server
  succeeds for current enforced revisions and future `upcoming` revisions only; older cached
  revisions cannot be refetched from the server.
- **Clean-room scope (Copyright Act Article 13).** Only statutory texts and official
  promulgation/enforcement metadata are included. Third-party book classification TOCs,
  UI chrome, inline editorial notes, and internal database identifiers are strictly excluded.
- **Commit SHAs are not stable, and will not become stable.** hyogo-reiki is built from
  Hyogo Prefecture's official law data; it is not an append-only log. Every build rebuilds
  the whole history, and SHAs change when official data is corrected, when an amendment
  lands in the middle of the history (commits are ordered by enforcement date), or when a
  fix to the renderer changes the files. One change rewrites every SHA after it, so a SHA
  permalink on GitHub can break. Refer to a law by its file path (the law ID), the
  enforcement date and the amending law's number instead. They are in each commit message
  (`施行日`, `改正法令`) and in the frontmatter (`amendment.enforced`, `amendment.law_num`),
  and combined in `revision_id`: `<law ID>_<enforcement date>_<amending law ID>`.

## Finding a law

File names are clean-room law IDs, which stay the same when a title changes. Search the
frontmatter by title:

```sh
git grep -l '^title: "情報公開条例"' -- laws
```

## Following one article

Heading depth depends on the chapters around an article, so match any depth:

```sh
git log -L '/^##*  *第１条/,/^##*  *第２条/:laws/ordinance/412/412-ord-006.md'
```

This takes the first match, the main text. For an article of a 附則, start the range at
that 附則's heading, which names its amending law: `/^## 附　則（令和７年/,/^## 附　則/`.

## 出典 / Source

This section states where the data comes from and what was changed. It is separate from
the licence terms in the next section.

出典：兵庫県法規集（<https://web.pref.hyogo.lg.jp/kk32/houki.html>）

兵庫県法規集の例規データを [hyogo-reiki-builder](https://github.com/noiehoie/hyogo-reiki-builder) が markdown に加工して作成。
条文の文字は変更していない（markdown のための見出し記号とエスケープ、表のHTML化を加えた）。正本は兵庫県公報。収録は兵庫県法規集が公開する現行版および未施行将来版に限る。

設計と構成は [houritsu](https://github.com/Kohei-Wada/houritsu)（Kohei-Wada）に倣っている。

The characters of the statute text are unchanged; headings, markdown escapes and HTML
tables are added. This is not the official text; the official text is the 兵庫県公報.
Revision history is limited to what Hyogo Prefecture's online law database publishes from
December 2026 onward.

## License

The statute text is not copyrighted (著作権法第13条), and neither is its mechanical
conversion to markdown. You may use them without permission; CC BY 4.0 adds no
restriction on using them.

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) applies only to whatever in this
repository the author holds copyright or other licensable rights in. It applies to
nothing else.

If you reuse the data, a credit to hyogo-reiki (<https://github.com/noiehoie/hyogo-reiki>)
is appreciated. Where no licence is needed, this is a request, not a requirement.

No warranty: this is not legal advice, and the text may be out of date or wrong. Check
the 兵庫県法規集 or the 兵庫県公報 before relying on it.

## Lint

```sh
uvx rumdl@0.2.79 check
```
