---
name: taildrop
description: "Send and receive files to/from any device on the Tailscale tailnet using Taildrop. Use when the user asks to send or taildrop a file to a device or phone, ship a build to a device, or check/retrieve pending Taildrop files."
---

# Taildrop

Move files between devices on the tailnet. Every command below is the real `tailscale file` surface of Tailscale 1.104.5 (verified with `tailscale file --help`).

## Send

```sh
# to one device, by name
tailscale file cp ./release.apk Pixel-8:

# stdin with an explicit name (a stdin file must have --name)
cat build.log | tailscale file cp - --name build.log Pixel-8:

# to several devices at once
tailscale file cp ./app.ipa --targets Pixel-8,Work-Mac:
```

- The trailing colon is required: `<name>:` addresses that device's Taildrop inbox.
- `--targets` lists the devices that are currently valid cp targets (names plus their online/offline state).
- Files to an **offline** device queue on this machine until the target comes online.
- `cp` prints no success message. No output and exit 0 means the file is queued or delivered. Check with `tailscale status` if unsure.
- Windows/PowerShell: quote paths with spaces. Prefer single quotes.

## Retrieve / list

There is no inbox listing command: checking is a retrieval. `get` moves whatever is waiting in **this** machine's inbox into a target directory. An empty inbox means nothing happens, which is the check.

```sh
# one-shot: drain the inbox into a directory (safe to run to just check)
tailscale file get ./taildrop-inbox

# block until at least one file arrives, then drain
tailscale file get --wait ./taildrop-inbox

# continuous: keep pulling until interrupted (Ctrl-C)
tailscale file get --loop ./taildrop-inbox

# verbose output names each file as it moves, so you can confirm what arrived
tailscale file get --verbose ./taildrop-inbox
```

- `--conflict` (default `skip`) controls the target directory: `skip` leaves a colliding file in the inbox and prints an error, `overwrite` replaces it, `rename` keeps both.
- If you need to know *what* is waiting without taking it, there is no non-destructive read — `get --verbose` into a scratch directory is the practical equivalent.

## Troubleshooting

- `unknown device` from `cp` → the name is not on this tailnet. Run `tailscale file --targets` for the current list.
- Nothing arriving on the target → the sender queued to an offline target. Confirm the device is online (`tailscale status`) and re-run `get` on the target.
- `tailscale file` not found → Tailscale 1.100+ required. Check with `tailscale version`.
