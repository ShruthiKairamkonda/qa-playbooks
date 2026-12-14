# Flaky Test Triage
1. Quarantine with owner + expiry, never silent-delete
2. Cluster by failure signature; check timing, data, environment, order dependence
3. Fix root cause: explicit waits, isolated data, deterministic mocks
4. Re-enable after 20 consecutive green runs; track flake rate weekly
