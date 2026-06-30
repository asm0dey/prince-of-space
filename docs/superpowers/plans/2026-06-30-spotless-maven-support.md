# Spotless Maven Support Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make prince-of-space usable from `spotless-maven-plugin`, document the working recipe, and correct the existing false README claim.

**Architecture:** `spotless-maven-plugin` has a **closed** set of step elements and **no SPI** for third-party `FormatterStepFactory`. The only generic escape hatch in the Maven plugin is `<jsr223>` (a JSR-223 / Groovy script). The recipe runs a one-line Groovy script that calls `io.princeofspace.Formatter#format(String)` from `prince-of-space-core`, with `prince-of-space-core` + `groovy-jsr223` added as `spotless-maven-plugin` dependencies. There is **no new production Java** — the deliverable is a documented recipe plus an end-to-end test that proves `mvn spotless:apply` formats Java through prince-of-space.

**Tech Stack:** Maven, `spotless-maven-plugin`, Groovy JSR-223 engine, `prince-of-space-core`, Apache `maven-invoker` (test only), JUnit 5, AssertJ, Gradle.

## Context — why this change

`README.md:90` currently tells Maven users to "add the same coordinate as a dependency of `spotless-maven-plugin`, then use `PrinceOfSpaceStep.create(...)` in the plugin configuration." **This is impossible.** `spotless-maven-plugin` is configured in XML; it recognizes only the step elements declared as `@Parameter` fields inside its own factory classes (`<googleJavaFormat>`, `<palantirJavaFormat>`, …). Maven binds XML to those fields by reflection. `FormatterStepFactory` is an interface, but there is no ServiceLoader / extension point — a third-party jar implementing it on the classpath is never wired into any `<java>` element. A truly native `<princeOfSpace>` element would require an upstream PR to `diffplug/spotless` (rejected: out of this repo's control, gated on their release cadence; the project's README Non-goals also list "First-party Maven/Gradle plugins").

Confirmed via Context7 against `/diffplug/spotless`: the JSR-223 step (`com.diffplug.spotless.maven.generic.Jsr223`) is "the only built-in generic mechanism for adding arbitrary custom logic without implementing FormatterStepFactory." So JSR-223 is the supported Maven path. Outcome: a working, tested `<jsr223>` recipe and accurate docs.

## Global Constraints

- JDK 21+ to build; published bytecode targets Java 17 (`--release 17`). (No new bytecode here.)
- Gradle group `io.github.agustafson.princeofspace`; dev `version=2.1.3-SNAPSHOT` (`gradle.properties`). README quick-start coordinates track `readmeMavenCoordinatesVersion=2.1.2` and are written by `./gradlew syncReadmeVersions` — do not hand-edit pinned version strings that the sync owns.
- Java package for implementation is `io.princeofspace.*`; classes in `io.princeofspace.internal` are package-private. (No internal classes touched here.)
- Every test touching `Formatter` must assert idempotency: `format(format(x)) == format(x)`. The Maven e2e test satisfies this by running `spotless:apply` twice and asserting the second run is a no-op.
- This change does **not** alter formatter output shape, so `docs/canonical-formatting-rules.md` is untouched. A public-knob/policy decision **is** introduced, so `docs/technical-decision-register.md` gets a new TDR (CLAUDE.md rule).
- New tracked files must be `git add`-ed explicitly; confirm `git status` is clean for intended changes before committing.

## File Structure

- `gradle/libs.versions.toml` — add `maven-invoker` version + library alias (test-only dependency).
- `modules/spotless/build.gradle.kts` — add `maven-invoker` as `testImplementation`; add a gated Gradle task (or test JVM arg wiring) that runs the e2e test only when `PRINCE_MAVEN_IT=true`, after `:core:publishToMavenLocal`.
- `modules/spotless/src/test/resources/maven-it/pom.xml` — fixture Maven project: `spotless-maven-plugin` with `<dependencies>` (groovy-jsr223 + prince-of-space-core) and a `<java>` → `<jsr223>` step running the prince-of-space Groovy one-liner.
- `modules/spotless/src/test/resources/maven-it/src/main/java/it/Sample.java` — deliberately mis-formatted input that prince-of-space will reformat.
- `modules/spotless/src/test/java/io/princeofspace/spotless/PrinceOfSpaceMavenJsr223IT.java` — JUnit test that copies the fixture to a temp dir, runs `mvn spotless:apply` twice via maven-invoker, asserts the file got formatted and the second run is idempotent. Gated with `assumeTrue` on `PRINCE_MAVEN_IT`.
- `README.md` — correct the false `:90` Maven sentence; add a `### Spotless (Maven)` recipe block.
- `docs/technical-decision-register.md` — add **TDR-028** (Maven support is JSR-223; native element rejected).
- `docs/formatting-rules.md` — add a short Maven-usage pointer if the Gradle Spotless usage is documented there (mirror, don't duplicate the README recipe verbatim — link to it).

The canonical Groovy script string (keep identical everywhere it appears):

```groovy
new io.princeofspace.Formatter(io.princeofspace.model.FormatterConfig.defaults()).format(source)
```

---

### Task 1: JSR-223 Maven recipe fixture + gated end-to-end test

**Files:**
- Modify: `gradle/libs.versions.toml`
- Modify: `modules/spotless/build.gradle.kts`
- Create: `modules/spotless/src/test/resources/maven-it/pom.xml`
- Create: `modules/spotless/src/test/resources/maven-it/src/main/java/it/Sample.java`
- Test: `modules/spotless/src/test/java/io/princeofspace/spotless/PrinceOfSpaceMavenJsr223IT.java`

**Interfaces:**
- Consumes: `io.princeofspace.Formatter#format(String)` (exists at `modules/core/src/main/java/io/princeofspace/Formatter.java:98`), `io.princeofspace.model.FormatterConfig#defaults()` — both invoked from the Groovy script, not from Java.
- Consumes: `prince-of-space-core` resolved from the **local** Maven repo at the current dev version (`2.1.3-SNAPSHOT`), published by `./gradlew :core:publishToMavenLocal`.
- Produces: nothing for later tasks (Task 2 only reuses the canonical Groovy string above).

**Version note (resolve before committing):** the fixture needs a real published `spotless-maven-plugin` artifact version. The Gradle catalog's `spotless = "8.4.0"` is the **Gradle plugin id** version, NOT the Maven plugin artifact version. At time of writing the latest `com.diffplug.spotless:spotless-maven-plugin` is `2.44.5`. **Step 0 below confirms the current value;** put it in the fixture pom property `<spotless.maven.version>` and use whatever Maven Central actually resolves.

- [ ] **Step 0: Confirm the current spotless-maven-plugin version**

Run: `curl -s "https://search.maven.org/solrsearch/select?q=g:com.diffplug.spotless+AND+a:spotless-maven-plugin&core=gav&rows=1&wt=json" | grep -o '"v":"[^"]*"' | head -1`
Expected: a version like `"v":"2.44.5"`. Use that value for `<spotless.maven.version>` in the fixture pom. (If offline, use `2.44.5`.)

- [ ] **Step 1: Add maven-invoker to the version catalog**

In `gradle/libs.versions.toml`, under `[versions]` add:

```toml
maven-invoker = "3.3.0"
```

Under `[libraries]` add:

```toml
maven-invoker = { module = "org.apache.maven.shared:maven-invoker", version.ref = "maven-invoker" }
```

- [ ] **Step 2: Create the mis-formatted fixture input**

Create `modules/spotless/src/test/resources/maven-it/src/main/java/it/Sample.java`:

```java
package it;
class Sample{void m(){int x=1;System.out.println(x);}}
```

- [ ] **Step 3: Create the fixture pom with the JSR-223 recipe**

Create `modules/spotless/src/test/resources/maven-it/pom.xml`. Replace `@spotlessMavenVersion@` and `@princeVersion@` are NOT used — hardcode the confirmed values (the test does not filter resources). Use the version from Step 0 and the dev version `2.1.3-SNAPSHOT`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>it</groupId>
  <artifactId>prince-maven-it</artifactId>
  <version>0.0.1</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <spotless.maven.version>2.44.5</spotless.maven.version>
  </properties>

  <build>
    <plugins>
      <plugin>
        <groupId>com.diffplug.spotless</groupId>
        <artifactId>spotless-maven-plugin</artifactId>
        <version>${spotless.maven.version}</version>
        <dependencies>
          <dependency>
            <groupId>org.codehaus.groovy</groupId>
            <artifactId>groovy-jsr223</artifactId>
            <version>3.0.9</version>
          </dependency>
          <dependency>
            <groupId>io.github.agustafson.princeofspace</groupId>
            <artifactId>prince-of-space-core</artifactId>
            <version>2.1.3-SNAPSHOT</version>
          </dependency>
        </dependencies>
        <configuration>
          <java>
            <jsr223>
              <name>prince-of-space</name>
              <engine>groovy</engine>
              <script>new io.princeofspace.Formatter(io.princeofspace.model.FormatterConfig.defaults()).format(source)</script>
            </jsr223>
          </java>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

Note: `prince-of-space-core` and `groovy-jsr223` are declared as **plugin** `<dependencies>` so both the formatter classes and the Groovy engine sit on the plugin's classpath. `<jsr223>` itself needs only `name`/`engine`/`script`.

- [ ] **Step 4: Write the failing end-to-end test**

Create `modules/spotless/src/test/java/io/princeofspace/spotless/PrinceOfSpaceMavenJsr223IT.java`:

```java
package io.princeofspace.spotless;

import org.apache.maven.shared.invoker.DefaultInvocationRequest;
import org.apache.maven.shared.invoker.DefaultInvoker;
import org.apache.maven.shared.invoker.InvocationRequest;
import org.apache.maven.shared.invoker.InvocationResult;
import org.apache.maven.shared.invoker.Invoker;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

import java.io.File;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Stream;

import static java.util.Collections.singletonList;
import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assumptions.assumeTrue;

/**
 * End-to-end check that prince-of-space formats Java through spotless-maven-plugin's
 * {@code <jsr223>} step. Gated on {@code PRINCE_MAVEN_IT=true} because it shells out to a
 * real Maven and downloads spotless-maven-plugin + groovy from Maven Central.
 */
class PrinceOfSpaceMavenJsr223IT {

    @Test
    void mavenSpotlessApplyFormatsAndIsIdempotent(@TempDir Path work) throws Exception {
        assumeTrue("true".equals(System.getenv("PRINCE_MAVEN_IT")),
                "set PRINCE_MAVEN_IT=true to run the Maven end-to-end test");

        // Copy the fixture project into a writable temp dir.
        Path fixture = Path.of("src/test/resources/maven-it");
        try (Stream<Path> paths = Files.walk(fixture)) {
            paths.forEach(src -> copy(src, work.resolve(fixture.relativize(src))));
        }
        Path sample = work.resolve("src/main/java/it/Sample.java");

        // First apply: must reformat the file.
        runApply(work);
        String formatted = Files.readString(sample);
        assertThat(formatted).contains("int x = 1;");
        assertThat(formatted).doesNotContain("int x=1;");

        // Second apply: idempotent — file unchanged.
        runApply(work);
        assertThat(Files.readString(sample)).isEqualTo(formatted);
    }

    private static void runApply(Path projectDir) throws Exception {
        InvocationRequest request = new DefaultInvocationRequest();
        request.setPomFile(projectDir.resolve("pom.xml").toFile());
        request.setGoals(singletonList("spotless:apply"));
        request.setBatchMode(true);
        Invoker invoker = new DefaultInvoker();
        String mavenHome = System.getenv("MAVEN_HOME");
        if (mavenHome != null) {
            invoker.setMavenHome(new File(mavenHome));
        }
        InvocationResult result = invoker.execute(request);
        if (result.getExecutionException() != null) {
            throw result.getExecutionException();
        }
        assertThat(result.getExitCode()).as("mvn spotless:apply exit code").isZero();
    }

    private static void copy(Path src, Path dest) {
        try {
            if (Files.isDirectory(src)) {
                Files.createDirectories(dest);
            } else {
                Files.createDirectories(dest.getParent());
                Files.copy(src, dest);
            }
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

- [ ] **Step 5: Wire maven-invoker into the spotless module's test classpath**

In `modules/spotless/build.gradle.kts`, inside `dependencies { ... }`, add:

```kotlin
    testImplementation(libs.maven.invoker)
```

- [ ] **Step 6: Run the test WITHOUT the gate flag — verify it is skipped**

Run: `./gradlew :spotless:test --tests "io.princeofspace.spotless.PrinceOfSpaceMavenJsr223IT"`
Expected: the test reports as **skipped/aborted** (assumption not met), build PASSES. This proves the default build (and CI without the flag) is unaffected.

- [ ] **Step 7: Publish core locally, then run the gated test for real**

Run:
```bash
./gradlew :core:publishToMavenLocal
PRINCE_MAVEN_IT=true ./gradlew :spotless:test --tests "io.princeofspace.spotless.PrinceOfSpaceMavenJsr223IT" --info
```
Expected: PASS — `mvn spotless:apply` reformats `Sample.java` to contain `int x = 1;` and the second apply is a no-op. (Requires Maven on PATH / `MAVEN_HOME`, and network access to Maven Central. If `:core:publishToMavenLocal` publishes a different version than `2.1.3-SNAPSHOT`, update the fixture pom's `prince-of-space-core` version to match `gradle.properties` `version=`.)

- [ ] **Step 8: Confirm the normal build is still green**

Run: `./gradlew :spotless:test`
Expected: PASS (existing `PrinceOfSpaceStepTest` + the new IT skipped). Confirm `:spotless` jacoco coverage gate still holds — no new main code was added, so `PrinceOfSpaceStep` coverage is unchanged.

- [ ] **Step 9: Stage new files and commit**

```bash
git add gradle/libs.versions.toml modules/spotless/build.gradle.kts \
  modules/spotless/src/test/resources/maven-it/pom.xml \
  modules/spotless/src/test/resources/maven-it/src/main/java/it/Sample.java \
  modules/spotless/src/test/java/io/princeofspace/spotless/PrinceOfSpaceMavenJsr223IT.java
git status   # confirm nothing intended is left untracked
git commit -m "test: prove prince-of-space works in spotless-maven-plugin via JSR-223"
```

---

### Task 2: Correct the false README claim and document the Maven recipe + TDR

**Files:**
- Modify: `README.md` (the `### Spotless` section, ending at the line that currently starts "Put the Spotless module on the classpath…")
- Modify: `docs/technical-decision-register.md` (append TDR-028)
- Modify: `docs/formatting-rules.md` (add a one-line Maven pointer only if Spotless usage is already covered there)

**Interfaces:**
- Consumes: the canonical Groovy script string from the top of this plan (must match the fixture pom in Task 1 exactly).
- Produces: nothing.

- [ ] **Step 1: Fix the false Maven sentence in README**

In `README.md`, find the sentence ending the Spotless section:

> Maven: add the same coordinate as a dependency of `spotless-maven-plugin`, then use `PrinceOfSpaceStep.create(...)` in the plugin configuration.

Replace that single sentence with:

```markdown
Maven users cannot call `PrinceOfSpaceStep.create(...)` — `spotless-maven-plugin` is configured in XML and has no extension point for third-party steps. Use the JSR-223 recipe below instead.
```

- [ ] **Step 2: Add the Maven recipe block to README**

Immediately after the corrected paragraph (still inside the `### Spotless` area, before `### IntelliJ Plugin`), add:

````markdown
#### Spotless (Maven)

`spotless-maven-plugin`'s only generic step is `<jsr223>`. Run prince-of-space from a one-line Groovy script, with `prince-of-space-core` and a Groovy JSR-223 engine on the plugin classpath:

```xml
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <version>${spotless.maven.version}</version>
  <dependencies>
    <dependency>
      <groupId>org.codehaus.groovy</groupId>
      <artifactId>groovy-jsr223</artifactId>
      <version>3.0.9</version>
    </dependency>
    <dependency>
      <groupId>io.github.agustafson.princeofspace</groupId>
      <artifactId>prince-of-space-core</artifactId>
      <version>2.1.2</version>
    </dependency>
  </dependencies>
  <configuration>
    <java>
      <jsr223>
        <name>prince-of-space</name>
        <engine>groovy</engine>
        <script>new io.princeofspace.Formatter(io.princeofspace.model.FormatterConfig.defaults()).format(source)</script>
      </jsr223>
    </java>
  </configuration>
</plugin>
```

To change formatting options, build a non-default `FormatterConfig` in the script (the `source` variable holds the unformatted code; the script's return value is the formatted code).
````

(The `2.1.2` core version is the published-release coordinate — same value `syncReadmeVersions` writes elsewhere. If you re-run `./gradlew syncReadmeVersions`, confirm it leaves this block consistent; if the script doesn't manage this block, keep it pinned to `readmeMavenCoordinatesVersion`.)

- [ ] **Step 3: Add TDR-028 to the decision register**

In `docs/technical-decision-register.md`, after TDR-027, append:

```markdown
### TDR-028: Maven Spotless support is delivered via JSR-223, not a native step

- **Context:** Users asked to use prince-of-space from `spotless-maven-plugin`. The Gradle plugin accepts any `FormatterStep` via `addStep(PrinceOfSpaceStep.create(...))`, but the Maven plugin is XML-configured with a closed set of built-in step elements and exposes no SPI/ServiceLoader for third-party `FormatterStepFactory` implementations.
- **Decision:** Document and test the supported path: spotless-maven-plugin's generic `<jsr223>` step running a one-line Groovy call into `io.princeofspace.Formatter#format(String)`, with `prince-of-space-core` + a Groovy JSR-223 engine declared as plugin dependencies. Do **not** build a first-party Maven mojo (already a README Non-goal). A native `<princeOfSpace>` element would require an upstream change to `diffplug/spotless`; not pursued here.
- **Consequence:** README's prior instruction to "use `PrinceOfSpaceStep.create(...)` in the plugin configuration" was incorrect and is replaced by the JSR-223 recipe. An end-to-end test (`PrinceOfSpaceMavenJsr223IT`, gated on `PRINCE_MAVEN_IT`) runs `mvn spotless:apply` to guard the recipe.
```

- [ ] **Step 4: Add a Maven pointer in formatting-rules.md (only if Spotless is covered there)**

Run: `grep -n "Spotless" docs/formatting-rules.md`
- If Spotless usage IS documented there, add one line near it: `For Maven, use the spotless-maven-plugin \`<jsr223>\` recipe in the README.`
- If Spotless is NOT mentioned there, skip this step (don't introduce a new section — the README is the home for usage recipes).

- [ ] **Step 5: Verify docs build / links**

Run: `grep -n "PrinceOfSpaceStep.create" README.md`
Expected: the only remaining match is the Gradle `addStep(...)` example — the false Maven sentence is gone.

- [ ] **Step 6: Commit**

```bash
git add README.md docs/technical-decision-register.md docs/formatting-rules.md
git status
git commit -m "docs: correct Maven Spotless usage to JSR-223 recipe (TDR-028)"
```

---

## Verification (end-to-end)

1. **Default build unaffected:** `./gradlew :spotless:test` → PASS, the Maven IT skipped, jacoco gate holds.
2. **Full build:** `./gradlew build` → PASS (Spotless/Checkstyle/SpotBugs clean; no new main code).
3. **Real Maven proof:**
   ```bash
   ./gradlew :core:publishToMavenLocal
   PRINCE_MAVEN_IT=true ./gradlew :spotless:test --tests "*PrinceOfSpaceMavenJsr223IT*"
   ```
   → PASS: `mvn spotless:apply` reformats the fixture (`int x=1;` → `int x = 1;`) and the second run is idempotent.
4. **Docs accurate:** `grep -n "PrinceOfSpaceStep.create" README.md` shows only the Gradle example; the README Maven recipe matches the fixture pom's `<jsr223>` script verbatim; TDR-028 present.

## Self-Review

- **Spec coverage:** "add spotless maven support" → Task 1 delivers + tests the only viable mechanism (JSR-223); Task 2 documents it and removes the misleading claim. The native-element and own-mojo alternatives were ruled out (TDR-028, README Non-goals) and recorded.
- **Placeholder scan:** Version of `spotless-maven-plugin` is the one unresolved value; Step 0 resolves it with a concrete fallback (`2.44.5`) — not left as TBD. Core version `2.1.3-SNAPSHOT` (fixture) vs `2.1.2` (README published) is intentional and explained.
- **Type consistency:** The Groovy script string is identical in the fixture pom (Task 1 Step 3), README (Task 2 Step 2), and the canonical block at the top. `Formatter#format(String)` and `FormatterConfig#defaults()` verified to exist.
- **Risk:** The e2e test needs Maven + network; it is gated off by default so it never breaks offline/CI-without-flag builds. The gate flag `PRINCE_MAVEN_IT` mirrors the repo's existing `PRINCE_BENCH_*` opt-in pattern.
