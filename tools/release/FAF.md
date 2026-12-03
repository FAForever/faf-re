# FAF Develop and FAF stable

FAF plays Draiget's releases ([Draiget/scfa-re](https://github.com/Draiget/scfa-re), tags `YYYY.MM.NNN`) as this repository builds them from his source, never his binaries. Two workflows do it:

| Workflow | Started | What it does |
|---|---|---|
| [FAF Develop](../../.github/workflows/faf-develop.yml) | every hour, and by hand | Builds Draiget's newest release when it has no build here yet, publishes it as the pre-release `<tag>-faf` and puts its `main_x64.exe` on FAF Develop |
| [FAF stable](../../.github/workflows/faf-stable.yml) | by hand only | Makes one of those builds FAF's stable release: `<tag>-faf` becomes this repository's latest release |

## FAF Develop

| Job | What it does |
|---|---|
| `plan` | The release: the tag the run was started with, or else the highest `YYYY.MM.NNN` among Draiget's newest 100 releases, nightlies and pre-releases left out. A tag must be one he published a release for. When `<tag>-faf` exists, the hourly run stops there, and a run by hand skips to `develop`: that is how FAF Develop goes back to an older build. The hourly run happens in FAForever/faf-re only, not in forks |
| `build` | Checks out Draiget's repository at the release's commit and builds `main_x64.exe` as his [release workflow](README.md) does, with the clang-cl his `nightly-release.yml` names at that commit (`LLVM_VERSION`): the simulation has to come out of the same compiler for a FAF build to play his builds' replays. Fails unless the exe reports the tag as its version, which only a clean build of the tagged commit does ([cmake/FafBuildInfo.cmake](../../cmake/FafBuildInfo.cmake)). His code runs in this job only, which holds no secret |
| `release` | Publishes `main_x64.exe`, `main_x64.pdb` and `SHA256SUMS.txt` as the pre-release `<tag>-faf`, titled `<tag> x64`, with links to his release and commit |
| `develop` | Downloads the release's `main_x64.exe`, checks it against `SHA256SUMS.txt` and posts it to FAF's `exe/upload` for `fafdevelop` with the secret `apiKey` of the `deploy` environment. The API replaces the exe of FAF Develop's current version, and the client fetches it again by its md5 |

The tag is Draiget's with `-faf`, on this repository's commit that ran the build. His tag itself can't be used: his newer commits are not in this repository until someone merges them, and his tag name on one of this repository's commits would give a build of that commit his version label.

The bytes are FAF's own, not his, so the symbols for a crash report from FAF Develop are this release's `main_x64.pdb`. The build leaves out what FAF Develop doesn't deliver: the x86 exe, the Linux package and `faf-re-lua.nx2`, which his zips carry. FAF Develop delivers the exe alone, and its Lua comes from FAForever/fa.

A failed `develop` job leaves the release in place, and the hourly run doesn't try it again: re-run the failed job, or start FAF Develop by hand with the tag.

## FAF stable

Started by hand with a tag whose `<tag>-faf` exists. The pre-release becomes a full release, marked as the latest, so `/releases/latest` points at it; the files stay the bytes FAF Develop played. The release that was stable before stays an ordinary release, and starting FAF stable with its tag makes it stable again.

The environment `stable` can require reviewers (Settings, Environments, `stable`): a run then waits until one of them approves it.

FAF's stable featured mod, `faf`, doesn't get the exe. FAF's API takes an exe for `fafbeta` and `fafdevelop` only (faf-java-api, `ExeUploaderService.checkAllowedBranchName`), and its deployment of `faf` copies the original `ForgedAlliance.exe` and writes the game version into its bytes (`LegacyFeaturedModDeploymentTask.createPatchedExe`), which would break this exe. Both have to change in faf-java-api before FAF stable can post to `faf`; until then, FAF's stable build is this repository's latest release.

## Settings

- Environment `deploy`: the secret `apiKey`, FAF's key for `exe/upload`.
- Environment `stable`: reviewers, if a second person should approve each stable release.
- GitHub turns a public repository's scheduled workflows off after 60 days without activity in it. FAF Develop then builds nothing until it is turned on again in the Actions tab, or started by hand.
