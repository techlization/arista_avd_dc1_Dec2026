# arista_avd_dc1_Dec2026 — DC1 Arista AVD Fabric & CI/CD

Automated Arista EOS fabric generation, documentation, pre/post running-config backups, deployment, and GitHub webhook/PR CI/CD for **DC1** using **Arista Validated Design (AVD 6.3.0)**, **Ansible**, and **Jenkins**.

## Fabric & Architecture Overview

* **Spines:** `DC1-Spine1`, `DC1-Spine2`
* **Leafs:** `DC1-Leaf1`, `DC1-Leaf2`, `DC1-Leaf3`, `DC1-Leaf4`
* **Multi-Tenant Services & Endpoints:** `group_vars/NETWORK_SERVICES/Tenant1.yml`, `Tenant2.yml`, and `group_vars/CONNECTED_ENDPOINTS/endpoints.yml`
* **Fabric & Role Inputs:** `group_vars/FABRIC/` (`00_connectivity.yml`, `10_fabric.yml`, `20_network_services_keys.yml`, `vault.yml`), `group_vars/SPINES/spines.yml`, `group_vars/LEAFS/leafs.yml`
* **Generated & Backup Artifacts:** `intended/configs/`, `intended/structured_configs/`, `documentation/`, and `config_backup/*_{pre,post}_running-config.conf`
* **Diagram Source:** `docs/dc1-avd-cicd.drawio` (open in draw.io / diagrams.net)

## Topology & Flow Diagrams

```text
                  +---------------+       +---------------+
                  |  DC1-Spine1   |       |  DC1-Spine2   |
                  +-------+-------+       +-------+-------+
                          |       Underlay      |
        +-----------------+-------+-------+-----+-----------------+
        |                 |               |                       |
+-------+-------+ +-------+-------+ +-------+-------+       +-------+-------+
|   DC1-Leaf1   | |   DC1-Leaf2   | |   DC1-Leaf3   |       |   DC1-Leaf4   |
+---------------+ +---------------+ +---------------+       +---------------+
                          \               /
                           +-------------+-------------+
                           | Connected Endpoints / VRFs|
                           +---------------------------+
[Branch / PR Diff Review] -> [GitHub Webhook /github-webhook/] -> [Jenkins Workspace]
                                                                          |
        +---------------------------------+-------------------------------+
        v                                 v                               v
[git diff vs origin/main]        [build.yml (AVD 6.3.0)]       [deploy.yml (main only)]
                                                                 -> config_backup diff
Usage
Local CLI (on ansibleserver)
Create a feature branch and inspect git diff before committing.
Run ansible-playbook -i inventory.yml build.yml --ask-vault-pass (or --vault-password-file).
Open a Pull Request against main and review Files changed on GitHub.
Jenkins Webhook Automation
Configure GitHub webhook https://<jenkins-url>/github-webhook/ (application/json, push events).
Store the Ansible Vault password as Jenkins Secret text credential arista-avd-vault-pass.
Ensure arista.avd:6.3.0 is installed under /var/lib/jenkins/.ansible/collections.
Merge approved PRs into main to trigger build.yml, deploy.yml, and Backup Diff Summary.
Latest Verified Run Notes (Dec 22, 2026)
All 6 switches (DC1-Spine1..2, DC1-Leaf1..4) produced matching pre/post backups in /var/lib/jenkins/workspace/arista-avd-dec2026/config_backup/.
Diff review confirmed only interface Ethernet9 was removed on DC1-Spine1; all other switches had zero config changes.
<ElicitationsGroup message="Final polish options if you want another follow-up:">
  <Elicitation label="Add .gitignore for AVD runs" query="Write a .gitignore for arista_avd_dc1_Dec2026 so Jenkins backups and temp files stay out of PR diffs."/>
  <Elicitation label="Add manual deploy approval" query="Add a Jenkins input approval gate before deploy.yml runs on main."/>
  <Elicitation label="Migrate to /opt/avd-venv" query="Show exact commands to migrate AVD 6.3.0 from system Python to /opt/avd-venv safely."/>
</ElicitationsGroup>
