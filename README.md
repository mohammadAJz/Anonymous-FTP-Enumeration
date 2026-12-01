# Anonymous FTP Enumeration

## Overview

This project demonstrates a practical network enumeration scenario focused on identifying active hosts, discovering open ports, detecting running services, and testing Anonymous FTP authentication.

The objective is to investigate an FTP service and determine whether it allows users to access files without providing a dedicated username and password.

All activities are performed in a controlled laboratory environment.

## Lab Environment

| Item | Description |
|---|---|
| Attacker Machine | Kali Linux |
| Target IP Address | 192.168.160.141 |
| Network Range | 192.168.160.0/24 |
| Primary Target Service | FTP |
| Enumeration Tool | Nmap |

---

## Step 1: Network Route Inspection

Before starting the enumeration process, inspect the network routing table.

**Command:**

```bash
ip route
```

**Purpose:**

This command displays the routing table and helps identify the network interface, gateway, and available network routes.

---

## Step 2: Host Discovery

Identify active hosts within the local network.

**Command:**

```bash
sudo nmap -sn 192.168.160.0/24
```

**Parameter Explanation:**

- `-sn`: Performs host discovery without port scanning.
- `192.168.160.0/24`: Specifies the target network range.

**Result:**

The target machine identified for further investigation:

`192.168.160.141`

---

## Step 3: Full TCP Port Scan

Scan all TCP ports on the target machine.

**Command:**

```bash
sudo nmap -sS -p- 192.168.160.141
```

**Parameter Explanation:**

- `-sS`: Performs a TCP SYN scan.
- `-p-`: Scans all TCP ports from 1 to 65535.

**Important Results:**

```text
PORT      STATE    SERVICE
20/tcp    closed   ftp-data
21/tcp    open     ftp
22/tcp    open     ssh
80/tcp    open     http
139/tcp   open     netbios-ssn
445/tcp   open     microsoft-ds
65500/tcp closed   unknown
...
65515/tcp closed   unknown
```

**Initial Analysis:**

The scan identified several services running on the target machine:

- FTP (21/tcp)
- SSH (22/tcp)
- HTTP (80/tcp)
- NetBIOS (139/tcp)
- SMB (445/tcp)

---

## Step 4: Service and Version Detection

Identify service versions and run Nmap default scripts against the discovered ports.

**Command:**

```bash
sudo nmap -sC -sV -p21,22,80,139,445 192.168.160.141
```

**Parameter Explanation:**

- `-sC`: Runs Nmap's default scripts.
- `-sV`: Detects service versions.
- `-p`: Specifies the target ports.

**Important Results:**

```text
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 2.0.8 or later
22/tcp  open  ssh         OpenSSH 9.1 (protocol 2.0)
80/tcp  open  http        Apache httpd 2.4.59 ((Unix))
139/tcp open  netbios-ssn Samba smbd 4
445/tcp open  netbios-ssn Samba smbd 4
```

**Service Analysis:**

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.0.8 or later |
| 22 | SSH | OpenSSH 9.1 |
| 80 | HTTP | Apache 2.4.59 |
| 139 | SMB | Samba 4 |
| 445 | SMB | Samba 4 |

**Additional Security Observations:**

- HTTP TRACE method was enabled.
- SMB Signing was not mandatory.

These observations do not automatically indicate exploitable vulnerabilities, but they may require further security assessment.

---

## Step 5: Anonymous FTP Authentication

Based on the discovered FTP service, Anonymous FTP authentication was selected for further investigation.

**Connect to the FTP server:**

```bash
ftp 192.168.160.141
```

**Username:**

```text
anonymous
```

**Password:**

Press Enter without entering a password.

**Result:**

Anonymous FTP authentication was successful.

The server allowed access without requiring a dedicated user account.

### Check the Current Remote Directory

**Command:**

```ftp
pwd
```

**Output:**

```text
Remote directory: /
```

The FTP client successfully accessed the root directory of the remote FTP service.

---

## Step 6: Directory and File Enumeration

Inspect the available files and directories on the FTP server.

**Command:**

```ftp
ls -la
```

**Output:**

```text
drwxr-xr-x    3 0 0 4096 Jun 08 2024 .
drwxr-xr-x    3 0 0 4096 Jun 08 2024 ..
drwxr-xr-x    2 0 0 4096 Jun 08 2024 files
```

**Analysis:**

The FTP server contains a directory named `files`.

The directory listing indicates that further investigation may reveal accessible files.

---

## Step 7: File Download

Download the identified file from the FTP server.

**Command:**

```ftp
get u.txt
```

**Purpose:**

This command transfers the remote file `u.txt` to the local Kali Linux machine.

The FTP client saves the downloaded file in the current local working directory.

---

## Step 8: Exit FTP Session

Terminate the FTP session.

**Command:**

```ftp
bye
```

The connection to the FTP server is closed.

---

## Step 9: Inspect the Downloaded File

After downloading the file, inspect its contents locally.

**Command:**

```bash
cat u.txt
```

**Example Output (Hypothetical):**

```text
Username: admin
Note: This file contains sensitive configuration information.
FTP Access: Anonymous
```

**Analysis:**

The example file contains configuration-related information.

This demonstrates how Anonymous FTP access may expose sensitive information when files are not properly protected.

**Important:** The displayed file content is hypothetical and is provided for demonstration purposes only.

---

## Security Impact

Anonymous FTP access may introduce several security risks:

- Unauthorized access to exposed files.
- Disclosure of sensitive information.
- Exposure of internal configuration details.
- Potential information gathering for further security assessments.

## Recommendations

- Disable Anonymous FTP access if it is not required.
- Restrict FTP directory permissions.
- Avoid storing sensitive information in publicly accessible directories.
- Use encrypted alternatives such as SFTP or FTPS.
- Regularly review FTP access permissions and server configurations.

## Tools Used

- Kali Linux
- Nmap
- FTP Client
- Linux Command Line

## Disclaimer

This project is intended for educational purposes and authorized penetration testing only.

All activities should be performed in controlled laboratory environments or on systems for which explicit permission has been granted.
