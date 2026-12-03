<!-- markdownlint-disable -->

# Hardening Report: wagoid--commitlint-github-action/v6.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wagoid--commitlint-github-action/v6.2.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag rather than a SHA digest: `image: docker://wagoid/commitlint-github-action:6.2.1`. Anyone who can push to that tag can change the image that runs. Pin it to a digest instead, e.g. `docker://wagoid/commitlint-github-action@sha256:<digest> # 6.2.1`.

Locations:

- `action.yml:38`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 53835c6..ae9a11d 100644
--- a/action.yml
+++ b/action.yml
@@ -35,7 +35,7 @@ outputs:
     description: The error and warning messages for each one of the analyzed commits
 runs:
   using: docker
-  image: docker://wagoid/commitlint-github-action:6.2.1
+  image: docker://wagoid/commitlint-github-action:6.2.1@sha256:86a04e0a99128551a7555c269d2b675c3c85f61358cf7dd558f6b873b66f561a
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

Pinned runs.image to docker://wagoid/commitlint-github-action:6.2.1@sha256:86a04e0a99128551a7555c269d2b675c3c85f61358cf7dd558f6b873b66f561a (digest from lookup_container_digest, same as the previous harden), keeping the docker:// scheme and the tag inline.

