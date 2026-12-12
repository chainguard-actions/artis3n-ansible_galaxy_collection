<!-- markdownlint-disable -->

# Hardening Report: artis3n--ansible_galaxy_collection/v3.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **artis3n--ansible_galaxy_collection/v3.1.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action (runs.using: docker) whose runs.image points to a mutable tag, not a SHA digest: `image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v3.1.0`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:45`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/artis3n/ansible_galaxy_collection:v3.1.0@sha256:5f9cf265dbde4c8ed872cbf443cb397fd72b01aebd896978553f13acdc23f19b, keeping the docker:// scheme and the tag inline.

