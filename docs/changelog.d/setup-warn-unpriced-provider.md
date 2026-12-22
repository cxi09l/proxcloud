### Upgrade notes

- **Catalog and pricing may change from Done to Needs attention** (#1124), even when private plans or engine-specific
  rules cover all customers. Go-live is unaffected. Check existing rates before adding a paid rule: it also charges
  matching earlier usage in the open billing cycle (`docs/onboarding.md`, `docs/api.md`).

### Added

- **Platform setup warns about missing public prices** (#1124). Catalog and pricing flags each Kubernetes, database
  or object storage provider without an unfiltered base price on an enabled public plan. Only disabled providers
  are skipped. A base price of 0 clears the warning for an intentionally free service
  (`internal/platform/admin/setupstatus.go`, `test/integration/admin_setup_status_test.go`,
  `web/admin/src/docs/content/platform-admin/platform-setup.md`).
