# Clip Embed Editor

A full copy of the Claude artifact "Clip Embed Editor"
(https://claude.ai/artifact/HtzXgrzehXuUbBgAc8npVo), taken 2026-12-02.

| Path | What it is |
| --- | --- |
| `index.html` | The published page, exactly as the artifact serves it (version `1796226297-d970`). |
| `artifact.json` | Publish settings: runtime contract and declared capabilities (assets, db, downloads, mcp, tts). |
| `data/clips/*.json`, `data/groups/*.json` | The page's shared database: one file per document, named by document id. |
| `assets/` | Every file in the artifact's asset store, named `<asset id>.<ext>`. Clips reference them by id (`thumbHd`, `thumbTall`, `quoteBg`); the page loads them from `/_blob/<asset id>`. |
| `scheduled-task/fill-clip-details.md` | The prompt of the "Fill clip details" scheduled task the page fires after a clip is saved. |

## Notes

- The page depends on the Claude artifact runtime (`window.claude.use(...)`) for its
  database, asset store, downloads, text-to-speech and the scheduled task. Opened as a
  plain file it has none of those; the page's own "Download this whole page" button
  produces a self-contained copy that works outside Claude.
- `index.html` still points at the original scheduled task id
  (`trig_01N1vTexeianeqJ9FEWMuFB2`), whose prompt targets the original artifact.
- Some assets are byte-identical duplicates stored under different ids; all are kept so
  every id resolves.

## Copy artifact

A separate artifact was published from this repo's `index.html`:
https://claude.ai/artifact/HedjaCXL87WSRi2zFN3Jnu. Its assets are copies with new ids;
`copy-asset-id-map.json` maps each original asset id to the copy's id, and the copy's
database holds `data/` with those ids substituted.
