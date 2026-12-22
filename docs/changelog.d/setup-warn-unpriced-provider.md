### Added

- **Platform setup warns about missing public prices** (#1124). The optional Managed services step flags each public
  Kubernetes, database or object storage provider without a matching rule on an enabled public plan. Go-live stays
  available. A rule added later also charges earlier usage in the open billing cycle
  (`internal/platform/admin/setupstatus.go`, `test/integration/admin_setup_status_test.go`, `docs/onboarding.md`,
  `docs/api.md`).
