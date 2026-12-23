# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project purpose

`arabterm` is a curated SQLite database of Arabic/English/French multilingual dictionaries (~400k terms across ~50 dictionaries). It is the upstream data source for [Wiki Term Base](https://wikitermbase.toolforge.org/). The Python package is a thin layer over SQLAlchemy models and migration scripts — there is no application, library API, or test suite. Most "work" in this repo is producing the SQL dumps in [db/](db/) from the canonical `arabterm.db`.

A small Astro static site under [website/](website/) is also derived from `arabterm.db` at build time and deployed to GitHub Pages — see "Website" below.

## Common commands

```sh
make db                    # unpack arabterm.db from the committed arabterm.db.gz (do this first)
make init                  # uv sync --all-extras
make format                # ruff check --select I --fix + ruff format (via uv run)
make regenerate_dumps      # full pipeline: see "Dump regeneration" below
make dump                  # just re-dump SQLite + MariaDB without re-migrating
make readme                # regenerate the Dictionaries table in README.md from arabterm.db
make validate              # check the data invariants of arabterm.db (also run in CI)
make check_domains         # compare the dictionaries' domains with Wikidata's P921 (network, read-only)
make sync_domains          # ...and write the differences to arabterm.db
make website_init          # npm install inside website/ (first time only)
make website_dev           # astro dev server (HMR) at http://localhost:4321/arabterm/
make website_build         # build website/dist/ for production
make website_preview       # serve the built dist/ — use this to test the prod bundle
```

Granular Make targets (composed by `regenerate_dumps`): `init_mariadb`, `delete_mariadb`, `migrate_to_mariadb`, `search_mariadb term="..."`, `validate`, `dump_sqlite`, `dump_mariadb`, `readme`. `check_domains` / `sync_domains` are not part of it: they read Wikidata. No test runner — there are no code tests; `make validate` tests the *data*.

Environment: copy `example.env` to `.env` and set `MARIADB_PASSWORD`. Python recipes invoke `uv run --env-file .env`, which loads `SQLITE_URL`, `MARIADB_URL`, and `MARIADB_PASSWORD` for the script. The two shell-only recipes that need `MARIADB_PASSWORD` (`init_mariadb`, `dump_mariadb`) source `.env` inline. No manual `source .env` is needed.

## Architecture

### Two parallel models, one source of truth

The canonical data lives in `arabterm.db` (SQLite). MariaDB is a *derived* format, regenerated from SQLite.

`arabterm.db` itself is **gitignored**: at ~110 MiB it is past GitHub's hard 100 MiB per-file limit. What is committed is [arabterm.db.gz](arabterm.db.gz) (~30 MiB), and `make db` unpacks it. `make db` refuses to overwrite an existing `arabterm.db`, so it can never clobber local edits; every target that reads the database depends on `require_db`, which fails with a pointer to `make db` rather than a confusing SQLite error. `make dump` recompresses it (`gzip -n`, so an unchanged database produces an unchanged file rather than a fresh 30 MB blob), which means the archive cannot go stale as long as changes go through `make regenerate_dumps`. Note that `db/sqlite/arabterm.sql.gz` carries the same content again in `.dump` form — the redundancy is deliberate for now, but it is the obvious thing to drop if repo size becomes pressing. This is why two near-identical SQLAlchemy model files exist:

- [arabterm/sqlite_models.py](arabterm/sqlite_models.py) — typed columns without lengths; uses `onupdate=utc_now` Python-side for `updated_at`.
- [arabterm/mariadb_models.py](arabterm/mariadb_models.py) — same shape, but `String(255)`, `mysql_engine="InnoDB"`, server-side `ON UPDATE CURRENT_TIMESTAMP`, and a critical `FULLTEXT` index on `term(arabic, english, french, description)`.

The FULLTEXT index is the *reason* MariaDB exists in this project: SQLite has no equivalent for the `MATCH(...) AGAINST(... IN NATURAL LANGUAGE MODE)` search used by the consuming Toolforge app (see `search_mariadb.py`). If you change the schema, update both model files in lockstep.

### Domains

Every dictionary is tagged with what it is about, so that wikitermbase can show it next to a term and search within one domain. Four tables in all: `dictionary`, `term`, and

- `domain` — one row per subject: `name_tech` (slug, e.g. `mathematics`: it goes into URLs and the API as is), `name_arabic` / `name_english` / `name_french`, and `wikidata_id`;
- `dictionary_domain` — the links (`dictionary_id`, `domain_id`). A dictionary has at least one domain, and two when it is about two subjects (`at_mathematics_astronomy`).

The source of truth is Wikidata: a dictionary's domains are the values of "main subject" (P921) on its item, and a domain's `wikidata_id` is that value (Q66785817 "mathematical terminology"), one domain per distinct value. What this repo adds is the display names, because Wikidata's labels do not read well as tags: «رياضيات» / Mathematics, not «مصطلحات الرياضيات» / "mathematical terminology". Keep them short, without «مصطلحات» or the article, in the three languages.

[arabterm/scripts/sync_domains.py](arabterm/scripts/sync_domains.py) keeps `dictionary_domain` equal to P921: `make check_domains` reports the differences, `make sync_domains` writes them and drops the domains no dictionary uses any more. It never invents a domain: a P921 value without a row in `domain` is listed with its Wikidata labels and the script stops, until it is run with the names — `make sync_domains args='--domain Q59772185 statistics "إحصاء" Statistics Statistique'`. Or the value is not to be a domain at all: Wikidata keeps it, arabterm drops it. Such values are listed in [arabterm/scripts/ignored_domains.json](arabterm/scripts/ignored_domains.json) (`--ignore QID label "why"` appends one) and removed from every dictionary's P921 before the comparison. The review app of ocr-dicts (`reviewapp/domains.py`) reads the same list. The list of domains is maintained as a tree on Arabic Wikipedia, https://ar.wikipedia.org/wiki/ويكيبيديا:مصادر_موثوق_بها/معاجم_وقواميس_وأطالس/شجرة_المجالات/الفروع (each branch with its Wikidata item): **a new P921 value that is in the tree is added without asking**, under the tree's name without the article («الصيدلة» → «صيدلة»); **for one that is not in the tree, whether it becomes a domain or is ignored is the user's call: ask, never pick.** A dictionary whose item has no P921 is left as it is (and fails `make validate` if it has no domain): set P921 on Wikidata first, do not link it by hand. Do not "fix" a domain that looks wrong here either (some P921 values are loose): correct P921 on Wikidata, then sync. The script needs the network, so it is run by hand and never by `regenerate_dumps` or CI.

### Dump regeneration pipeline

`make regenerate_dumps` chains targets via `$(MAKE)` (not as prerequisites) to enforce strict ordering:

0. `validate` — see "Data validation" below. Runs first so that bad data fails in seconds, before any dump is produced.
1. `init_mariadb` — `docker start mariadb` if it exists, else `docker run` a fresh `mariadb:11.8` container with DB `arabterm` on port 3306. Either way the container is capped so that a migration cannot starve the machine it runs on: by default half of the CPUs and a quarter of the memory that `docker info` reports, so the caps follow the machine (Make variables `MARIADB_CPUS` / `MARIADB_MEMORY`, overridable on the command line), and the target waits for the server to accept connections (the image's `healthcheck.sh`) before returning.
2. `delete_mariadb` — runs [arabterm/scripts/delete_mariadb.py](arabterm/scripts/delete_mariadb.py). Despite the README phrasing, this drops the **tables**, not the container — it gives migration a clean slate inside the running container.
3. `migrate_to_mariadb` — [arabterm/scripts/migrate_to_mariadb.py](arabterm/scripts/migrate_to_mariadb.py). Commits dictionaries before terms to satisfy the FK, then the domains and their links to the dictionaries; preserves SQLite PKs. Terms are streamed from SQLite and inserted in batches of `BATCH_SIZE` rows, one commit per batch — never load the whole `term` table as ORM objects or commit it in one transaction, that takes gigabytes and has brought an 8 GB machine down. Two things keep it fast (about 40 s for 600k terms), and both are easy to undo by accident: the insert goes to `Term.__table__`, not to the mapped class (an ORM insert omits NULL columns and so splits every batch into hundreds of small statements), and the FULLTEXT index is dropped before the load and built after it. The `ALTER TABLE term FORCE` after the drop is not optional: without it the rebuilt index finds nothing. Because the copy is not atomic, the script ends by checking the MariaDB row count.
4. `search_mariadb term="telescope"` — checks that FULLTEXT search returns results; the script exits non-zero when it finds nothing, which stops the pipeline before any dump is written.
5. `dump` → `dump_db` + `dump_sqlite` + `dump_mariadb`. `dump_db` recompresses `arabterm.db` into `arabterm.db.gz`. SQLite dumps via `sqlite3 ... .dump`; MariaDB dumps via `docker exec mariadb-dump` then `docker cp`. Both are gzipped into `db/sqlite/` and `db/mariadb/`.
6. `readme` — [arabterm/scripts/update_readme.py](arabterm/scripts/update_readme.py). Regenerates the Dictionaries table in [README.md](README.md) (between the `DICTIONARIES_TABLE_START`/`_END` HTML comment markers) from the current `dictionary` table, with each dictionary's domains. Sorted most-recently-added first (`created_at DESC, id DESC`). Never hand-edit that block.

### Data validation

[arabterm/scripts/validate_db.py](arabterm/scripts/validate_db.py) (`make validate`) checks the invariants of `arabterm.db`: every term has an Arabic and an English value, no orphan terms, `nbr_entries` equals the real row count, every `wikidata_id` is a well-formed and unique QID, every `archive_org_url` is a bare `archive.org/details/` URL, a dictionary with a scan and page numbers has a `page_offset` (and no `page_offset` without a scan), every dictionary has a domain, no dictionary takes a legacy slug of the website (see "Website"), and the domains are sound (slug, Arabic and English names, a unique QID, no link to a missing row, no domain without a dictionary). It reads only `arabterm.db` (and the website's `legacy-slugs.json`) and never the network, so that a CI result depends on the pull request alone and not on somebody editing Wikidata. The consequence: it cannot tell whether a QID is the *right* item (e.g. the item of another edition of the same work) — that stays a manual check, step 2 of the new-dictionary checklist — nor whether a dictionary's domains are still the ones Wikidata gives it: that is `make check_domains`. The script is stdlib-only on purpose, so CI runs it with plain `python3`.

Existing violations are recorded in [arabterm/scripts/validation_baseline.json](arabterm/scripts/validation_baseline.json) (term ids / `name_tech` slugs per check, plus `exempt` for whole dictionaries such as `al_mawrid_al_hadeeth`, which has no Arabic column). The baseline is a ratchet: a violation not in it fails, and so does a baseline entry that is no longer a violation — after fixing data, run `make validate_update_baseline` and commit the shrunken file. Never use `validate_update_baseline` to silence a new violation that is a real data error; fix the data instead.

[`.github/workflows/validate-db.yml`](.github/workflows/validate-db.yml) runs `make db` + `make validate` on every pull request that touches `arabterm.db.gz`, the script, the baseline or the legacy slugs.

### Downstream notification

[`.github/workflows/notify-wikitermbase.yml`](.github/workflows/notify-wikitermbase.yml) fires only when `db/mariadb/arabterm.sql.gz` changes on `main`. It uses the `WIKITERMBASE_DISPATCH_PAT` secret to dispatch an `arabterm-data-updated` repository_dispatch event to `forzagreen/wikitermbase`, which auto-opens a PR there. The event carries what that PR needs to say what it is for: the commit SHA, the message of the head commit (it becomes the PR title and description, so the squash-merge message of a data PR is worth writing well), and a Markdown summary of the data changes produced by [arabterm/scripts/summarize_changes.py](arabterm/scripts/summarize_changes.py), which compares `arabterm.db.gz` before and after the push (dictionaries added / removed / changed, domains added / removed / renamed and the dictionaries whose domains changed, terms added / removed / modified per dictionary). The summary step is best effort (`continue-on-error`): the dispatch is sent even if it fails. SQLite-only changes do *not* trigger the notification — if you intend to publish a data change, regenerate **both** dumps.

### Hugging Face mirror

[arabterm/scripts/export_hf.py](arabterm/scripts/export_hf.py) (`make hf_export`) writes a fourth derived view into the gitignored `hf/` folder: `data/terms.parquet` (one row per term, with the dictionary's `name_tech` joined in as `dictionary`), `data/dictionaries.parquet` (with the slugs of the dictionary's domains as the list column `domains`), `data/domains.parquet`, and a dataset card `README.md` rendered from the template [arabterm/scripts/hf_dataset_card.md](arabterm/scripts/hf_dataset_card.md) (`string.Template`, so a literal `$` in the template must be written `$$`). `make hf_push` uploads it to <https://huggingface.co/datasets/forzagreen/arabterm> with `HF_TOKEN` from `.env`. [`.github/workflows/publish-huggingface.yml`](.github/workflows/publish-huggingface.yml) does the same on every push to `main` that touches `arabterm.db.gz`, the script or the template, using the `HF_TOKEN` repository secret; its `workflow_dispatch` is for republishing by hand. Both need the `hf` extra (`pyarrow`, `huggingface_hub`), installed by `make init`; the dump pipeline does not depend on it. If you change the schema, update the column tables in the card template too, and the pyarrow schemas in the script. The card's numbers and its Domains and Dictionaries tables are rendered from the database at export time, never edited by hand.

### Website

[website/](website/) is an [Astro](https://astro.build/) static site (deployed to <https://forzagreen.github.io/arabterm/>) that reads `arabterm.db` at build time (the gh-pages workflow runs `make db` first, since the unpacked file is not in the checkout) via `better-sqlite3` and emits one HTML page per dictionary (paginated 1000 terms / page) plus a per-dict JSON download. It's a third derived view of the DB alongside the SQLite and MariaDB dumps — no JSON is committed.

The home page lists the dictionaries with their domains ([DictionaryTable.astro](website/src/components/DictionaryTable.astro)): a «المجال» column of tags, and a menu above the table that narrows the list to one domain. A tag does the same, and so does `?domain=<slug>`, which is where the tags of a dictionary page link. The filter takes rows out of the table rather than hiding them (the striping of every other row would break) and composes with the column sort. The per-dictionary JSON carries the domains too.

The «الجديد» button in the header ([WhatsNew.astro](website/src/components/WhatsNew.astro)) tells returning visitors what is new, once: the panel opens by itself when there is unseen news and closing it marks the news seen, in `localStorage` (`whatsNew`: feature ids and largest dictionary id — nothing is sent anywhere). Dictionaries added since the last visit are detected from the dictionary ids built into every page (`getDictionaryIndex()` in `db.ts`), so a new dictionary announces itself on the next deploy. Features are the hand-written `FEATURES` list in [whatsNew.ts](website/src/lib/whatsNew.ts): add an entry (stable `id`, date, plain Arabic for a non-technical reader, optional `media` animation) only for something a visitor of the site notices — never dependency or build changes — and prune entries after a few months. A first visit records the state silently. The same mechanism exists in wikitermbase with its own list.

Legacy unprefixed URLs from the original Angular site (e.g. `/water_engineering/`) are preserved as static HTML redirects to the canonical `name_tech` URL (`/at_water_engineering/`). The legacy slug list lives in [website/src/lib/legacy-slugs.json](website/src/lib/legacy-slugs.json) (`LEGACY_SLUGS` in `db.ts`) — never remove a legacy slug from this list, even if its underlying dictionary changes. When a published dictionary is renamed, add its old slug to `RENAMED_SLUGS` in `db.ts`, so that the old URL (and the legacy one that led to it) redirects to the new page. Do not give a new dictionary one of these slugs either: its page and the redirect would have the same path. If it happens, the dictionary wins (no redirect is emitted) and its page links to the `at_` dictionary the old URL led to. `make validate` fails on such a dictionary; the one accepted case, recorded in the baseline, is `meteorology` (Iraqi Academy), which the user chose to keep rather than rename.

[`.github/workflows/gh-pages.yml`](.github/workflows/gh-pages.yml) runs `npm run build` inside `website/` on every push to `main` and uploads `website/dist/` to GitHub Pages.

## Conventions

- Adding a new dictionary — full checklist:
  1. **Back up first**: `cp arabterm.db arabterm.db.bak` (gitignored). A botched insert into the canonical SQLite is the only real failure mode here.
  2. **Resolve the Wikidata labels** if the dictionary has a QID — fetch `https://www.wikidata.org/wiki/Special:EntityData/<QID>.json` and use the official `ar`/`en`/`fr` labels. Append the publication year in parentheses to `name_arabic` to match the existing series (e.g. `... (2020)`). Wikidata sometimes uses ALL CAPS or typos in the English/French labels — match the style of existing entries (sentence case for French, no typos).
     For a paper dictionary, also take its archive.org scan from the "full work available at URL" (P953) statement and the offset from that statement's "file page offset" (P8330) qualifier, into `archive_org_url` (bare item URL: drop any `/mode/…`, keep the file path of a multi-volume item) and `page_offset`. Printed page `p` is then `<archive_org_url>/page/n<p + page_offset - 1>/mode/1up`, which is the link wikitermbase and the Cite Q module on ar.wikipedia build. Without P8330, infer the offset from the scan's OCR (`<book>_hocr_searchtext.txt.gz` + `_hocr_pageindex.json.gz`): for each term, the 0-based scan page `n` whose text contains its English form votes for `n - page + 1`; take the mode, and add it to Wikidata as the P8330 qualifier. A scan that drifts by a few pages (missing or extra sheets) gets the dominant offset — near the right page is good enough. `page` holds the *printed* page: a multi-volume work whose volumes each start at page 1 must not be numbered continuously.
  3. **Pick a `name_tech` slug**: follow the existing series naming. The 2020 educational series uses `topic_NN` (e.g. `educational_supervision_47`); older ArabTerm-website entries use the `at_` prefix (e.g. `at_water_engineering`). `samples/NN_topic_…/` folder names flip to `topic_NN` slugs.
  4. **Insert** the `dictionary` row (set `nbr_entries` to the actual row count) **and** the `term` rows in a single SQLite transaction. Pre-check that the slug and `wikidata_id` aren't already taken, and that the slug is not in `website/src/lib/legacy-slugs.json`. Use the `Dictionary.id` returned by `lastrowid` as the `term.dictionary_id`.
  5. **Give it its domains**: `make sync_domains` reads P921 ("main subject") of the new item and links the dictionary to the matching domains (see "Domains"). If the item has no P921 yet, ask the user to set it on Wikidata; if its value is new here, ask the user whether it becomes a domain (then pass its names with `args='--domain …'`) or is ignored (`args='--ignore …'`). `make validate` fails on a dictionary without a domain.
  6. **Run `make regenerate_dumps`** — it starts with `make validate`, so a term without Arabic/English, a wrong `nbr_entries`, a duplicate QID or a missing domain stops it before any dump is written. That single target now also rewrites the Dictionaries table in `README.md`. Commit the resulting `arabterm.db.gz`, `db/sqlite/arabterm.sql.gz`, `db/mariadb/arabterm.sql.gz`, and `README.md` together (plus `validation_baseline.json` if it changed). `arabterm.db` is gitignored and is never committed. The website will pick up the new dictionary automatically on the next deploy.
  7. Per the user's `feedback_conventional_commits` memory: branch `feat/...`, commit `feat: ...`.
- The repo contains large notebooks (`V2.ipynb`, `MigrateDB.ipynb`, etc.) and scratch directories (`playground/`, `samples/`) used for historical scraping/ingestion. They are not part of the published pipeline — don't edit them as part of routine changes.
- Python 3.10+, SQLAlchemy 2.x style (`Mapped[...]`, `mapped_column`).
