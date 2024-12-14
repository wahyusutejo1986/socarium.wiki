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

#### Clone Repository
```bash
git clone https://github.com/wahyusutejo1986/socarium.git

### Permission
Give permission for setup.sh:
```bash
cd socarium
chmod +x setup.sh
./setup.sh