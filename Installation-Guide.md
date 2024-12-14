# Installation Guide

## Prerequisites

### System Requirements
- **Memory:** Minimum 16GB RAM.
- **Disk Space:** At least 50GB of free space.
- **Operating System:** Linux (Ubuntu recommended).

### Required Tools
Install the following tools:
```bash
sudo apt update
sudo apt install -y docker docker-compose git curl wget build-essential python3-pip

```bash
git clone https://github.com/wahyusutejo1986/socarium.git
cd socarium

```bash
chmod +x setup.sh
./setup.sh

---

### Step 3: **Create a Modules Overview Page**
Title: `Modules Overview`

```markdown
# Modules Overview

Socarium integrates the following SOC platforms:

| **Platform** | **Purpose**                                   | **Location**                          |
|--------------|-----------------------------------------------|---------------------------------------|
| **Wazuh**    | Security monitoring and compliance.           | `modules/wazuh/docker-compose.yml`   |
| **IRIS**     | Incident response and forensic analysis.      | `modules/iris/docker-compose.yml`    |
| **Shuffle**  | Workflow orchestration and automation.        | `modules/shuffle/docker-compose.yml` |
| **MISP**     | Threat intelligence sharing.                  | `modules/misp/docker-compose.yml`    |
| **OpenCTI**  | Cyber threat intelligence analysis.           | `modules/opencti/docker-compose.yml` |

For more details on setting up each module, visit:
- [Wazuh Setup](./Wazuh-Setup)
- [IRIS Setup](./IRIS-Setup)
- [Shuffle Setup](./Shuffle-Setup)
- [MISP Setup](./MISP-Setup)
- [OpenCTI Setup](./OpenCTI-Setup)

