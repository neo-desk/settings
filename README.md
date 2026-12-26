# Settings

**Appearance**: colour scheme, accent (one of four, or any colour of your own: dragged out of a plane of shades, typed as a hex code, or picked off the screen with an eyedropper, and shifted just far enough to be read in each scheme), corner radius and glass, applied to every open Neo app at once, and the desktop picture, chosen from those beside the one now set, those the system comes with, or any file; on Neo's own desktop, also the backdrop it draws itself. **Windows**: whether windows float where you put them or are tiled to share the screen, and for tiling the layout (a main window and a stack, columns, a grid, or one at a time) with a picture of it, the main window's share and how many main windows there are, where a new window goes, the gap between windows and the margin at the screen's edge, apps that always float, and the keys that work it; on Linux, also a scratchpad, for Neo's own desktop: how small windows grow towards the sides, and how far in that begins, with a picture of it. **Trackpad** (where there is one) and **Mouse**: reverse scrolling for each on its own, the trackpad following the fingers and the wheel not, to begin with. **Sound**: which device sound plays through and which it is heard through, each picked from a list, with the system's output volume, mute and input volume. **Network**: each connection's address, router, name servers and hardware address, and Wi-Fi on and off, the networks in range with how strong each is, joining one (with its password the first time), leaving it and forgetting it; on macOS, which tells apps only of the networks it remembers, those. **Bluetooth**: on and off, and the devices this computer knows, with what they are and their battery where they say. **Notifications**: how long they stay, and one to try. **Startup**: which of Neo's background apps (Launcher, NeoShell, NeoCap, Apollo) start at login; one turned off stays off, and those that Neo's own desktop starts itself say so there. **Updates**: which channel, stable or nightly, each app updates itself from, for all of them at once or one by one. **Shortcuts**: the keys that work from anywhere, for reference. **Accessibility**: text size and reduced motion. **About** this computer.

Part of [Neo](https://github.com/neo-desk/toolkit), whose toolkit and shared parts it takes at the revision named in `Cargo.toml`.

```sh
cargo run                         # run it from here
cargo xtask install               # build it and add it to this computer's app launcher, following stable
cargo xtask install --from stable # or install the newest release (or --from nightly)
cargo xtask uninstall
cargo test
```

## Releases and updates

A tag `vX.Y.Z` matching the version in `Cargo.toml` releases that version on the **stable** channel; `main` is released every night it changes on the **nightly** channel, as the pre-release tagged `nightly` (`.github/workflows/release.yml`). An installed Settings looks at its channel when it starts, and installs anything newer to run from the next time it opens; while it runs, a notification says when something new is out. Its settings (⌘, or Ctrl+,) choose the channel, or Settings ▸ Updates does for every Neo app.
