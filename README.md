# Linux Network File Server using Samba

## Project Overview

A hands-on project to transform an Ubuntu laptop into a network file server, allowing other devices on the same Wi-Fi network to access shared folders. This demonstrates practical Linux system administration and networking skills.

## Objective

Enable file sharing across different operating systems (Windows, Linux, macOS) on a local network using the SMB/CIFS protocol via Samba.

## Architecture

```
┌─────────────────┐
│  Ubuntu Laptop  │
│  (Samba Server) │
│  192.168.1.10   │
└────────┬────────┘
         │
    Wi-Fi Network
         │
    ┌────┴─────┐
    │          │
┌───▼────┐ ┌──▼──────┐
│Windows │ │ Linux   │
│Client  │ │ Client  │
└────────┘ └─────────┘
```

## Prerequisites

- Ubuntu Linux system
- Local network (Wi-Fi or Ethernet)
- Root/sudo access
- Basic understanding of Linux commands

## Implementation

### Step 1: Install Samba

```bash
sudo apt update
sudo apt install samba
```

**What this does:**
- Installs the Samba server package
- Installs the `smbd` service (Samba daemon)
- Sets up SMB/CIFS file sharing capability

### Step 2: Create a Shared Folder

```bash
mkdir ~/Shared
```

Or with full path:
```bash
mkdir /home/<username>/Shared
```

**Purpose:** This directory will be accessible to network clients.

### Step 3: Configure Samba

Edit the Samba configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

Add this configuration at the bottom:

```ini
[Shared]
path = /home/<username>/Shared
browseable = yes
writable = yes
guest ok = no
read only = no
create mask = 0775
directory mask = 0775
```

**Configuration breakdown:**
- `[Shared]` - Share name visible on network
- `path` - Absolute path to shared directory
- `browseable = yes` - Share visible in network browser
- `writable = yes` - Users can write files
- `guest ok = no` - Requires authentication
- `read only = no` - Allows modifications
- `create mask = 0775` - Default file permissions
- `directory mask = 0775` - Default directory permissions

### Step 4: Create Samba Password

**Critical concept:** Linux system passwords and Samba passwords are separate!

```bash
sudo smbpasswd -a <username>
```

You'll be prompted to create a Samba-specific password.

**Why this is necessary:**
- Samba maintains its own password database
- Windows clients authenticate using this Samba password
- Without this step, authentication will fail

### Step 5: Restart Samba Service

```bash
sudo systemctl restart smbd
```

Alternative commands:
```bash
sudo systemctl start smbd    # Start service
sudo systemctl stop smbd     # Stop service
sudo systemctl status smbd   # Check status
```

### Step 6: Find Your Server IP Address

```bash
ip addr
```

Or simpler:
```bash
hostname -I
```

Example output: `192.168.1.10`

### Step 7: Connect from Client Devices

**On Windows:**
1. Open File Explorer
2. Type in address bar: `\\192.168.1.10\Shared`
3. Enter your Samba username and password

**On Linux:**
1. Open file manager
2. Navigate to: `smb://192.168.1.10/Shared`
3. Or use command line:
```bash
smbclient //192.168.1.10/Shared -U username
```

**On macOS:**
1. Finder → Go → Connect to Server
2. Enter: `smb://192.168.1.10/Shared`

## Troubleshooting Guide

### Problem 1: Windows Can't Find the Share

**Symptoms:**
- "Network path not found" error
- Share doesn't appear in network browser

**Diagnosis steps:**
```bash
# Check if Samba is running
systemctl status smbd

# Verify IP address
hostname -I

# Test connectivity
ping 192.168.1.10  # (from client)
```

**Possible causes:**
- Wrong IP address
- Devices on different networks/VLANs
- Samba service not running
- Network discovery disabled on client

**Solutions:**
```bash
# Ensure Samba is running
sudo systemctl start smbd
sudo systemctl enable smbd  # Start on boot

# Check which network interface
ip addr show
```

### Problem 2: Access Denied / Authentication Failed

**Symptoms:**
- Prompted for credentials, but rejected
- "Access is denied" error

**Root cause:**
- Linux user exists, but Samba user doesn't

**Solution:**
```bash
# Create Samba user
sudo smbpasswd -a username

# Verify Samba user exists
sudo pdbedit -L -v
```

### Problem 3: Permission Denied (After Authentication)

**Symptoms:**
- Successfully connected
- Can't read or write files

**Diagnosis:**
```bash
# Check directory ownership
ls -ld ~/Shared

# Check directory permissions
ls -la ~/Shared
```

**Solutions:**
```bash
# Fix ownership
sudo chown username:username ~/Shared

# Fix permissions
chmod 755 ~/Shared
chmod 775 ~/Shared  # For group write access

# Recursive fix for all contents
sudo chown -R username:username ~/Shared
chmod -R 755 ~/Shared
```

### Problem 4: Firewall Blocking Samba

**Symptoms:**
- Timeouts when connecting
- Service running but unreachable

**Check firewall:**
```bash
sudo ufw status
```

**Solution:**
```bash
# Allow Samba through firewall
sudo ufw allow samba

# Or manually allow ports
sudo ufw allow 139/tcp
sudo ufw allow 445/tcp

# Reload firewall
sudo ufw reload
```

### Problem 5: Server Not Appearing in Network Browser

**Why this happens:**
- Network discovery relies on NetBIOS/WS-Discovery
- Often doesn't work reliably across all networks

**Workaround:**
- Don't rely on automatic discovery
- Directly type the server address: `\\192.168.1.10`
- Bookmark the location after first connection

### Problem 6: Configuration Syntax Error

**Symptom:**
- Samba fails to restart after editing config

**Solution:**
```bash
# Validate configuration before restarting
testparm

# This will show syntax errors and warnings
# Fix any issues in /etc/samba/smb.conf
```

## Essential Commands Used

### Package Management
```bash
apt update              # Update package lists
apt install samba       # Install Samba
```

### Service Management
```bash
systemctl status smbd   # Check service status
systemctl start smbd    # Start service
systemctl stop smbd     # Stop service
systemctl restart smbd  # Restart service
systemctl enable smbd   # Enable on boot
```

### Networking
```bash
ip addr                 # Show IP addresses
hostname -I             # Show primary IP
ping <ip>               # Test connectivity
```

### File Operations
```bash
mkdir ~/Shared          # Create directory
ls -la ~/Shared         # List with permissions
chmod 755 ~/Shared      # Change permissions
chown user:user ~/Shared # Change ownership
```

### Samba-Specific
```bash
smbpasswd -a <user>     # Add Samba user
pdbedit -L              # List Samba users
testparm                # Validate config
smbstatus               # Show connections
```

### Editors & Tools
```bash
nano /etc/samba/smb.conf # Edit config
cat /etc/samba/smb.conf  # View config
```

## Key Concepts Learned

### 1. Linux System Administration
- Package installation and management
- Service/daemon management with systemd
- Configuration file editing
- User and group management

### 2. Networking Fundamentals
- IP addressing and subnets
- SMB/CIFS protocol (TCP ports 139, 445)
- Network discovery mechanisms
- Client-server architecture

### 3. SMB/CIFS Protocol
- Cross-platform file sharing standard
- Authentication mechanisms
- Share configuration and permissions

### 4. User Authentication
- Separation of Linux and Samba password databases
- Password synchronization concepts
- Authentication troubleshooting

### 5. File System Permissions
- Linux ownership (user:group)
- Permission modes (rwx)
- Octal notation (755, 775)
- How permissions affect Samba access

### 6. Service Management
- Systemd service control
- Service states (active, inactive, failed)
- Enabling services at boot
- Viewing service logs

### 7. Configuration Management
- INI-style configuration files
- Configuration validation
- Best practices for editing system configs
- Backup before modification

### 8. Troubleshooting Methodology
- Systematic problem diagnosis
- Log file analysis
- Network connectivity testing
- Permission verification

## Skills Demonstrated

- **Linux Administration** - Package management, service control, system configuration
- **Networking** - TCP/IP, SMB protocol, network troubleshooting
- **Security** - Authentication, authorization, firewall configuration
- **Problem-Solving** - Systematic debugging, root cause analysis
- **Documentation** - Understanding of configuration files and man pages

## Real-World Applications

This project demonstrates skills applicable to:
- Corporate file server setup
- Home network storage solutions
- Cross-platform environments
- DevOps infrastructure
- IT support and troubleshooting

## Security Considerations

### Implemented
- Authentication required (`guest ok = no`)
- User-specific passwords
- Firewall configuration

### Production Recommendations
- Use strong passwords
- Restrict share access to specific users
- Implement encryption (SMB3)
- Regular security updates
- Network segmentation
- Backup strategies

## Future Enhancements

Possible improvements to explore:
- Multiple shares with different permission levels
- Group-based access control
- LDAP/Active Directory integration
- Encrypted SMB3 connections
- Automated backups of shared content
- Disk quotas per user
- Recycle bin for deleted files

## Resources & References

- [Samba Official Documentation](https://www.samba.org/samba/docs/)
- [Ubuntu Samba Server Guide](https://ubuntu.com/server/docs/samba-file-server)
- [smb.conf man page](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)

---

**Project Status:** ✅ Successfully deployed and operational

**Platform:** Ubuntu Linux

**Protocol:** SMB/CIFS via Samba
