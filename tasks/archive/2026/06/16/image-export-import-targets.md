# Add `image-export` / `image-import` Makefile targets

**Status:** done — implemented 2026-06-16
**Created:** 2026-06-13

## Goal

Add the OCI-image save/load convenience targets that **modelviewprojection** already has, so the built
image can be archived to a tar (to move it to an offline/air-gapped machine, or snapshot a known-good
build) and reloaded later without a rebuild. Part of standardizing this target pair across all the
container-template projects — see the "Makefile contract" in `~/.claude/CLAUDE.md`.

## Reference implementation

`modelviewprojection/modelviewprojection/Makefile` (the only project that had it as of 2026-06-13;
its copy hardcodes `podman`, lacks `.PHONY`, and doesn't gitignore the tar — fixed below):

```make
image-export: ## export the OCI image
	podman save $(CONTAINER_NAME) -o $(CONTAINER_NAME)-$(shell date +%m-%d-%Y_%H-%M-%S).tar
image-import: ## import the OCI image, "make image-import FILE=foo.tar"
	podman load -i $(FILE)
```

## Current state

`graphicalcontainer` has neither target. **Note its command variable is `PODMAN_CMD`** (not
`CONTAINER_CMD` like the other projects), and `CONTAINER_NAME = graphicsdemo`. Use `PODMAN_CMD` in the
targets to match the rest of this Makefile.

## Proposed targets

```make
.PHONY: image-export
image-export: ## export the OCI image to a timestamped tar in the repo root
	$(PODMAN_CMD) save $(CONTAINER_NAME) -o $(CONTAINER_NAME)-$(shell date +%m-%d-%Y_%H-%M-%S).tar

.PHONY: image-import
image-import: ## import an OCI image tar: make image-import FILE=foo.tar
	$(PODMAN_CMD) load -i $(FILE)
```

## Notes / decisions

- **Gitignore the artifacts:** add `$(CONTAINER_NAME)-*.tar` (i.e. `graphicsdemo-*.tar`) — or `*.tar` —
  to `.gitignore`; exported tars are large and must never be committed.
- **No `image` prerequisite by default** (so `save` errors cleanly if nothing's built rather than
  triggering a rebuild); add `image-export: image` if you'd prefer auto-build.
- **Nested podman:** `save`/`load` start no container → no `--cgroups=disabled`, runs fine nested.
- **`image-import` requires `FILE=`** — `make image-import FILE=graphicsdemo-06-13-2026_12-00-00.tar`.
- **Consistency aside (optional, out of scope):** this project uses `PODMAN_CMD` while the rest of the
  family uses `CONTAINER_CMD`. If you ever want to unify the naming, that's a separate cleanup — these
  targets just follow the local convention.

## Acceptance

- `make help` lists `image-export` and `image-import` with `##` descriptions.
- `make image-export` writes `graphicsdemo-<timestamp>.tar`; `make image-import FILE=…` reloads it.
- The exported tar pattern is gitignored.
