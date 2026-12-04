# doc2vec (fork)

Fork of [kagent-dev/doc2vec](https://github.com/kagent-dev/doc2vec). It adds the OpenRouter reranker and builds a controller image that runs in a homelab Kubernetes cluster. Build and test commands are in `package.json`.

## Tests

On Node 24 the suite only runs with:

```sh
npx vitest run --execArgv=--liftoff-only
```

## Upstream

- `upstream` points to kagent-dev; its push URL is `DISABLED`. Never push, tag or open PRs or issues there.
- A fix meant for upstream goes on a branch from `upstream/main`, cherry-picked without the fork's CI commits.
- Bring upstream in by merging `upstream/main` into `main`.

## Releases

- Nothing is published to npm. `.github/workflows/tag.yaml` builds both images on every pull request without pushing them. A tag, or a manual run with a version, pushes them; only a tag makes a GitHub release.
- Tags are `v<upstream version>-rerank.<n>`, e.g. `v2.18.1-rerank.1`. Never reuse an upstream tag such as `v2.18.1`: upstream already has them.
- The workflow drops the leading `v`, so `v2.18.1-rerank.1` builds `ghcr.io/jdavid77/doc2vec/controller:2.18.1-rerank.1` and `ghcr.io/jdavid77/doc2vec/mcp:2.18.1-rerank.1`.
- The controller image is the root `Dockerfile`, target `runtime` (amd64 only). The MCP image is `mcp/Dockerfile` (amd64 and arm64).

## Gotchas

- A page and its `#fragment` URLs produce chunks with the same `chunk_id`. Deletes must match on the URL as well as the id, or removing the duplicate deletes the real page. `removeObsoleteChunksSQLite` does this; `removeObsoleteFilesSQLite` still deletes by id only.
- The crawler skips URLs that look like file names, so a page path ending in something like `/1.0` is never indexed.
