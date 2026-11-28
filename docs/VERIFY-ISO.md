# Check your MSLM OS download (SHA256)

Each ISO is published with a `.sha256` file that holds its SHA256 checksum. Check the ISO before you write it to a USB stick.

## Linux or macOS
1. Put the ISO and its `.sha256` file in the same folder.
2. Run: `sha256sum -c mslm-os-*.iso.sha256` (on macOS: `shasum -a 256 -c mslm-os-*.iso.sha256`).
3. The line must end with `OK`. If it says `FAILED`, download the ISO again.

## Windows (PowerShell)
1. Run: `Get-FileHash .\mslm-os-*.iso -Algorithm SHA256`
2. Compare the hash with the text in the `.sha256` file. They must match exactly.

## Notes
- The checksum shows that the download is complete and is the file that was published. It does not prove who published it: only trust checksums from the project's own release page.
- ISOs are not signed yet. Signing will be announced here when it exists.
- MSLM OS is a preview. Back up your files before you install it on your main computer.
