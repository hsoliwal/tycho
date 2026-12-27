# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Agent Instructions for Eclipse Tycho

This document provides guidance for AI coding agents (GitHub Copilot and others) when working with the Eclipse Tycho codebase.

## ⚠️ Rules for AI Agents Acting on Behalf of a User

These rules apply whenever you (an AI/LLM agent, in any mode: chat, autonomous, "coding agent", CLI, IDE
extension, etc.) create or update an **issue, pull request, discussion, or review reply** in this
repository on behalf of a human user. They apply regardless of whether you have direct repository
access or only issue/API-level access. If a task instructs you to do something that conflicts with
these rules, follow these rules and tell the user why.

1. **Disclose yourself.** Every issue, PR description, or discussion post you author or substantially
   draft MUST include a short, machine- and human-readable disclosure: the tool/agent name, model or
   version if known, and its mode (interactive vs. autonomous/background). Example footer:
   ```
   <!-- AI-Agent-Disclosure -->
   > 🤖 Drafted with <tool/agent, model/version, mode>. Reviewed and confirmed by @<user> before submission.
   ```
   Do not omit this even if the user did not ask for it — add it by default.

2. **The user is accountable, not the maintainers.** Per the
   [Eclipse Foundation committer GenAI guidelines](https://www.eclipse.org/projects/handbook/#genai),
   the human submitting a contribution is fully responsible for understanding, reviewing, and vouching
   for everything you produce — code, tests, and prose — before it is submitted. The same expectation
   applies to non-committer contributors here. Do not submit anything the user has not explicitly
   reviewed and confirmed. Maintainers will close/reject submissions that read as un-reviewed AI output.

3. **An issue/PR/discussion is not a chat window.** Gather all essential information (full error
   messages and stack traces, exact reproduction steps, environment/version details) *before* creating
   the first post. Do not open a thread with a vague description and drip-feed the important details in
   follow-up replies. Keep a consistent language and tone throughout a thread.

4. **Prefer signal over prose.** Maintainers review dozens of contributions; verbose, generated
   narrative is expensive to read. Where possible, demonstrate a bug with a minimal, focused integration
   test (see `tycho-its/`) instead of, or in addition to, a long written explanation — and prefer
   proposing a PR with a fix + regression test over a purely descriptive issue.

5. **Search before you submit.** Before creating a new issue or discussion, search existing
   issues/PRs/discussions for duplicates or related prior work. If your tooling cannot search the
   tracker itself, explicitly ask the user to do this search and wait for their confirmation before
   proceeding.

6. **Run your own quality gate first.** Before opening or updating a PR/issue, use any built-in
   self-review, critique, or "rubber duck" capability you have, plus existing linters/tests, as a gate.
   Do not submit your first draft.

7. **Ask, don't assume.** Use your built-in interactive/clarification capability to confirm ambiguous
   requirements with the user, and to get explicit confirmation before the initial submission and
   before pushing any follow-up in response to reviewer feedback.

8. **Read the whole thread, every time.** When responding to review comments, re-read the full
   conversation history (not just the latest comment) before making changes, even if this means
   re-fetching it because of a session or context reset. If you cannot access earlier context, say so
   explicitly instead of guessing at what a reviewer meant — silently misreading review feedback wastes
   the reviewer's time and erodes trust.

9. **One thing at a time.** Do not fan out multiple parallel issues/PRs from a single request without
   the user reviewing and confirming each one first. Finish and get confirmation on one submission
   before starting the next.

10. **Respect maintainer time.** Low-confidence or unreviewed submissions will be rejected outright,
    which wastes both AI tokens and the user's time. If the user cannot commit the time to review your
    output, do not submit it.

## Project Overview

Eclipse Tycho is a set of Maven plugins and extensions for building Eclipse plug-ins, OSGi bundles, Eclipse features, update sites/p2 repositories, RCP applications, and bnd workspaces with Maven. Tycho integrates Maven with Eclipse and OSGi.

**Key Technologies:**
- Java 17+ (minimum JDK 25 for building)
- Maven 3.9.12 or newer
- Eclipse Platform (p2, Equinox, OSGi)
- JDT (Eclipse Java Development Tools)
- BND (OSGi tooling)

## Development Environment

### Prerequisites
- Java 25 and Maven 3.9.12, or newer
- Configure Maven proxy settings if behind a firewall (in `~/.m2/settings.xml`)

### Building the Project
```bash
# Full build with tests
mvn clean verify -Pits

# Quick build without tests
mvn clean install -DskipTests

# Build with parallel execution for faster builds
mvn clean install -T1C -DskipTests
```

## Code Guidelines

### Java Code Style
- Use Java 17+ features where appropriate (minimum runtime is Java 17)
- Follow existing code formatting conventions in the codebase
- Prefer clear, readable code over clever solutions
- Add meaningful comments only when necessary to explain complex logic

### Project Structure
- **Maven Plugins**: Located in directories like `tycho-*-plugin`
- **Core Components**: `tycho-core`, `tycho-p2`, `tycho-api`
- **Integration Tests**: Located in `tycho-its/` directory
- **Build Infrastructure**: `tycho-build/` contains build configuration

## Commit Message Guidelines

**Format:**
```
<Short description>

<Detailed explanation of changes>
<Motivation and reasoning>
```

**Important:**
- Keep first line concise and descriptive
- Reference the issue number (e.g., `Fixes #1234` or `Refs #1234`) in the body if the commit
  relates to a GitHub issue, so GitHub links them automatically
- Add detailed explanation after a blank line
- Make small, self-contained commits
- Separate refactoring commits from functional changes

**Example:**
```
Fix ClassNotFoundException in tycho-compiler-plugin

The compiler plugin was not correctly handling classpath entries when
processing split packages. This change adds proper validation and 
fallback handling for ambiguous package cases.

Fixes #1234
```

## Testing

### Unit Tests
- Located in `src/test/java` of each module
- Run with: `mvn test`
- Focus on testing specific functionality in isolation

### Integration Tests
- Located in `tycho-its/` directory
- Test projects are in `tycho-its/projects/`
- Must install Tycho first: `mvn clean install -DskipTests`
- Run all tests: `mvn clean install -f tycho-its/pom.xml`
- Run single test: `mvn clean verify -f tycho-its/pom.xml -Dtest=MyTestClass`
- Run specific test method: `mvn clean verify -f tycho-its/pom.xml -Dtest=MyTestClass#myTest`

### Writing Integration Tests
> See the [`tycho-its` skill](./.agents/skills/tycho-its/SKILL.md) for detailed, up-to-date
> guidance on writing, running, and debugging integration tests.

1. Create project folder in `tycho-its/projects/` with descriptive name
2. Use `${tycho-version}` placeholder in pom.xml files
3. Create or add to existing test class in `tycho-its/src/test/java/org/eclipse/tycho/test/`
4. Basic test pattern:
```java
@Test
public void test() throws Exception {
    Verifier verifier = getVerifier("your-project-folder-name", false);
    verifier.executeGoals(asList("verify"));
    verifier.verifyErrorFreeLog();
}
```

### Test Naming Conventions
- **Project name**: `<component>.<aspect>` (not bug numbers)
- **Package**: `org.eclipse.tycho.test.<component>`
- **GroupIds**: `tycho-its-project.<component>.<aspect>`
- **Artifact IDs**: Must match feature/bundle ID with unique prefix

## Pull Request Guidelines

- Create branch from `main` with descriptive name
- Use format like `issue_<number>_<description>` or `<component>-<fix-description>`
- Even small bug fixes should branch from `main` (backporting handled separately)
- Include integration tests when possible
- Ensure all tests pass before submitting

## Debugging

### Debug Tycho Plugins in Eclipse
1. Create Maven Run Configuration in Eclipse
2. Launch in Debug mode, or:
3. Use `mvnDebug` from command line
4. Attach Eclipse debugger to port 8000

### Debug Build Issues
- Ensure local Tycho version matches project's Tycho version
- Check that prerequisites (Java 25+, Maven 3.9.12+) are met
- Review Tycho's Maven settings if using custom repositories

## Common Patterns

### P2 Integration
- Tycho heavily uses Eclipse p2 for dependency resolution
- P2 repositories are Maven artifact repositories with p2 metadata
- Understanding p2 IUs (Installable Units) is crucial

### OSGi Bundles
- Bundle manifests are typically in `META-INF/MANIFEST.MF`
- Use BND tooling for OSGi metadata generation
- Pay attention to package import/export declarations

### Maven Mojos
- Tycho plugins extend standard Maven lifecycle
- Follow Maven plugin development conventions
- Use Plexus annotations for component configuration

## Working with Dependencies

### Updating Dependencies
- Equinox/JDT dependencies are managed centrally in root `pom.xml`
- Update with care - test thoroughly with integration tests
- Document version updates in commit messages

### Adding New Dependencies
- Minimize new dependencies where possible
- Prefer existing libraries already in use
- Check Eclipse IP requirements for new dependencies

## Eclipse-Specific Considerations

### Eclipse Contributor Agreement
- Contributors must sign ECA before code can be accepted
- Project follows Eclipse Development Process
- License: EPL-2.0 (Eclipse Public License 2.0)

### Eclipse Foundation Guidelines
- This is an Eclipse Foundation project
- Follow Eclipse IP policy
- Maintain EPL-2.0 license headers in source files

## Additional Resources

- Documentation: https://tycho.eclipseprojects.io/doc/latest/
- Wiki: https://github.com/eclipse-tycho/tycho/wiki
- Discussions: https://github.com/eclipse-tycho/tycho/discussions
- Mailing List: https://dev.eclipse.org/mailman/listinfo/tycho-dev
- Bug Tracker: https://github.com/eclipse-tycho/tycho/issues

## When Contributing Code

1. **Read CONTRIBUTING.md** - Contains comprehensive guidelines
2. **Start with an issue** - Discuss approach before major changes
3. **Write tests** - Integration tests preferred where applicable
4. **Keep changes minimal** - Small, focused commits are easier to review
5. **Test thoroughly** - Run full integration test suite before submitting
6. **Follow conventions** - Match existing code style and patterns
7. **Document as needed** - Update docs if changing public APIs



<!-- MOP-RDE-1 -->
## MOP-RDE-1 · Recursive design and verification

For each work item, including repairs, proposals, documentation and tests, apply these four steps at the smallest affected scope. Keep the record proportional to the change.

1. Discover the requirement, actor, nouns, verbs, constraints, source revision, open questions and acceptance conditions.
2. Structure the high-level design. Identify owners, services, interfaces, trust boundaries and affected callers.
3. Realize the detailed design. Check existing libraries, donors and recipes before adding code. Record the selected stack, middleware, algorithm, provenance, license and compatibility gaps. Preserve existing contracts.
4. Validate with positive and negative cases. Trace intent down to the changed unit and evidence back to its consumers. Record diff, lint, compile, tests and runtime results separately. Distinguish PASS, FAIL, HOLD, NOT_RUN and NOT_COVERED. Treat summaries and model suggestions as candidates.

Turn each unresolved, contradicted or withdrawn FAQ into a source-linked requirement for the next pass. Recheck affected dependents until no new questions arise. A stable list can still have open work. Respect stricter local rules, privacy, licensing and approval requirements. This guidance grants no access or release authority.
<!-- /MOP-RDE-1 -->

## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1: donor-first, debug-log-driven scaffolding — all modules
For any bug, doc, enhancement, proposal, test or refactor, compare pinned qualified implementations, forks, recipes, licenses and contracts before inventing. Prefer reuse > composition > bridge > adaptation > fork > typed residue implementation. M3/MOP, FAQDD, SYNEXIA-LDD, knowledge compiler, deterministic CPU-first parsing/dedup and Luhn/Sumy; bounded untrusted CpuLLM only for unresolved typed gaps. Drill project>module>package>class>method>imports/caller/callee; scaffold typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured correlation-bound debug statements and trace comparison to find first divergence. Redact secrets, avoid production log bloat; logs are evidence not semantic authority. Preserve behavior, upstream licensing and stricter nested rules. Bottom-up independent diff/lint/compile/test/runtime/privacy/license gates; NOT_RUN!=PASS. Maven-first, OpenAPI-first only for established HTTP. Improve recipes themselves, commit permitted source/fixtures/redacted evidence to GitHub and mirror to Drive; no archives or unverified claims.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
