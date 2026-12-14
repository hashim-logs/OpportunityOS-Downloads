# OpportunityOS v0.1.1

Choose one **x64** download. All four builds are unsigned and run under your own account. Your work stays in your local user profile, including when you use the portable version.

## Windows

- [Per-user installer](https://github.com/hashim-logs/OpportunityOS-Downloads/releases/download/v0.1.1/OpportunityOS-0.1.1-windows-x64.exe) — Run the installer, then open **OpportunityOS** from Start.
- [Portable executable](https://github.com/hashim-logs/OpportunityOS-Downloads/releases/download/v0.1.1/OpportunityOS-0.1.1-windows-x64-portable.exe) — Double-click the downloaded file to run without installing.

## Linux

**[Debian package for Ubuntu and Linux Mint](https://github.com/hashim-logs/OpportunityOS-Downloads/releases/download/v0.1.1/OpportunityOS-0.1.1-linux-x64.deb)**

Open a terminal in the download folder and run the following command to install or upgrade from 0.1.0.

```sh
sudo apt install ./OpportunityOS-0.1.1-linux-x64.deb
```

Launch **OpportunityOS** from the applications menu or type `opportunityos` without `sudo`.

**[AppImage](https://github.com/hashim-logs/OpportunityOS-Downloads/releases/download/v0.1.1/OpportunityOS-0.1.1-linux-x64.AppImage)**

Run these commands in the download folder. No installation is required.

```sh
chmod +x OpportunityOS-0.1.1-linux-x64.AppImage
./OpportunityOS-0.1.1-linux-x64.AppImage
```

If FUSE is unavailable, use `./OpportunityOS-0.1.1-linux-x64.AppImage --appimage-extract-and-run`.

## Verify your download

Compare the result of `Get-FileHash .\filename.exe` in PowerShell or `sha256sum filename` on Linux with the matching entry in [SHA256SUMS.txt](https://github.com/hashim-logs/OpportunityOS-Downloads/releases/download/v0.1.1/SHA256SUMS.txt). Substitute the name of your downloaded file.
