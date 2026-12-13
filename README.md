# Raspberry Pi Manager

[![CI](https://github.com/rcrderby/raspberry-pi-manager/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/rcrderby/raspberry-pi-manager/actions/workflows/ci.yml?query=branch%3Amain)

## Overview

The Ansible automation in this repo provisions and maintains Raspberry Pis that display CRG screens.

### Kiosk/Locked Mode

Each Pi runs Raspberry Pi OS (64-bit) and starts in kiosk mode, where Chromium displays a CRG page full screen without any desktop interaction. In this mode, the Pi is locked: its boot partition is read-only, and changes to its root file system are kept in memory and discarded at reboot, which allows it to tolerate power losses without corrupting the OS or file system.

At startup, Chromium shows a countdown, then opens the CRG page once the CRG server responds. If the server does not respond, Chromium shows a countdown to the next attempt.

In kiosk mode, the Pi accepts commands from a USB keyboard or through a VNC session that tell Chromium to:

- Reload the page (`Ctrl` + `R` or `F5`)
- Zoom in (`Ctrl` + `=`)
- Zoom out (`Ctrl` + `-`)
- Reset the zoom to 100% (`Ctrl` + `0`)

### Unlocked Mode

Unlocking a Pi starts the Raspberry Pi desktop, for maintenance, updates, etc. In this mode, the Pi will not automatically launch Chromium.

## Getting Started

### Ansible Playbooks

| Playbook | Purpose |
| --- | --- |
| `playbooks/cloud-init.yml` | Writes the network configuration for the SD card of each new Pi |
| `playbooks/maintenance.yml` | Configures, updates, locks, and unlocks Pis |
| `playbooks/relocate.yml` | Applies the inventory hostname and IP address to a Pi provisioned on a staging network, then shuts it down |
| `playbooks/site.yml` | Configures unlocked Pis; run by the `maintenance.yml` playbook |

### Environment Setup

The playbooks run from a computer on the same network as the Pis. Provisioning a new Pi requires Internet access to install required packages. Without Internet access, the playbook stops before making changes to a Pi. During maintenance, a Pi without Internet access skips the package upgrade. Run all Ansible commands from the root of the repository.

#### Credentials

All Pis share one password for the user `rcr`. Ansible prompts for the password for SSH connectivity, and again for sudo access; press Enter at the sudo prompt to use the same password.

#### Development Container

The development container in `.devcontainer/` has every tool the playbooks need. It requires:

1. Docker
2. The VS Code [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers "VS Code Dev Containers Extension") extension

To use it:

1. Clone and open this repository in VS Code.
2. Run **Dev Containers: Reopen in Container**.
3. Run Ansible commands in the VS Code terminal.

#### Separate Ansible Installation

To run the playbooks without the development container, install Python 3.13 (or later) and `sshpass`, then use these commands to install the required tools and Ansible collections:

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

```bash
scripts/install-collections.sh
```

Activate the virtual environment with `source .venv/bin/activate` in each new terminal.

### New Pi Provisioning

To provision several Pis at once, repeat steps 1–6 for each Pi, then run step 7 once.

1. **Add the Pi to the Ansible inventory.** Skip this step for a Pi that is already in the inventory.
   1. Add the hostname to the model group in `inventory/hosts.yml`: `pi5`, `pi4`, or `pi3` (Raspberry Pi 3 Model B+ only).
   2. Create `inventory/host_vars/<hostname>.yml` with the Pi's IP address and CRG page. For example:

      ```yaml
      ---
      network_address: 10.0.40.X
      kiosk_url: http://crg:8000/views/wb/?theme=null
      ```

      A Pi 4 controls a temperature-activated fan connected to GPIO14. For a Pi 4 with other hardware connected to GPIO14, add `pi_config_gpio_fan: false` to this file.

      A Pi 3 Model B+ has 1 GB of RAM. A locked Pi uses RAM to store changes to its file system. The `pi3` group reduces the Chromium disk cache to 20 MB, and a demanding CRG page might exhaust the allocation.

2. **Create the network configuration file.** This writes `build/cloud-init/<hostname>/network-config` files for every Pi in the inventory:

   ```bash
   ansible-playbook playbooks/cloud-init.yml
   ```

3. **Write the Raspberry Pi OS to the SD card** with [Raspberry Pi Imager](https://www.raspberrypi.com/software/):

   | Setting | Value |
   | --- | --- |
   | Device | Raspberry Pi 5, Raspberry Pi 4, or Raspberry Pi 3, to match the Pi hardware |
   | Operating system | Raspberry Pi OS (64-bit) |
   | Hostname | The hostname from the inventory, such as `north-wall-pi-1` |
   | User name and password | `rcr` and the shared password |
   | Wi-Fi | None |
   | SSH | Enabled, with password authentication |
   | Raspberry Pi Connect | Disabled |

4. **Copy the network configuration file** to the SD card. Open the `bootfs` volume of the SD card, and replace the default `network-config` file with the `build/cloud-init/<hostname>/network-config` file. Eject the SD card.

5. **Start the Pi.** Insert the SD card and connect the Pi to the network. Connect a display to the HDMI port; on a Pi 4 or Pi 5, use the port next to the USB-C power port (HDMI0) - the second HDMI port is disabled. Connect the Pi to power. After a few minutes, the Pi responds to pings:

   ```bash
   ping -c 1 10.0.40.X
   ```

6. **Remove the old host key** if the Pi uses an IP address that was previously in use:

   ```bash
   ssh-keygen -R 10.0.40.X
   ```

7. **Configure and lock the Pi.** Run `maintenance.yml` with the `--limit` parameter and the hostname. To provision several Pis, separate the hostnames with commas, or omit the `--limit` parameter to provision every Pi in the inventory:

   ```bash
   ansible-playbook playbooks/maintenance.yml --ask-pass --ask-become-pass --limit north-wall-pi-1
   ```

   The playbook configures the Pi, upgrades its packages, and locks the OS. The Pi reboots several times during this process.

### Provisioning a Pi on a Staging Network

A Pi can be provisioned and tested on a staging network with a temporary hostname and IP address, then configured with its final inventory hostname and IP address before it moves to production. It will use its final settings at its next boot.

1. **Add the Pi to the Ansible inventory** file with its final inventory hostname and IP address, as in step 1 of [New Pi Provisioning](#new-pi-provisioning).
2. **Create the staging inventory** file, `inventory/staging.yml`, with a temporary hostname and an IP address on the staging network. Git ignores this file, so staging settings stay out of the repository. For example:

   ```yaml
   ---
   # inventory/staging.yml
   raspberry_pis:
     children:
       pi5:
         hosts:
           staging-pi-1:
             network_address: 192.168.1.250
             network_gateway: 192.168.1.1
             network_nameservers:
               - 192.168.1.1
             base_hosts:
               - address: 192.168.1.10
                 names:
                   - crg
             kiosk_url: http://crg:8000/views/wb/?theme=null
   ```

   Put the Pi in the group for its model, such as `pi5`. Set the `base_hosts` address to the CRG server on the staging network, so the CRG page loads while the Pi is on that network. `relocate.yml` uses only `inventory/hosts.yml`, which uses the production CRG server.

3. **Provision the Pi with the temporary hostname.** Follow steps 2–7 of [New Pi Provisioning](#new-pi-provisioning), with `staging-pi-1` as the hostname and `192.168.1.250` as the IP address. Add both inventories to each `ansible-playbook` command:

   ```bash
   ansible-playbook -i inventory/hosts.yml -i inventory/staging.yml playbooks/maintenance.yml --ask-pass --ask-become-pass --limit staging-pi-1
   ```

4. **Apply the final inventory hostname and IP address.** Run `relocate.yml` with `--limit` and the inventory hostname, and `relocate_from` with the staging IP address:

   ```bash
   ansible-playbook playbooks/relocate.yml --ask-pass --ask-become-pass --limit north-wall-pi-1 -e relocate_from=192.168.1.250
   ```

   The playbook shows the settings it will apply and waits for confirmation. It then unlocks the Pi, applies its inventory settings, locks it, and shuts it down. The Pi is not reachable at the staging address after it shuts down, so check the settings before confirming.

5. **Start the Pi on the production Pi network.** Remove the old host key if the Pi uses an IP address that was previously in use, as in step 6 of [New Pi Provisioning](#new-pi-provisioning). The next Pi staged at the same staging address needs the same step for the staging address:

   ```bash
   ssh-keygen -R 192.168.1.250
   ```

### Pi Maintenance

Every maintenance task uses the `playbooks/maintenance.yml` playbook. Without the `--limit` parameter, it includes every Pi. To include a subset of Pis, add `--limit` with hostnames separated by commas, or with an inventory group:

```bash
# Perform maintenance on north-wall-pi-1 and main-scoreboard-pi-1
ansible-playbook playbooks/maintenance.yml --ask-pass --ask-become-pass --limit north-wall-pi-1,main-scoreboard-pi-1
```

```bash
# Perform maintenance on all Raspberry Pi 5 devices
ansible-playbook playbooks/maintenance.yml --ask-pass --ask-become-pass --limit pi5
```

| Task | Options | Result |
| --- | --- | --- |
| Update the Pis | None | Unlocks, applies inventory settings, upgrades packages, and locks |
| Change a setting, such as `kiosk_url` | None, after editing the inventory | Same as updating the Pis |
| Unlock for work on the desktop | `-e maintenance_mode=unlock` | Reboots into the desktop |
| Lock after work on the desktop | `-e maintenance_mode=lock` | Removes SSH authorized keys and reboots into kiosk mode |
| Show the lock state | `-e maintenance_mode=status` | Reports `<hostname> is locked.` or `<hostname> is unlocked.` |
| Replace or re-image an SD card | Not applicable | Follow steps 2–7 of [New Pi Provisioning](#new-pi-provisioning) |

Note: a Pi without Internet access skips the package upgrade, and the playbook displays the cause. The other maintenance tasks, including locking, work without Internet access.

The package upgrade runs in steps, and the playbook reports the result of each step for each Pi: it lists the packages to upgrade, downloads them, installs them, and reports the number of packages upgraded. Each task shows its start time and how long the previous task took, plus the `TASKS RECAP` at the end lists the slowest tasks. To watch the packages install on a Pi while the playbook runs, open a new terminal window and connect to a PI with its IP address:

```bash
ssh -t rcr@10.0.40.X sudo tail -f /var/log/apt/term.log
```

Locking a Pi removes its SSH authorized keys, so a key added to an unlocked Pi does not persist. A key added to a locked Pi lasts until the next reboot.

If one or more Pis have configuration failures or cannot be reached, the playbook continues running against the other Pis, and lists any failures in the `PLAY RECAP`. After resolving any problems, run the playbook again with `--limit` and the hostnames of the Pis that reported failures.

Before unlocking a Pi for an update, `playbooks/maintenance.yml` stops if the Pi's hardware model does not match its model group in the inventory. `playbooks/site.yml` stops if a Pi is locked, or if its hardware model does not match its model group.

## Development

The roles, checks, dependencies, and secrets are described in [docs/development.md](docs/development.md).
