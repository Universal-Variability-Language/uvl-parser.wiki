> Assumptions:
> – The Java module is in `./java`.
> – You use `make java_parser` (which runs `mvn package` and `mvn install`).
> – You’ll deploy through Sonatype OSSRH to Maven Central.

## 0) One-time setup with Sonatype (OSSRH)

1. Create a Sonatype (OSSRH) account and request access for your **Group ID** (e.g., `io.github.yourname` or your domain).
2. When Sonatype confirms, you’ll be able to deploy to the staging repository at `s01.oss.sonatype.org`.

> I’ll tailor snippets if you tell me your final **groupId/artifactId**.

---

## 1) Prerequisites on your machine

Install Java, Maven, and your dev tools:

```bash
# From the repository root
make dev    # installs antlr4-tools, python deps (safe to run even if you only need Java)
# If you don't want Python bits, ensure you have:
# - Java 11+ (or the version you target)
# - Maven 3.8+
# - ANTLR (if your Java build requires it)
```

Optional check:

```bash
java -version
mvn -version
```

---

## 2) Generate & build the Java parser locally

From the repo root:

```bash
make java_parser
# (equivalent to `cd java && mvn package && mvn install`)
```

This compiles and installs the artifact to your local `~/.m2` for downstream testing.

---

## 3) Create and load a GPG key (for signing)

Maven Central requires signed artifacts.

### 3.1 Generate a key (one time)

```bash
gpg --full-generate-key
# Type: RSA and RSA
# Size: 4096
# Expiration: up to you (e.g., 2y)
# Name/Email: matches your project identity
# Choose a strong passphrase
```

List keys and note the **KEY_ID**:

```bash
gpg --list-secret-keys --keyid-format LONG
```

### 3.2 Publish your public key

Upload your **public** key to a key server (so Central can fetch it):

```bash
gpg --keyserver hkps://keys.openpgp.org --send-keys <YOUR_KEY_ID>
```

(You can also use `keyserver.ubuntu.com`.)

---

## 4) Configure Maven credentials and signing

Create (or edit) `~/.m2/settings.xml` with your Sonatype creds and GPG passphrase:

```xml
<settings>
  <servers>
    <!-- Match the <distributionManagement>/<repository>/<id> in your POM -->
    <server>
      <id>ossrh</id>
      <username>${env.SONATYPE_USERNAME}</username>
      <password>${env.SONATYPE_PASSWORD}</password>
    </server>
  </servers>

  <profiles>
    <profile>
      <id>release</id>
      <properties>
        <!-- Let the maven-gpg-plugin find your key -->
        <gpg.executable>gpg</gpg.executable>
        <gpg.passphrase>${env.GPG_PASSPHRASE}</gpg.passphrase>
      </properties>
    </profile>
  </profiles>

  <activeProfiles>
    <activeProfile>release</activeProfile>
  </activeProfiles>
</settings>
```

Then export the env vars in your shell (or use your preferred secret manager):

```bash
export SONATYPE_USERNAME="your-sonatype-username"
export SONATYPE_PASSWORD="your-sonatype-password"
export GPG_PASSPHRASE="your-gpg-passphrase"
```

---

## 5) Ensure your `pom.xml` is Central-ready

In `./java/pom.xml`, include:

* **Coordinates**: `<groupId>`, `<artifactId>`, `<version>`
* **Project metadata**: `<name>`, `<description>`, `<url>`
* **Licenses**
* **Developers**
* **SCM** (Git repo URL)
* **Distribution Management** pointing to OSSRH
* **Plugins**: `maven-source-plugin`, `maven-javadoc-plugin`, `maven-gpg-plugin`, `nexus-staging-maven-plugin`

Example (adjust ids and URLs):

```xml
<project>
  <modelVersion>4.0.0</modelVersion>

  <groupId>io.github.yourhandle</groupId>
  <artifactId>uvl-parser</artifactId>
  <version>1.2.3</version>
  <name>UVL Parser (Java)</name>
  <description>Java parser for UVL</description>
  <url>https://github.com/yourhandle/your-repo</url>

  <licenses>
    <license>
      <name>Apache License, Version 2.0</name>
      <url>https://www.apache.org/licenses/LICENSE-2.0</url>
      <distribution>repo</distribution>
    </license>
  </licenses>

  <developers>
    <developer>
      <id>jgalindo</id>
      <name>José A. Galindo</name>
      <url>https://github.com/yourhandle</url>
    </developer>
  </developers>

  <scm>
    <url>https://github.com/yourhandle/your-repo</url>
    <connection>scm:git:https://github.com/yourhandle/your-repo.git</connection>
    <developerConnection>scm:git:ssh://git@github.com/yourhandle/your-repo.git</developerConnection>
    <tag>HEAD</tag>
  </scm>

  <distributionManagement>
    <repository>
      <id>ossrh</id>
      <name>OSSRH</name>
      <url>https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/</url>
    </repository>
    <snapshotRepository>
      <id>ossrh</id>
      <name>OSSRH Snapshots</name>
      <url>https://s01.oss.sonatype.org/content/repositories/snapshots/</url>
    </snapshotRepository>
  </distributionManagement>

  <build>
    <plugins>
      <!-- Attach sources -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-source-plugin</artifactId>
        <version>3.3.0</version>
        <executions>
          <execution>
            <id>attach-sources</id>
            <goals><goal>jar-no-fork</goal></goals>
          </execution>
        </executions>
      </plugin>

      <!-- Attach javadocs -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-javadoc-plugin</artifactId>
        <version>3.6.3</version>
        <executions>
          <execution>
            <id>attach-javadocs</id>
            <goals><goal>jar</goal></goals>
          </execution>
        </executions>
      </plugin>

      <!-- Sign artifacts -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-gpg-plugin</artifactId>
        <version>3.2.4</version>
        <executions>
          <execution>
            <id>sign-artifacts</id>
            <phase>verify</phase>
            <goals><goal>sign</goal></goals>
          </execution>
        </executions>
      </plugin>

      <!-- Stage/Release to OSSRH -->
      <plugin>
        <groupId>org.sonatype.plugins</groupId>
        <artifactId>nexus-staging-maven-plugin</artifactId>
        <version>1.6.13</version>
        <extensions>true</extensions>
        <configuration>
          <serverId>ossrh</serverId>
          <nexusUrl>https://s01.oss.sonatype.org/</nexusUrl>
          <autoReleaseAfterClose>true</autoReleaseAfterClose>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

> If your build generates code before compile (e.g., via ANTLR Maven plugin), ensure that plugin is also configured here.

---

## 6) Bump the version

Maven Central **won’t accept an already-released version**.
Edit `./java/pom.xml`:

```xml
<version>1.2.4</version> <!-- bump -->
```

Commit the change.

---

## 7) Build, sign, and stage the release

From the repo root:

```bash
# Regenerate and build locally (optional but good sanity step)
make java_parser

# Clean + deploy to OSSRH (staging)
cd java
mvn clean deploy
```

This will:

* Build the jar(s),
* Attach sources & javadocs,
* **Sign** them with your GPG key,
* Upload to **OSSRH staging**.

If `nexus-staging-maven-plugin` is configured as above with `autoReleaseAfterClose=true`, the staging repository will be **closed and released automatically**. Otherwise, you’ll need to log in to the Sonatype UI to **Close** then **Release** the staging repo.

---

## 8) Verify release on Maven Central

Propagation to Maven Central can take a few minutes. Then:

* Search for your `groupId:artifactId` on search.maven.org
* Or try consuming it:

```xml
<!-- in a test project -->
<dependency>
  <groupId>io.github.yourhandle</groupId>
  <artifactId>uvl-parser</artifactId>
  <version>1.2.4</version>
</dependency>
```

Run `mvn -U clean verify` in that test project to confirm it resolves from Central.

---

## 9) Snapshots (optional)

For snapshot pushes during development:

* Use an **-SNAPSHOT** version in `pom.xml` (e.g., `1.2.5-SNAPSHOT`)
* Deploy:

```bash
cd java
mvn clean deploy
```

Snapshots land in `https://s01.oss.sonatype.org/content/repositories/snapshots/` and are immediately available.

---

## Troubleshooting

* **401/403 auth errors**
  Check `~/.m2/settings.xml` `<server><id>ossrh</id>…` matches your POM’s `<distributionManagement><repository><id>ossrh</id>`. Verify env vars are exported and correct.

* **GPG signing fails / “no secret key”**
  Ensure `gpg --list-secret-keys` shows your key, and that the `maven-gpg-plugin` is picking it up. If you have multiple keys, configure `-Dgpg.keyname=<KEY_ID>`.

* **“Missing javadoc or sources”**
  Ensure the `maven-source-plugin` and `maven-javadoc-plugin` executions are present (Central requires them).

* **Staging not auto-released**
  Set `autoReleaseAfterClose=true` in `nexus-staging-maven-plugin` or log into Sonatype UI to manually **Close** then **Release** the staging repository.

---

## Quick command recap

```bash
# One-time
gpg --full-generate-key
gpg --keyserver hkps://keys.openpgp.org --send-keys <YOUR_KEY_ID>
# configure ~/.m2/settings.xml
export SONATYPE_USERNAME=...
export SONATYPE_PASSWORD=...
export GPG_PASSPHRASE=...

# For each release
make java_parser                 # or: (cd java && mvn package && mvn install)
# bump <version> in java/pom.xml
cd java && mvn clean deploy
```
