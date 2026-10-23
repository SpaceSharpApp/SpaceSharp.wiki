For the maintainer. [CONTRIBUTING.md](https://github.com/SpaceSharpApp/SpaceSharp/blob/main/CONTRIBUTING.md) and [DEVELOPING.md](https://github.com/SpaceSharpApp/SpaceSharp/blob/main/DEVELOPING.md) say the same; this is the checklist form.

## Versioning

`major.minor.patch`. Fixes and small improvements ship as soon as they are ready as patch releases (2.5.1, 2.5.2, 2.5.17); there is no upper limit and no reason to hold a fix back. The minor bumps for new features or changed behavior; the major only when the app changes shape (new file format, dropped platform, a different scanner).

## Before the commit

1. `CHANGELOG.md`: the section is complete, written for the user, and its heading is `## <version>` without an unreleased marker (the release script and the in-app What's new read the heading).
2. `<Version>` in `SpaceSharp/SpaceSharp.csproj` and `SpaceSharp.Core/SpaceSharp.Core.csproj`; `<PreviousVersion>` moved to the release before (the update prompt's preview says "You have" that).
3. The README's version badge, and its "What's new" badge if the minor changed.
4. `docs/header.png` and `docs/social-preview.png` by hand if the version shows in them.
5. `.\tools\screenshots.ps1` for every scene whose screen changed, then `python tools\make-mobile-shots.py`; copy the new pictures into the website.
6. `dotnet test` green, and `.\tools\layout-audit.ps1` clean or its findings known ([Building from source](Building-from-Source#testing-right-to-left-and-clipped-text)). Commit and push; the workflow runs the tests again.

## Build, sign, upload

On the PC with the code-signing certificate (SimplySign Desktop signed in, or the card inserted), with a token in the environment:

```powershell
$env:GITHUB_TOKEN = gh auth token
.\installer\release.ps1 -Sign <thumbprint> -Upload
```

The thumbprint is the certificate's SHA-1 in certmgr.msc. The script runs three stages: **Build** (tests, the four publishes, the app exes signed), **Pack** (Velopack packages with Setup.exe and Update.exe signed, the branded MSIs signed, the 1.x bridge files, a check of every signature) and **Upload** (a draft release with every asset and the changelog section as its notes). Without `-Upload` it builds into `Releases\` for trying on another PC; `-NoX86` skips 32-bit; `-SkipDelta` for the first release on a channel.

## Publish

1. Read the draft on GitHub: assets attached, notes right. Replace the notes with a friendlier write-up if you want; the in-app What's new reads the changelog, not the release notes.
2. **Publish.**
3. Tag the released commit with the bare version: `git tag 2.5.1 && git push origin 2.5.1`. Installed copies read What's new from `CHANGELOG.md` at that tag.

## After

- The website: version fallbacks, screenshot names and cache-busters, JSON-LD `softwareVersion` and `dateModified`, the FAQ if a setting moved.
- Store listings (Softonic and the like): the "What's new" section.
- This wiki: `_Footer.md`'s version, Home's "New in" list, the pages the release touched ([Editing this wiki](Editing-this-Wiki#when-a-release-ships)).
- GitHub Actions only runs tests. Nothing is built there, so a broken run reaches nobody: installed copies only see published releases, and a draft is yours to delete.
