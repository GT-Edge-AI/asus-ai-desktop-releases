# ASUS AI Desktop downloads

ASUS AI Desktop runs AI fully on your own ASUS PC, powered by the onboard NVIDIA(R) GPU. This repository is the public download page for the Windows and Linux builds. It contains release files only, no source code.

Product page and PC picker: https://gtedge.ai/asus

## Downloads

Latest version: ASUS AI Desktop 4.4.2, released Dec 14, 2026 ([release notes and files](https://github.com/GT-Edge-AI/asus-ai-desktop-releases/releases/tag/asus-ai-desktop-4.4.2)).

Every version is published on the [Releases page](https://github.com/GT-Edge-AI/asus-ai-desktop-releases/releases) with release notes and SHA-256 checksums (SHA256SUMS-*.txt files).

- Windows 11 on x64 (NVIDIA) and on Arm64 (ProArt RTX Spark): installer (.exe) or portable (.zip)
- Linux x64: .deb, .rpm, Arch package, AppImage
- NVIDIA(R) DGX OS 7 on arm64 (ASUS Ascent GX10)

## Verify your download

Linux:

    sha256sum -c SHA256SUMS-linux.txt

Windows (compare the output with SHA256SUMS-windows.txt):

    certutil -hashfile <file> SHA256

## Early Access

Early Access builds are not yet signed, so the first launch may show a warning.

## Support

- Bugs and ideas: [open an issue](https://github.com/GT-Edge-AI/asus-ai-desktop-releases/issues/new/choose)
- Security problems: report privately, see [SECURITY.md](SECURITY.md)
