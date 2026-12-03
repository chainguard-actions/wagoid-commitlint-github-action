<!-- markdownlint-disable -->

# Hardening Report: wagoid--commitlint-github-action/v6.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wagoid--commitlint-github-action/v6.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: docker://wagoid/commitlint-github-action:6.2.0`. Pin to an immutable digest (e.g. docker://wagoid/commitlint-github-action@sha256:<digest> # 6.2.0).

Locations:

- `action.yml:38`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 0d069dc..0c96408 100644
--- a/action.yml
+++ b/action.yml
@@ -35,7 +35,7 @@ outputs:
     description: The error and warning messages for each one of the analyzed commits
 runs:
   using: docker
-  image: docker://wagoid/commitlint-github-action:6.2.0
+  image: docker://wagoid/commitlint-github-action:6.2.0@sha256:e8c10d30bdd216f48bbc2a8479a000a248b072cd71cdb9900b940fee5e70c775
 branding:
   icon: check-square
   color: blue

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://wagoid/commitlint-github-action:6.2.0@sha256:e8c10d30bdd216f48bbc2a8479a000a248b072cd71cdb9900b940fee5e70c775 (digest from registry lookup; matches prior harden). Kept the docker:// scheme and the inline tag.

