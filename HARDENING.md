<!-- markdownlint-disable -->

# Hardening Report: artis3n--ansible_galaxy_collection/v2.12.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **artis3n--ansible_galaxy_collection/v2.12.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v2.11.0`. Whoever controls that tag can point it at a different image. Pin it to a digest instead, e.g. `docker://ghcr.io/artis3n/ansible_galaxy_collection@sha256:<digest> # v2.11.0`.

Locations:

- `action.yml:58`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index fbad54f..6fcc705 100644
--- a/action.yml
+++ b/action.yml
@@ -54,7 +54,7 @@ inputs:
 runs:
   using: 'docker'
   # Takes ~3 minutes to build the container so speed up consumer invocations by using pre-built image
-  image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v2.11.0
+  image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v2.11.0@sha256:5b3d08cf91d41e2090e72cf4e57d19b8b6c6a033aced59e00a185c2de1b71ef3
 branding:
   icon: 'box'
   color: 'purple'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/artis3n/ansible_galaxy_collection:v2.11.0@sha256:5b3d08cf91d41e2090e72cf4e57d19b8b6c6a033aced59e00a185c2de1b71ef3. I looked up the digest and it matches the one the previous harden used. The docker:// scheme and the v2.11.0 tag are kept as they were.

