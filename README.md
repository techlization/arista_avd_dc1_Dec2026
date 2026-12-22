# arista_avd_dc1_Dec2026 — DC1 Arista AVD Fabric & CI/CD

Automated Arista EOS fabric generation, documentation, pre/post running-config backups, deployment, and GitHub webhook/PR CI/CD for **DC1** using **Arista Validated Design (AVD 6.3.0)**, **Ansible**, and **Jenkins**.

## Fabric & Architecture Overview

* **Spines:** `DC1-Spine1` (`Loopback0`: `51.0.0.1/32`), `DC1-Spine2`
* **Leafs:** `DC1-Leaf1`, `DC1-Leaf2`, `DC1-Leaf3`, `DC1-Leaf4`
* **Multi-Tenant Services & Endpoints:** Defined in `group_vars/NETWORK_SERVICES/Tenant1.yml`, `Tenant2.yml`, and `group_vars/CONNECTED_ENDPOINTS/endpoints.yml`
* **Fabric & Role Inputs:** `group_vars/FABRIC/` (`00_connectivity.yml`, `10_fabric.yml`, `20_network_services_keys.yml`, `vault.yml`), `group_vars/SPINES/spines.yml`, and `group_vars/LEAFS/leafs.yml`
* **Generated & Backup Artifacts:** `intended/configs/`, `intended/structured_configs/`, `documentation/`, and `config_backup/*_{pre,post}_running-config.conf`
* **Diagram Source:** `docs/dc1-avd-cicd.drawio` (open in draw.io / diagrams.net)

## Network Topology & CI/CD Flow

### 1. DC1 Fabric Topology

```text
                       +---------------+       +---------------+
                       |  DC1-Spine1   |       |  DC1-Spine2   |
                       | (51.0.0.1/32) |       |               |
                       +-------+-------+       +-------+-------+
                               |    Underlay / EVPN    |
             +-----------------+-------+-------+-------+-----------------+
             |                 |               |                         |
     +-------+-------+ +-------+-------+ +-------+-------+       +-------+-------+
     |   DC1-Leaf1   | |   DC1-Leaf2   | |   DC1-Leaf3   |       |   DC1-Leaf4   |
     +---------------+ +---------------+ +---------------+       +---------------+
                               \               /
                                +-------------+-------------+
                                | Connected Endpoints / VRFs|
                                |  (Tenant1, Tenant2, hosts)|
                                +---------------------------+
```

### 2. GitHub PR Review, Webhook & Deployment Flow

```text
+-----------------------+     Push / Merge     +---------------------------+
| Feature Branch & PR   | -------------------> | GitHub Webhook            |
| (Files Changed Diff)  |      to main         | POST /github-webhook/     |
+-----------------------+                      +-------------+-------------+
                                                             |
                                                             v
                                               +-------------+-------------+
                                               | Jenkins Pipeline          |
                                               | /var/lib/jenkins/workspace|
                                               | Vault Secret text->mktemp |
                                               +-------------+-------------+
                                                             |
               +---------------------------------------------+----------------------------------+
               v                                             v                                  v
+--------------+---------------+              +--------------+---------------+   +--------------+---------------+
| Verify Checkout & Diff       |              | build.yml (AVD 6.3.0)        |   | deploy.yml (main only)       |
| git diff vs origin/main      |              | intended/ & documentation/   |   | eAPI + config_backup diff    |
+------------------------------+              +------------------------------+   +------------------------------+
```

## Repository Structure

```text
arista_avd_dc1_Dec2026/
├── Jenkinsfile
├── README.md
├── ansible.cfg
├── build.yml
├── deploy.yml
├── inventory.yml
├── config_backup/
│   ├── DC1-Leaf{1..4}_{pre,post}_running-config.conf
│   └── DC1-Spine{1,2}_{pre,post}_running-config.conf
├── documentation/
│   ├── devices/DC1-{Leaf1..4,Spine1,Spine2}.md
│   └── fabric/
│       ├── FABRIC-documentation.md
│       ├── FABRIC-p2p-links.csv
│       └── FABRIC-topology.csv
├── group_vars/
│   ├── CONNECTED_ENDPOINTS/endpoints.yml
│   ├── FABRIC/
│   │   ├── 00_connectivity.yml
│   │   ├── 10_fabric.yml
│   │   ├── 20_network_services_keys.yml
│   │   └── vault.yml
│   ├── LEAFS/leafs.yml
│   ├── NETWORK_SERVICES/
│   │   ├── Tenant1.yml
│   │   └── Tenant2.yml
│   └── SPINES/spines.yml
├── intended/
│   ├── configs/DC1-{Leaf1..4,Spine1,Spine2}.cfg
│   └── structured_configs/DC1-{Leaf1..4,Spine1,Spine2}.yml
└── scripts/
    └── create_vault.sh
```

## Usage

### Local CLI Workflow (on `ansibleserver`)

1. Create a feature branch instead of committing directly to `main`:

   ```bash
   cd ~/arista_avd_dc1_Dec2026
   git checkout -b feat/dc1-update
   ```
2. Edit inputs under `group_vars/`, review diffs locally with `git diff`, and stage changes:

   ```bash
   git diff
   git add -p
   git commit -m "Update DC1 fabric vars"
   git push -u origin feat/dc1-update
   ```
3. Run the build playbook locally:

   ```bash
   ansible-playbook -i inventory.yml build.yml --ask-vault-pass
   ```
4. Open a Pull Request against `main` on GitHub and inspect line-by-line changes under **Files changed**.

### GitHub PR Protection & Diff Review

1. Open **Settings → Rules → Rulesets** (`arista-avd-dec2026`) on GitHub.
2. Under **Target branches**, add **Default branch** (or `refs/heads/main`).
3. Enable **Require a pull request before merging**, **Block force pushes**, and optionally **Restrict deletions**.
4. Switch **Enforcement status** from **Disabled** to **Active** and save changes.
5. View diffs anytime in the browser via:
   * **Pull Requests → Files changed** (Unified or Split view)
   * **Compare URL:** `https://github.com/techlization/arista_avd_dc1_Dec2026/compare/main...<branch>`
   * **Commits** or file-level **History**

### Jenkins Webhook Automation

1. Install the **GitHub plugin** in Jenkins and enable **Enable proxy compatibility** under **CSRF Protection** if using `ngrok` or a reverse proxy.
2. Store the Ansible Vault password in Jenkins **Credentials** as a **Secret text** credential with ID `arista-avd-vault-pass` (used to decrypt `group_vars/FABRIC/vault.yml` via a temporary `mktemp` file removed on `EXIT`).
3. Ensure `arista.avd:6.3.0` is installed for the `jenkins` user:

   ```bash
   sudo -u jenkins ansible-galaxy collection install arista.avd:==6.3.0 -p /var/lib/jenkins/.ansible/collections
   ```
4. Configure the GitHub webhook at `https://<jenkins-url>/github-webhook/` with `application/json` content type for **push** events.
5. The `Jenkinsfile` runs inside `/var/lib/jenkins/workspace/arista-avd-dec2026` using `#!/bin/bash` (`set -euo pipefail`) and runs:
   * **Verify Checkout & Diff** (`git diff --stat` vs `origin/main`)
   * **Build Intended Configs & Docs** (`build.yml`)
   * **Deploy to DC1 Fabric** (`deploy.yml`, restricted to `main`)
   * **Backup Diff Summary** (`diff -u` on `config_backup/*_{pre,post}_running-config.conf`)

## Verification Notes (Dec 22, 2026)

* End-to-end Jenkins webhook build succeeded on `ansibleserver` with `arista.avd:6.3.0`, `arista.eos:12.3.0`, `ansible.netcommon:8.8.1`, and `ansible.utils:6.1.1`.
* All six switches (`DC1-Spine1`, `DC1-Spine2`, `DC1-Leaf1`–`DC1-Leaf4`) generated `pre` and `post` running-config backups in `/var/lib/jenkins/workspace/arista-avd-dec2026/config_backup/`.
* Pre/post diff confirmed only `interface Ethernet9` was removed on `DC1-Spine1`; all other switches had zero running-config changes.

## Hardening & Maintenance Recommendations

* **Workspace Isolation:** Keep Jenkins builds inside `/var/lib/jenkins/workspace/arista-avd-dec2026` and local CLI work inside `~/arista_avd_dc1_Dec2026`.
* **Vault Hygiene:** Keep `group_vars/FABRIC/vault.yml` encrypted in Git and never commit plaintext vault passwords.
* **Python Stability:** Consider migrating both CLI and Jenkins to a dedicated virtualenv (`/opt/avd-venv`) to avoid `pip` vs Debian `apt` collisions (such as `python3-cryptography`).
* **Diff Cleanliness:** Consider ignoring runtime backups in `.gitignore` or reviewing `group_vars/` changes first before inspecting large rendered `intended/` files.
