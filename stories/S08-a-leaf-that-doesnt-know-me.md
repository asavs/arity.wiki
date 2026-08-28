---
story: S8
title: "A leaf that doesn't know me"
written_by: antigravity (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

**Kernel Context Initialized: `engine-leaf-9428`**
**Role:** Rust Backend Builder
**Brief Received:**
```
Task: Fix failing test `tests/path_resolver_test.rs::test_absolute_path_expansion` on Windows runner.
Repository: C:\Users\example\.gemini\antigravity-cli\scratch\services\config-service
Rules: 
1. Use std::path::PathBuf and Path for cross-platform correctness; do not hardcode separators.
2. Run test suite using `cargo test` before and after.
3. Keep changes minimal. Do not touch unrelated code.
```

**Work Log:**
The kernel initialized its workspace at `C:\Users\example\.gemini\antigravity-cli\scratch\services\config-service`. It executed `cargo test --test path_resolver_test` to reproduce the reported failure. The test runner output verified the bug:
```
thread 'test_absolute_path_expansion' panicked at 'assertion failed: `(left == right)`
  left:  `"C:\\Users\\example\\.gemini\\antigravity-cli\\scratch\\services\\config-service/config/settings.toml"`,
 right:  `"C:\\Users\\example\\.gemini\\antigravity-cli\\scratch\\services\\config-service\\config\\settings.toml"`'
```

The kernel inspected `src/resolver.rs` using local read tools. It found that the absolute path resolution logic used string interpolation with a hardcoded forward slash:
```rust
// Line 42
let full_path = format!("{}/{}", repo_root, relative_path);
```
To fix this, the kernel replaced the format-string approach with the standard library's `Path` joining utility:
```rust
// Refactored Line 42
let full_path = std::path::Path::new(repo_root)
    .join(relative_path)
    .to_string_lossy()
    .into_owned();
```
The kernel re-ran `cargo test --test path_resolver_test`. The output indicated success:
```
running 1 test
test test_absolute_path_expansion ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```
The kernel ran the full suite via `cargo test` to ensure zero regressions, confirming that all 14 unit tests passed. It staged the modified `src/resolver.rs`, ran `git commit -m "fix(resolver): use platform-aware path joining to resolve Windows path mismatch"`, and prepared its final telemetry.

**Kernel Report (First-Person):**
"I identified a platform-specific bug in `src/resolver.rs` where path construction relied on hardcoded string formatting (`{}/{}`). This caused tests to fail on Windows because of mismatched path separators. I replaced the formatting string with Rust's native `std::path::Path::join` construct, which correctly outputs backslashes on Windows and forward slashes on Unix. The local test suite has run successfully without regression, and the change has been committed to the repository."

## The machinery

The execution of `engine-leaf-9428` represents the extreme edge of memory tiering (Axiom 8). Its memory context contained strictly isolated task parameters: the file path of the failing test, the absolute local repository path, the compile errors, and the universal system instructions (git formatting conventions and target language standards). Excluded from this tier was any trace of Asa's biography, conversational history, project-wide high-level architectural goals, or even the fact that "Asa" is the user. The name "asas" appeared only as a substring in the absolute filepath `C:\Users\example\...`, processed by the bot as an inert string literal.

Excluding the user from this memory tier made the kernel significantly better. First, it maximized context efficiency; by omitting hundreds of thousands of tokens of biographical and conversational history, the model's processing was streamlined, minimizing latency. Second, it avoided conversational bias; a leaf bot that does not know the user will not write code designed to please their style or match their mood, nor will it attempt to converse or negotiate. It focuses purely on standard library idiomatic correctness.

Organized strictly by aptitude rather than project (Axiom 2), the leaf bot was equipped with a highly restricted toolset. It possessed local read and write tools (`view_file`, `replace_file_content`) and execute permissions (`run_command` scoped to the repo directory to run tests and make git commits). It did not have the `search_web` or `read_url_content` tools, preventing it from wasting time looking up external cargo crates when std library solutions were required. Crucially, it lacked the ability to call `ask_question` or invoke subagents (Axiom 2). If it could not solve the problem with the provided tools and files, its only exit path was to fail back to the dispatcher.

The per-prompt router cast this kernel onto Gemini 3.1 Flash (Axiom 3). This model was chosen because the task was a straightforward syntax correction with low cognitive complexity. Under Axiom 3, the router weighs provider quota, model capabilities, and cost. In this instance, the router detected that a Gemini subscription seat was scheduled to reset in 45 minutes with 40% unused quota remaining. By choosing this seat, the run cost zero API dollars. Furthermore, because this was a short-lived task requiring no subsequent conversation, the router ignored warm-cache persistence (Axiom 7). Rather than using an expensive Anthropic seat with a short, sliding 5-minute warm cache window, it spun up a cold, cheap Gemini kernel.

The dispatcher—a middle-tier project coordinator bot running on Gemini 3.1 Pro—orchestrated this by analyzing the failing test logs from the CI pipeline. It identified that the failure was isolated to a single test file and its immediate dependency in `src/resolver.rs`. It stripped out all personal metadata, created a clean task brief, and generated the execution instruction for the leaf.

Upon completion, two accounts were created (Axiom 9). The leaf wrote its own first-person report describing the refactoring of `src/resolver.rs` from format interpolation to `Path::join`. Simultaneously, the archivist bot (running a higher-tier model) reviewed the shell input/output logs and wrote an impartial third-person entry: *"Kernel engine-leaf-9428 resolved a path separator test failure in config-service by replacing hardcoded formatting with native Rust std::path methods. All 14 tests now pass. Changes committed to local git."* Both accounts were saved to the Task Tier (Axiom 8), keeping the Project Tier and the Voice Tier clean and free of minor code telemetry.

## What this story demands that doesn't exist yet

- **Quota-Reset-Aware Seat Selector:** A broker that tracks remaining subscription-seat tokens and resets timestamps for multiple provider accounts, dynamically routing tasks to maximize free quota utilization (Axiom 3).
- **Context-Filter Compiler:** A pipeline layer that strips personalization details and high-level conversational threads, constructing the minimal memory payload for Task Tier execution (Axiom 8).
- **Automated Dual-Entry Archivist:** An asynchronous parser that evaluates raw execution logs and automatically generates third-person summaries independent of the model's self-reporting (Axiom 9).
- **Fine-grained Environment and Command Sandbox:** A harness layer capable of enforcing strict directory path constraints and running platform-aware testing suites without external network access.

## Open questions

- If a leaf bot encounters an ambiguous test failure that could be fixed in multiple valid ways, how does it bubble that decision up to the middle bot without direct user intervention?
- How do we handle git identity and signing key delegation to a transient leaf bot so that its commits are recognized as trusted but distinct from the human user?
- Does the overhead of running a secondary archivist kernel to summarize the task (Axiom 9) negate the cost savings of using a cheap, high-throughput model for the leaf execution?
