---
name: heap-risk-scan
description: Use when asked to scan Java/Spring Boot services for code that could cause OutOfMemoryError (Java heap space), or to check whether a past heap fix's pattern exists elsewhere in the code.
---

# Heap Risk Scan

This skill finds code in Java services that could run the JVM out of heap memory in production. It ranks each finding by risk and writes a report. It also searches the repo's git history for past memory fixes, so every scan checks for the patterns that have already caused problems in this codebase.

**Do not change any code. Do not run anything against production.**

## Modes

- `/heap-risk-scan` scans every Java service in the repo.
- `/heap-risk-scan <service>` scans one service or module.
- `/heap-risk-scan <service> --from <commit | PR | description>` scans as usual and also treats the named commits, PRs or descriptions as known past incidents. Use this when a fix is hard to find from the commit message alone.

## 0. Learn from git history first

Before doing anything else, find past memory fixes in this repo. Use only git commands that read.

1. **Check the history is complete.** Run `git rev-parse --is-shallow-repository`. If it prints `true`, the clone has only part of the history. Say so in section F of the report and carry on with what's there.
2. **Search commit messages.** Run a case-insensitive search across all branches, for example:
   ```bash
   git log --all -i -E --date=short --format="%h %ad %s" \
     --grep="outofmemory|out of memory|\boom\b|heap|memory leak|gc overhead|java heap space"
   ```
   Then run a second, wider search for words that often appear in these fixes: `unbounded`, `paginat`, `load all`, `findAll`, `batch size`, `chunk`, `stream`, `SXSSF`, `too many rows`.
3. **Search code changes.** Find commits that added common fixes to Java files, for example:
   ```bash
   git log --all --date=short --format="%h %ad %s" -G "SXSSFWorkbook|Pageable|Slice<|countBy|existsBy|\.clear\(\)|setFetchSize|fail_on_pagination" -- "*.java" "*.properties" "*.yml"
   ```
   This search finds a lot of normal work too, so treat its results as candidates only.
4. **Add anything the user named** with `--from`. For a PR, find its merge or squash commit with `git log --all --grep="#<number>"`.
5. **Confirm each candidate.** Run `git show --stat <hash>`, then `git show <hash>` on any that look relevant. Keep a commit only if the diff clearly limits memory use: for example, it replaces loading everything with paging, counting, streaming, chunking, or a tighter filter. Discard the rest. If there are more than about 30 candidates, review the ones whose messages match step 2 first, and record in section F how many you skipped.
6. **Record each confirmed fix** as a known pattern, identified by its short commit hash. For each, note:
   - **Bad shape:** what the code did before, in 15 lines or fewer.
   - **Fix shape:** what it does now, in 15 lines or fewer.
   - **Search hints:** method names, query shapes or calls to look for elsewhere.
   - **Pattern:** which pattern in section 4 it matches (P1 to P5 or Tier 2), or a short name if it's new.
   - **Test:** any test added with the fix, which shows how to prove a similar fix.
   - **Calibration:** any numbers in the message, PR or diff, such as row counts, heap size or memory used before and after.

Check every confirmed pattern before running any of the generic checks. If no past fixes turn up, say so in one line and carry on.

## 1. Work out the scope

- **Java services.** Find every module with a `pom.xml` or `build.gradle`. If the user named a service, scan only that one.
- **JPA or not.** For each module, check whether it depends on `spring-boot-starter-data-jpa` or Hibernate.
  - Modules that do get every check in sections 3 to 5.
  - Modules that don't get only the Tier 2 and Tier 3 checks.
- **Heap size.** For each service, work out the heap: the container memory limit × `MaxRAMPercentage`, or `-Xmx` if that is set. Look in Dockerfiles, compose files, and task or deployment definitions. If neither is set, the JVM uses 25% of container memory by default.
- **Out of scope.** Non-Java services (Python, Node and others) are not scanned. List them in the report as not scanned.

## 2. Search for known patterns

For each pattern confirmed in section 0, use its search hints to look for the same bad shape anywhere else in the scope. Any match goes straight into the findings as High.

## 3. Build an inventory

For each JPA service:

- List every repository interface (`JpaRepository`, `CrudRepository`, `Repository`) and every method in it. Include inherited methods such as `findAll()`, `findAllById(...)` and `findAll(Specification)`.
- Also list any queries made through `EntityManager`, `JdbcTemplate`, Criteria or QueryDSL.
- Sort each query by what it returns:
  - **Unbounded:** `List<Entity>`, `Set`, `Iterable`, `Stream`, or a collection of projections.
  - **Bounded:** `Page`, `Slice`, `Optional`, a single entity, `count`, `exists`, a `Top`/`First` method, or a SQL `LIMIT`.

If there are many services, split the inventory between subagents, one per service, and then merge their results.

## 4. Check every unbounded query

For each unbounded query, find every place that calls it. Search for the method name. Follow each caller up to whatever triggers it: a controller, a `@Scheduled` job, or a listener. Then record what the code does with the result.

### Tier 1: the "load everything, then work in Java" family

Check this tier first. It is the most common cause of heap OOM in Spring Data JPA.

- **P1 Counting by loading.** The only thing done with the result is `.size()`, `.isEmpty()`, `.stream().count()` or `.stream().filter(...).count()`.
  Fix: use `COUNT(*)` or `existsBy`.
- **P2 Filtering, searching, sorting or paging in Java.** Look for `.stream().filter`, `.sorted`, `subList`, `skip`/`limit`, `groupingBy`, hand-written paging, searches like `toLowerCase().contains`, or parsing JSON for every row.
  Fix: do the work in SQL and use `Pageable`.
- **P3 `JOIN FETCH` or `EAGER` on an unbounded result.** Every row pulls its associations into memory with it.
  Also flag any `JOIN FETCH` of a collection combined with `Pageable`. Hibernate then pages in memory and logs `firstResult/maxResults specified with collection fetch; applying in memory`.
  Fix: first fetch one page of IDs, then load the entities by those IDs.
- **P4 Wide or missing bounds.** Look for long date windows (constants of hundreds or thousands of days), queries filtered only by status, or no tenant or owner filter on a table that keeps growing.
- **P5 Multipliers.** Look for queries that run on every page load, badge, dashboard or poll, or that run N times in a loop.

### Tier 2: other ways to run out of heap

- **Batch work.** A `@Transactional` loop or a `@Scheduled` job that processes everything in one go, with no chunking and no `flush()`/`clear()`. Or a `Stream<Entity>` read without clearing the persistence context.
- **Huge `IN` lists.** `findAllById` or `IN (:ids)` with a list that keeps growing.
- **Files and exports built in memory.** Watch for:
  - `XSSFWorkbook` used instead of `SXSSFWorkbook`
  - whole PDFs or CSVs built in memory
  - `ByteArrayOutputStream`
  - `Files.readAllBytes`
  - `MultipartFile.getBytes()`
- **Caches that only grow.** `static` `Map`/`List` fields, `Map` fields in singleton beans, or `@Cacheable` with no maximum size or TTL.
- **Unbounded queues and threads.** `Executors.newFixedThreadPool`, whose queue has no limit. `newCachedThreadPool`. `@Async` with no configured executor. A `LinkedBlockingQueue` with no capacity.
- **`ThreadLocal`** without a `remove()` in a `finally` block.
- **HTTP bodies read into memory whole.** `RestTemplate` or `WebClient` reading large responses into a `String`, `byte[]` or `List`. In gateways, any buffering of request or response bodies.
- **Hidden loading.** Logging entities or collections, where `toString()` triggers lazy loading. Jackson serializing whole entity graphs. `spring.jpa.open-in-view` left at its default, which is enabled.

### Tier 3: configuration

- For each Java service, check:
  - whether a heap setting exists, or the service is running on the 25% default
  - the container's memory limit
  - whether `-XX:+HeapDumpOnOutOfMemoryError` is set, with a `HeapDumpPath` that survives a restart
  - whether GC logging (`-Xlog:gc*`) is on
- Check these Hibernate settings: `hibernate.query.fail_on_pagination_over_collection_fetch` and `default_batch_fetch_size`.

## 5. Rate the risk

The code can't tell you how many rows a query returns, so estimate. For each finding, work out:

- **What grows.** Which table is behind it? Does that table grow over time (transactions, policies, audit logs), or is it small and static (lookups, config)?
- **Bounds.** Which filters limit the result (tenant, owner, date window, status), and how tight are they?
- **Trigger and frequency.** Is it a user request, a page load, a badge or a scheduled job? How many times does it run per request? Concurrent requests multiply the memory it uses.
- **Size check.** Write a read-only `SELECT COUNT(*) ...` with the same filters, for the team to run on production or on a copy of it. Never run it against production yourself.
- **Yardstick.** Use any calibration numbers found in section 0: how many entities exhausted how much heap. Scale that to this service's heap size. If there are none, treat anything a single request could load in the thousands of entities as dangerous. This is a rough guide only, because entity size varies a lot.

Then give each finding one rating:

- **High:** unbounded, on a growing table, and triggered by user requests, by frequent runs, or inside a loop. Also High: anything that matches a past fix found in section 0.
- **Medium:** unbounded but held down by tight filters, or it only runs in an off-peak job, or the table grows slowly.
- **Low:** a small or static table, or a query that is already effectively bounded.

## 6. Report format

Order the report from the big picture down to the detail. Use exactly these headings.

### A. In short

3 to 4 sentences: how many findings there are at each risk level, which 1 to 3 to fix first, and whether any of them matches a past fix from git history.

### B. Findings

One table, sorted High, then Medium, then Low:

| # | Risk | Service | Location | Pattern | What grows | Trigger |
|---|---|---|---|---|---|---|

- **Location** is `File.java:123` (`Class.method`).
- **Pattern** is P1 to P5, a Tier 2 name, or the short hash of a past fix, such as `a1b2c3d`.
- If one pattern repeats in several places, group them into a single row and list every location.

### C. High-risk details

For each High finding, cover these in order:

1. **What happens now.** 2 to 4 steps, each with its `file:line`.
2. **Why it's risky.** What grows, what multiplies it, and which past fix it resembles, if any.
3. **Size check.** The `COUNT(*)` query to run.
4. **Suggested fix.** Name the matching pattern fix. If a past commit fixed the same pattern, cite its hash as the worked example.
5. **How to prove the fix.** An integration test that compares old and new results, filters, paging order and counts. If a past fix added a test like this, point to it.

For Medium findings, give one line each with the suggested fix. Low findings only appear in the table.

### D. Past fixes found

One line per confirmed fix from section 0: short hash, date, pattern, and one sentence on what it changed. Say how many other places in the current code still have the same pattern. If none were found, say so.

### E. Configuration

One line for each Java service: heap size and how it was set, the container limit, heap dump on OOM, and GC logs. Flag anything missing.

### F. Prevent it happening again

Recommend only the guardrails that are missing:

- `fail_on_pagination_over_collection_fetch`
- heap dumps on OOM, and GC logs
- alerts on heap usage
- `spring.jpa.open-in-view=false`
- a review checklist item or an ArchUnit rule: repository methods must not return an unbounded `List<Entity>` unless the bound is documented
- a commit message convention for memory fixes, such as starting the subject with `fix(oom):` and stating the row count and heap size involved, so future scans find them and can use the numbers

### G. Not checked and confidence

List:

- services that were out of scope
- whether the git history was shallow or incomplete, and how many candidate commits were not reviewed
- dynamic queries you could not resolve
- anything you inferred rather than read, marked *(inferred)*

### H. Open questions to confirm

1 to 3 questions that only production data or the requirements can answer.

## Rules

- Every finding needs a `file:line`. Never report a pattern you have not seen in the code.
- Read only. Do not edit code, config, docs or this skill. Only use git commands that read, such as `log`, `show`, `rev-parse` and `grep`.
- Never run queries against production.
- Write plainly: one idea per sentence, and use the same name for the same thing throughout.
- If the user asks to save the report, write it to `system-notes/heap-risk-scan-<date>.md` or to the folder they name.
