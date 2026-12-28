# Specification 06: CI/CD, Binary Caching & Upgrade Lifecycle

## 1. Two-Tier Flake Architecture (`flake.nix`)

The repository isolates flake inputs into two distinct tiers:

1. **Tier 1: Userspace System Inputs (`nixpkgs`, `nixos-hardware`)**
   - Supplies the entire userspace package set (PipeWire, BlueZ, Soloist, systemd, etc.).
   - Updated weekly by [`.github/workflows/kernel.yml`](../.github/workflows/kernel.yml), together with tier 2 (this fork does not rely on Renovate).
2. **Tier 2: Linux Kernel Inputs (`nixpkgs-kernel`, `nixos-hardware-kernel`)**
   - Locks the exact Raspberry Pi kernel derivation.
   - Decoupled from userspace `nixpkgs` updates so software bumps do not force kernel rebuilds.
   - Updated by [`.github/workflows/kernel.yml`](../.github/workflows/kernel.yml) weekly on Sundays at 03:00 UTC.

---

## 2. Continuous Integration Pipeline (CI/CD)

```mermaid
flowchart TD
    PR["Push or PR on main"] --> CI["Workflow ci.yml (ubuntu-latest x86_64)"]
    
    subgraph Build["Build & Cross-Compilation Stage"]
        K_CHECK{"Has the kernel changed?"}
        K_CHECK -->|"Yes"| K_BUILD["Cross-compile kernel (x86_64 -> aarch64, ~3min)"]
        K_CHECK -->|"No"| K_CACHE["Fetch kernel from Cachix cache"]
        
        K_BUILD --> SYS_BUILD["Build toplevels (HOSTS in ci.yml)"]
        K_CACHE --> SYS_BUILD
        
        SYS_BUILD --> CACHIX["Push paths to Cachix (settings.cache.name)"]
    end
    
    CI --> Build
    CACHIX --> RECORD["Check each toplevel is in Cachix, record its store path"]
    RECORD --> TEST["nix flake check --no-build"]
    
    TEST --> PROMOTE{"Branch == main ?"}
    PROMOTE -->|"Yes"| FF_PROD["Move prod (fast-forward): commit = main SHA + deploy/<host>.path"]
    PROMOTE -->|"No"| FINISH["PR checks pass"]
```

### 2.1 Deploy files on `prod`

- After the toplevels are pushed, the `build` job checks that the toplevel of every host in `HOSTS` is in the Cachix cache (`nix path-info --store`) and passes `<host> <store path>` to the `promote` job.
- `promote` creates one commit and pushes it to `prod`:
  - tree: the tree of the main commit, plus `deploy/<host>.path` for each host (one line: `/nix/store/<hash>-nixos-system-<host>-<version>`);
  - parents: the main commit (first parent) and the previous `prod` commit, so `prod` always moves by fast-forward (never forced).
- `prod` therefore never points to a system missing from the cache. `deploy/` exists only on `prod`: CI fails if `main` contains it.
- The main commit a `prod` commit was made from is its first parent (or `prod` itself for the commits made before deploy files existed). `prod` moves only if that commit is an ancestor of the new main commit.

---

## 3. Public Binary Cache (Cachix)

- **Cache Name and Public Key:** `cache` in [`hosts/settings.nix`](../hosts/settings.nix), read by the Pis and by the workflows.
- **Function:** Stores the cross-compiled kernel, AirPlay 2 packages, and complete system closures.
- **Guarantee:** Edge devices download pre-built binaries and never compile code locally.

---

## 4. Device Deployment & Auto-Upgrade (`autoupgrade.nix`)

Raspberry Pis update autonomously without operator intervention:

### 4.1 Nightly Upgrade Service (`nixos-upgrade.service`)
- **Mode:** `settings.autoUpgradeMode`, `"path"` by default (4.4). `"flake"`: `nixos-rebuild switch --flake github:DavidM42/nix-pi-audio/prod#<hostName>` (evaluates the flake on the Pi: hundreds of MB of RAM, OOM on a 1 GB Pi without swap).
- **Execution Schedule:** Daily at **04:30** (`randomizedDelaySec = 20min` to prevent network spikes).
- **In-Place Activation:** `switch`.
- **Reboot Policy:** `autoUpgradeReboot = false`. Userspace software updates activate seamlessly without rebooting the player. With `true`, when the kernel, initrd or modules changed and the time is between 04:00 and 05:30, the new generation is made the boot default and the Pi reboots one minute later.

### 4.2 Hardware/Kernel Change Detection
After a successful upgrade, a verification script checks:
- `/run/booted-system/kernel` vs `/run/current-system/kernel`
- `/run/booted-system/initrd` vs `/run/current-system/initrd`
- `/run/booted-system/kernel-modules` vs `/run/current-system/kernel-modules`
- `/run/booted-system/firmware` vs `/run/current-system/firmware`

If any of these paths changed, an alert is sent to Discord and/or Slack (if `DISCORD_WEBHOOK` / `SLACK_WEBHOOK` are configured):  
`"Update applied, but the kernel or firmware changed: reboot the Pi to use it."`

### 4.3 Operator CLI Command (`pi-update`)
Operators connected over SSH can initiate upgrades on demand:
```bash
# Switch to the system published on prod (path mode, 4.4):
pi-update

# Fallback: evaluate the flake on the Pi (prod by default, or a branch such as main):
pi-update --flake
pi-update --flake main
```
The utility streams progress, switches generation, and alerts the operator if `sudo reboot` is required.

### 4.4 Path Mode (`pi-upgrade-path`)
The Pi never evaluates the flake; peak memory is a few tens of MB.
1. Download `https://raw.githubusercontent.com/DavidM42/nix-pi-audio/prod/deploy/<hostName>.path` (no git clone). Network error: failure (Discord/Slack alert by the failure hook).
2. Check its first line matches `^/nix/store/<32-char hash>-nixos-system-<hostName>-[A-Za-z0-9._+-]+$`. Otherwise: failure.
3. If `/nix/var/nix/profiles/system` and `/run/current-system` already are that path: nothing to do.
4. If the path is not valid locally, request `<hash>.narinfo` from the Cachix cache. HTTP 404: nothing changes, the service exits successfully, the event is logged and (nightly service only) reported on Discord/Slack once per path. Any other answer: failure.
5. `nix-store --realise <path> --option max-jobs 0 --option builders ""`: substitution only; a path missing from the caches makes the update fail instead of building it.
6. `nix-env -p /nix/var/nix/profiles/system --set <path>`, then `<path>/bin/switch-to-configuration switch` in a transient unit (`systemd-run --unit=nixos-rebuild-switch-to-configuration`, as `nixos-rebuild` does), so the switch survives the restart of the unit or SSH session that started it.
