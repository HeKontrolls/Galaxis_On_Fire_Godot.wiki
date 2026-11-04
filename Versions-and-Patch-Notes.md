````markdown
# Versions and Patch Notes

Galaxis on Fire is in active alpha development. Build identities help match a game session, bug report, or source checkpoint to the work it contains.

## Reading the version

For example, `v0.1.0-alpha+build.2` contains:

- **0.1.0:** Release version: major, minor, and patch numbers.
- **alpha:** Development channel. Beta and release-candidate channels are also supported.
- **build.2:** The increasing build number for that checkpoint.

The game version appears in its main menu and window title. It is separate from the Godot engine's version. Multiplayer checks the game build when joining.

## Patch notes

[CHANGELOG.md](https://github.com/HeKontrolls/Galaxis_On_Fire_Godot/blob/main/CHANGELOG.md) contains the numbered build history and notes about additions, improvements, fixes, and verification.

The multiplayer development work includes hosting/joining, shared-world synchronization, guest saves and reconnection, the combined HP/MP panel, and improved raised-ally spacing.

## For contributors: changing build info

`version.json` in the project root holds the release version, build number, name, and date. The preparation helper synchronizes that information into Godot's runtime settings and the changelog.

From the project folder:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Prepare-Build.ps1 -Message "Name of the next build"
```

Use `-Bump Patch`, `-Bump Minor`, or `-Bump Major` for a release-number change. Use `-ReuseVersion` when revising an already-prepared build without advancing its number again.

## Uploading a checkpoint

Git Commit App uses selected source files plus required version metadata. It commits the build and creates its annotated version tag when you submit the checkpoint. A prepared build is reused rather than incremented twice. The commit message becomes the final build name.

Preparing metadata does not upload it. A source tag also does not automatically produce a compiled game or publish a GitHub Release. GitHub wiki pages are maintained separately from the main project's files.

[Home](Home) · [Wiki Index](Wiki-Index) · [Game Repository](https://github.com/HeKontrolls/Galaxis_On_Fire_Godot)
````