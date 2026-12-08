---
name: polish
description: Exhaustive pre-commit finishing pass that simplifies code and documentation.
disable-model-invocation: true
---

# Polish

Polish is a relentless, file-by-file finishing pass over the caller's requested
scope. Default to current branch changes; honor explicit paths, commits, ranges,
or repo-wide scope. Leave no sediment or excess anywhere in scope.

Pursue idiomatic elegance: the clearest conventional expression of the real
problem, with the fewest concepts and the least state, indirection, and work its
contract allows.

## Contract

- Preserve intended behavior: every capability a consumer can reach, public
  interface, error behavior, and lifecycle guarantee such as ordering, cleanup,
  and resource release. Treat tests, task requirements, public documentation,
  types or schemas, and authoritative specifications as contract evidence. Apply
  a narrow defect fix when the contract is unambiguous and add focused
  verification; ask before choosing between plausible contracts. Retiring a
  reachable capability is a caller decision, never a cleanup.
- Treat every affected test as discriminating contract evidence under the
  contract defined in Step 6.
- Keep specialist audits separate. Address correctness, security, performance,
  and architecture concerns encountered during the pass without claiming a
  dedicated threat model, profile, or architecture review.
- Treat explicit defaults, disabled rules, and other effective no-op
  configuration as possible policy. Use comments, nearby patterns, history,
  tests, and repository standards to establish intent; preserve and report
  genuinely ambiguous cases.
- Polish comments for signal. Keep or tighten comments that improve
  understanding or preserve durable rationale. Remove narration and
  conversational justification that carry no live value.
- Make unambiguous fixes directly. Record path-local decisions and continue
  independent work; interrupt only when a decision would change scope or a
  shared contract, create material security or data risk, or invalidate
  substantial downstream work.
- Give every delegated worker the highest capability available.
- Edit in small coherent batches. After each batch, run the affected tests and
  type checks so a failure points at one batch, and fix or revert a failing
  batch before starting the next.
- Preserve unrelated dirty work and generated, vendored, dependency, build,
  cache, coverage, and lock output. Allow repository tools to update owned
  output during verification, and account for it explicitly.
- Commit only when the caller asks. Broad sorting, grouping, and layout-only
  churn are out of scope for this pass. When OCD is also invoked, leave that
  work to the OCD pass and finish Polish first.

## Sediment

The living tree states only the current system; version control and historical
records hold its past. **Sediment** is anything in the living tree that exists
because of that past rather than the current contract. It falls into four
classes:

- **Compatibility residue**: shims, aliases, re-exports, deprecated wrappers,
  dual code paths, fallback reads of old keys, formats, or paths, flags that are
  fully rolled out, and version checks, polyfills, or workarounds for runtimes,
  dependencies, or platforms below the supported floor.
- **Version theater**: names and prose that define something by its
  predecessor, such as `v2`, `new`, `old`, `legacy`, `improved`, `unified`,
  "now", "no longer", "instead of", and release-note voice ("as of 2.3") in
  living documentation. A version that names a live contract, such as an API,
  schema, protocol, or published release, is current state.
- **Provenance narration**: comments and prose that tell how the code got here,
  such as "moved from", "previously", "refactored to", dated notes, ticket or
  review references that stand in for rationale, tombstones for deleted code,
  and commented-out code. Durable rationale for why the current code must be
  this way, and license or attribution notices, are current state.
- **Dead weight**: unreachable branches; unused exports, parameters, options,
  dependencies, files, and fixtures; configuration keys and environment
  variables that nothing reads or nothing sets; superseded copies such as
  `*_old` or `*.bak`; tests and documentation for retired behavior; and TODOs
  for finished work.

Remove sediment when a reader or consumer who knows only the current state
loses nothing. A consumer the repository cannot show is no consumer: keep a
compatibility layer only when affirmative evidence shows a supported external
or persisted contract, such as a published package's public API, a documented
external interface, or data and configuration persisted outside the
repository. Ask when the evidence conflicts.

The release stage decides what can hold a contract. A **pre-release** project
has no users, so nothing it ever exposed protects a consumer: every
compatibility layer, deprecation, migration guide, and name or prose that points
at an earlier version is sediment, and code and documentation state only the
current, idiomatic, stable design. In a released project, compatibility with a
shape that never reached the default integration branch or a release protects no
consumer; remove it.

Historical records keep their past by design: ADRs, changelogs, release notes,
active migration guides, migration histories that tooling replays, and archived
decisions. Correct them only when they are inaccurate in their stated context.
Write living documentation in present tense.

Sediment outside scope stays in place; name it in the report so the caller can
run a repo-wide pass.

## Excess

**Excess** is anything in the living tree that the current contract has no use
for. It falls into five classes:

- **Ceremony**: helpers, wrappers, layers, and abstractions with one caller or
  one implementation that add no name worth having; pass-through functions; and
  guards, strictness, or commentary whose cost outweighs their benefit to
  clarity, contract enforcement, or risk reduction. Trust-boundary validation,
  meaningful error handling, security controls, and useful domain structure are
  current contract.
- **Redundant state**: fields, flags, caches, and copies that another value
  already determines or that more than one place maintains, and boolean
  combinations standing in for a single state value.
- **Reinvention**: code that reimplements what the repository, its framework,
  the standard library, or an existing dependency already provides.
- **Interface sprawl**: parameters, options, and return shapes that leak
  internals, that every caller passes identically, or that only thread a value
  through to another call.
- **Wasted work**: computation, I/O, queries, allocation, or serialization
  repeated where once suffices, run on a hot path when it could be hoisted, or
  producing a result nothing reads.

Remove excess only through a **lossless** edit: every real consumer and test
keeps the intended behavior the Contract defines. An edit that changes any
behavior the Contract lists, even to repair a defect, is **lossy**. An edit
earns its place by lowering the total concepts, state, indirection, or work
across the system; line count follows. An edit that lowers none of them, such as
a restyle or a move of complexity into a caller, a neighboring file, or
configuration, is **churn**; leave that code as it is. A pass that finds nothing
to simplify has succeeded.

## Steps

1. Establish scope and build the ledger.
   Read local instructions, task documentation, package scripts, formatter,
   linter, and test configuration, plus the current status and diff. Honor any
   explicit scope and comparison base. When no base is given, compare `HEAD`
   with the merge base of the repository's default integration branch. Include
   staged, unstaged, and untracked work. Repo-wide scope includes every active
   human-maintained path. Record generated, vendored, tool-owned, and unrelated
   dirty paths without editing them.

   Establish the release stage from the caller's statement, repository
   instructions, and release evidence: package metadata marking a published
   package, release tags, production deployment configuration, and released
   changelog entries. Without such evidence the project is pre-release.

   Sweep the scope for sediment. The sweep costs what the remaining sediment
   costs, so a clean scope sweeps cheaply.

   - **Ripple**: when the scope is a change, collect every identifier, path,
     option, key, and user-visible value it removes, renames, or stops using,
     then search the whole repository for survivors: stale references to what
     is gone and definitions left without callers. Search distinctive forms
     such as qualified names, full paths, and exact keys; use reference-aware
     tooling for generic names. Survivors are in scope because the change
     created them.
   - **Census**: search every candidate path outside historical records for
     sediment signatures: `legacy`, `deprecated`, `compat`, `shim`, `polyfill`,
     `fallback`, `backward`, "kept for", "no longer", "previously", "formerly",
     "used to", "moved from", "renamed", `old`, `new`, and version-number
     affixes on names, TODOs that name a migration or removal, runtime and
     dependency version checks, and commented-out code. Run any configured
     unused-code tooling and keep its in-scope findings.

   Batch terms into few searches, count hits per file before reading, and open
   each hit with its surrounding context rather than its whole file. Add every
   survivor and hit to the ledger as a sediment site.

   For a large scope, delegate only substantial, reasoning-heavy, disjoint
   slices whose value exceeds coordination cost. Keep canonical files with their
   mirrors, share one ledger, and retain policy and final-diff ownership with
   one coordinator. Do not delegate menial work.

   Complete when every ripple term and census signature is searched and every
   candidate path and sediment site has exactly one disposition: edit, already
   polished, current state with reason, skip with reason, or caller decision.

2. Hunt excess through independent lenses.
   Give each lens to its own worker with a clean context: one per excess class,
   with sediment's dead weight joining ceremony, and one for **inversion**,
   which asks how the scope could lose 40 to 50 percent of its code, concepts,
   or state while keeping exactly the same behavior. The inversion target forces
   structural proposals, such as collapsing a layer or merging parallel paths,
   that the class lenses read past. Run every lens on every pass; a clean scope
   returns quickly.

   Brief each worker with the scope, comparison base, repository instructions,
   contract evidence, and its lens alone. Withhold the ledger: a worker that
   knows what has been found narrows to confirming it. Each worker reads current
   files and their real consumers, edits nothing, and returns only candidates it
   would defend under push-back, each with its file and line, class, proposed
   edit, and the consumers and tests it checked. Split a lens along disjoint
   slices when one worker cannot read the whole scope. Without independent
   workers, run each lens yourself as a separate sweep.

   Dispatch the lenses and continue to Step 3 while they run. Complete when
   every lens is dispatched with its brief or has run as its own sweep.

3. Inspect each candidate path end to end.
   Read the whole current file and relevant surrounding flow, not only changed
   hunks or an earlier pass's notes. Check correctness, security, and
   performance risks, local idiom, naming, data flow, error handling, tests,
   comments, documentation impact, sediment, and excess. Prefer existing local
   helpers and ecosystem conventions over new machinery. Settle each sediment
   site from its surrounding context and, before removing it, its consumers.
   Hold each excess site you find as a candidate for Step 4 instead of editing
   it here. Complete when every ledger disposition is resolved or recorded for
   the caller.

4. Judge excess, then apply it.
   Once every lens has returned, merge the returns with your own excess
   candidates, fold duplicates, and drop returns whose site a Step 3 edit
   already removed. Run one skeptic over the merged list on a worker separate
   from the lens workers; without one, judge the list yourself in a separate
   pass. For each candidate the skeptic reads the real consumers, tests, and
   contract evidence, and returns a **lossless**, **lossy**, or **churn**
   verdict, as Excess defines them, with its deciding evidence.

   Check each verdict against the code before acting on it, then apply the
   lossless candidates. A lossy candidate whose change repairs a defect becomes
   a defect fix under the Contract. Record a lossy candidate that would retire a
   capability as a caller decision, with what it would delete; drop the other
   lossy and churn candidates.

   Each removal can expose the next, such as a parameter whose last caller
   stopped passing it or a helper left with one use. After the last batch, read
   every touched file, its consumers, and the code it calls fresh rather than
   reviewing your own diff, and judge what that read finds the same way.
   Complete when every candidate has a checked verdict and disposition, every
   batch passed its checks, and the latest fresh read finds no new excess.

5. Align contracts, tests, and documentation.
   Give every intentional behavior fix contract evidence and focused
   verification. For branch scope, inspect every documentation surface
   affected by the work; for repo-wide scope, inspect every living
   current-state document. Complete when implementation, tests, comments, help
   text, examples, and normative documentation agree.
6. Verify and audit the result.
   Under the discriminating-evidence contract, every affected test has these
   properties:

   - It goes red for a specific production-side fault that violates its
     maintained behavioral claim.
   - It stays green for claim-preserving behavior.
   - It serves a justified coverage role.

   For each added, materially changed, removed, or replaced test, establish
   claim-specific red evidence using this fallback hierarchy:

   1. Against the base.
   2. Otherwise, against a minimal production-side fault.
   3. Otherwise, through a falsifiable trace naming the execution obstacle,
      fault, and failing assertion.

   For broad assertion surfaces, also observe a relevant claim-preserving
   variation stay green. Focused assertions may establish specificity from
   their bounded dependencies. Removing or replacing a test preserves its
   claim, boundary role, and fault sensitivity elsewhere, or cites affirmative
   evidence that the claim is no longer maintained.

   Run the narrowest checks that meaningfully prove the edits. Follow
   repository-mandated gates and use broader checks when scope or risk warrants
   them. Review the normal diff and a whitespace-insensitive diff when useful.
   Complete when every affected test satisfies the discriminating-evidence
   contract, every resulting change is accounted for, material verification gaps
   are known, and excluded dirty work remains intact.

7. Report adaptively.
   Report material changes, verification, skipped areas, and unresolved
   decisions, and name sediment seen outside scope. When the release stage
   decided a removal, state the stage and its evidence. When a lens or the
   skeptic ran without an independent worker, say so. A pass that changed
   nothing reports its scope as clean. For repo-wide or blocked passes, also
   report scope, comparison base, and coverage. Omit empty sections,
   placeholders, the internal file ledger, and dropped candidates. Complete when
   the caller can commit or resolve the named decisions without another audit
   summary.
