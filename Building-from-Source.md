## What you need

- The [.NET 10 SDK](https://dotnet.microsoft.com/download), on Windows, macOS or Linux.
- An editor: JetBrains Rider or Visual Studio open `SpaceSharp.sln`; anything else works with the command line.
- Git LFS, for the brand source files under `.github/branding` (`git lfs install` once).

## Build, run, test

```powershell
git clone https://github.com/SpaceSharpApp/SpaceSharp.git
cd SpaceSharp
dotnet run --project .\SpaceSharp\SpaceSharp.csproj
dotnet test
```

The tests are what the GitHub workflow runs on every push and pull request; it never builds release assets. They cover the layout, the tree, scanning, the saved-scan format and compare, the filter, Insights, the keyboard layouts, and the strings: a test fails when code or XAML asks for a key `Strings.resx` lacks.

On Windows the file-table scan and the Explorer entry work from a debug build like from a release; the fast scan starts a second copy of the debug exe elevated. On macOS and Linux the app runs with the folder walk and the platform's own trash.

## The three projects

| Project | What it is |
|---|---|
| `SpaceSharp.Core` | Plain `net10.0`, no Avalonia, no Win32: the tree, the layout, scanning, saved scans and compare, the filter, Insights, settings, every string |
| `SpaceSharp` | The app: Avalonia windows and controls, the Windows scanners, the shell, the updater |
| `SpaceSharp.Tests` | xUnit, against Core and the app's platform-neutral parts |

[Architecture](Architecture) explains how they fit and where to add things.

## The pretend PC

`dotnet run --project SpaceSharp -- --mock` starts on a sample drive with generic names, sizes and dates, a comparison from yesterday (grew, shrank, new and gone items), and five pretend drives in the list, so every screen has something to show without scanning anything. In a running app, **Ctrl+Shift+Alt+M** loads it and **Ctrl+Shift+Alt+U** opens the update prompt with nothing behind it. None of the three is listed in the app.

## Screenshots

`.\tools\screenshots.ps1` builds Release and poses each scene on the pretend PC (`none`, `drawer`, `insights`, `changes`, `inspect`, `settings`, `menu`, `start`, `about`, `update`, `light`), capturing the window off the screen into `docs\`. Pass scene names to redo a few. The monitor's scaling sets the pixel size; 125% or 150% looks right on GitHub. `python tools\make-mobile-shots.py` then writes the small WebP copies the website uses.

## A clean build after XAML changes

If the app crashes at start after you renamed or added a control in XAML, delete `SpaceSharp\obj` and build again; the compiled XAML cache can go stale.

## Conventions

File-scoped namespaces, `var` where the type is obvious, XML doc comments on public members, terse conventional comments, the formatting in `.editorconfig`, American English in code, comments and UI text. [CONTRIBUTING.md](https://github.com/SpaceSharpApp/SpaceSharp/blob/main/CONTRIBUTING.md) has the full list and how to send a change.
