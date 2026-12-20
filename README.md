# Mulholland Drive for VioletOS

Use the original browser game on your Violet phone. **A nearby Mac running Chrome and the Violet Apps companion is required.** The AArch64 app handles the screen and controls while the Mac renders Mulholland Drive.

1. [Download Violet Apps for Mac](https://github.com/Leanderlorenzo/Violet-Apps/releases/download/violetos-v2.0.0/Violet-Apps-2.0.0.zip). Unzip and open **Start Violet Apps.command**. Keep the Mac awake on the same Wi-Fi.
2. In the VioletOS Store, install from **Leanderlorenzo/violetos-mulholland-drive** or [download mulholland-d-aarch64.elf](https://github.com/Leanderlorenzo/violetos-mulholland-drive/releases/latest/download/mulholland-d-aarch64.elf).
3. Enter the address shown on the Mac. Compare the codes, tap Pair and type the matching code on the Mac.

[Setup and privacy](violet/README.md) · [Original source](mulholland-drive/) · [Original HTML](Titles/Mulholland-Drive.html) · [Full collection](https://github.com/Leanderlorenzo/Violet-Apps/tree/01002791f9a7d273ac290c5385bc386c2d012136)

Build this title with Violet Agent on macOS by running `python3 violet/build.py`. The result is `violet/dist/mulholland-d-aarch64.elf`. The build uses the VioletOS package ID `mulholland-d`.
