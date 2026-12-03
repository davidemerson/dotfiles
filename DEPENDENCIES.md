# Dependencies

## Supported Platforms
- Debian Linux (13+)
- OpenBSD (7.8+)
- macOS (with Homebrew)

## Installed Software

### All Platforms
- **Font**: Berkeley Mono Variable NNIX (`~/.fonts/bmv.otf`) — set as the generic `monospace` family via `~/.config/fontconfig/fonts.conf`, so every fontconfig client inherits it.
- **Fallback font** (Linux desktop): [Hack Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts) — downloaded to `/usr/local/share/fonts/HackNerdFont` by `provision.sh` and listed second in foot's `font=`, so glyphs Berkeley Mono lacks (Nerd Font icons) still render.
- **Cursor** (Linux/OpenBSD): [plan9 Xcursor theme](https://github.com/wintermute-cell/xcursor-plan9) vendored at `~/.icons/plan9`, set default via `~/.icons/default` + `Xcursor.theme` (X11) and `seat xcursor_theme` (sway/Wayland); `XCURSOR_THEME`/`SIZE` exported in the session.
- **Shell**: bash (Linux/OpenBSD), zsh (macOS default)
- **Editor**: [issy](https://github.com/davidemerson/issy) — built from source via Zig 0.15.x (0.16+ breaks the build; provisioning verifies the version) and installed to `/usr/local/bin/issy`. Set as `EDITOR` in `.bashrc`/`.zshrc`. Configured via `~/.issyrc`. Re-running `provision.sh` compares the installed commit (`issy --version`) against upstream `HEAD` and rebuilds when a newer one exists (or when it stops linking after an OpenBSD upgrade).
- **ssh-agent** (Linux/OpenBSD): `.bashrc` starts one shared per-user agent on a fixed `$XDG_RUNTIME_DIR` socket and reuses it across shells and the WM session (macOS uses the launchd agent). Needed for `workstation` and SSH commit signing.
- **Version Control**: git
- **Multiplexer**: tmux (in base on OpenBSD; via apt/brew elsewhere) — config at `~/.tmux.conf`
- **Agent multiplexer**: [herdr](https://herdr.dev) — homebrew-core on macOS, prebuilt release binary on Linux (x86_64/aarch64) at `/usr/local/bin/herdr`; no OpenBSD builds upstream, skipped there
- **Remote shell**: mosh (all platforms) + `~/.local/bin/workstation` — probes/falls back between overlay paths and moshes into the admin workstation; per-machine targets configured in `~/.config/workstation.conf` (seeded once by provisioning, never overwritten, and carried in the encrypted bundle so a rebuild does not silently revert it to the blank template). **The admin box at the far end must allow UDP 60000–61000 from wherever you connect** — that machine is not provisioned by this script, so its firewall is not this script's to configure
- **System fetch**: [pfetch](https://github.com/dylanaraps/pfetch) — minimal, dependency-free; runs on interactive shell login (outside tmux)
- **AI CLI**: [Claude Code](https://claude.com/claude-code) — per-user install via the upstream script → `~/.local/bin/claude` (Linux + macOS; skipped on OpenBSD)
- **Tools**: nano, htop, btop, nmap, lsd; curl + wget (Linux/OpenBSD; macOS uses the system `curl`)

### Linux (Sway Desktop)

> Everything in this section is **skipped on a headless host** — see
> [Headless hosts](README.md#headless-hosts-linux). A server gets the "All
> Platforms" set above plus the maintenance/hardening packages
> (`unattended-upgrades`, `needrestart`, `nftables`, `zram-tools`,
> `systemd-oomd`, `smartmontools`, `fwupd`, `rasdaemon`) and `1password-cli`,
> but no compositor, greeter, browser or GUI application.

- **Compositor**: Sway, swaybg, swayidle, xwayland
- **Terminal**: foot
- **Status Bar**: waybar
- **Launcher**: wofi
- **Lock Screen**: swaylock
- **Audio**: PipeWire + WirePlumber + `pipewire-pulse` (PulseAudio is masked; the `pulseaudio` waybar module and `pamixer`/`pavucontrol` talk to the compatibility socket). `libspa-0.2-bluetooth` adds A2DP/HFP for Bluetooth headsets.
- **Volume**: pamixer + wob (OSD); waybar `pulseaudio` module + `pavucontrol` — scroll = volume, left-click opens the output-device / per-app picker, right-click = mute
- **Editors**: micro, Sublime Text
- **Browser**: Google Chrome (upstream apt repo) — set as the default browser via update-alternatives + xdg
- **Clipboard**: wl-clipboard + cliphist — Sway autostarts `wl-paste --primary --watch wl-copy` (selection→clipboard) and `wl-paste --watch cliphist store` (history, `$mod+v` picker)
- **Password manager**: 1Password + `1password-cli` (`op`) — upstream apt repo with debsig-verify; `$mod+p`/`$mod+Shift+p`/`$mod+Shift+z`
- **Apps**: Todoist (official AppImage → `/opt/todoist`, `$mod+t`), Joplin (official AppImage → `/opt/joplin`), Fastmail (official Flatpak `com.fastmail.Fastmail`, `$mod+e`), Tresorit (official signed `.run` → `~/.local/share/tresorit`; per-user, so it installs as the target user, not root), VLC, Audacity, Zoom (official `.deb`), GitHub Desktop (community `shiftkey` build)
- **Packaging**: Flatpak + Flathub (for Fastmail and any Flatpaks)
- **Networking**: ZeroTier (`zerotier-one`; upstream apt repo, UDP 9993 opened in the firewall)
- **Hardware**: fwupd (firmware; not auto-flashed), rasdaemon (ECC/MCE logging, enabled), ethtool, nvme-cli, smartmontools, lm-sensors, alsa-utils; non-free firmware (`firmware-realtek` + `firmware-misc-nonfree`, e.g. RTL8761BU Bluetooth)
- **Bluetooth**: bluez + rfkill, `bluetooth.service` enabled. The kernel brings the adapter up on its own, but without the BlueZ userspace there is no `bluetoothd` and no `bluetoothctl`, so nothing can ever pair.
- **GPU**: when an NVIDIA card is detected, `contrib`/`non-free` are enabled and a real driver is installed over nouveau (which cannot reclock Turing/Ampere and has no CUDA or NVENC), along with kernel headers + DKMS. On Turing and newer the driver comes from **NVIDIA's own Debian repo** (`nvidia-open`, pinned so it cannot hijack anything but the driver stack), because Debian caps out at 550 everywhere but experimental — and 550 predates DRM timeline syncobj, so wlroots cannot advertise `linux-drm-syncobj-v1`, clients fall back to implicit sync, and Chromium/Electron windows flicker. Pre-Turing cards, architectures NVIDIA publishes no repo for, and unreachable networks fall back to Debian backports and then the release. `nvidia-drm` is given `modeset=1 fbdev=1` — Wayland will not start without KMS — and the nouveau blacklist is *verified* after install rather than assumed, since a packaging migration can leave it deferred as a `.dpkg-new` and strand the machine with no blacklist at all. Requires a reboot. Skipped entirely on non-NVIDIA and headless hosts.
- **Screen capture**: xdg-desktop-portal + `-wlr` + `-gtk`. The wlroots backend is what makes the ScreenCast portal work on sway (Chrome/Zoom screen share, OBS); it needs PipeWire, and captures whole outputs rather than individual windows.
- **Maintenance**: unattended-upgrades (all Debian updates, autoremove, no auto-reboot), needrestart (report-only), journald capped at 1G, smartd (SMART monitoring), and a weekly `healthcheck` timer logging to the journal (`journalctl -t healthcheck`)
- **Hardening**: nftables host firewall (default-deny inbound; SSH/mosh/ZeroTier allowed) + kernel/network sysctl hardening (`/etc/sysctl.d/99-nnix-hardening.conf`)
- **Reliability**: zram compressed swap (zstd, 50% of RAM, via `zram-tools`) + systemd-oomd for graceful low-memory handling
- **Notifications**: mako (Wayland; `~/.config/mako/config`, palette-themed)
- **Removable drives**: udisks2 + udiskie — Sway autostarts `udiskie --automount`, so any USB drive mounts under `/media/$USER/` on plug-in with a mako notification; `usb-eject` (or `usb-eject /dev/sdX1`) unmounts and powers off every removable drive so it is safe to pull. `ntfs-3g` and `exfatprogs` cover Windows/macOS-formatted drives
- **Screenshots**: grim + slurp via `~/.local/bin/shot` (Wayland-aware; `Print` / `Shift+Print`) → saved to `~/pictures/screenshots` and copied to the clipboard
- **File manager**: [nnn](https://github.com/jarun/nnn) — registered as the `inode/directory` handler via a generated `nnn.desktop` that spawns `foot` explicitly, so folders open from Chrome, wofi and portal dialogs; `n` in bash/zsh gives cd-on-quit (`^G`)
- **Viewers**: zathura (+ poppler) for PDF and imv for images — set as the per-user `application/pdf` and `image/*` handlers (imv's types read from its own desktop entry); palette-themed `~/.config/zathura/zathurarc` and `~/.config/imv/config`. Before this, both types fell through to Chrome
- **Shell tools**: fzf (Ctrl-R history, Ctrl-T files), fd (`fdfind`), git-delta (diff pager); Qt apps follow dark via `adwaita-qt`/`adwaita-qt6` + `QT_STYLE_OVERRIDE`, and GTK4/libadwaita + the xdg portal + Chrome via a `prefer-dark` dconf default
- **Smart card**: pcscd + libccid + opensc + pcsc-tools (pcscd.socket enabled; the stock CCID driver covers readers like the ACR1552)
- **VM Tools**: open-vm-tools-desktop (auto-detected)
- **Build**: build-essential
- **Console Font**: Berkeley Mono (NNIX), a ~16x32 PSF bitmap rasterized from `bmv.otf` (`scripts/build-console-font.sh`), used for tty1-6 and the tuigreet greeter

### OpenBSD (i3 Desktop)
- **Window Manager**: i3
- **Terminal**: st (suckless) — built from [st-flexipatch](https://github.com/bakkeby/st-flexipatch) (pinned) with `st/config.h` + `st/patches.h`. Patches: clipboard (selection auto-copies to system CLIPBOARD), keyboard-select (mouseless copy), scrollback + mouse wheel, anysize, bold-is-not-bright, boxdraw. Falls back to the packaged `st` (which also provides terminfo) if the build fails.
- **Status Bar**: i3bar + i3status
- **Launcher**: dmenu — built from [dmenu-flexipatch](https://github.com/bakkeby/dmenu-flexipatch) (pinned) with `dmenu/config.h` + `dmenu/patches.h`: fuzzy match + highlight, case-insensitive, centered, line-height padding, border. Packaged `dmenu` is the fallback.
- **Notifications**: dunst (`~/.config/dunst/dunstrc`, palette-themed); `$mod+m/n/Shift+m` volume changes show an OSD via `~/.local/bin/volnotify`
- **Screenshots**: scrot + xclip via `~/.local/bin/shot` (`Print`/`$mod+p` full, `$mod+Shift+p` region) → saved to `~/pictures/screenshots` and copied to clipboard
- **Clipboard history**: clipmenu (`clipmenud` daemon; `$mod+c` picks via dmenu)
- **Lock Screen**: `~/.local/bin/lock` (scrot → ImageMagick pixelate → i3lock); triggered by xss-lock (X-screensaver idle) and xautolock; `$mod+z` manual
- **X resources**: `~/.Xresources` (crisp Xft) merged in `.xinitrc`; Caps→Escape, key-repeat tuning
- **Volume**: sndioctl (built-in)
- **Privilege**: doas (configured for wheel group)
- **Browser**: Chromium (`chromium`, launched as `chrome`; `$mod+b`) — Google Chrome has no OpenBSD build, so Chromium replaces it here
- **Apps**: VLC, Audacity (packaged). 1Password, Todoist, Joplin, Fastmail, Zoom, and GitHub Desktop have no OpenBSD builds and are skipped.

### macOS
- **Terminal**: WezTerm (via Homebrew cask)
- **Editors**: micro
- **Apps** (casks): 1Password + CLI, Todoist, Joplin, Fastmail, VLC, Audacity, Zoom, GitHub Desktop (official on macOS)
- **Package Manager**: Homebrew (installed automatically)

### Private assets (not in this repo)

- **Berkeley Mono Variable NNIX** (`dotfiles/.fonts/bmv.otf`) and the console
  bitmap built from it (`scripts/BerkeleyMonoNNIX.psf.gz`) are commercial,
  licensed per-person, and therefore **not tracked here**. `provision.sh`
  unseals them at provision time from an encrypted bundle published at
  `https://assets.nnix.com/provisioning/nnix-secrets.tar.gpg`, falling back to
  `$NNIX_ASSET_DIR` and then 1Password, and degrading to system fallbacks when
  none is available. See "Secrets, and how a bare machine gets them" in the
  README.
- `gpg` is a **runtime** dependency of that path (already present on every
  supported platform); `age` is deliberately not used, as it cannot read a
  passphrase without a tty and so cannot decrypt unattended.
- `otf2bdf` and `bdf2psf` are needed only to *rebuild* the console bitmap
  (`scripts/build-console-font.sh`); they are not runtime dependencies and
  `provision.sh` never invokes them.

## Theming (palette-wide rice)
- **Colored man/less**: `LESS_TERMCAP` in the shell rc (light-blue headings, navy/white standout) — all platforms
- **GTK** (Linux/OpenBSD): `~/.config/gtk-{3,4}.0/settings.ini` — dark theme preference + plan9 cursor; on Linux `color-scheme='prefer-dark'` is also set as a system dconf default so libadwaita, the xdg portal, and Chrome honor dark
- **btop**: `~/.config/btop/themes/nnix.theme` (grayscale + navy/blue), selected in `btop.conf`
- **waybar**: on-brand gray→blue load + network histograms (`~/.config/waybar/{loadgraph,netgraph}.sh`) plus labeled ET/UTC clocks (`%Z` auto-labels EST/EDT). The address readout is also a custom module (`netaddr.sh`) rather than the built-in `network` one, which renders an IPv6 ULA in preference to the v4 lease and ignores its own `family` option — see that script's header.
