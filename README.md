# factory-tenant-export

Use this repository to see what a tenant of an agentic software factory holds, and what the factory does for it. It is the reference tenant of [PaulDuvall/factory](https://github.com/PaulDuvall/factory): one app, checked, built and attested by that factory's pipeline.

## What it holds

| Path | What it is |
|---|---|
| `src/`, `test/` | The export app: a Lambda that turns up to 10,000 table rows into a CSV file within half a second, per `specs/SPEC-014-export-latency.md` |
| `specs/` | The app's signed spec, the list of protected paths and the dependency exceptions |
| `tenant.json` | The manifest: where the specs are, what an agent may edit, the check commands and thresholds, the build and the deploy |
| `.github/workflows/factory.yml` | The caller workflow, which pins the factory release |
| `infra/sandbox/` | The app's sandbox resources: the Lambda, its role and boundary, its log group and the `export_jobs` table |
| `approvers.txt` | The keys whose signed commits may change a protected path |
| `allowed-deps.txt` | The dependencies the app may install |

## The factory release it pins

`factory.yml` calls the factory's `verify.yml` at commit `51ae9db`, the factory's release `v0.1.0`. The pin is a protected path, so moving it needs an approver-signed commit.

## What runs on each push

Every push to `main` or `candidate/**` runs three jobs:

1. `checks`: the factory's `verify.yml` runs the manifest's checks against the pushed commit.
2. `build`: compiles the app into `dist/function.zip`.
3. `attest`: signs build provenance for that zip.

Nothing deploys yet. `tenant.json` sets `deploy` to `none`. The tenant deploy has been on hold since 2026-12-15, and it needs the factory's admission work, backlog item `factory-vrf` there.

## Changing it

- A producer delivery, an agent's work on a signed task, may change only `src/` and `test/`, the manifest's `edit_scope`. The factory's producer refuses a change outside it.
- Each path in `specs/protected-paths.txt` needs a commit signed by a key in `approvers.txt`.

## How it maps to the reference architecture

The factory is the reference implementation of the [Agentic Factory Reference Architecture](https://github.com/PaulDuvall/agentic-factory-reference-architecture) 0.1.0. [This repository's conformance file](https://github.com/PaulDuvall/agentic-factory-reference-architecture/blob/v0.1.0/conformance/factory-tenant-export.yaml) records how it fills each slot at commit `40fbd97`. It fills 21 of the 49 MUST slots. 22 slots take the factory's status, because the factory's workflows fill them for this repository.

## License

MIT. See `LICENSE`.
