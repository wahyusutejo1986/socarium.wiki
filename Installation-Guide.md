# Installation Guide

## Prerequisites

### System Requirements
- **Memory:** Minimum 16GB RAM.
- **Disk Space:** At least 100GB of free space.
- **Operating System:** Linux (The SOC Package Tested with Ubuntu 24.04).

### System Overview

![](https://github.com/wahyusutejo1986/soc/blob/master/images/socarium.png)

#### Clone Repository
Clone all the repository for the deployment SOC package
```bash
git clone https://github.com/wahyusutejo1986/socarium.git
```

#### Give The Execute Permission 
Give the permission to the all scripts in the socarium folder
```bash
cd ~/socarium
```
```bash
chmod +x *.sh
```

#### Run The Script
Run the main installation script:
```bash
./main.sh
```

Run the prerequisites installation script to ensure all necessary dependencies are installed:

![](https://github.com/wahyusutejo1986/soc/blob/master/images/manu1.png)

This will download and install all required tools and libraries.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/process1.png)

Wait for the installation to complete. This process may take some time depending on your system and network speed.

If the process finish the starting menu will pop up again.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/manu1.png)