# open-design-image

Public, anonymously-pullable Docker images of [nexu-io/open-design](https://github.com/nexu-io/open-design) (Apache-2.0), built **unmodified** from upstream release tags using the upstream in-tree [`deploy/Dockerfile`](https://github.com/nexu-io/open-design/blob/main/deploy/Dockerfile).

```bash
docker pull ghcr.io/caonyx/open-design:latest     # latest upstream release
docker pull ghcr.io/caonyx/open-design:0.15.0     # pinned release
```

## Why does this exist?

The official image `ghcr.io/nexu-io/od` is currently **not anonymously pullable** — the GHCR package is private, which breaks the documented self-hosting quickstart (`docker pull` returns `unauthorized`). This is tracked upstream in [nexu-io/open-design#4645](https://github.com/nexu-io/open-design/issues/4645).

Until that is resolved, this repo's GitHub Actions workflow:

1. Checks the latest upstream release tag daily (`open-design-vX.Y.Z`).
2. Checks out the upstream source at that tag — **no patches, no additions, no credentials**.
3. Builds `deploy/Dockerfile` exactly as upstream CI would.
4. Publishes `ghcr.io/caonyx/open-design:<X.Y.Z>` and `:latest` (linux/amd64).

Once `ghcr.io/nexu-io/od` becomes publicly pullable, **prefer the official image** and treat this one as deprecated.

## Trust & provenance

- Build definition: [`.github/workflows/build.yml`](.github/workflows/build.yml) — small enough to audit in a minute.
- Every image is built in public GitHub Actions from a public upstream tag; the full build log is available under this repo's Actions tab.
- Nothing is layered on top of upstream. If you don't want to trust our builds, the same workflow is trivially forkable.

## License

Upstream open-design is Apache-2.0; these images redistribute its built form under the same license. This repo's own files are also Apache-2.0.
