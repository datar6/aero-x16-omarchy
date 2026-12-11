# GIGABYTE AERO X16 on Omarchy

Cheat sheet and config backup for a GIGABYTE AERO X16 4WH (BIOS FB04, Ryzen AI 9 465 + Radeon 890M, RTX 5070 Laptop) running Omarchy (Arch + Hyprland).

## Quick commands

### Power and firmware modes

| Task | Command |
|---|---|
| Current profile | `powerprofilesctl get` |
| Change profile | `powerprofilesctl set performance` (`balanced`, `power-saver`) or the battery panel |
| What the service applied | `journalctl -u gb-power-sync -n 5` |
| Restart the service | `sudo systemctl restart gb-power-sync` |
| RTX power right now | `nvidia-smi --query-gpu=power.draw,clocks.gr,power.limit --format=csv` |
| Why the RTX is throttled | `nvidia-smi -q -d PERFORMANCE` |
| RTX stuck at ~11 W | `sudo systemctl restart nvidia-powerd`, or switch the profile away and back |
| RTX stuck at 180 MHz after suspend | only a reboot helps (powerd restart and charger replug do not) |
| CPU max frequency right now | `cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq` (5090000 outside power-saver, 2000000 in power-saver) |
| CPU stuck at 2 GHz | `powerprofilesctl set balanced; powerprofilesctl set performance` (see below) |

CPU 2 GHz cap: `omarchy-power-profiles-daemon` 0.30 caps every core at 2 GHz in power-saver and does not lift the cap when you leave it ([omacom/omarchy#19706](https://github.com/omacom/omarchy/issues/19706)). `gb-power-sync` restores the full frequency (up to 5.09 GHz) on every switch to balanced or performance.

Profile → firmware mapping (applied automatically by `gb-power-sync`):

| Profile | Mode (WMI 237) | Quiet flag `CRAF` (WMI 87) | Gaming fans `FANB` (WMI 113) |
|---|---|---|---|
| power-saver | 0 (eco) | 1 (RTX capped at 30 W) | 0 |
| balanced | 1 | 0 | 0 |
| performance | 3 (gaming) | 0 | 1 |

### Battery charge limit

| Task | Command |
|---|---|
| Show limit and charge | `gb-charge-limit` |
| Charge to 80% (default) | `sudo gb-charge-limit 80` |
| Any limit from 60 to 100 | `sudo gb-charge-limit 60` |
| Charge to 100% (before a trip) | `sudo gb-charge-limit off` |

The limit is stored in `/etc/gb-charge-limit` and restored at boot.

Charging does not resume right below the limit. The EC has a hidden hysteresis (no register for it in the DSDT): at 75% with the limit at 80% the battery stays at 0 A on AC and the charging icon is not shown. This is expected; the laptop runs from the charger and the battery does not drain. To top up to the limit now:

```bash
sudo gb-charge-limit off   # starts charging immediately
sudo gb-charge-limit 80    # once it is charging; the EC stops at 80%
```

Check the real state: `cat /sys/class/power_supply/BAT1/current_now` (0 = not charging; the reported status may still say `Charging`).

### Gaming

Steam launch options (Properties → Launch Options), Proton Experimental:

```
prime-run gamemoderun mangohud %command%
```

For Deadlock, append ` -vulkan`.

Until Dawn (newer DLSS 310.x instead of the bundled 3.7, Transformer upscaling model, in-game DLSS FG 2x):

```
PROTON_ENABLE_NGX_UPDATER=1 DXVK_NVAPI_DRS_SETTINGS=ngx_dlss_sr_override=on,ngx_dlss_sr_override_render_preset_selection=render_preset_latest prime-run gamemoderun mangohud %command%
```

Do not force multi frame generation (`ngx_dlss_fg_override=on,ngx_dlssg_multi_frame_count=2`): it causes a black screen after the intro. In-game: aspect ratio Free (the panel is 16:10), DLSS Quality, DLSS Frame Generation on.

Check the DLSS version actually loaded: `strings -el ~/.local/share/Steam/steamapps/compatdata/<appid>/pfx/drive_c/ProgramData/NVIDIA/NGX/models/dlss/versions/*/files/*.bin | grep -A1 -x FileVersion`

God of War (2018): no frame generation in this game; DLSS 2.3.4 is bundled and the driver override does not upgrade it. Copy a newer `nvngx_dlss.dll` (310.x, e.g. from Hogwarts Legacy) into `common/GodOfWar/` (keep the original as `nvngx_dlss.dll.2.3.4.bak`; Steam "verify files" restores it), then:

```
DXVK_NVAPI_DRS_SETTINGS=ngx_dlss_sr_override=on,ngx_dlss_sr_override_render_preset_selection=render_preset_latest prime-run gamemoderun mangohud %command%
```

In-game: AMD FSR 2.0 Off, DLSS Quality (1708×1068 → 2560×1600, preset K), DLSS Sharpness 0, Advanced → Reflex On. Graphics: Textures/Models/Anisotropic Ultra, Shadows/Reflections/Atmospherics/AO High (~5.8 GB VRAM). To check the DLSS version and preset on screen, add `DXVK_NVAPI_SET_NGX_DEBUG_OPTIONS=DLSSIndicator=1024` in front.

Stray: under Proton Experimental it lags and then freezes for 120 s at the same spot (`GameThread timed out waiting for RenderThread`; no Xid in `journalctl -k`). Fix: Properties → Compatibility → **Proton 9.0-4**, with the standard launch options (`prime-run gamemoderun mangohud %command%`). Runs smoothly on max settings.

The Room 4: Old Sins (Unity 2019, D3D11). Through DXVK it hangs the RTX 5070 (`Xid 109 CTX SWITCH TIMEOUT`, `Xid 31 MMU Fault` in `journalctl -k`): the image freezes on the Fireproof logo while the music plays. Use WineD3D (OpenGL) instead:

```
PROTON_USE_WINED3D=1 gamemoderun mangohud %command% -screen-width 2560 -screen-height 1600
```

Unity arguments go after `%command%`; anything before it is run as a command. Rendering on the Radeon (`DXVK_FILTER_DEVICE_NAME="AMD Radeon 890M"`) gives a black screen in Discrete mode; it should work in Dynamic mode.

| Task | How |
|---|---|
| Show/hide MangoHud | `Ctrl_R + Shift_R + H` |
| Toggle the 165 FPS cap | `Ctrl_R + Shift_R + L` |
| Record an FPS log | `Ctrl_R + Shift_R + R` → `~/Documents/mangohud-logs` |
| Is the game on the RTX? | `nvidia-smi`: the game process should be listed |
| Temperatures | `sensors`, `nvidia-smi` |

Before playing: use the stock charger (not the 100 W USB-C one) and the **performance** profile.

### MUX mode (BIOS → Display Mode)

| Mode | Panel | `prime-run` needed |
|---|---|---|
| Dynamic | AMD, `eDP-2`, RTX sleeps | yes |
| Discrete | NVIDIA, `eDP-1` | no (harmless) |

Video drivers (VA-API), the 165 Hz monitor setting and the shell render loop adapt automatically (`display-gpu-env`).

### Razer DeathAdder V3 mouse

| Task | Command |
|---|---|
| GUI | Polychromatic (app launcher) |
| Polling rate | `python3 -c "from openrazer.client import DeviceManager as D; d=D().devices[0]; d.poll_rate=2000"` |
| Check DPI and polling rate | `python3 -c "from openrazer.client import DeviceManager as D; d=D().devices[0]; print(d.dpi, d.poll_rate)"` |

Pointer acceleration is off in `~/.config/hypr/input.lua` (`accel_profile = "flat"`).

### Troubleshooting

| Symptom | Fix |
|---|---|
| Omarchy shell frozen | `pkill -9 quickshell; hyprctl dispatch 'hl.dsp.exec_cmd("omarchy-launch-shell")'` |
| Normal shell restart | `omarchy restart shell` |
| F-keys only work with Fn | `Fn + Esc` (Fn Lock) |
| Microphone silent | `wpctl set-mute @DEFAULT_AUDIO_SOURCE@ 0` or the mic mute key |
| Black video in Chrome | check `~/.local/bin/display-gpu-env`, log out and back in |
| Hyprland config errors | `hyprctl reload && hyprctl configerrors` |
| Whole system frozen (lock screen stuck, nothing responds) | hold `Alt + GiMATE`, press `R E I S U B` one by one (safe reboot instead of the power button) |

Lock-screen freeze: after the lock screen turns the display off (DPMS), waking it sometimes makes `nvidia-modeset` livelock in `nvDIFRPrefetchSurfaces` and Hyprland blocks forever (`journalctl -b -1 -k | grep -E 'blocked for more|nvDIFR'`). It is a known NVIDIA open driver bug on 580–620 ([NVIDIA/open-gpu-kernel-modules#1289](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1289)) and does not need system suspend. Workaround: instead of DPMS off, `gb-lock-blank` drops the backlight to its minimum (the NVIDIA backlight cannot switch off: 0 is the dimmest level, `bl_power` is ignored), so waking needs no modeset. `gb-lock-blank-patch` points the Omarchy lock screen at it and is rerun by a pacman hook after every `omarchy` update (then `omarchy restart shell`).

## Repository contents

| File | Installed to | Purpose |
|---|---|---|
| `bin/gb-power-sync` | `/usr/local/bin/` | Maps Omarchy power profiles to firmware modes, restarts `nvidia-powerd`, lifts the 2 GHz CPU cap |
| `systemd/gb-power-sync.service` | `/etc/systemd/system/` | Starts the service at boot |
| `systemd/acpi_call.conf` | `/etc/modules-load.d/` | Loads the `acpi_call` module (package `acpi_call-dkms`) |
| `bin/gb-charge-limit` | `/usr/local/bin/` | Battery charge limit (EC `BCPS`/`BCPC`) |
| `polkit/50-gb-charge-limit.rules` | `/etc/polkit-1/rules.d/` | Optional: change the limit via `pkexec` without a password |
| `bin/gb-lock-blank`, `bin/gb-lock-blank-patch` | `/usr/local/bin/` | Lock-screen blank via backlight instead of DPMS (NVIDIA DIFR hang workaround) |
| `pacman/gb-lock-blank.hook` | `/etc/pacman.d/hooks/` | Re-applies `gb-lock-blank-patch` after `omarchy` updates |
| `sysctl/99-sysrq.conf` | `/etc/sysctl.d/` | Full SysRq for `R E I S U B` |
| `udev/70-gimate-sysrq.hwdb` | `/etc/udev/hwdb.d/` | GiMATE key becomes SysRq (the keyboard has no Print key); then `sudo systemd-hwdb update && sudo udevadm trigger` |
| `bin/display-gpu-env` | `~/.local/bin/` | Detects which GPU drives the panel and prints env vars |
| `uwsm/env` | `~/.config/uwsm/env` | Loads `display-gpu-env`, pins Zed to the AMD GPU |
| `hypr/hyprland-gpu-env.lua` | end of `~/.config/hypr/hyprland.lua` | Same for Hyprland |
| `hypr/monitors.lua` | `~/.config/hypr/` | 165 Hz for both `eDP-1` and `eDP-2` |
| `hypr/input-razer.lua` | end of `~/.config/hypr/input.lua` | Flat mouse acceleration |
| `mangohud/MangoHud.conf` | `~/.config/MangoHud/` | Overlay layout and hotkeys |
| `omarchy-plugin/datar6.power/` | `~/.config/omarchy/plugins/` | Optional: battery panel with charge-limit buttons |
| `gigabyte-bios-bug-report.txt` | — | Report to Gigabyte about the `\_SB.PC00` ACPI bug |

### Fresh install

```bash
sudo pacman -S acpi_call-dkms gamemode mangohud openrazer-daemon
yay -S polychromatic
sudo gpasswd -a $USER gamemode
sudo gpasswd -a $USER openrazer

sudo install -m755 bin/gb-power-sync bin/gb-charge-limit /usr/local/bin/
sudo install -m644 systemd/gb-power-sync.service /etc/systemd/system/
sudo install -m644 systemd/acpi_call.conf /etc/modules-load.d/
sudo install -m755 bin/gb-lock-blank bin/gb-lock-blank-patch /usr/local/bin/
sudo install -Dm644 pacman/gb-lock-blank.hook /etc/pacman.d/hooks/gb-lock-blank.hook
sudo install -m644 sysctl/99-sysrq.conf /etc/sysctl.d/
sudo install -Dm644 udev/70-gimate-sysrq.hwdb /etc/udev/hwdb.d/ && sudo systemd-hwdb update && sudo udevadm trigger
sudo gb-lock-blank-patch
sudo systemctl daemon-reload
sudo systemctl enable --now gb-power-sync nvidia-powerd
sudo gb-charge-limit 80

install -m755 bin/display-gpu-env ~/.local/bin/
cp mangohud/MangoHud.conf ~/.config/MangoHud/
# Append hypr/*.lua and uwsm/env to the matching files by hand
```

Battery panel with charge-limit buttons (instead of the stock one):

```bash
cp -r omarchy-plugin/datar6.power ~/.config/omarchy/plugins/
sudo install -m644 polkit/50-gb-charge-limit.rules /etc/polkit-1/rules.d/
# In ~/.config/omarchy/shell.json replace "omarchy.power" with "datar6.power"
omarchy restart shell
```

To go back to the stock panel, switch the id back to `"omarchy.power"` and delete the plugin folder.

### Uninstall

```bash
sudo systemctl disable --now gb-power-sync
sudo rm /usr/local/bin/gb-power-sync /usr/local/bin/gb-charge-limit \
  /usr/local/bin/gb-lock-blank /usr/local/bin/gb-lock-blank-patch \
  /etc/pacman.d/hooks/gb-lock-blank.hook /etc/sysctl.d/99-sysrq.conf \
  /etc/udev/hwdb.d/70-gimate-sysrq.hwdb \
  /etc/systemd/system/gb-power-sync.service /etc/modules-load.d/acpi_call.conf \
  /etc/gb-charge-limit /etc/polkit-1/rules.d/50-gb-charge-limit.rules
sudo pacman -S omarchy   # restores the stock lock screen
```

## Reference: firmware methods

Called through `acpi_call` (root required):

```bash
# write: method <id>, value <v> (one hex byte)
echo '\_SB.PCI0.AMW0.WMBD 0 0x<id> b<v>000000' | sudo tee /proc/acpi/call; sudo cat /proc/acpi/call
# read an EC register
echo '\_SB.PCI0.SBRG.EC0.CRAF' | sudo tee /proc/acpi/call; sudo cat /proc/acpi/call
```

| WMI id | EC register | Purpose |
|---|---|---|
| 237 (`0xED`) | — | Power mode 0–3 |
| 87 (`0x57`) | `CRAF` | Quiet flag: 1 = RTX capped at 30 W |
| 113 (`0x71`) | `FANB` | Gaming fans |
| 100 (`0x64`) | `BCPS` | Charge policy: 0 standard, 1 custom stop |
| 101 (`0x65`) | `BCPC` | Charge stop threshold, % |

To dump and read the ACPI table: `sudo cat /sys/firmware/acpi/tables/DSDT > DSDT && iasl -d DSDT` (package `acpica`); the methods are in `Method (WMBD` and `Method (WMBC`.

Known BIOS FB04 bug: the NVIDIA SSDT references `\_SB.PC00.AMW0.LTGP` instead of `\_SB.PCI0…`, so `dmesg` logs `AE_NOT_FOUND` every time the RTX wakes up. Harmless.
