# Clip

<p align="center">
  <img alt="Windows 11" src="https://img.shields.io/badge/Windows-11-0078D4?style=flat-square&logo=windows">
  <img alt=".NET 8" src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet">
  <img alt="WinUI 3" src="https://img.shields.io/badge/WinUI-3-2B7FFF?style=flat-square">
  <img alt="yt-dlp" src="https://img.shields.io/badge/yt--dlp-bundled-23B894?style=flat-square">
</p>

Clip is a Windows application for downloading video and audio from links. It uses `yt-dlp`, `ffmpeg`, and `ffprobe`.

## Features

| Feature | How it works |
| --- | --- |
| Single link | Paste a link, click `Analyze`, then `Download`. |
| TXT with links | Click `TXT` and select a file containing links. |
| Drag and drop | Drag a link or `.txt` file into the app window. |
| Clipboard | Only links to supported video services are detected automatically. |
| Queue | Downloads run sequentially, one at a time. |
| Formats | `MP4`, `MOV`, `WebM`, `MP3`. |
| Quality | `4K`, `1440p`, `1080p`, `720p`, `480p`, `360p`, `Original`. |
| Trimming | Specify the start and end of a segment. |
| History | Completed downloads are saved in local history. |

## Services

Clip recognizes these platforms:

| Service | Notes |
| --- | --- |
| YouTube / YouTube Shorts | Public links work without cookies. If YouTube requests sign-in, Clip tries browser cookies. |
| X / Twitter | Availability depends on X platform restrictions. |
| Instagram | Some links require a browser login. |
| TikTok | Public links usually work through `yt-dlp`. |
| Reddit | Links are resolved via `api.reddit.com`. |

Links to other sites are ignored by automatic clipboard checks, TXT import, and drag and drop.

## System Tray

If hiding to the tray is enabled, the Windows close button hides the window. The tray icon can show Clip, hide the window, paste a link, start a download, pause the queue, or exit the application.

## TXT Import

The file can contain links in any of these formats:

```text
https://youtu.be/example1
https://youtu.be/example2 https://www.tiktok.com/@user/video/123
https://x.com/user/status/123; https://www.instagram.com/reel/example/
https://youtu.be/example3: https://reddit.com/r/videos/comments/example
```

Duplicate links are added once.

## Build

Put the binaries here:

```text
Clip\Resources\bin\yt-dlp.exe
Clip\Resources\bin\ffmpeg.exe
Clip\Resources\bin\ffprobe.exe
```

Commands:

```powershell
dotnet restore
dotnet build .\Clip.sln -c Debug -p:Platform=x64
```

Run from source:

```powershell
dotnet run --project .\Clip\Clip.csproj
```

## Ready-to-run EXE

Portable build:

```powershell
.\scripts\publish-unpackaged.ps1
```

Result:

```text
artifacts\Clip-win-x64\Clip.exe
```

Move the entire `Clip-win-x64` folder together.

Single-file installer:

```powershell
.\scripts\build-installer.ps1
```

Result:

```text
artifacts\ClipSetup.exe
```

The installer places the application in:

```text
%LOCALAPPDATA%\Programs\Clip
```

Uninstall:

```powershell
.\artifacts\ClipSetup.exe /uninstall
```

After installation, Clip also appears in Windows Settings -> Apps -> Installed apps. For local cleanup from the repository, use:

```powershell
.\scripts\uninstall.ps1
```

By default, uninstall removes only the application, shortcuts, and uninstall entry. History, settings, and logs in `%LOCALAPPDATA%\Clip` are preserved. To remove user data as well:

```powershell
.\scripts\uninstall.ps1 -RemoveUserData
```

## Certificate Signing

A public release requires a code-signing certificate from a trusted certificate authority. A self-signed certificate is suitable for local testing.

Create a test certificate:

```powershell
mkdir certs
$cert = New-SelfSignedCertificate `
  -Type CodeSigningCert `
  -Subject "CN=Clip Dev" `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -HashAlgorithm SHA256

$password = Read-Host "PFX password" -AsSecureString
Export-PfxCertificate `
  -Cert $cert `
  -FilePath .\certs\clip-dev.pfx `
  -Password $password
```

Build and sign `Clip.exe` inside the installer and `ClipSetup.exe` itself:

```powershell
$password = Read-Host "PFX password" -AsSecureString
.\scripts\build-installer.ps1 `
  -CertificatePath .\certs\clip-dev.pfx `
  -CertificatePassword $password
```

Verify the signature:

```powershell
signtool verify /pa /v .\artifacts\ClipSetup.exe
```

`signtool.exe` is included in the Windows SDK and available in Visual Studio Developer PowerShell. Keep certificates, `.pfx` files, and passwords outside Git.

## Troubleshooting

| Error | Solution |
| --- | --- |
| `Missing required binary` | Check `yt-dlp.exe`, `ffmpeg.exe`, and `ffprobe.exe` in `Clip\Resources\bin`. |
| `Sign in to confirm you're not a bot` | Sign in to YouTube in Chrome, Edge, Firefox, or Brave and retry the download. Clip uses cookies only after this error. |
| `Could not copy Chrome cookie database` | Close Chrome and try again. Clip also tries Edge, Firefox, or Brave if installed. |
| `Clip could not locate the output file` | Update `yt-dlp.exe` and check the download directory and write permissions. |
| SmartScreen warning at startup | Sign the release with a trusted code-signing certificate. |
| Drag and drop failed | Drag the link text, a link from the address bar, or a `.txt` file into the Clip window. |

## Data

```text
Downloads: %USERPROFILE%\Downloads\Clip
History:   %LOCALAPPDATA%\Clip\history.json
Settings:  %LOCALAPPDATA%\Clip\settings.json
Log:       %LOCALAPPDATA%\Clip\crash.log
```
