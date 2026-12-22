# Raspberry Pi Manager

[![CI](https://github.com/rcrderby/raspberry-pi-manager/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/rcrderby/raspberry-pi-manager/actions/workflows/ci.yml?query=branch%3Amain)

## Contents

- [Overview](#overview)
  - [Kiosk/Locked Mode](#kiosklocked-mode)
  - [Unlocked Mode](#unlocked-mode)
- [Getting Started](#getting-started)
  - [Ansible Playbooks](#ansible-playbooks)
  - [Environment Setup](#environment-setup)
  - [New Pi Provisioning](#new-pi-provisioning)
  - [Provisioning a Pi on a Staging Network](#provisioning-a-pi-on-a-staging-network)
  - [Pi Maintenance](#pi-maintenance)
- [Development](#development)

## Overview

The Ansible automation in this repo provisions and maintains Raspberry Pis that display CRG screens.

### Kiosk/Locked Mode

Each Pi runs Raspberry Pi OS (64-bit) and boots into kiosk mode, where Chromium displays a CRG page full screen without any desktop interaction. The Pis operate in a locked state, with a read-only boot partition. Changes to a Pi's root file system take place in memory and do not persist between boot cycles. This configuration allows Pis to tolerate power losses without OS or file system corruption.

When a Pi boots, Chromium displays a CRG connection countdown timer while Pi services start. When the timer expires, the Pi attempts to connect to CRG and opens its configured CRG page if CRG responds. If CRG does not respond, Chromium displays a countdown to its next connection attempt.

In kiosk mode, the Pi accepts commands from a USB keyboard or through a VNC session that tell Chromium to:

- Reload the page (`Ctrl` + `R` or `F5`)
- Zoom in (`Ctrl` + `=`)
- Zoom out (`Ctrl` + `-`)
- Reset the zoom to 100% (`Ctrl` + `0`)

### Unlocked Mode

Unlocking a Pi starts the Raspberry Pi desktop. Use unlocked mode for maintenance, updates, etc. In unlocked mode, the Pi does not automatically launch Chromium, and changes persist between boot cycles.

## Getting Started

### Ansible Playbooks

| Playbook | Purpose |
| --- | --- |
| `playbooks/cloud-init.yml` | Writes the network configuration to copy to the SD card of each new Pi |
| `playbooks/maintenance.yml` | Configures, updates, locks, and unlocks Pis |
| `playbooks/relocate.yml` | Applies production hostname and network settings to a Pi provisioned on a staging network, then shuts it down |
| `playbooks/site.yml` | Configures unlocked Pis; run by the `playbooks/maintenance.yml` and `playbooks/relocate.yml` playbooks |

### Environment Setup

Run all Ansible commands from a computer on the same network as the Pis and from the repository's root directory.

> [!IMPORTANT]
> Provisioning a new Pi requires Internet access to install required packages. The playbook does not configure any Pis that fail their Internet access check.

#### Credentials

All Pis share the user ID `rcr` and a password. When you run a playbook, Ansible prompts for the password for SSH connectivity, and again for sudo access. Press `Enter` or `Return` at the sudo prompt to use the SSH password.

> [!TIP]
> To use a different shared user ID, change the value for the `ansible_user` variable in `inventory/group_vars/raspberry_pis.yml`. Use the same user ID when you run Raspberry Pi Imager, and in place of `rcr` in SSH command examples.

#### Development Container

The development container in `.devcontainer/` has every tool the playbooks need. It requires:

1. Docker
2. The VS Code [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers "VS Code Dev Containers Extension") extension

To use it:

1. Clone and open this repository in VS Code.
2. Run **Dev Containers: Reopen in Container**.
3. Run Ansible commands in the VS Code terminal.

#### Separate Ansible Installation

To run the playbooks without the development container, install Python 3.13 (or later) and `sshpass`, then use these commands to install the required packages and Ansible collections:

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

Follow steps 1-7 to provision a single Pi. To provision several Pis at once:

- Complete step 1 once for each Pi.
- Run step 2 once.
- Repeat steps 3-6 once for each Pi.
- Run step 7 once.

#### Step 1: Add the Pi to the Ansible Inventory

> [!NOTE]
> Skip this step for a Pi that is already in the inventory.

1. Add the Pi's hostname to the model group in `inventory/hosts.yml`: `pi5`, `pi4`, or `pi3` (Raspberry Pi 3 Model B+ only).
2. Create `inventory/host_vars/<hostname>.yml` with the Pi's IP address and CRG page URL. For example:

   ```yaml
   ---
   network_address: 10.0.40.X
   kiosk_url: http://crg:8000/views/wb/?theme=null
   ```

> [!IMPORTANT]
> A Pi 4 controls a temperature-activated fan connected to GPIO14. For a Pi 4 with other hardware connected to GPIO14, add `pi_config_gpio_fan: false` to its `host_vars` file.

<!-- Callout separator to comply with markdownlint MD028 -->

> [!NOTE]
> A Pi 3 Model B+ has 1 GB of RAM. A locked Pi uses RAM to store changes to its file system. The `pi3` group reduces the Chromium disk cache to 20 MB, and a demanding CRG page might exhaust the allocation.

#### Step 2: Create the Network Configuration File

`playbooks/cloud-init.yml` writes `build/cloud-init/<hostname>/network-config` files for every Pi in the inventory:

```bash
ansible-playbook playbooks/cloud-init.yml
```

> [!TIP]
> Use the `--limit` parameter to create network configuration files for specific Pis or inventory groups.

#### Step 3: Write Raspberry Pi OS to the SD Card

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) with these settings:

| Setting | Value |
| --- | --- |
| Device | Raspberry Pi 5, Raspberry Pi 4, or Raspberry Pi 3, to match the Pi hardware |
| Operating system | Raspberry Pi OS (64-bit) |
| Hostname | The Pi's hostname from the inventory, such as `north-wall-pi-1` |
| User name and password | `rcr` and the [shared password](#credentials) |
| Wi-Fi | None |
| SSH | Enabled, with password authentication |
| Raspberry Pi Connect | Disabled |

#### Step 4: Copy the Network Configuration File to the SD Card

1. Open the `bootfs` volume of the SD card.
2. Replace the default `network-config` file with the `build/cloud-init/<hostname>/network-config` file.
3. Eject the SD card.

#### Step 5: Boot the Pi

> [!IMPORTANT]
> On a Pi 4 or Pi 5, use the HDMI port next to the USB-C power port (HDMI0). The playbook disables the second HDMI port (HDMI1).

1. Insert the SD card.
2. Connect the Pi to the network.
3. Connect a display to the HDMI port.
4. Connect the Pi to power and boot it.
5. After a few minutes, test network connectivity to the Pi with the `ping` utility:

   ```bash
   ping -c 1 10.0.40.X
   ```

#### Step 6: Remove the Old SSH Host Key

Required if the IP address was previously in use. This is necessary if you replace or re-image a Pi and use the same IP address.

```bash
ssh-keygen -R 10.0.40.X
```

#### Step 7: Configure and Lock the Pi

Run the `playbooks/maintenance.yml` playbook with the `--limit` parameter and the Pi's hostname. To provision several Pis, separate the hostnames with commas, or omit the `--limit` parameter to provision every Pi in the inventory:

```bash
ansible-playbook playbooks/maintenance.yml --ask-pass --ask-become-pass --limit north-wall-pi-1
```

The playbook configures the Pi, upgrades its packages, and locks the OS.

> [!NOTE]
> The Pi reboots several times during this process.

### Provisioning a Pi on a Staging Network

You can provision a Pi on a staging network with a temporary hostname and IP address. If you have a CRG server on the staging network, you can configure the Pi to attempt to connect to it for testing purposes. Afterward, the `playbooks/relocate.yml` playbook configures the staged Pi with its production hostname and IP address.

#### Step 1: Prepare the Production Inventory Values

1. Add the Pi's production hostname to `inventory/hosts.yml`.
2. Use the production hostname to create `inventory/host_vars/<hostname>.yml` with the production IP address, as in [step 1 of New Pi Provisioning](#step-1-add-the-pi-to-the-ansible-inventory).

#### Step 2: Create a Staging Inventory File

1. Create the file `inventory/staging.yml`.
2. Create a group for the Pi's model, such as `pi5`.
3. Set a temporary hostname for the Pi as a key under `hosts`. Add one key for each Pi you stage.
4. Set staging network values for `network_address`, `network_prefix`, and `network_gateway`.
5. Add at least one value to the `network_nameservers` list.
6. Set a `kiosk_url`.
7. If you have a CRG server on your staging network, use the `base_hosts` section to set its IP address and hostname.

```yaml
---
# inventory/staging.yml example
raspberry_pis:
  children:
    # Example Pi model group
    pi5:
      hosts:
        # Example temporary hostname
        staging-pi-1:
          # Example staging network values
          network_address: 192.168.1.250
          network_prefix: 24
          network_gateway: 192.168.1.1
          network_nameservers:
            - 192.168.1.1
          kiosk_url: http://crg:8000/views/wb/?theme=null
          base_hosts:
            # Optional staging network CRG server IP address
            - address: 192.168.1.10
              names:
                # Optional staging network CRG server hostname
                - crg
```

> [!NOTE]
> Git ignores `inventory/staging.yml`.

#### Step 3: Provision the Pi with Its Temporary Hostname

Follow [steps 2-7 of New Pi Provisioning](#step-2-create-the-network-configuration-file), with the changes below. Add `-i inventory/staging.yml` to each `ansible-playbook` command to bypass the production inventory file (`inventory/hosts.yml`) during staging.

- **[Step 2](#step-2-create-the-network-configuration-file):** Run `playbooks/cloud-init.yml` with the staging inventory:

  ```bash
  ansible-playbook -i inventory/staging.yml playbooks/cloud-init.yml --limit staging-pi-1
  ```

- **[Step 3](#step-3-write-raspberry-pi-os-to-the-sd-card):** In Raspberry Pi Imager, use the temporary hostname, such as `staging-pi-1`.
- **[Step 4](#step-4-copy-the-network-configuration-file-to-the-sd-card):** Copy the file for the temporary hostname, such as `build/cloud-init/staging-pi-1/network-config`, to the SD card.
- **[Steps 5](#step-5-boot-the-pi) and [6](#step-6-remove-the-old-ssh-host-key):** Use the staging IP address, such as `192.168.1.250`, with `ping` and `ssh-keygen`.
- **[Step 7](#step-7-configure-and-lock-the-pi):** Run `playbooks/maintenance.yml` with the staging inventory and the temporary hostname:

  ```bash
  ansible-playbook -i inventory/staging.yml playbooks/maintenance.yml --ask-pass --ask-become-pass --limit staging-pi-1
  ```

> [!CAUTION]
> In [step 4 of New Pi Provisioning](#step-4-copy-the-network-configuration-file-to-the-sd-card), do not copy the file with the production hostname, such as `build/cloud-init/north-wall-pi-1/network-config`, to the SD card. Doing so makes the Pi unreachable on the staging network.

#### Step 4: Apply the Production Hostname and IP Address

After the Pi completes its provisioning on the staging network, run `playbooks/relocate.yml` with `--limit` and the Pi's production hostname. Also use `-e relocate_from=` and the Pi's staging IP address:

```bash
ansible-playbook playbooks/relocate.yml --ask-pass --ask-become-pass --limit north-wall-pi-1 -e relocate_from=192.168.1.250
```

> [!IMPORTANT]
> `playbooks/relocate.yml` configures one Pi per run. To relocate several Pis, run it once for each Pi, with that Pi's production hostname and staging IP address.

The playbook shows the new settings it will apply to the staged Pi and waits for confirmation. Afterward, the playbook unlocks the Pi, applies its production inventory settings, locks it, and shuts it down.

> [!WARNING]
> The Pi is not reachable at the staging IP address after it shuts down, so verify the production settings before confirming.

#### Step 5: Start the Pi on the Production Pi Network

1. Connect the Pi to the production network and power it on. It boots with its production hostname and IP address, in kiosk mode.
2. If the Pi's production IP address was previously in use, remove the old SSH host key, as in [step 6 of New Pi Provisioning](#step-6-remove-the-old-ssh-host-key):

   ```bash
   ssh-keygen -R 10.0.40.X
   ```

> [!IMPORTANT]
> To stage another Pi with the same staging IP address, first remove the old SSH host key for the staging IP address:
>
> ```bash
> ssh-keygen -R 192.168.1.250
> ```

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
| Replace or re-image an SD card | Not applicable | Follow [steps 2-7 of New Pi Provisioning](#step-2-create-the-network-configuration-file) |

> [!NOTE]
> A Pi without Internet access skips the package upgrade, and the playbook displays the reason. The other maintenance tasks, including locking, work without Internet access.

The package upgrade runs in steps, and the playbook reports the result of each step for each Pi: it lists the packages to upgrade, downloads them, installs them, and reports the number of packages upgraded. Each task shows its start time and how long the previous task took, plus the `TASKS RECAP` at the end lists the slowest tasks. To watch the packages install on a Pi while the playbook runs, open a new terminal window and connect to the Pi with its IP address:

```bash
ssh -t rcr@10.0.40.X sudo tail -f /var/log/apt/term.log
```

> [!NOTE]
> Locking a Pi removes its SSH authorized keys. A locked Pi does not retain new keys after a reboot.

If one or more Pis have configuration failures or cannot be reached, the playbook continues running against the other Pis, and lists any failures in the `PLAY RECAP`. After resolving any problems, run the playbook again with `--limit` and the hostnames of the Pis that reported failures.

Before unlocking a Pi for an update, `playbooks/maintenance.yml` stops if the Pi's hardware model does not match its model group in the inventory. `playbooks/site.yml` stops if a Pi is locked, or if its hardware model does not match its model group.

## Development

The roles, checks, dependencies, and secrets are described in [docs/development.md](docs/development.md).
