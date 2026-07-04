# Environment Setup

This page documents the complete setup process for the development environment, 
including known issues encountered during setup.

## Prerequisites
- Windows 10/11 with WSL2 support
- Administrator rights on your Windows machine
- GitHub account
- Personal Access Token (GitHub Settings → Developer Settings → Personal Access Tokens → Classic → repo scope)

---

## 1. WSL2 + Ubuntu 22.04

Open PowerShell as Administrator and run:

```bash
wsl --install -d Ubuntu-22.04
```

After installation, set your Linux username and password when prompted.

Verify the correct version was installed:

```bash
lsb_release -a
```

Expected output: `Ubuntu 22.04.x LTS`

> **Note:** `wsl --install` without specifying `-d Ubuntu-22.04` may install a newer 
> Ubuntu version by default. Always specify the version explicitly.

---

## 2. ROS2 Humble Installation

Follow the official ROS2 Humble installation guide:  
[https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

Important notes:
- Set locale to UTF-8 before installing (required by ROS2 internals)
- Choose **Desktop Install** - includes RViz2, demos, and all necessary tools
- Run the talker/listener test to verify installation:

In terminal 1:
```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

In terminal 2:
```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp listener
```

If messages are being published and received, ROS2 is correctly installed.

---

## 3. Git Installation & Configuration

Install Git:

```bash
sudo apt update
sudo apt install git -y
```

Verify installation:

```bash
git --version
```

Configure your identity (use the same email as your GitHub account):

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Verify configuration:

```bash
git config --list
```

---

## 4. Clone Repository

```bash
cd ~
git clone https://github.com/TolgahanYavuz/amr-ros2-project.git
cd amr-ros2-project
```

When prompted:
- Username: your GitHub username
- Password: your Personal Access Token (not your GitHub password)

---

## 5. VS Code + Remote WSL

Install VS Code on Windows:  
[https://code.visualstudio.com/](https://code.visualstudio.com/)

Install the **WSL Extension** from the Extensions panel (`Ctrl+Shift+X`), search for "WSL" by Microsoft.

Open the project directly from the Ubuntu terminal:

```bash
cd ~/amr-ros2-project
code .
```

VS Code will open with the project loaded in the WSL environment. Verify by checking 
the bottom-left corner - it should show `WSL: Ubuntu-22.04` in green.

---

## 6. Workspace Structure

The ROS2 workspace is organized as follows:

amr-ros2-project/
├── src/
│   ├── amr_description/      # URDF/Xacro robot models

│   ├── amr_simulation/       # Gazebo worlds and launch files

│   ├── amr_bringup/          # Top-level launch files and parameters

│   ├── amr_perception/       # Camera and object detection nodes

│   └── amr_navigation/       # Nav2 configuration and custom nodes

├── docs/                     # Architecture diagrams and notes

└── scripts/                  # Helper scripts

---

## 7. Troubleshooting & Known Issues

### Wrong Ubuntu version installed
`wsl --install` without `-d Ubuntu-22.04` may install Ubuntu 26.04 or newer by default.

Fix: unregister the wrong distribution and install the correct one:

```bash
wsl --list --verbose         # check installed distributions
wsl --unregister Ubuntu      # remove wrong version
wsl --install -d Ubuntu-22.04
```

### WSL distribution fails to start after ROS2 installation
Error: `Wsl/Service/CreateInstance/E_FAIL`

This can occur if the virtual disk becomes corrupted during installation, 
possibly due to antivirus software interfering with WSL file operations.

Fix: unregister and reinstall the distribution:

```bash
wsl --unregister Ubuntu-22.04
wsl --install -d Ubuntu-22.04
```

Then repeat the ROS2 installation from the beginning. Before starting, 
run `sudo apt update && sudo apt upgrade -y` to ensure the base system 
is stable before installing ROS2.

### `wsl` command not found inside Ubuntu terminal
The `wsl` command is a Windows command and only works in PowerShell or CMD, 
not inside the Linux terminal itself.

Fix: open a separate PowerShell window for WSL management commands, 
keep the Ubuntu terminal open separately.

### Windows Explorer crash during WSL activity
In rare cases, the Windows Explorer process may crash during heavy WSL 
operations, causing desktop icons and taskbar to disappear.

Fix: open Task Manager (`Ctrl+Shift+Esc`), find "Windows Explorer", 
right-click and select "Restart". No reboot required.