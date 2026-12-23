# Publishing a plugin update

Publish from the **jjuisse** account to [jjuisse/plugins](https://github.com/jjuisse/plugins) on `main`.
Check the author, committer and remote before pushing. Use the account’s GitHub
no-reply address. Keep private projects, earlier history and build directories local.
The feed is the root `repo.json`. Keep every other plugin entry and visibility
setting intact when publishing a release.

1. Update `Version` in `Plugin/StageManager.csproj`, the README version, and
   `RELEASE-NOTES.md`. Use a new version for each download.
2. Build on Windows with .NET 10 and references matching the supported stable
   Dalamud version. For a Dalamud API change, update the SDK and compatibility
   checks in `tools/prepare-release.py` after reviewing the native adapter.

   ```powershell
   dotnet build Plugin/StageManager.csproj -c Release
   node --test tests/web.test.js
   dotnet run --project tests/CoreTests/CoreTests.csproj -- tests/rehearsal.stage.json --bridge
   python tools/prepare-release.py
   ```

3. Upload the versioned ZIP from `artifacts/` to `packages/` on `main` and publish the reviewed Stage Manager source.
4. Download the public ZIP from the exact URL in `artifacts/repo.json` and compare its SHA-256 hash with `artifacts/SHA256SUMS.txt`. Check the archive for local paths, personal details and unexpected files.
5. Confirm that the other entries match the current public feed and that `InternalName` remains `StageManager`. Publish `artifacts/repo.json` as the root `repo.json` on `main`. Verify the live feed and the install, update and testing links.

Use this feed in Dalamud.

```text
https://raw.githubusercontent.com/jjuisse/plugins/main/repo.json
```

The package contains only Stage Manager assemblies, its dependency manifest,
plugin manifest, and README. Do not distribute Dalamud, game assemblies,
local configuration, rehearsal exports, or build reference directories.

Web changes are published separately through the existing website repository.
See `DEPLOYMENT.md` for web deployment details.
