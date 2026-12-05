# Purpose

Own the supervisor executable and its process lifetime.

## Ownership

- `easy-service/main.go` wires configuration, prerequisite validation, persisted state, image preparation, controller, proxy and shutdown.
- `easy-service/cli.go` implements the same binary's `status`, `redeploy`, `restart`, `kill-draining`, `config` and help commands through the supervisor's Unix socket; CLI dispatch precedes configuration loading and sandbox validation.
- Internal `__runtime` invocations read an inherited private descriptor, drop real credentials and prevent privilege escalation before executing PRoot; the guest re-exec closes the descriptor and replaces its environment.
- `runtimeAdapter` bridges the sandbox implementation to the supervisor runtime contract.
- `easy-service/real_test.go` owns opt-in checks with actual Git/OCI/PRoot/Linux UID execution: BusyBox lifecycle, HOME/tmp setup persistence above 64 MiB, Docker DNS, overlapping ports, bad candidates, memory/orphan cleanup, and an ordinary Go-image build with image PATH and explicit HOME.
- Lifecycle policy belongs to `internal/supervisor`; isolation belongs to `internal/sandbox`.

## Local Contracts

- Fail startup if root/PRoot prerequisites or restart reconciliation fail.
- Runtime adapters pass the selected cached image root, commands and environment to the runtime owner; sandbox owns PORT allocation and shared-network endpoints.
- Check configured mount sources before preparing the image and pass the immutable mount list to the candidate runtime.
- Keep runtime process lifetime separate from polling/signal cancellation. On shutdown, stop accepting HTTP requests while the engine drains/stops instances; engine completion bounds frontend shutdown, including slow clients. Honor configured drain and bounded sandbox-stop time.
- Propagate fatal owner errors to the process; keep transient image/revision failures retryable through their owning subsystem.
- Use `State.Recoverable` for prior revision recovery; both configured Git source and runtime image must match. Cached image recovery depends only on the runtime image.
- Supply immutable candidate Git/image/runtime settings through Controller.Configure. Resolve images lazily through the controller so initialization failures keep show/set/apply available. Initial recovery tries the accepted cached digest before registry access and supplies saved sandbox identity to the engine. Reuse the current digest on app-only applies. Collect stale caches only after usable selection; log cleanup failures.
- Bind the private control socket before reconciliation or image preparation, refusing a second live supervisor for the same DATA_DIR before it mutates owned state. Status/show remain available during candidate work; initialization and actions run in the controller.
- Actions use the existing serialized controller; CLI requests do not own sandbox or watcher lifetime.
- The CLI uses DATA_DIR (default /data), reports action failures with a nonzero exit status, and prints status without exposing Git credentials or application environment. Explicit config show prints managed values; set requires NAME=value batches and rejects malformed batches before sending them, unset restores defaults, and apply durably submits staged changes and returns acceptance with an ID. `config apply --wait` waits through deployment and drain, returning failure for a rejected or superseded submission; disconnecting that CLI does not cancel submitted work.
- Status includes running/queued apply IDs and the last result/error; acceptance is distinct from successful deployment.
- Status reports active app CPU/RAM and lists setup, candidate and draining instances during overlap; show not running without an active instance and unavailable on sampling errors.
- Show and successful set output sorted NAME=value lines without headings, quoting/escaping whitespace, quotes and backslashes to keep each value on one physical line. Set without arguments reads that format from stdin, decodes quoted values without shell expansion, accepts blank lines/CRLF and rejects malformed, duplicate, unreadable or oversized input before sending the batch. Argument values remain literal after normal shell parsing.
- Boot first with Docker defaults plus accepted CONFIG_DIR overrides; load only directory defaults before saved overrides so an overridden invalid Docker value cannot block startup. Missing Git/run settings keep the CLI available.
- Create /data, /config and /logs as private root-owned directories in the image; require no Dockerfile VOLUME or default Compose volume mapping.
- Wire one log manager to setup/running instance output; lifecycle events log names/identity, never configuration values.

## Work Guidance

- Trace main, HTTP shutdown and engine shutdown together when changing cancellation.
- Do not add caller-specific recovery or isolation fallbacks.

## Verification

- `go test -race ./cmd/easy-service` checks reconciliation error propagation.
- `TestCLICommandsOverUnixSocket` checks CLI command methods, readable status, argument validation, action failures and missing-supervisor errors without requiring deployment configuration.
- `TestConfigTextRoundTrip` checks exported values through stdin import and durable staging over a real control socket, including quoting, whitespace, newlines and literal shell syntax.
- `TestExistingControlOwnerPreventsReconciliation` checks that a second supervisor cannot reach state reconciliation or replace the existing live control socket.
- `make check` covers wiring and cross-package contracts.
- As root with the documented tools, build a public static test binary: `CGO_ENABLED=0 go test -c -o /tmp/easy-service-tests ./cmd/easy-service`, then `/tmp/easy-service-tests -test.run 'TestReal(RuntimeLifecycle|GoImageEnvironmentAndSetup)' -test.timeout 10m -test.v -real-runtime`.
- TestRealConfigurationCLIAndRestart uses a built EASY_SERVICE_REAL_BINARY with port-80 access to exercise empty-container status/CLI setup, real app output and startup errors in console/retained logs, pending/accepted restart persistence, asynchronous acceptance, queue coalescing during drain, draft isolation, bad candidates, rejected setup exits hidden by successful descendants, urgent retirement kill and live log-policy trim.
- Real runtime helpers must be statically linked and executable through their parent directories. Build optional tests with CGO_ENABLED=0 and go test -c -o /tmp/easy-service-tests, then run that executable with -real-runtime. Production Docker builds already use CGO_ENABLED=0.

## Child DOX Index

No child docs. This contract covers `easy-service/`.
