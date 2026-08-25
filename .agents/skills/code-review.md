---
name: code-review
description: >-
  Reviews changes against rss-parser's documented history of real defects — its
  hotspot files, recurring failure modes, and coupling rules, all derived from
  mining this repository's own commit log and past PR reviews. Use whenever the
  user asks for a code review, asks you to look over a diff, branch, PR, or
  staged changes, asks "does this look right" or "what could break", or is about
  to commit or open a pull request. Also use proactively after writing or
  modifying code in this repo, before reporting the work as done.
---

# Code Review — rss-parser

Review against what has actually broken here before. Every finding cites the
commit where the pattern bit previously; findings that cannot cite anything are
nits and belong in the linter.

The shape of this project explains most of its bugs: it turns arbitrary,
frequently malformed third-party XML into a stable JSON shape. Real feeds
violate every assumption the code makes about structure, and the test suite is
a fixed set of golden files that cannot know about the feed that will break
tomorrow. Almost every pattern below is a variant of that.

## Scope

Determine what to review, in order:
1. User named a scope → use it.
2. Staged changes exist (`git diff --cached --stat`) → review those.
3. On a feature branch → `git diff $(git merge-base HEAD master)...HEAD`
4. Otherwise → `git show HEAD`

Default branch is `master`.

## Before reviewing

Check whether the diff touches a hotspot file (table below). If it does, say so
and raise scrutiny. Then, for each modified file:

```bash
git log --oneline -12 -- <file>
```

A hunk sitting on lines a recent bug fix touched is worth flagging on its own —
code that was just fixed and is being changed again is code that is not well
understood. `lib/parser.js` in particular has had the same three or four
mistakes made in it repeatedly over ten years.

## Failure patterns

<!-- BEGIN GENERATED: patterns -->
### P1 — Indexing into an xml2js node without proving it exists

**Check when:** any new or modified read of parsed XML in `lib/parser.js` or
`lib/utils.js` — `xmlItem[...]`, `channel[...]`, `entry[...]`, `.$`, `[0]`,
`.href`, `.text`.

**Failure:** xml2js gives you `undefined` for an absent element, and an element
with no attributes has no `.$` at all. Chaining `[0]`, `.$` or `.$.href` onto
either throws a `TypeError` and takes down the whole parse — not just that one
field. This is by far the most common defect in this repository. It survives
review every time because the code is obviously correct for the feed the author
was looking at, and the golden fixtures in `test/input/` all happen to include
the element.

**Tell:** count the hops. `a['x'][0].$.href` makes four assumptions and the
diff usually justifies zero of them. Every existing guarded read in this file
is a scar — `channel['atom:link'] && channel['atom:link'][0] && channel['atom:link'][0].$`
at `lib/parser.js:211`, `xmlItem.$ && xmlItem.$['rdf:about']` at `:246`,
`category && category.$ && category.$.text` at `:296`. New code should look
like those, or use `?.`/`??` as `:251` now does. Ask specifically: what happens
when this element is missing, and what happens when it is present but bare?

**Seen in:** `0d97a30` (2022-11-11, added `xmlItem['media:content'][0].$`) →
`67e4800` (2023-11-29, crashed on every feed without `media:content`, fixed
with `?.[0]?.$ ?? null`) — a full year of a hard crash on ordinary feeds.
`67c3dbb` (2021-05-05, added unguarded `xmlItem.$['rdf:about']`) → `12f3cd2`
(2023-03-06, guarded it). Also `43038c2` (2018-10-02, `<rss>` tag with no
attributes), `b00f728` (2019-01-07, empty `atom:link` href), `55f947e`
(2019-11-11, `entry.author` with no `name`), `02a6184` (2016-09-16, no
`itunes:owner`), `af6a5ad` (2021-03-11, `itunes:category`/`keywords` with no
`.$.text`), `c1f59ec` (2017-02-22, `itunes:image` on item).

### P2 — Assuming an element occurs exactly once, or is a string

**Check when:** the diff reads a repeatable RSS/Atom element, or calls a string
method (`.split`, `.trim`, `.match`) on parsed XML.

**Failure:** two independent variations, both of which have shipped. Feeds
legitimately repeat elements, so `x[0]` silently drops data when there are
several. And an element with attributes parses to an object with `_` and `$`
rather than a string, so string methods on it either throw or produce garbage.

**Tell:** `[0]` on something the spec allows to repeat (`itunes:keywords`,
`itunes:category`, `link`, `category`, `media:content`). Or a string method
applied to a value that came straight out of xml2js without a
`typeof x._ === 'string'` / `x.$ && x.$.text` check first. See the layered
handling at `lib/parser.js:309-320` — that code is ugly because each layer was
a separate bug report.

**Seen in:** `81a107a` (2019-05-24, `channel['itunes:keywords'][0].split(',')`)
→ `63bfdff` (2020-10-19, keywords-as-object) → `16f1c7d` (2020-03-19,
multiple keywords elements) → `af6a5ad` (2021-03-11, keywords as `$.text`).
Four fixes to one field. Also `95e4d72` (2018-03-05, empty `entry.updated`
producing a `RangeError` from `toISOString`).

### P3 — Silent output-shape changes hidden inside a golden-file regeneration

**Check when:** the diff touches any file under `test/output/`, and especially
when it touches many of them, or when the commit message mentions regenerating
mocks.

**Failure:** `test/parser.js` compares parsed output to `test/output/*.json`
with `deep.equal`, and `WRITE_GOLDEN=true npm test` rewrites those files
wholesale. That is the intended workflow, but it means the golden files are
simultaneously the only specification of the output format and trivially
overwritable. A regeneration that was meant to add one field also silently
records every other change in flight, and reviewers skim thousand-line JSON
diffs.

**Tell:** read the golden diff for hunks unrelated to the stated change. A
regeneration should add or change exactly the field the PR is about. Key
reordering across the whole file is a signal the goldens were stale before this
PR and are now being fixed silently. If a field disappears from a golden file,
that is a user-visible regression regardless of what the commit message says.

**Seen in:** `12f3cd2` (2023-03-06, "regenerate test mocks" — the `rdf:about`
fix also rewrote `pagination-links.json` and `xml2js-options.json` with
unrelated key reordering and field churn). `75f52f7` (2024-02-06, "fix media
content tests" — 4,600 added lines of golden output, the only record that
`mediaContent` changed the public shape). `d527f3c` (2026-02-05, a blanket
find-and-replace rename in `3176b72` rewrote strings inside
`test/input/giantbomb-podcast.rss` and had to be reverted).

### P4 — Parser change with no feed fixture to prove it

**Check when:** `lib/parser.js`, `lib/utils.js` or `lib/fields.js` changed, and
nothing under `test/input/` did.

**Failure:** 82 commits have touched the parser; only 23 added a
`test/input/` fixture. Almost every entry in P1 and P2 above was fixed without
one — which is exactly why the same field kept breaking. A parse fix with no
fixture asserts nothing about the malformed input that motivated it, so the
next refactor reintroduces the bug and CI stays green.

**Tell:** does the diff add an input feed that exercises the *absent* or
*malformed* case, not just the happy path? A one-line guard added to
`parseItemRss` needs a fixture where the element is missing. The workflow is:
add `test/input/<name>.<ext>`, add a case to `test/parser.js`, then
`WRITE_GOLDEN=true npm test` (`README.md:262`), then read the generated golden
rather than trusting it.

**Seen in:** `67e4800` (2023-11-29, `media:content` crash fix, `in=0 out=0
spec=0`), `af6a5ad` (2021-03-11, keywords/categories fix, no fixture),
`12f3cd2` (2023-03-06, `rdf:about` fix regenerated goldens but added no input),
`e8007ef` (2024-01-25, timeout fix, no test). Contrast `16f1c7d` and `55f947e`,
which did add fixtures and have not regressed.

### P5 — Request lifecycle in `parseURL`: rejecting without stopping the socket

**Check when:** the diff touches `lib/parser.js:73-134` — timeouts, redirects,
`req`/`res` handlers, `etags`, `lastModified`.

**Failure:** this block has been rewritten five times, each fix exposing the
next flaw. Rejecting the promise does not close the socket, so the process
hangs or leaks; not clearing the timer keeps the event loop alive; recursing on
a raw `Location` header breaks relative redirects. Tests pass either way
because mocha runs with `--exit`, which papers over dangling handles.

**Tell:** every rejection path in `parseURL` must also destroy the request, and
every timer must be cleared on both settle paths. Prefer `req.destroy(err)` —
it routes through the existing `req.on('error', reject)` at `:119`, so
rejecting separately as well is redundant (this was the review note on #264).
For redirects, confirm `url.resolve(feedUrl, location)` is used, not the raw
header.

**Seen in:** `4968db5` (2018-12-17, `req.setTimeout`) → `9858a9d` (2019-12-10,
replaced with bare `setTimeout` to catch ECONNREFUSED) → `bcabafc` (2020-02-03,
"clear timeouts", timer leak) → `e8007ef` / #264 (2024-01-25, `reject` without
`req.destroy` left the socket open). Redirects: `4967c43` (2017-03-27) →
`7e942fe` (2019-07-02, relative redirects).

### P6 — Falsy-vs-undefined option defaulting

**Check when:** the diff adds or changes a default in the `Parser` constructor
(`lib/parser.js:18-30`) or reads `this.options.*`.

**Failure:** `if (!options.maxRedirects)` cannot distinguish "not supplied"
from "explicitly 0". Passing `maxRedirects: 0` to disable redirects instead
gets the default of 5; `timeout: 0` gets 60 s. The guard at `:88` then adds a
second, separate meaning for the falsy case. The original review comment on
PR #23 predicted this class of bug precisely — an empty settings object leaving
both counters undefined and allowing infinite redirects.

**Tell:** `!options.x` used for defaulting a numeric or boolean option. Use
`options.x === undefined` unless zero genuinely has no meaning for that option.
Note `43038c2` deliberately went the *other* direction here, so if you propose
changing it, say what the intended semantics of `0` are.

**Seen in:** `43038c2` (2018-10-02, changed `=== undefined` to `!`),
`lib/parser.js:25-26` and `:88` (current state), review comment on PR #23
(2017) raising the same failure mode for `settings.maxRedirects`.

### P7 — Public output field added without type or documentation

**Check when:** the diff makes the parser emit a new key on a feed or item, or
adds an entry to `lib/fields.js`.

**Failure:** `index.d.ts` and `README.md` are maintained by hand and separately
from the parser, so new fields land in the JS and never appear in the types.
TypeScript consumers cannot see them without an index-signature escape hatch.
Only 4 of 82 parser commits touched `index.d.ts`, and 1 of 6 `lib/fields.js`
commits did. `mediaContent` (`lib/parser.js:251`, shipped 2022) and
`rdf:about` (`:246`, shipped 2021) are both still absent from `index.d.ts`
today.

**Tell:** new emitted key → is it in `index.d.ts`, and is it documented in
`README.md`? Also check `lib/fields.js` for duplicates while you are there:
`fields.feed` currently repeats `author`, `creator`, `title` and `generator`,
and `fields.item` repeats six entries, including `image` twice in
`podcastItem` (`lib/fields.js:66,68`). Harmless but a sign nobody is reading
these lists.

**Seen in:** `0d97a30` (2022-11-11, `mediaContent`, no types), `67c3dbb`
(2021-05-05, `rdf:about`, no types), `18dd399` (2021-06-18, `episodeType`, no
types), `626eaca` (2020-11-04, `categoriesWithSubs`, no types), `a04ef24`
(2018-05-21, itunes keywords, no types).

### P8 — Removing or narrowing a `lib/fields.js` entry

**Check when:** an entry is deleted from `fields.feed`, `fields.item`,
`fields.podcastFeed` or `fields.podcastItem`.

**Failure:** `utils.copyFromXML` (`lib/utils.js:34`) copies *only* the fields
listed, and `buildRSS` populates all feed-level output through it
(`lib/parser.js:227`). Deleting a name therefore silently stops emitting that
field for every RSS and RDF feed. There is no type error and, unless a golden
file happens to cover it, no test failure. Aliases like `['dc:title','title']`
look like duplicates of `'title'` but read a completely different element, so
they are not substitutes for each other.

**Tell:** for any removed entry, name the feed types that lose the field and
confirm a golden file still covers it. Treat it as a breaking change unless
proven otherwise.

**Seen in:** PR #305 (open, "break the tests" — removing `'title'` from
`fields.feed` drops feed-level title parsing for all RSS/RDF feeds), PR #299
(open, review required removing an entry from `fields.item` only, not
`fields.feed`).

### P9 — Regex changes in `utils.stripHtml`

**Check when:** either regex in `utils.stripHtml` (`lib/utils.js:5-9`) changes,
or anything touching `getSnippet`.

**Failure:** these two expressions run over untrusted feed content and are the
one real ReDoS surface in the library, so they attract "just make it
non-greedy" fixes that quietly change output. Constraining a character class
can make the first pattern stop crossing an inner `<`, after which the second
pattern eats the rest and leaks a raw tag fragment into `contentSnippet`. A
literal `<` inside a quoted attribute value is valid HTML5, so this is
reachable from real feeds. Performance-motivated tests here also tend to assert
nothing about time — they only fail because the slow path exceeds mocha's
default 2 s timeout, and there is no `.mocharc`, so a suite-wide timeout bump
silently disarms them.

**Tell:** for any regex edit, run the old and new expression against
`a<p title="5 < 3">b` and `a<b<c>d` and compare output. For any performance
test, require an explicit `this.timeout(...)` or an actual elapsed-time
assertion rather than relying on the framework default.

**Seen in:** `1be35db` (2020-07-21, "improve snippetting" — reworked both
regexes and added `test/html.js`), PR #308 (open, ReDoS fix — review found the
character-class change truncated matches on a literal `<` and that the new
test's guarantee was implicit).

### P10 — `dist/` left stale after a source change

**Check when:** `lib/` or `index.js` changed.

**Failure:** the browser bundles in `dist/` are committed artifacts, built by
`scripts/build.sh` and served to browser consumers via
`dist/rss-parser.min.js`. 79 of 86 source-touching commits did not rebuild
them, so the committed bundle is behind the source: `mediaContent` and the
conditional-request support (`If-None-Match`) are in `lib/parser.js` but absent
from `dist/rss-parser.js`. `test/browser.js` serves `dist/` directly, so
browser tests validate the stale bundle, not the change under review.

**Tell:** this is usually *correct* for a PR — the documented release flow
(`README.md:264`) rebuilds `dist/` at publish time, not per-commit. Flag it
only when the change is browser-relevant or the PR claims to fix browser
behavior, and never ask a contributor to commit a rebuild as review churn. If a
PR *does* include `dist/` changes, check they correspond to its source diff and
nothing else.

**Seen in:** `bba9cf3` (2024-02-12, `Revert "add legacy ssl for build"` — the
last commit to touch `dist/`), `8e962eb` (2023-04-11, dependency collision
during build). Current staleness verified against `lib/parser.js:251` and
`:78-84`.
<!-- END GENERATED: patterns -->

## Coupling rules

If the diff touches one side without the other, ask why.

<!-- BEGIN GENERATED: coupling -->
| If the diff touches | It probably also needs | Historical co-change |
|---|---|---:|
| `test/input/*` | `test/output/*` (regenerate goldens) | 32 of 35 commits (91%) |
| `lib/parser.js` / `index.js` | `test/output/*` | 34 of 82 (41%) |
| `lib/parser.js` / `index.js` | `test/parser.js` (new case) | 28 of 82 (34%) |
| `lib/parser.js` / `index.js` | `test/input/*` (new fixture) | 23 of 82 (28%) — see P4 |
| new emitted output field | `index.d.ts`, `README.md` | 4 of 82 (4%) — see P7 |
| `lib/fields.js` | `index.d.ts` | 1 of 6 (16%) — see P7 |
| `dist/*` | `package.json` version bump | 14 of 53 (26%) — release flow |

The first row is a hard rule: a new input fixture with no corresponding golden
file fails the suite. The middle rows are low percentages *because* they were
skipped, not because they are unnecessary — that is the finding, not the norm.
<!-- END GENERATED: coupling -->

## Hotspot files

<!-- BEGIN GENERATED: hotspots -->
| File | Bug fixes | Commits | Fix ratio |
|---|---:|---:|---:|
| `lib/parser.js` | 10 | 34 | 29% |
| `index.js` (pre-3.0 monolith, now a 3-line re-export) | 9 | 49 | 18% |
| `test/parser.js` | 7 | 43 | 16% |
| `README.md` | 7 | 42 | 16% |
| `test/output/giantbomb-podcast.json` | 4 | 6 | 66% |
| `.github/workflows/node.js.yml` | 4 | 10 | 40% |
| `index.d.ts` | 3 | 20 | 15% |
| `lib/utils.js` | 2 | 4 | 50% |

`lib/parser.js` is the single file that matters — it carries both the highest
fix count and a high fix ratio, and every pattern P1–P8 lives in it. The
`index.js` row is historical: it was the whole library until `ea3ad4e`
(2018-01-17, v3.0) split it into `lib/`. `lib/utils.js` has only four commits
but two were fixes, and it is where P9 lives.

The `giantbomb-podcast.json` ratio is real but mostly reflects P3 churn rather
than parser bugs — it is the largest golden file, so every output-shape change
lands in it.
<!-- END GENERATED: hotspots -->

## Reviewer conventions

<!-- BEGIN GENERATED: reviewers -->
Recurring substantive concerns from past PR reviews (42 review comments
sampled):

- **Don't mutate module-level field arrays.** `TOP_FIELDS`/`ITEM_FIELDS`, now
  `lib/fields.js`, must be `concat`-ed per call, not pushed to — otherwise they
  grow on every parse and eventually exhaust memory. Raised on #27; the
  resulting pattern is `lib/parser.js:209-210`.
- **Don't create empty output objects speculatively.** Only attach `itunes`
  (or any sub-object) once you know it will have fields. Raised on #12; the
  opposite fix was needed in `02a6184`.
- **Falsy checks on options allow infinite/incorrect behavior.** Raised on #23
  — see P6.
- **Destroying the request is the way to abort; a bare `reject` is not.**
  Raised on #264 and #146 — see P5.
- **Removing a `fields.js` entry silently drops output.** Raised on #305 —
  see P8.
- **Tests that depend on the framework's default timeout aren't tests.**
  Raised on #308 — see P9.
- **Redundant guards get pushed back on too.** #168 asked to *remove* a guard.
  Guard the reads that real feeds break (P1), not every read.

Procedural nits that recur and should be automated instead:
- Indentation and formatting fixes (#6, `334b32c`, `777984c`, `ef4f4a2`) —
  there is no linter or formatter in this repo; adding Prettier or ESLint would
  remove a whole class of review comment.
- Unused variables left behind (#112, `267759e`) — an ESLint `no-unused-vars`
  rule would catch these.
- Naming consistency, e.g. `settings` vs `options` (#27).
- Duplicated test cases (#72).
- Requests to document new options in `README.md` (#27) — a PR template
  checklist item would cover it.

`rbren` is the sole substantive reviewer across the entire history. Everything
above currently depends on his availability, which is the reason this file
exists.
<!-- END GENERATED: reviewers -->

## Output format

Group by confidence, highest first. For each finding: location, which pattern
it matches, the historical evidence, and the concrete fix.

```
### High confidence

**`lib/parser.js:253` — unguarded attribute read on a new element**
Matches P1. Identical to `0d97a30`, which crashed every feed lacking
`media:content` for a year until `67e4800`. Use `xmlItem['media:thumbnail']?.[0]?.$ ?? null`,
and add a `test/input/` fixture without the element (P4).
```

Close with a note on which hotspot files the diff touched, if any.

## Rules

- **Cite or drop it.** No historical evidence and no concrete failure mode
  means it is a nit. Leave it out. A short review that is all signal beats a
  long one people learn to skim.
- **Do not restyle.** There is no linter here, which makes formatting comments
  tempting. Resist; recommend a linter instead.
- **Ask "what does a malformed feed do here?"** on every parser change. It is
  the single highest-yield question in this repository.
- **Say when it's clean.** If the diff avoids every known trap, say so and
  stop. Manufacturing findings trains people to ignore this skill.
- **Absence of a pattern is not absence of a bug.** The catalog covers what has
  broken before, not everything that can break. Still raise things that look
  wrong — just mark them as judgment rather than documented pattern, and flag
  them as candidates for the catalog.

## Retired patterns

<!-- BEGIN GENERATED: retired -->
Kept so nobody re-adds a rule that a design change made moot.
- *TypeScript declaration export shape* — `index.d.ts` broke three separate
  ways in five months (`4a44c0a` 2018-11-05 class not exported, `f021cca`
  2019-02-26 `RSSParser is not a constructor`, `5ca9c48` 2019-03-13 utility
  types not exported) and dominated the SZZ output. Retired: the current
  `declare namespace Parser` + `export = Parser` structure has been stable
  since 2019, and no export-shape fix has landed in six years. The *content*
  drift is still live as P7.
- *Callback-vs-promise dual API* — `utils.maybePromisify` centralized this in
  `ea3ad4e` (2018-01-17, v3.0); no bug has been attributed to it since.
<!-- END GENERATED: retired -->

---
<!-- BEGIN GENERATED: provenance -->
Generated by `code-review-calibration` on 2026-08-25.
Window: full history (2015-11-13 → 2026-08-25) — the recommended 18-month
window contains only 8 commits, far too few to mine, so all statistics span the
entire log. Commits analyzed: 316 non-merge. Fix commits: 41 (12%).
Fix-detection pattern: `git log --no-merges -i --grep='fix' --grep='bug' --grep='revert'`.
No conventional-commit prefixes are used in this repo, so prefix matching was
not available; the 12% rate falls in the expected 10–25% band. Reverts: 2.
PR reviews sampled: 42 review comments across 15 PRs (via the GitHub REST API;
`gh` was not installed). SZZ was run over the full history but its top results
were dominated by `index.d.ts` refactors — treated as noise and retired above.
Patterns kept: 10 of ~16 candidates. Confidence: high for P1–P5 and P7–P8 (all
multiply cited with a clear introduce→fix chain), moderate for P6, P9 and P10
(each rests on two or three data points plus current-state verification).
Regenerate when this drifts — quarterly, or after any significant incident.
<!-- END GENERATED: provenance -->
