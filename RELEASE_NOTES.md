# Drupal 11.4.14 — ReadyStack release `11.4.14-CE-ubuntu24.04-r4`

Generated 2026-12-08 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/drupal:11.4.14-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:6df5f1ae1e514e36a681c5764ee7b005b4da4073bed599b7099e694cd00e2e1d` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:12d66c98fa02a14297a16fafc5e0f52a8f583f0abeaff4cfe9866c273f9ab724` [`TARGET_DIGEST.txt`].
- **Upstream:** Drupal 11.4.14 built from source at `11.4.14` of https://github.com/drupal/recommended-project — upstream notes: https://github.com/drupal/recommended-project/releases/tag/11.4.14 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `www-data`.
- **Build:** `source-rebuild-php`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `11.4.14-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (11.4.14); ReadyStack rebuild.
- Drupal 11.4.14 is unchanged from the release this supersedes (11.4.14-CE-ubuntu24.04-r3); this release rebuilds it. Changes: libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-141595, UBUNTU-CVE-2026-139881, UBUNTU-CVE-2026-141595, UBUNTU-CVE-2026-141596, ...); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (UBUNTU-CVE-2025-5222, USN-9584-1); libpq5 moves from 16.15-0ubuntu0.24.04.1 to 16.16-0ubuntu0.24.04.1 (CVE-2026-116307, CVE-2026-116309, CVE-2026-116315, CVE-2026-116325, ...). Settings, ports and data volumes are those of 11.4.14-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-08)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `www-data` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/drupal:11.4.14-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Set DRUPAL_TRUSTED_HOSTS to the host names the site is reached by; without it Drupal accepts any Host header (its status report flags this) and generated links can point at a host an attacker chose.
- **Before exposing this service:** Port 8080 is plain HTTP: put a TLS-terminating reverse proxy in front and set DRUPAL_REVERSE_PROXY_ADDRESSES to its address.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:12d66c98fa02a14297a16fafc5e0f52a8f583f0abeaff4cfe9866c273f9ab724`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 4 of 4 use cases passed (6 authored, 4 kept in the suite; 2 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- 2 further authored checks were not exercised and are not counted above: 1 needed credentials the build's check does not have; 1 expected HTTP 200 from `/core/install.php`, which this image refuses to everyone with HTTP 403 by design (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-08).

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/drupal:11.4.14-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

