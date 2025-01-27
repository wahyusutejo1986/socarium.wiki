# Installation Guide

## Prerequisites

### System Requirements
- **Memory:** Minimum 16GB RAM.
- **Disk Space:** At least 100GB of free space.
- **Operating System:** Linux (The SOC Package Tested with Ubuntu 24.04).

### Recommendation Deployement

![](https://github.com/wahyusutejo1986/socarium/blob/main/images/Infrastructure%20Deployement.png)

### Required Tools
Install the following tools:
```bash
sudo apt update
sudo apt install -y docker docker-compose git curl wget build-essential python3-pip

#### Clone Repository
```bash
git clone https://github.com/wahyusutejo1986/socarium.git

### Permission
Give permission for setup.sh:
```bash
cd socarium
chmod +x setup.sh
./setup.sh