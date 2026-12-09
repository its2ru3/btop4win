# btop4win local build on this machine (isams)

Machine: Intel i5-11300H, 4 cores / 8 threads, Windows 11, iGPU only.
Repo: `D:\dev\Cloned\btop4win` (work on branch `bug-fix`).
This file is in `D:\dev\Cloned\btop4win\btop4win\x64\`, which is git-ignored, so it is never committed.

## Installed copies (do not touch)

| Install | Exe | Config folder |
|---|---|---|
| WinGet (`btop4win` on PATH) | `C:\Users\isams\AppData\Local\Microsoft\WinGet\Packages\aristocratos.btop4win_Microsoft.Winget.Source_8wekyb3d8bbwe\btop4win\btop4win.exe` | same folder as the exe |
| scoop (`btop`) | `C:\Users\isams\scoop\apps\btop\current\btop4win.exe` | `C:\Users\isams\scoop\apps\btop\current\` |

Both are named `btop4win.exe`. Typing `btop4win` runs the WinGet one. The local build is always run by its full path below.

## 1. Build (Release x64)

VS installed: Visual Studio 18 Community. Its toolset is **v145**, and the project file still says v143 (VS 2022), so pass v145 on the command line:

```powershell
cd D:\dev\Cloned\btop4win
& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\MSBuild.exe" `
    btop4win.sln -t:btop4win -p:Configuration=Release -p:Platform=x64 -p:PlatformToolset=v145 -m -nologo
```

Output: `D:\dev\Cloned\btop4win\x64\Release\btop4win.exe`

Debug build (same command with `-p:Configuration=Debug`) goes to `x64\Debug\`.
Do not build `Release-LHM` here: it needs `external\CPPdll.lib`, which is not in the repo.

## 2. Themes (one time, and again after theme changes)

The local exe reads `themes\` from its own folder:

```powershell
Copy-Item -Recurse -Force D:\dev\Cloned\btop4win\themes D:\dev\Cloned\btop4win\x64\Release\themes
```

## 3. Run

```powershell
D:\dev\Cloned\btop4win\x64\Release\btop4win.exe
```

Optional shortcut in your PowerShell profile (`notepad $PROFILE`):

```powershell
function btop-dev { & "D:\dev\Cloned\btop4win\x64\Release\btop4win.exe" @args }
```

Check the version: `D:\dev\Cloned\btop4win\x64\Release\btop4win.exe --version` (should print 1.0.5).

## 4. Config and logs

The local build keeps its own `btop.conf`, `btop.log` and `themes\` in `x64\Release\`. The installed copies are untouched.
To start from your installed settings, copy the WinGet config once:

```powershell
Copy-Item "C:\Users\isams\AppData\Local\Microsoft\WinGet\Packages\aristocratos.btop4win_Microsoft.Winget.Source_8wekyb3d8bbwe\btop4win\btop.conf" D:\dev\Cloned\btop4win\x64\Release\btop.conf
```

## 5. Rebuilding

Close the local btop4win window first (Windows locks a running `.exe`), then repeat step 1. Step 2 is only needed when themes change.
