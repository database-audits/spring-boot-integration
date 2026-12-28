# database-audits-spring-boot-integration

The facts that the skills of the [dbUnit Claude plugin](https://github.com/dbunit/dbunit-claude-plugin) need, besides those of the `CLAUDE.md`. The settings for their scripts are in `repository.json`.

* **Release tags.** `v<x.y.z>`, which `maven-release-plugin` creates.
* **Layout.** Two Maven modules. `integration` has the Spring wiring, with `src/main/java`, `src/test/java`, and the site pages in `src/site/asciidoc`. `archetype` generates the example tests from the templates in `src/main/resources/archetype-resources`, and each folder of its `src/test/resources/projects` is one test.
* **Rules check.** The `skipRules` setting leaves out `final-class`: the `CLAUDE.md` does not have this rule. The script does not check the scope and the type of a commit, as the `CLAUDE.md` has no list in the form that it reads, so compare them with the line "Commits" there. The repository has no `changes.xml`, so the script does not check the rules for one. Ignore a hit on a commit that `maven-release-plugin` made, such as `build(release): prepare release v3.1.0`.
* **Credit check.** It does not apply, as it reads the `changes.xml`.
* **Snapshot for probes.** Only the integration module can run probes: `snapshot.sh . <sha> <dir> -pl integration`. The snapshot is then `<dir>/integration`. Prove a claim about a template with a project of `src/test/resources/projects`, run on a copy of the repository.
* **Compiling one commit.** The default, a compile with the Maven wrapper. It compiles no template, as those become Java code only in the tests of the archetype.
* **Tip checks.** `verify_copy.sh . <work dir> <name>` runs that of the `tipChecks` setting, `clean install`: the tests of both modules. Start Docker first, as the generated projects need a database. The command also puts both artifacts into the local Maven repository, in the place of those of the same `-SNAPSHOT` version, because the generated projects take them from there.
* **Database checks.** None beyond the tip checks, which run the generated tests on PostgreSQL and MySQL.
* **Sweeps.** The written rules, probes, the public API diff of the integration module against the jar of the last release, the Java blocks of the site, stale names, and the flat diff lists. The templates are no Java files that compile, so search them with `git grep` too. The time-zone matrix does not apply: the pom does not read `test.timezone`.
* **Checks while working.** `./mvnw verify -pl integration -Dit.test=<Class>` runs one test class of the integration module, without Docker. After a change to a template, run the tip check.
* **Site.** Build it in a throwaway copy with `./mvnw clean package site -DskipTests -pl integration`, and read the changed pages under `integration/target/site`.
* **CI.** `build-any-branch.yml` has one job, `compile-and-unit-test`, which runs `clean install` on Linux, with the tests of the archetype. It cannot start by hand. A pull request has a run of its own, also for a branch of the repository, and only that run builds the merge with the base branch. A push that changes only the site, `*.adoc` files, or `*.md` files starts no build. Reproduce with `./mvnw clean install`. Of `known-causes.md`, only the first part applies. `ci_summary.py` has no cause for an image that Testcontainers could not pull from Docker Hub. `publish-docs.yml` publishes the site, from `main` only.
* **Releases.** Every release so far shipped from `main`, and there is no release branch. `issue_status.py` expects the next minor release for work on `main`: when the maintainer plans a patch release from `main`, that patch is the right milestone, and the difference is no mistake. `releasing.adoc` has the steps.
* **Issues.** The label group is `area:`, with one label for each module: `area: archetype` and `area: spring integration`. There is no project board.

## Rules reviews keep catching

* A change to an audit of `core` changes four places here: `DatabaseAuditSuite`, the `*AuditAssertion`, the bean in `DatabaseAuditTestConfiguration`, and the configuration that the archetype generates for one datasource.
* The generated classes use only JUnit and the classes of this product: no Lombok, and no other library.
