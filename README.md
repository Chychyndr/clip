# Clip

<p align="center">
  <strong>A native Windows application for downloading video, audio, and short clips.</strong><br>
  A WinUI 3 shell around <code>yt-dlp</code>, <code>ffmpeg</code>, and <code>ffprobe</code>.
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%2022H2%2B%20%7C%2011-0078D4?style=flat-square&logo=windows">
  <img alt=".NET" src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square&logo=dotnet">
  <img alt="WinUI" src="https://img.shields.io/badge/WinUI-3-5C2D91?style=flat-square">
</p>

## About

Clip saves media from links in a clean Windows application. It displays previews, lets you select formats and quality, supports time-based trimming, manages the download queue, and keeps local history.

The interface follows Windows 11 style: Mica backdrop, translucent cards, compact layout, clear states, and quick tray actions.

## Features

- Paste links, drag and drop, and clipboard monitoring.
- Preview with cover, title, platform, author, and duration.
- Formats: `MP4`, `MOV`, `WebM`, `MP3`.
- Quality selection: `4K`, `1440p`, `1080p`, `720p`, `480p`, `360p`.
- Trim a segment by start and end times.
- Download queue with up to 3 active tasks.
- Cancel, retry, open file, and open folder.
- Download history in a local JSON file.
- System tray icon with quick actions.
- Bundled `yt-dlp`, `ffmpeg`, and `ffprobe`.
- Resolve Reddit links via `api.reddit.com`.
- Automatic discovery of Instagram cookies in installed browsers.

## Stack

- C# 12
- .NET 8
- WinUI 3
- Windows App SDK
- Unpackaged desktop build

## Build Requirements

To build on Windows 11, install:

- Visual Studio 2022
- Workload `.NET desktop development`
- Windows App SDK / WinUI tools
- .NET 8 SDK

Also put the executables in this directory:

```text
Clip/
  Resources/
    bin/
      yt-dlp.exe
      ffmpeg.exe
      ffprobe.exe
```

Where to get the binaries:

- `yt-dlp.exe`: https://github.com/yt-dlp/yt-dlp/releases
- `ffmpeg.exe` and `ffprobe.exe`: https://www.gyan.dev/ffmpeg/builds/

## Run from Source

Open PowerShell in the repository root:

```powershell
dotnet restore
dotnet build .\Clip.sln -c Debug -p:Platform=x64
dotnet run --project .\Clip\Clip.csproj
```

Through Visual Studio:

1. Open `Clip.sln`.
2. Select the `x64` platform.
3. Set `Clip` as the startup project.
4. Press `F5`.

## Build the Application

The repository includes a publish script:

```powershell
.\scripts\publish-unpackaged.ps1
```

After completion, this folder will appear:

```text
artifacts/
  Clip-win-x64/
    Clip.exe
    Clip.dll
    Resources/
      bin/
        yt-dlp.exe
        ffmpeg.exe
        ffprobe.exe
```

Ready-to-run file:

```text
artifacts\Clip-win-x64\Clip.exe
```

Run `Clip.exe` on Windows 11 from the `Clip-win-x64` directory. Keep the entire directory intact because the application uses files from `Resources\bin`.

## Build a Single Downloadable File

For distribution, it is convenient to build an installer:

```powershell
.\scripts\build-installer.ps1
```

Output file:

```text
artifacts\ClipSetup.exe
```

This is a single `.exe` that can be uploaded to GitHub Releases. When launched, it installs Clip in:

```text
%LOCALAPPDATA%\Programs\Clip
```

After installation, a shortcut appears in Start and the application launches automatically.

## Data Storage

```text
Downloads: %USERPROFILE%\Downloads\Clip
Settings:  %LOCALAPPDATA%\Clip\settings.json
History:   %LOCALAPPDATA%\Clip\history.json
```

## Public Release

Sign the application with a certificate before distribution. Without a signature, Windows Defender SmartScreen may show a warning on first launch.
