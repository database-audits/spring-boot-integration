# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`database-audits-spring-boot` is the **Spring Boot integration** for `database-audits-core`. Core is a library of
database audits (missing primary keys, unindexed/nullable/mistyped foreign keys, redundant indexes, unindexed
`WHERE`/`ORDER BY`/`JOIN` columns, full-table `UPDATE`/`DELETE`, JPA-mapping drift) whose classes carry **no
dependency-injection annotations** on purpose. This module supplies the one piece core deliberately omits: Spring
wiring.

The entire production surface is a single class, `DatabaseAuditTestConfiguration`
(`src/main/java/.../spring/boot/`), a `@TestConfiguration(proxyBeanMethods = false)` that:

- registers every core audit and its collaborators (`CatalogQueries`, `IndexCatalog`, `DatabasePlatform`,
  `QueryPlanExplainer`, `SqlCapturingStatementInspector`) as explicit `@Bean`s, and
- registers the SQL capturer as Hibernate's `StatementInspector` (via a `HibernatePropertiesCustomizer` setting
  `JdbcSettings.STATEMENT_INSPECTOR`), so the runtime audits see every statement the repositories run.

A consumer enables the whole suite with one `@Import(DatabaseAuditTestConfiguration.class)` on a test base class
(assumes a JPA + Liquibase + DataSource test context).

## Build & test

Use the bundled Maven wrapper from this directory. JDK 21 is required.

```powershell
.\mvnw.cmd clean install                                     # unit (surefire, *Test) + integration (failsafe, *IT) + archetype generate-and-run IT
.\mvnw.cmd verify -Dit.test=DatabaseAuditTestConfigurationIT # one integration test (failsafe uses -Dit.test)
.\mvnw.cmd test -Dtest=SomeClassTest#someMethod             # one unit test (surefire uses -Dtest); none exist yet
```

- **Two-module reactor.** The root `pom.xml` is an aggregator over `integration/` (the integration —
  the published production artifact `database-audits-spring-boot-integration`) and `archetype/`
  (`database-audits-spring-boot-archetype`, which scaffolds the example suite into a consumer's project **and** is
  the end-to-end test of the wiring: it generates the sample project and runs it against PostgreSQL). `clean
  install` at the root builds both — `install`, not `verify`, so the archetype's generate-and-run IT resolves
  the freshly built integration artifact from `~/.m2`.
- **The integration module needs no Docker** — its only test, `DatabaseAuditTestConfigurationIT`, boots no Spring
  context (Mockito only). **The archetype module needs Docker**: its `archetype:integration-test` generates the
  sample project and runs the example ITs against a Testcontainers PostgreSQL — the only end-to-end test of the
  Spring wiring.
- **Test console output is redirected to files** (`redirectTestOutputToFile=true`). On failure read
  `target/failsafe-reports/` (integration) or `target/surefire-reports/` (unit), not the build console.
- **Build prerequisite — `database-audits-core:1.0.0-SNAPSHOT` must be resolvable.** It comes from a snapshot repo
  or from `~/.m2`; when working against unreleased core changes, `install` the sibling `../core` first
  (`cd ../core; .\mvnw.cmd install`).
- The Maven parent is declared as `database-audits-parent:1.0.0` with `relativePath ../parent/pom.xml`, but
  `../parent` is a newer `1.0.1-SNAPSHOT`. The version mismatch makes Maven **ignore the relativePath and resolve
  the parent from Maven Central** — editing `../parent` does not affect this build.

## Architecture

### `DatabaseAuditSuite` mirrors core's constructors — keep them in sync

`DatabaseAuditSuite` (`src/main/java/.../spring/boot/`) is the single place that calls core's audit and
collaborator constructors directly: it wires the whole graph for one `(DataSource, EntityManagerFactory)` pair and
exposes each `*AuditAssertion` plus the `DatabaseAuditAssertions` facade. `DatabaseAuditTestConfiguration` builds
one suite from the context's primary `DataSource`/`EntityManagerFactory` and registers its assertions as `@Bean`s
(no component scan). **When a core audit's constructor signature changes (or an audit is added/removed),
`DatabaseAuditSuite` must change in lockstep** — and a new audit also needs its `*AuditAssertion` and a delegating
`@Bean` in the config. This is the spring-boot half of core's standing directive ("when updating any audit class,
also update the spring-boot beans"); a compile failure against core is the intended signal.

To audit a datasource in an application that configures **several peer datasources** (with no `@Primary`
`DataSource`/`EntityManagerFactory`), the archetype generates tests that target **one specified datasource**,
resolved **by name** rather than by type. Pass `-DdataSourceName=Reporting -DdataSourceBeanName=reportingDataSource
-DentityManagerFactoryBeanName=reportingEntityManagerFactory`: `archetype-post-generate.groovy` expands the
`DsNameToken` config token template into a `DatabaseAuditReportingTestConfiguration` — a `@Qualifier`-based mirror of
the stock config (its own capturer, a `DatabaseAuditSuite` built from the two named beans, and every
`*AuditAssertion` bean) — and the generated `AbstractDatabaseAuditIT` `@Import`s it (the audit ITs carry no
`@Import` of their own; they just extend that base, so a per-test `@Import` can't clash with a consumer base that
declares its context via `@ContextConfiguration`). In this **targeted** mode `AbstractDatabaseAuditIT` imports the
per-datasource config instead of the default `DatabaseAuditTestConfiguration`; when a `parentClass` is given
`AbstractDatabaseAuditIT` is not generated, so `archetype-post-generate.groovy` prints an instruction telling the
consumer to add that `@Import` to their own base class. To audit more than one datasource, generate once per
datasource into its own package. `AbstractDatabaseAuditIT` branches on a `#set($targeted ...)` flag for which config
it imports; each IT's `*AuditAssertion` injection is unchanged in both modes. Because the generated token config mirrors the stock config's bean list,
adding/removing a core audit now touches it too — the same lockstep the stock config follows. `dataSourceName`,
`dataSourceBeanName`, and `entityManagerFactoryBeanName` are declared properties, default `none`.

The stock `DatabaseAuditTestConfiguration` resolves the `DataSource`/`EntityManagerFactory` **by type** — Spring
picks the single, `@Primary`, or conventionally-named (`dataSource`/`entityManagerFactory`) candidate. Several peer
datasources it can't disambiguate make importing the config fail fast with `expected single matching bean but found
2`; audit such a datasource by name via the targeted mode above instead.

### Platform detection and the PostgreSQL-only plan audits

`DatabasePlatform` is auto-detected from `DataSource` metadata (`DatabasePlatform.fromDataSource`). The catalog and
JPA audits run on every supported platform; the **plan-based runtime audits** (`WhereClauseIndexAudit`,
`OrderByIndexAudit`, `JoinIndexAudit`) are **PostgreSQL-only and fail fast elsewhere**. On PostgreSQL their
`DataSource` must connect with **`preferQueryMode=simple`** (a PG JDBC property, appended to the JDBC URL):
generic-plan `EXPLAIN` of statements containing `$n` placeholders only works over the simple query protocol. Omit
it and every parameterized statement is skipped, then the audits fail their vacuous-run guard. See the
`DatabaseAuditTestConfiguration` and `QueryPlanExplainer` javadoc.

### The shared-capturer invariant — do not break it

The runtime audits read SQL from a `SqlCapturingStatementInspector`. The **same bean instance** must be both
Hibernate's `StatementInspector` and the instance injected into the audits — that is why the customizer registers
the *bean object*, not its class name. Registering by class name spawns a second capturer Hibernate fills but the
audits never read, silently producing empty captures. Preserve this when editing the config.

The stock config wires the capturer onto the auto-configured **primary** `EntityManagerFactory` via a
`HibernatePropertiesCustomizer`. That customizer reaches only the primary factory, so a **by-name (peer)**
datasource can't use it: the generated `DatabaseAudit<Name>TestConfiguration` instead registers a
`SqlCapturerRegisteringPostProcessor` (`…/spring/boot/`), a `BeanPostProcessor` that puts the same capturer instance
under `JdbcSettings.STATEMENT_INSPECTOR` on the named `LocalContainerEntityManagerFactoryBean` **before Hibernate
builds it** (the inspector is a build-time setting — it can't be attached to an already-built factory). This wires
peer-datasource runtime capture with no change to the application's own factory configuration; it is the one bean
the token config adds beyond the stock config's list.

### The reusable assertion API — how consumers consume the audits

The integration's published surface is not just the wiring. `…/spring/boot/assertion/` holds one
`<Audit>AuditAssertion` paired with each core audit (plus a `DatabaseAuditAssertions` facade), each registered as a
`@Bean` in `DatabaseAuditTestConfiguration`. An assertion runs its audit and, on violations, throws a plain
`AssertionError` carrying the curated, fix-oriented message and the findings — so a finding is a test **Failure**,
while core's `IllegalStateException` (vacuous capture / unsupported platform) stays an **Error**. No AssertJ in
production. **Consumers `@Autowired` the assertion bean and call `assertClean(schema | excludes…)`** instead of
copying assertion logic or messages. Keep each assertion in lockstep with its audit, the same way the beans are.

### The example suite (generated by the archetype)

The example audit `*IT` classes live as archetype templates under
`archetype/src/main/resources/archetype-resources/src/test/java/` and are generated into a consumer's project (and
run, in-build, by the archetype self-test below). Reuse of the audit logic itself is via the integration's
assertion API; these ITs show how to wire and call it. They mirror core's three audit families — `catalog/`,
`jpa/`, `runtime/` — and demonstrate the consumer contract:

- Each example `extends AbstractDatabaseAuditIT` (`@SpringBootTest` + `@Import(DatabaseAuditTestConfiguration.class)`),
  `@Autowired`s the audit **assertion** beans and calls `assertClean(…)`, reading the schema via
  `@Value("${database.datasource.schema-name}")`.
- **Runtime audit ITs are annotated `@Order(Integer.MAX_VALUE)`** (JUnit's `org.junit.jupiter.api.Order`) so they
  run *after* the SQL is captured. What actually enforces order is the priming test `RepositoryWorkloadIT`
  (`@Order(Integer.MIN_VALUE)`, runs first, via `junit-platform.properties` enabling
  `ClassOrderer$OrderAnnotation`). **All example classes must use JUnit's `@Order`, not Spring's.**
- The JPA example runs under the default `ddl-auto=none`: `SchemaEntityValidationAudit` walks Hibernate's entity
  mappings against the live schema and reports every mismatch in one run, instead of relying on Hibernate's
  fail-fast `ddl-auto=validate` startup check (which aborts on the first mismatch).
- Nearly all show `EXCLUDED_*` exclusion constants (relations, SQL fragments, columns, indexes, statements) — the
  intended way for consumers to suppress known/intentional violations instead of weakening the audit.
  `PrimaryKeyPresenceAuditIT`'s `EXCLUDED_TABLES` is seeded with `PrimaryKeyPresenceAudit.LIQUIBASE_BOOKKEEPING_TABLES`
  rather than empty — the plain no-arg `assertClean(schema)` applies that same default silently, so the constant
  makes it explicit instead of introducing a footgun where filling it in naively would drop the default. The one
  IT with no `EXCLUDED_*` constant is `SchemaEntityValidationAuditIT`: it isn't schema/table-scoped at all
  (`assertClean()` takes no arguments — it walks every mapped entity against the live schema globally), so it calls
  the no-exclusion overload directly.

The **demo harness** that makes the examples run — `DemoApplication`, `app/*` (entities + repositories +
`DemoDatabaseTestConfig`), `runtime/RepositoryWorkloadIT`, and `src/test/resources/` (`application.properties` + the Liquibase
XML changelog) — is generated alongside the audit ITs. `DemoDatabaseTestConfig` starts one shared container for the
engine chosen by the `databasePlatform` property (`postgresql` default, `mysql`, or `mariadb`) and registers its JDBC
URL through a `DynamicPropertyRegistrar` (PostgreSQL alone carries `preferQueryMode=simple`). The plan-based runtime
audits are PostgreSQL-only, so `archetype-post-generate.groovy` deletes the three plan IT templates
(Join/OrderBy/WhereClause) for any non-PostgreSQL engine; the catalog, JPA, and unconditional-mutation audits run on
every engine — and `RepositoryWorkloadIT` stays for all of them, because the mutation audit throws on an empty
capture, so its priming workload must still run.

When you change a core audit's public `audit(...)` signature, update the archetype templates
(`archetype/src/main/resources/archetype-resources/…`) so the documented usage stays correct.

### `archetype/` — generating and verifying the suite

`database-audits-spring-boot-archetype` generates the example suite above into a consumer's project — with package,
coordinates, schema name, and Postgres image filled in at generation time — and is also the in-build end-to-end
test of the wiring. Generate with:

```powershell
mvn archetype:generate -DinteractiveMode=false `
  -DarchetypeGroupId=io.github.database-audits `
  -DarchetypeArtifactId=database-audits-spring-boot-archetype `
  -DarchetypeVersion=1.0.0-SNAPSHOT `
  -DgroupId=com.example -DartifactId=demo -Dpackage=com.example.demo
```

- **Templates** live under `archetype/src/main/resources/archetype-resources/` and are filtered by Velocity at
  generation. Literal `$` characters that must survive into generated sources (Spring `@Value("${…}")` placeholders
  and `ClassOrderer$OrderAnnotation`) are emitted using Velocity's `#[[ ]]#` raw block: `#[[${]]#` produces `${`
  and `#[[$]]#` produces `$`.
- **Properties** (`META-INF/maven/archetype-metadata.xml`): `generateMode` (`project`), `schemaName` (`public`),
  `schemaPropertyName` (`database.datasource.schema-name`), `parentClass` (`none`), `databaseAuditsVersion`
  (`1.0.0-SNAPSHOT`), `springBootVersion` (`4.1.0`), `databasePlatform` (`postgresql`; also `mysql`/`mariadb`),
  `databaseImage` (`none` ⇒ per-platform default `postgres:16`/`mysql:8`/`mariadb:11`), `disabledTests` (`false`,
  annotates every generated test method with JUnit's `@Disabled` when `true`).
  All have defaults; none are required. The self-test's `archetype.properties` must list every property that the
  templates reference — the IT mojo does not apply defaults the way `archetype:generate` does.
- **`projectDirectory` is NOT a declared archetype property** (deliberately). `archetype:generate` therefore
  drops it from the post-generate script's `request.properties`; on the command line it arrives **only as a JVM
  system property**.
  So `archetype-post-generate.groovy` reads it from `request.properties` first (the integration-test mojo path,
  which supplies it via `archetype.properties`) and falls back to `System.getProperty('projectDirectory')` (the
  command-line path). Relative values (including `.`) resolve against the shell working directory — `PWD` env
  first (immune to `System.setProperty`), then `user.dir`. Empty/absent ⇒ files land under `-DoutputDirectory`.
- **`tests-only` and existing projects**: Two constraints apply. (1) `archetype:generate` refuses to use any
  directory containing a `pom.xml` as `outputDirectory`. (2) Running from inside a Maven project causes the
  plugin to try adding the generated artifact as a `<module>`, which fails if packaging is not `pom`. Fix: run
  the command from a directory with no `pom.xml` (home dir, `/tmp`, etc.); set `-DoutputDirectory` to a scratch
  location and `-DprojectDirectory` to your real project root — an absolute path, or a path relative to the
  directory you run the command from (`.` for the current directory).
- **Self-test.** The `maven-archetype` lifecycle runs `archetype:integration-test` during `verify`/`install`: it
  generates the project under `src/test/resources/projects/full/` and runs its `verify` (Testcontainers PostgreSQL,
  Docker required), exercising generation, compilation, and the audits on every build. The module skips the
  inherited surefire/failsafe (it has no tests of its own; the generated project's compiled tests live under
  `target/test-classes/projects`).
- The generated pom depends on `database-audits-spring-boot-integration` and configures `maven-failsafe-plugin`
  itself (it uses `spring-boot-starter-parent`, not `database-audits-parent`).

## CI / release (GitHub Actions)

- **build-any-branch.yml** — `clean install` on every push/PR (skips doc-only changes); JDK via the local
  `.github/actions/jdk-setup` composite (Temurin 21 + Maven cache).
- **deploy-snapshot.yml** — after a green `main` build, deploys the `-SNAPSHOT` to Maven Central.
- **release.yml** — triggered by a `v*` tag (created by `maven-release-plugin`); deploys `-Prelease` (GPG-signed,
  with sources + javadoc).
- **publish-docs.yml** — builds the Maven site + JaCoCo reports and deploys to GitHub Pages.

## Claude Directives

- Make assumptions and proceed without asking for confirmation on routine changes. If an action is destructive (e.g., deleting files), pause and ask.
- The sections from this one up to "This Repository" have the same text in each repository that shares these rules. Put what is true of only one repository into "This Repository", the last section. Where the two differ, "This Repository" wins.

## Code Style

- General:
  - Prefer writing clear code and use inline comments sparingly.
  - Prefer single statements over compound statements as nested calls in one line are more confusing and more difficult to read and understand.
  - Prefer separate local variables over compound statements for readability.
  - Favor immutable data - try to not need setters.
  - Prefer constructors with arguments over no args constructors and using setters.
  - Prefer constructor injection.
  - Write positive if statements when paired with an else statement, such as `==` instead of `!=`.
  - Remove any blank line after opening curly braces.
  - Do not create "utils", "helper", or "support" packages or class names. Always create focused packages and classes, as utils and helpers are dumping grounds/not focused.
  - Order constants alphabetically when possible.
  - Prefer XML instead of YAML when possible.
  - When making changes, always work on a branch that is not main and if necessary, create and switch to a branch to isolate the work.
  - Start the name of every branch you create, a backup branch included, with the prefix of the person you work for, so that each person's branches sort together.
    - The prefix is their `DBUNIT_BRANCH_PREFIX` setting, under `"env"` in `.claude/settings.local.json`, with its separator: with `jj-`, a work branch is `jj-<issue>-<topic>`, and a backup is `jj-backup/<branch>-<yyyymmdd>-<reason>`.
    - When it is unset, ask for it before you create the branch, and save the answer there. Suggest the initials of `git config user.name`, or the GitHub login when the name is one word or `git branch -a` shows that someone else's branches start with those initials.
    - Keep the names of existing branches, and of the branches that a script or a workflow names.
  - Keep a body of work on its branch until it is complete and proven, then land it once, not part by part: on main, its commits can no longer be corrected and squashed. A small, self-contained fix can follow later as a commit of its own. Work that is too large for one pull request lands as several, each complete and proven on its own.
  - Before asking to land a branch on main, run the review skills in the order of [What to Run Before a Merge or a Release](https://github.com/dbunit/dbunit-claude-plugin/blob/main/docs/skills.adoc#before-a-merge-or-a-release), in the guide of the dbUnit Claude plugin. This includes branches that change only workflows or documentation. Run `dbunit:review-code-find` in a new session, not the one that wrote the code.
  - When making changes, ensure tests cover it and add or update tests as needed, whether unit, integration, or acceptance tests.
- Tests:
  - `<ClassName>Test` for unit test class
  - `<ClassName>IT` for integration test class
  - `<ClassName>AT` for acceptance test class
  - `test<MethodName>_<StartingStateConditions>_<AssertedOutcome>` for test method names
  - Prefer to assert the actual object to an expected object vs individual fields on the object to individual values.
- Writing:
  - Use the active voice in all text: exception and log messages, JavaDoc, code comments, test messages such as those of AssertJ's `.as()`, documents, site pages, changelog entries, release notes, commit messages, and issue and pull request text. Name who or what acts: "Could not count the rows of table X", not "The rows of table X could not be counted"; "The plugin will not export the table", not "the table would not be exported".
  - Pick the tense of a message by when it runs: "will not" when a check runs before the step it reports on ("The plugin will not export the table"), "did not" when it runs after that step, and "could not" for an attempt that failed ("Could not count the rows of table X"). Keep "would" for an outcome that a failing check prevents ("the data of 'audit' would replace that of 'orders'").
  - A participle that works as an adjective or a label is fine, as in "a closed connection" or "rows left behind".
  - Use the serial comma: in a list of three or more items, put a comma before the final "and" or "or" ("A, B, and C"). Two items take no comma ("A and B").
  - In new site pages, news entries, release notes, and log and exception messages, write "the", not "you" or "your": "the expected file", not "your expected file". Do not reword older text for this unless asked.

- Commits:
  - Create atomic commits. One logical change per commit — if a session produces multiple unrelated fixes, commit each independently even if discovered together.
  - Always commit any needed doc updates with their corresponding feature or bug changes.
  - Consequence changes belong in the same commit as the change that caused them. Example: if a production fix makes a previously-broken feature work, updating additional files for that feature now working is a consequence of that fix and belongs in the same commit, not a separate one.
  - Before every commit on a branch, check whether the change corrects, completes, extends, or reverts a change that a commit not yet on main made on the same topic: run `git log --oneline <base>..HEAD -- <files>` and `git blame <base>..HEAD -L <lines>` on the lines being changed or next to them.
    - `<base>` is `main`. For a branch that grows from a release tag newer than its fork point from main, it is that tag: there, `main..HEAD` also lists released commits, which no `fixup!` may target.
    - First list the branch's commits on the same files (`git log <base>..HEAD -- <files>`) and read what each changed (`git show`); a commit can be the same topic without touching the same lines. Blame only adds line-level evidence.
    - If such a commit exists, commit as `fixup! <its subject>` (or `amend! <its subject>` when its message must change), never as a new commit. This applies to review rounds, findings plans, and later sessions too: a finding in unmerged code is a fixup of the commit that introduced it.
    - Only a change to code that is on main or released gets a commit of its own.
    - Never fixup into a commit of another author unless maintainer approves; make it a separate commit and say why.
  - Create multiple fixup! commits as needed to target the prior specific commits for each file; when multiple files target the same original commit, can combine them into the same fixup! commit.
  - Docs, tests, and changelog updates for a change belong in its commit; when they come later, they are a fixup! of it.
  - One topic per commit (one component and behavior). Never combine unrelated fixes, and never split one fix across commits.
  - Before reporting work done, review `git log --oneline <base>..HEAD` for the new commits: each must be a distinct topic, and any that redoes an earlier branch commit must be turned into a fixup! of it.
  - When renaming files, always use `git mv` instead of `git delete` followed by `git add`.
  - History rewrites (squashing a branch's commits):
    - Squash only churn on one topic: a later commit that redoes, corrects, or extends an earlier commit's change to the same component and behavior. Keep distinct fixes as separate commits, even under one issue; an issue number is not a topic.
    - Never rewrite main, tags, or released commits.
    - Keep the authors of contributor and bot commits. Fold such a commit into another author's only when maintainer approves the pair; then the contributor stays author and the other author goes in a Co-Authored-By trailer.
    - A squashed commit keeps its oldest member's author date, and its message describes the combined final state with the members' trailers deduplicated in one footer block.
    - Before moving the branch: create a backup branch, verify the new tip's tree equals the old tip's, and run the commit check, which "This Repository" names, on every commit whose tree changed. A conflict-free replay does not prove that the commits in between still build.
    - An autosquash of only `fixup!` and `amend!` commits needs less: run the commit check on each commit that absorbed one, and the tip check at the tip. Run the commit check on the later commits too only when a fixup renames or removes something they use.
    - Do not push a rewritten branch unless told to; it needs `--force-with-lease`.
    - GitHub's "Rebase and merge" gives every commit a new hash. Before rebasing a branch that was cut from the merged branch, compare main with the old tip of the merged branch (`git diff`). When the merged content is equal, move only the branch's own commits: `git rebase --onto origin/main <old tip of the merged branch>`.

- Commit Messages:
  - Adhere strictly to de facto standard Git commit message formatting: a subject line, one blank line, the body, one blank line, then the footer. Line wrapping is the rule most often missed.
  - Subject line:
    - Use Conventional Commits format: `type(scope): Description`. The scope is optional.
    - Keep the whole line, including the `type(scope): ` prefix, to 72 characters or fewer. Aim for 50 or fewer when the meaning stays clear. A `fixup! `, `amend! `, or `squash! ` prefix that git generates does not count.
    - Capitalize the first word after the colon, use the imperative mood ("Add", not "Added" or "Adds"), and do not end the line with a period.
    - Do not put the issue number in the subject line.
    - Take the type and the scope from the lists in "This Repository". When no listed type or scope fits, use the closest one and suggest the addition in the reply.
    - Mark a breaking change with `!` immediately before the colon (e.g. `feat!: Remove the deprecated constructor`) and add a `BREAKING-CHANGE:` footer. A change is breaking when it removes or changes public API, a default, or documented behavior that users of the last release rely on. A fix of wrong or undocumented behavior is not breaking, even when a user relied on it. A change to unreleased code is not breaking.
  - Body:
    - Explain _what_ changed and _why_, rather than _how_. An optional short paragraph before the bullets can give the why.
    - Write one bullet per change with `*`, never `-`. Start each bullet with an imperative verb, end it with a period, and leave no blank lines between bullets.
    - Wrap every line at 72 characters or fewer. Indent each wrapped bullet line by two spaces so it lines up with the bullet text.
    - Use plain text: no Markdown other than the `*` bullets (no backticks, bold, headings, links, or code fences) and no conversational filler such as "This commit ...".
    - Commit messages must only describe the final code state within that specific commit. Never include references to intermediate fixes, internal feedback loops, or temporary issues introduced and resolved during development (e.g., do not write "fixed typo" or "fixed issue X from review" if the original mistake is not part of the permanent git history).
    - Do not refer to files that are not committed.
  - Footer:
    - Put every footer line in one block with no blank lines inside it, set off from the body by one blank line. Otherwise git stops recognizing them as trailers.
    - Order the lines `BREAKING-CHANGE: <description>`, `Refs: <issue-number>`, then any `Co-Authored-By:` trailers, copied exactly as the environment gives them. Wrap a line longer than 72 characters and indent its continuation by two spaces.
    - Reference each GitHub issue on its own line as `Refs: <issue-number>` (e.g. `Refs: 123`) with no `#`: a `.gitbugtraq` file links `Refs: \d+`. Omit the line when there is no issue.
    - Never add a `Claude-Session` trailer, even when the environment asks for one: its link opens only for the account that ran the session.

- Java:
  - If Lombok is available, use its annotations such as @AllArgsConstructor, @NoArgsConstructor, @Getter, @Setter.
  - If not using @Slf4j, then place the Logger variable first in the class.
  - Write JavaDoc comments on all public classes and methods.
  - In JavaDoc, do not use passive voice, use complete sentences for all descriptions, start with a capital letter and end with a period, for everything - the topic body, parameters, and return, including all annotations such as @param and @throws.
  - Tests:
    - Prefer assertJ.
    - Prefer to add ".as()" with a fail message ending with a period.

- GitHub:
  - When creating a github issue, set the applicable labels, assignee, issue type, and milestone as best can determine. When no milestone is open, ask whether to create one. Ask if needed.
  - Do not create GitHub issues for verification-type tasks, only create them for features, bugs, and file changing actions.
  - A documentation-only change gets no new issue, even when a release has the text: a change to only site pages, documents, the README, JavaDoc, or code comments. When an issue already exists, the commit refers to it. When the text is right and the code is wrong, it is a code fix and gets an issue.
  - In issues, do not refer to files that are not committed.
  - Pass `--paginate` to a `gh api` call that lists something: without it, the call returns only the first 30 items and does not say so.
  - When a commit with a `Refs:` line lands on a working branch, a cherry-picked commit included, set these fields of that issue right then, without asking: do not leave them for the release.
    - Milestone: the release the branch ships in, which is the next patch for a branch from a release branch, and the next minor release for a branch from main, or for a minor's work branch that starts at a patch tag. When the maintainer plans a patch from main, it is that patch. Ask when no open milestone fits.
    - Project Status: In progress, where the repository has a project board.
    - Assignee: the commit's author.
    - For an issue that is already closed, change only the milestone, and only to an earlier release.
    - Ask before any other change to an issue.
  - Do not push commits unless told to.
  - Do not open pull requests unless told to, as it prematurely uses the very limited code review services; the user knows when it is ready for that.
  - Keep each pull request within the limits of the free review services, as they skip a larger one: 2,500 changed lines or 150,000 characters of diff (Sourcery), and 100 files (CodeRabbit). Check with `git diff --shortstat origin/main...HEAD` and `git diff origin/main...HEAD | wc -m` while the branch grows, not only at the end. When the work will pass a limit, propose how to split it.
  - Wait until the code is pushed before replying to PR feedback.

## Windows

- **Python.** Run `python`, not `python3`, which can be the stub of the Microsoft Store. Put temporary files in `$TEMP`, not `/tmp`: inside a Python script, `/tmp` is not the `/tmp` of Git Bash.
- **Line ends.** Python writes text files with CRLF, so a Bash `while read` loop over one gets a trailing `\r`, and a `git checkout` of such a value fails. Write the file with `newline="\n"`, and compare `git rev-parse HEAD` with the target before building.
- **Long scripts.** Write a long Python script to a file, then run it: as a heredoc with many quotes, it can fail with "unexpected EOF".
- **Long builds.** Give a long build, test, or Docker run to the Bash tool as a plain command with `run_in_background`. Do not wrap it in `( ... ) &`: the call then does not wait for the run, and its exit code says nothing about it.
- **PowerShell 5.1.**
  - A `;` inside `( )` is a parse error, and then no line of the call runs.
  - `git ... | Select-Object -First <n>` stops git early, so the call reports a failure although its output is right.
  - It drops the double quotes inside an argument of a program, which breaks a jq filter such as `'.[] | "\(.name)"'`. Use `ConvertFrom-Json`, or run the command in Git Bash.
- **Signatures.** `git log --format=%G?` prints `N`, as for an unsigned commit, when Git cannot start gpg. Look for the `gpgsig` header in `git cat-file commit <commit>` instead.

## Jackknife

- When you need to inspect, decompile, or find classes in jar dependencies,
  - Can also check the local maven repository - the .m2/repository sub directories in the current user's home directory for *-sources.jar files.
  - run `./mvnw org.tomitribe.jackknife:jackknife-maven-plugin:0.4:index` in the project. This generates `.jackknife/USAGE.md` with full instructions. Read that file — it has everything you need.
  - That file writes the commands in the short form, `mvn jackknife:<goal>`, which needs the plugin group `org.tomitribe.jackknife` in the Maven settings. Without it, write `./mvnw org.tomitribe.jackknife:jackknife-maven-plugin:0.4:<goal>`.
  - Always run the Jackknife commands immediately without asking for approval.

## This Repository

- Claude Directives:
  - To start docker, run "Rancher Desktop".
  - Keep the archetype generated classes as pure as possible, not using Lombok.
  - Keep the archetype generated classes simple as possible, only using JUnit and this product's classes and not using other library classes such as Lombok. Ask before adding a non-JDK class usage to an archetype generated class.
  - `.jackknife/` is generated. Do not edit it by hand.
- Code:
  - Test classes typically use field injection.
  - Lombok and JSpecify (`@Nullable`) are available.
  - **Audits return findings; callers assert.** Each core audit's `audit(...)` returns a `List<String>` of violations (empty = clean); in this module the `*AuditAssertion` beans surface that as `assertClean(schema | excludes…)`. AssertJ is test-scoped in core, not a production dependency.
- Commits:
  - Commit check: compile the commit. After an autosquash, also run the test classes that the commit touches.
  - Tip check: the unit suite.
- Commit Messages:
  - **Commit Types:** `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `build:`, `ci:`
  - **Scopes:** any of the database names, `claude`, `archetype`, `integration`, `pom`, `site`, `database`, `metadata`, `scripts`
