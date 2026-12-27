# Updating the AETHER download

1. Package the new build. You need Aether-Mac.dmg, Aether-Mac.zip and SHA256SUMS.txt.
2. On GitHub, open this repo > Releases > Draft a new release. Use a new tag such as `aether-v1.0.1`.
3. Drag in those three files, keeping their names, and publish. Never upload AetherRegions.app.
4. Edit `downloadaether/release.json`: set `version`, change the tag at the end of `base`,
   and update `bytes` and `sha256` for both files. Commit.

The page reads release.json for its links, sizes, version and checksums.
Do not commit the DMG or ZIP to the repo itself.
