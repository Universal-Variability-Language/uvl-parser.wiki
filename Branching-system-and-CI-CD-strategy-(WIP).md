# Branching & Release Strategy (PyPI + Maven Central)

We maintain two long-lived branches:

* **`main`** — production-ready.

  * **Python**: a Git tag here (e.g., `v1.4.0`) corresponds to a **stable PyPI release** `1.4.0`.
  * **Java**: a Git tag here corresponds to a **Maven Central release** (non-SNAPSHOT), staged and then released from OSSRH to Central.

* **`develop`** — integration branch.

  * **Python**: every push produces a **PEP 440 dev pre-release**: `X.Y.Z.devN`.
  * **Java**: every push produces a **SNAPSHOT**: `X.Y.Z-SNAPSHOT`, published to the OSSRH **snapshots** repository.

Feature branches (`feature/*`, `fix/*`) merge into `develop`; only reviewed code flows `develop → main`.

---

## Versioning

We use **Semantic Versioning**: `MAJOR.MINOR.PATCH`.

### Python (PyPI)

* While working toward the next stable `X.Y.Z`, `develop` publishes dev builds:

  * `X.Y.Z.dev0`, `X.Y.Z.dev1`, … (increments on each publish).
* When we tag on `main` (e.g., `v1.4.0`), we publish **`1.4.0`** (no suffix).
* After a stable release, bump `develop` to the next train (e.g., `1.5.0.dev0`).

### Java (Maven Central)

* While working toward `X.Y.Z`, `develop` uses a **SNAPSHOT** version:

  * `X.Y.Z-SNAPSHOT` (the same coordinate is overwritten on each push).
* When we tag on `main`, we set a **release** version:

  * `X.Y.Z` (no `-SNAPSHOT`), sign, **deploy to OSSRH staging**, then **release** to Maven Central.
* After releasing, bump `develop` to the next train, e.g., `X.(Y+1).0-SNAPSHOT` (or `X.Y.(Z+1)-SNAPSHOT` if patch train).

---

## Typical Cycle

1. Work on `feature/*` / `fix/*` from `develop`; PR into `develop`.
2. **Python dev build** (`X.Y.Z.devN`) and **Java SNAPSHOT** (`X.Y.Z-SNAPSHOT`) become available for testing.
3. When ready:

   * Create a **release PR** from `develop` → `main` (changelog, docs, final version).
   * **Tag `main`** as `vX.Y.Z`.
   * Publish **PyPI** `X.Y.Z` and **Maven Central** `X.Y.Z`.
4. Immediately bump `develop`:

   * **Python** → `X.(Y+1).0.dev0`
   * **Java** → `X.(Y+1).0-SNAPSHOT`

---

## How consumers install/test pre-releases

### Python (dev pre-releases)

* Opt in to pre-releases:

  ```bash
  pip install --pre your-package==1.4.0.dev7
  ```
* Or allow any latest pre-release:

  ```bash
  pip install --pre your-package
  ```

### Java (SNAPSHOTs)

Add the snapshots repository and depend on `-SNAPSHOT`.

**Maven**

```xml
<repositories>
  <repository>
    <id>ossrh-snapshots</id>
    <url>https://s01.oss.sonatype.org/content/repositories/snapshots/</url>
  </repository>
</repositories>

<dependency>
  <groupId>your.group.id</groupId>
  <artifactId>your-artifact</artifactId>
  <version>1.4.0-SNAPSHOT</version>
</dependency>
```

---

## Practical version bumps (what we actually change)

### Python

* `pyproject.toml` (or `setup.cfg` / `setup.py`) holds the base version:

  * On `develop`: `1.5.0.dev0` (increment `.devN` implicitly on each dev publish).
  * On `main` tag: set to `1.5.0`, publish, then advance `develop` to `1.6.0.dev0`.

### Java

* `java/pom.xml` holds the version:

  * On `develop`: `1.5.0-SNAPSHOT`.
  * On `main` tag: set to `1.5.0` (no suffix), deploy & release, then advance `develop` to `1.6.0-SNAPSHOT`.

> Tip: for Java, `mvn versions:set -DnewVersion=1.5.0` (and later `-DnewVersion=1.6.0-SNAPSHOT`) helps keep bumps clean.

---

## Hotfixes

* Branch from **`main`**: `hotfix/1.4.1`.
* **Python**: bump to `1.4.1`, publish, tag `v1.4.1`.
* **Java**: bump to `1.4.1` (no `-SNAPSHOT`), deploy & release to Central, tag `v1.4.1`.
* Merge the hotfix back into `develop`; ensure `develop` stays on the next train (`1.5.0.dev*` / `1.5.0-SNAPSHOT`).

---

## Changelog & Tags

* **Tags**: `vX.Y.Z` (match code metadata).
* **Changelog**: aggregate changes on `develop`. Finalize under `X.Y.Z` at release.
* Commit messages: `feat:`, `fix:`, `docs:`, etc., to ease changelog generation.

