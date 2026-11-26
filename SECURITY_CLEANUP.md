# Security cleanup status

This educational repository contains historical lab material. Private key and shared-secret files identified in the current tree have been replaced with non-secret placeholders. This updates the current tree only; the original blobs may still be recoverable from Git history, forks, cached copies, or clones.

## Required follow-up

- Treat every historical key or shared secret as exposed. Do not reuse it.
- If any certificate or key was used outside a disposable lab, revoke/replace it at its issuing system and update dependent lab certificates locally.
- Generate new lab-only credentials locally. Do not commit generated private keys or shared secrets.
- To purge historic blobs, rewrite repository history and coordinate a force-push with collaborators; local clones and forks must be recloned or cleaned separately. This repository's current editing channel cannot perform that history rewrite.
- Review GitHub secret-scanning alerts and any fork or cached copy independently.

No scan can guarantee a repository is invulnerable. Continue using isolated lab environments and least-privilege credentials.
