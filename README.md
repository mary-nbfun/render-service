# render-service

Generic HTML-to-MP4 segment rendering on GitHub Actions, powered by
[givemotion](https://www.npmjs.com/package/givemotion).

## How it works

- Each segment is a self-contained HTML composition
  (`<project>/<segment>.html`, 1920x1080 by default).
- The `render` workflow renders one matrix job per segment on
  `ubuntu-24.04` with Node 24, ffmpeg and CJK fonts installed.
- Rendered MP4s are uploaded as workflow artifacts, retained 7 days.

## Usage

Trigger the workflow manually (Actions tab or `gh workflow run render.yml`)
with:

| Input | Meaning | Default |
| --- | --- | --- |
| `project` | Directory containing segment HTML files | `examples/demo` |
| `segments` | JSON array of segment names, without `.html` | `["seg01"]` |
| `quality` | `draft` / `standard` / `high` / `max` | `draft` |

Example:

```bash
gh workflow run render.yml \
  -f project=examples/demo \
  -f segments='["seg01"]' \
  -f quality=draft
```

Download results with `gh run download <run-id>`.
