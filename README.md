# FFmpeg source for RatFrame

RatFrame (a Windows video editor) runs FFmpeg as a separate program, `ffmpeg.exe`. FFmpeg is free software by the FFmpeg
developers under the GNU General Public License version 3 or later; RatFrame is not part of FFmpeg.

This repository's releases hold the **complete corresponding source** of the `ffmpeg.exe` shipped with RatFrame:
FFmpeg itself, every library built into it at the exact version used, the build scripts and their patches.

## Release `ffmpeg-n8.1.3-1018-g945159fc5b` (RatFrame 2.0.0-beta.5 and later until replaced)
- `ffmpeg.exe` SHA-256 `c093e1393774bb68b78c03fd719e63f5832aa2cbf3908889a45ab7336858095e`
- Built by FFmpeg-Builds (https://github.com/FFmpeg-Builds/FFmpeg-Builds), release `autobuild-2026-11-30-12-45`,
  variant win64 gpl 8.1, FFmpeg commit `945159fc5ba05803b630b64bfe62ace6d50b85ad`
- Build scripts: `FFmpeg-Builds-c749f2e6531ef8ff4b83c5babe7af739d5243aa6.tar.gz`
- One archive per source, named after the build script that uses it; `MANIFEST.json` gives for each the repository,
  the pinned commit, tag or SVN revision, and the SHA-256; `SHA256SUMS.txt` lists every file.

To rebuild: unpack the build scripts and run `./build.sh win64 gpl 8.1` (needs Docker). The scripts download each source
at the pin recorded here; the archives in this release are those same sources, kept here so they stay available.

These files stay available for at least three years after RatFrame last ships this FFmpeg build.
