# Publish btop4win (this machine) to GitHub as a downloadable exe

Target: your fork `its2ru3/btop4win` (`origin`). Upstream is `aristocratos/btop4win`, which you don't publish to.
Version published here: the committed `master` (`3942a5e` at the time of writing). Uncommitted changes are not included.

## 0. One-time checks

```powershell
gh auth status          # must show github.com, logged in as its2ru3
git -C D:\dev\Cloned\btop4win status --short   # should be empty before publishing
```

## 1. Build from a clean clone (no local files, no uncommitted code)

```powershell
Remove-Item -Recurse -Force D:\dev\publish-src -ErrorAction SilentlyContinue
git clone --branch master D:\dev\Cloned\btop4win D:\dev\publish-src
cd D:\dev\publish-src
& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\MSBuild.exe" `
    btop4win.sln -t:btop4win -p:Configuration=Release -p:Platform=x64 -p:PlatformToolset=v145 -m -nologo
```

Output: `D:\dev\publish-src\x64\Release\btop4win.exe`. The build uses the static CRT (`/MT`), so users don't need the VC++ redistributable.

Quick check before packaging:

```powershell
D:\dev\publish-src\x64\Release\btop4win.exe --version      # prints btop4win version: 1.0.5
```

## 2. Package

```powershell
$pkg = "D:\dev\publish-src\package\btop4win"
Remove-Item -Recurse -Force D:\dev\publish-src\package -ErrorAction SilentlyContinue
New-Item -ItemType Directory $pkg | Out-Null
Copy-Item D:\dev\publish-src\x64\Release\btop4win.exe $pkg
Copy-Item -Recurse D:\dev\publish-src\themes $pkg\themes
Copy-Item D:\dev\publish-src\LICENSE, D:\dev\publish-src\README.md $pkg
Compress-Archive -Path $pkg -DestinationPath D:\dev\publish-src\btop4win-x64.zip -Force
```

Check the zip contents before uploading: `btop4win.exe`, `themes\`, `LICENSE`, `README.md`.

## 3. Tag and push (you run these; they publish to GitHub)

```powershell
cd D:\dev\publish-src
git tag -a v1.0.5-cpufix -m "CPU usage fixes"     # tag the commit that was built
git push origin master                              # publishes the commit
git push origin v1.0.5-cpufix                       # publishes the tag
```

## 4. Create the release with the exe

```powershell
gh release create v1.0.5-cpufix D:\dev\publish-src\btop4win-x64.zip `
    --repo its2ru3/btop4win `
    --title "btop4win 1.0.5 (CPU fixes)" `
    --notes "Fixes per-process CPU% (scale and denominator). Top graph total now rounds to nearest. Unofficial build from its2ru3/btop4win. Unsigned exe."
```

Open the release page with `gh release view v1.0.5-cpufix --repo its2ru3/btop4win --web`. Others download the zip from the Releases section.

## 5. Notes for people downloading it

- The exe is unsigned. Windows SmartScreen or antivirus may warn, as happened upstream (issues #38, #57). Say so in the release notes.
- Run as administrator only if you need full process details.
- Config and logs are written next to the exe.

## 6. Later updates

Commit on `master`, build from a clean clone again (step 1), then repeat steps 2–4 with a new tag (for example `v1.0.5-cpufix2`). Don't reuse a tag.
