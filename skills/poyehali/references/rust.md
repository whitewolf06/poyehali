# Rust

Use this profile when the project uses Rust or the user selects it. Add the [native desktop guidance](native-desktop.md) for an installed desktop UI. Keep the project's package layout, toolchain, runtime, and error conventions.

## Rules for the project

- Map the relevant Cargo packages, crate targets, and entry points to their responsibilities. Keep argument parsing, UI events, and protocol handling at their respective boundaries. When several entry points perform the same operation, identify the shared implementation and its I/O boundary.
- A small project can use one package with a library and multiple binaries. Use modules and visibility to express ownership. Introduce a separate crate, workspace, trait, or additional layer when a concrete consumer or dependency boundary warrants it. Apply the [size and responsibility review](documents.md#review-size-and-responsibility) within the existing layout. Clippy's [too_many_lines](https://doc.rust-lang.org/clippy/lint_configuration.html#too-many-lines-threshold) measures functions and methods separately.
- Name the owner of mutable state and the operations allowed to change it. Use distinct types for identifiers that could be confused and enums for meaningful alternatives. Preserve public contracts and saved formats. When a format uses legacy keys or numeric positions, map them explicitly to stable domain identifiers and check existing data still loads correctly.
- Validate external inputs. Review indexing and other potential panics against the bounds and invariants the code actually guarantees. Propagate or handle failures where the caller can act on them. Check that errors, including background failures, retain useful context and never disappear silently.
- Identify who releases resources on success, error, and cancellation. For owned child processes, define how to stop them and collect their exit status. Dropping a standard [Child](https://doc.rust-lang.org/std/process/struct.Child.html) handle leaves a running process alive.
- Where `unsafe` or FFI is used, keep the boundary small. State the safety conditions and how callers or wrappers uphold them, including who allocates and frees shared buffers and how long callbacks remain valid.

See [packages, crates, and modules](https://doc.rust-lang.org/stable/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html), [type safety](https://rust-lang.github.io/api-guidelines/type-safety.html), and [FFI](https://doc.rust-lang.org/nomicon/ffi.html).

## Optional Rust Desktop review levels

Preserve existing project limits. Where the choice is open, offer this alternative in the Rust desktop setup preview when inline tests or declarative UI account for much of the code. Keep the [general levels](documents.md#review-size-and-responsibility) unless the user opts in. Record the selected levels and affected Rust desktop modules in the project's coding standards. Reuse that choice on later runs. Keep CLI targets, shared libraries and web code on their own rules.

| Physical lines per file | Review |
| --- | --- |
| Up to 499 | Review correctness and responsibility as usual. |
| 500–999 | On substantial changes, check whether the parts still change together. |
| 1000–1499 | Review the architecture. Trace state ownership, system calls and background task lifetimes. Identify logic that can be tested without opening a window. |
| 1500+ | Also explain why the module belongs together and what a split would cost, or extract an independent component within scope and verify behavior. |

These are optional project guidelines. Keep the general counting and scope rules. Include inline tests and declarative UI (such as GPUI layout) in the total and explain their contribution. Exclude generated code and data-only files. Review complex functions at any size. A threshold alone never requires a split. For example, keep related settings controls and animations together while separating calculations from file reads when that makes them independently testable.

## Checks and setup by mode

For rules mode, derive commands and working directories from the relevant `Cargo.toml`, lockfile policy, toolchain files, Cargo configuration, scripts, and CI. Record applicable platforms, features, required tools, and project constraints. For a new Cargo project, consider `cargo fmt --check`, `cargo check`, `cargo clippy`, and `cargo test`. Use `cargo build` when linking or a runnable artifact matters. Select packages, targets, [feature combinations](https://doc.rust-lang.org/cargo/reference/features.html), lockfile flags, and lint severity from project requirements. Keep machine-specific blockers in the run report.

Keep [unit tests](https://doc.rust-lang.org/book/ch11-03-test-organization.html) close to the code when that fits the project. Exercise public contracts separately. Identify integration checks that need real tools or services and give them isolated inputs. Document which checks can run without those dependencies.

For configs mode, reuse existing tooling and configure only agreed checks with meaningful targets. In an empty project, leave source-dependent checks planned. Avoid creating a targetless package manifest, dummy source, or passing placeholder tests to satisfy a job.

For app mode, use the selected targets and verify one observable result. For a CLI, run a deterministic input and check output and exit status. For a library, test a public operation through its consumer-facing interface. For a desktop app, verify the UI scenario in the desktop guidance. Use the project's existing commands where available.
