<!-- markdownlint-disable -->

# Hardening Report: artis3n--ansible_galaxy_collection/v3.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **artis3n--ansible_galaxy_collection/v3.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This is a Docker action, and runs.image points to a tag that can change rather than a SHA digest: `image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v3.0.0`. Whoever controls the registry can move the tag to a different image. Pin it to a digest instead, e.g. `docker://ghcr.io/artis3n/ansible_galaxy_collection@sha256:<digest> # v3.0.0`.

Locations:

- `action.yml:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 82aacf8..169ef13 100644
--- a/action.yml
+++ b/action.yml
@@ -42,7 +42,7 @@ inputs:
 runs:
   using: 'docker'
   # Takes ~3 minutes to build the container so speed up consumer invocations by using pre-built image
-  image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v3.0.0
+  image: docker://ghcr.io/artis3n/ansible_galaxy_collection:v3.0.0@sha256:21e7ed653601199e89895647854c47feee50d3edd97df05deccbc9e6a708d983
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

Pinned runs.image to docker://ghcr.io/artis3n/ansible_galaxy_collection:v3.0.0@sha256:21e7ed65...d983 (digest resolved via registry, matches prior harden), keeping docker:// scheme and tag inline.

