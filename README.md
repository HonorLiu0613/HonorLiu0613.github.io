# Honor Liu — Personal Website

A Jekyll academic homepage with a profile sidebar, a year-by-year blog archive, and a direct link to the CV PDF. The layout follows [Chunkit Lau's AcademicPages site](https://chunkitlau.github.io/).

| Section | Source | URL |
| --- | --- | --- |
| About me and news | `_pages/home.md` | `/` |
| Blog Posts | `_pages/notes.html` | `/notes/` |
| Experience | `_pages/experience.html` | `/experience/` |
| CV PDF | `files/cv.pdf` | `/files/cv.pdf` |

## Editing and synchronizing notes

Obsidian is the main writing environment. Website Note Sync supports manual synchronization
of public Markdown notes in either direction between the vault and local `_notes/` files.
Concurrent changes require an explicit version choice, and touched notes are backed up.
Only notes with `publish: true` are exported; unpublished collection documents are excluded
from generated article routes. Public Git history is independent of this flag.

The desktop plugin is installed in the Obsidian vault. Click its refresh ribbon icon or run
**Website Note Sync: 预览并同步公开笔记**, review the plan, then synchronize.
It regenerates native Obsidian article HTML, linked assets, scoped Border styles, and the local
Jekyll build. Version 1.2.0 also provides a Git publication preview: inspect all website changes,
edit the commit message, then commit and push with the installed Git credentials. Sync opens
this preview by default; pushing requires clicking its button. Website-side Markdown edits must be synchronized
before building; a stale-render check prevents publishing cached old article bodies.

Settings provide Obsidian → website, website → Obsidian, and bidirectional modes, with
destination-change protection. Commands can sync only the current note or add missing
publication properties. The included Templater template is installed as
`99-模板/website-note.md` in the vault and keeps new articles unpublished by default.

See the [Chinese usage guide](docs/note-sync.md) for settings, publication flags, conflicts,
classification, attachments, and backups. Binary attachments are maintained in Obsidian and
exported to the website; their contents are not merged bidirectionally.

## Source map

- `_notes/`: editable public Markdown; stable `web_id` and English `web_slug` link both copies.
- `_includes/rendered-notes/`: generated native article HTML; do not edit directly.
- `assets/notes/<slug>/`: generated linked attachments with content hashes.
- `_experience/`: experience articles; `_data/experience.yml` supplies the timeline.
- `_data/navigation.yml`: the Blog Posts and direct CV links.
- `_config.yml`: the name, profile photo, bio, and contact details.
- `_includes/profile-sidebar.html`: the shared profile sidebar.
- `assets/css/site.css`: homepage, blog archive, and shared navigation.
- `assets/css/reading.css` and `assets/css/border.css`: article layout and Obsidian Border typography. `assets/js/site.js` supplies the article outline and code controls.
- `tools/website-note-sync/src/`: desktop plugin sources. Run its `build.py` to bundle `main.js`.
- `docs/migration.md`: old article names and redirects.
- `docs/homepage.md`: homepage editing and new article instructions.

Blog Posts automatically lists notes with `publish: true`, grouped by publication year and ordered newest first. Use the existing Obsidian workflow, or add a standalone Markdown file to `_notes/` with `title`, `date`, and `publish: true`. The [editing guide](docs/homepage.md) includes both routes. The native renderer preserves Markdown structures, and math uses the locally hosted MathJax bundle.

## Local build

Requires Ruby and Bundler. The current local environment uses Ruby 4.0.

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

After syncing notes, open `http://127.0.0.1:4000`, or check the production build:

```sh
bundle exec jekyll build --trace
python scripts/check-site.py _site
```

`_site`, root `vendor`, `node_modules`, and `.jekyll-cache` are generated local directories.
`assets/vendor` is a public browser runtime directory and must remain in Git.
Plugin sources, documentation, and validation scripts are excluded from generated output.

## Deployment and attribution

`.github/workflows/pages.yml` builds and deploys with GitHub Actions. Select **GitHub Actions**
under repository **Settings → Pages → Build and deployment**. Push reviewed source changes
to the default branch, or dispatch the workflow manually. Standard Pages safe builds do not
execute the custom math and render-validation plugins.

This site began with Academic Pages / Minimal Mistakes. Its original MIT license remains
in `LICENSE`. The current layouts and scoped styles replace the previous template stack.
