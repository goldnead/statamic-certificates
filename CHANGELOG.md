# Changelog

## 0.2.0 (2026-11-30)

### Fixed

- Revoking a certificate no longer ignores a failed delete of the stored PDF: `revoke()` still saves and announces the revocation, then throws, and revoking again retries the cleanup. `Certificates::revoke()` can now throw a `RuntimeException` for that case; the Control Panel shows an error message instead of the success one.
- A stored PDF that cannot be read or is empty is rendered again instead of being served as an empty download.
- A rendered PDF that cannot be stored is logged as an error instead of failing silently.
- An owner whose email address is empty or only whitespace is no longer sent a certificate mail. The warning log now also carries the certificate ID.

### Changed

- A certificate issued while no current brand can be resolved is still issued without a brand handle, but the case is now logged as a warning with the subject, the course and the exception.
- A certificate that fails to issue after course completion is logged as an error, naming `certificates:issue --backfill` as the way to issue it afterwards.

### Upgrading

- Minor, not patch: `Certificates::revoke()` can now throw a `RuntimeException`. Code that calls it outside the Control Panel and does not catch it will see that exception when the stored PDF cannot be deleted.
- No migration, no new config key. One new translation key (`revoked_cleanup_failed`) in `resources/lang/de/cp.php` and `resources/lang/en/cp.php`. The Control-Panel bundle is unchanged.

## 0.1.9 (2026-11-16)

### Changed

- The package download no longer contains `art/` and `MARKETPLACE.md` (`export-ignore`). No code change, no migration, no new config key.

## 0.1.8 (2026-10-21)

### Changed

- Compatible with statamic-courses 0.8 (`^0.8` added to the constraint). Nothing this addon reads has changed.

## 0.1.7 (2026-10-19)

### Changed

- Compatible with statamic-courses 0.7 (`^0.7` added to the constraint). Courses 0.7 only adds funnels-map edges; nothing
  this addon reads has changed.

## 0.1.6 (2026-10-18)

### Changed

- Compatible with statamic-courses 0.6 (`^0.6` added to the constraint). Courses 0.6 only adds a map provider for the funnels
  map; nothing this addon reads has changed.

## 0.1.5 (2026-10-18)

### Changed

- Compatible with statamic-courses 0.5 (`^0.5` added to the constraint). Courses 0.5 only adds lesson boxes; nothing this
  addon reads has changed.

## 0.1.4 (2026-10-17)

### Changed

- Settings: the addon now declares `settingsNavParent()` (`[section, name]` of its own Control Panel navigation entry). With statamic-brand-context 1.16 or newer its settings show as the sub-item "Einstellungen" under that entry; addons without a navigation of their own share one "Addon-Suite" page under Settings. Older brand-context versions ignore the method and keep the previous layout.

### Upgrading

- No migration, no new config key.

## 0.1.3 (2026-10-04)

### Changed
- Works with statamic-courses 0.4 (`^0.1 || ^0.2 || ^0.3 || ^0.4`). A course entry of kind
  `material` has no progress, so it never reaches the completion that issues a certificate.

## 0.1.2 (2026-09-24)

### Changed
- Works with statamic-courses 0.3 (`^0.1 || ^0.2 || ^0.3`).

## 0.1.1 (2026-09-23)

### Changed
- Works with statamic-courses 0.2 (`^0.1 || ^0.2`).

## 0.1.0 (2026-09-22)

First release.

First version.

### Added
- Certificates issued on statamic-courses' `CourseCompleted`, through `Certificates::issue()` and
  with `php artisan certificates:issue` (single, or `--backfill` from completed enrollments).
- Table `certificates_issued`: one certificate per learner and course via a unique index; learner
  name and course title snapshotted at issue time; revocation with date and reason.
- Non-guessable 20-character Crockford base32 code.
- PDF via dompdf, A4 landscape, per-brand template (issuer, logo, signature, signatory, accent
  colour, footer) through statamic-brand-context's settings layer; stored on a configurable disk,
  re-rendered when missing. Publishable Blade views.
- Public verification page `/certificates/verify/{code}` (valid, revoked, unknown; no difference
  between unknown and malformed codes; throttled) and an owner-only download route, both behind
  `CERTIFICATES_ROUTES_ENABLED`.
- Events `CertificateIssued` and `CertificateRevoked`; optional mail with the PDF attached.
- Antlers tags `{{ certificates }}` and `{{ certificates:for course="…" }}`.
- Control Panel screen "Certificates" with search and revoke, permission `manage certificates`.
- German and English translations.
- Issuer, signatory and brand handle frozen on the certificate; logo, signature image, colour
  and footer stay live.
- No certificate without a learner name (`LearnerNameMissing`, `CertificateNotIssued`), never the
  email address instead.
- `certificates:issue` runs in the course's brand (`brand-context.sites`) or `--brand`, needs a
  completed enrollment unless `--force`, and the backfill mails only with `--mail`.
- Revoked certificates are not rendered (`CertificateIsRevoked`) and a queued mail is dropped.
