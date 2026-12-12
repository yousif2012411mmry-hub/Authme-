# FlaronAuth 0.1.0 — source project

Target: Paper 1.21.11, Java 21. Intended for an offline-mode Java server with Geyser/Floodgate.

## Build on GitHub Actions

1. Upload the contents of this folder to the root of your GitHub repository (keep the `.github/workflows/build.yml` path).
2. Open the repository's **Actions** tab.
3. Select **Build FlaronAuth** and run it with **Run workflow**, or push a commit to `main`/`master`.
4. When the run succeeds, open the run and download the **FlaronAuth-JAR** artifact. The JAR is inside the downloaded artifact ZIP.

## Build locally

Install JDK 21 and Maven 3.9+, then run from this folder:

```bash
mvn clean package
```

The plugin JAR should be created at `target/FlaronAuth-0.1.0.jar`.

## First test installation

1. Do NOT remove FrozenAuth yet.
2. Stop the test server and back up the entire server and the old auth data file.
3. Build the JAR and put it in `plugins/` on a separate test server first.
4. Start once, then stop. Put a COPY of the old `data.yml` in `plugins/FlaronAuth/`.
5. Start and run `/fa import data.yml` as an operator.
6. Check the console import counts and test with a disposable account before any live migration.

The current importer expects old entries at `players.<uuid>.name` and `players.<uuid>.password`. It does not edit the source file. Confirm the old file's format before relying on migration; existing PBKDF2 hashes are only reusable if the old format matches the verifier.

## Important limitations

- This is a source project, not a precompiled or tested JAR.
- Premium ownership verification is not implemented. On an offline-mode server, a username alone does not prove Minecraft account ownership. Do not enable a name-only premium bypass.
- Bedrock bypass uses Floodgate's API via reflection.
- Test on a copy of the server first. Do not replace FrozenAuth on the live server until migration and gameplay tests pass.
