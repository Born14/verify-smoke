# verify-smoke

Smoke-test target for the Born14/verify Action.

Each PR opens against this repo's main branch and exercises the receipt-layer
Action against a small fixture set: one Kubernetes manifest, one Dockerfile,
one GitHub Actions workflow.

The Action is consumed at a specific commit SHA (NOT @v1) for pre-release
verification, then at @v1 after tag movement.
