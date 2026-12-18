
# C5 Enumeration Lab Report

> **Course:** IKB21403 Vulnerability Analysis  
> **Lab:** Chapter 5 - Enumeration  
> **Target:** Metasploitable 2  
> **Attacker systems:** Windows 10 with Zenmap; Kali Linux  
> **Test date:** `18 December 2026`  
> **Target IP:** `192.168.56.102`

## Executive Summary

This assessment performed ten enumeration exercises against a Metasploitable 2 virtual machine. The target responded at `192.168.56.102`. The observed results include TTL 64, FTP `vsFTPd 2.3.4`, successful anonymous FTP authentication, SMB on TCP/445 identifying Samba `3.0.20-Debian`, user and share information returned by Enum4linux, and an NFS export of `/` permitted to `*`. Nmap version detection identified several service versions, while OS detection returned no exact match. The RPC query listed portmapper, NFS, mountd, status, and lock-manager services.

These results indicate that the lab target exposes a broad attack surface and permits unauthenticated discovery of service and file-sharing information. The report documents enumeration only; it does not attempt exploitation. The results and screenshots below document the ten selected enumeration challenges.

## 1. Objectives

- Discover commonly exposed TCP services on the target.
- Infer operating-system characteristics from TTL and Nmap OS detection.
- Identify FTP, SMB, NFS, and RPC service information.
- Record evidence and assess the security implications of the observed exposure.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Target | Metasploitable 2 virtual machine |
| Target address | `192.168.56.102` |
| Attacker 1 | Windows 10 virtual machine with Nmap/Zenmap |
| Attacker 2 | Kali Linux virtual machine |
| Virtual network | Host-only, isolated lab subnet |
| Tools | Nmap/Zenmap, `ping`, `netcat`, FTP client, Enum4linux, `showmount`, `rpcinfo` |

### Scope and authorization

The only target in scope was the Metasploitable 2 VM at `192.168.56.102`, controlled by the student. Testing was limited to service enumeration and read-only listing. No exploitation, password guessing, file modification, or denial-of-service testing was performed.

## 3. Methodology

The target address `192.168.56.102` was confirmed from the Metasploitable network interface (`eth0`). Connectivity was verified from Kali and Windows. The selected lab challenges were performed using the commands below. Screenshots show the command, target address, and relevant output.

**Target interface evidence:** ![Metasploitable eth0 address](screenshots/target-ip.png)<img width="343" height="182" alt="target-ip" src="https://github.com/user-attachments/assets/dcff4d72-2042-468b-8a72-64484dd35c2a" />


### Commands executed

```text
![Metasploitable eth0 address] (01-eth0.png)
Challenge 2  - nmap -F 192.168.56.102
Challenge 5  - ping 192.168.56.102
Challenge 9  - nc -nv 192.168.56.102 21
Challenge 10 - ftp 192.168.56.102
Challenge 11 - nmap -Pn -p445 --script smb-os-discovery,smb-enum-users 192.168.56.102
Challenge 12 - enum4linux -a 192.168.56.102
Challenge 13 - showmount -e 192.168.56.102
Challenge 16 - nmap -sV 192.168.56.102
Challenge 17 - nmap -O 192.168.56.102
Challenge 19 - rpcinfo -p 192.168.56.102
```

## 4. Results

### 4.1 Fast Nmap Scan - Challenge 2

Command: `nmap -F 192.168.56.102`

The scan reported the target as up and identified the following open TCP ports in the screenshot provided:

| Port | Service shown by Nmap |
|---:|---|
| 21 | ftp |
| 22 | ssh |
| 23 | telnet |
| 25 | smtp |
| 53 | domain |
| 80 | http |
| 111 | rpcbind |
| 139 | netbios-ssn |
| 445 | microsoft-ds |
| 513 | login |
| 514 | shell |
| 2049 | nfs |
| 2121 | ccproxy-ftp |
| 3306 | mysql |
| 5432 | postgresql |
| 5900 | vnc |
| 6000 | X11 |
| 6667 | irc |
| 8009 | ajp13 |

**Interpretation:** The target exposes multiple network-facing services, including remote access, file sharing, databases, and web-related services. Enumeration alone does not establish that each service is vulnerable, but the breadth of exposed services increases the host's attack surface.

**Evidence:** ![Zenmap fast scan output](screenshots/02-fast-scan.png)<img width="340" height="342" alt="02-fast-scan" src="https://github.com/user-attachments/assets/287c5860-6fc2-4a67-aea7-61c4ec1b9ee3" />


### 4.2 TTL OS Fingerprinting - Challenge 5

Command: `ping 192.168.56.102`

**Observed result:** Four replies were received with `TTL=64`; packet loss was 0%.

**Interpretation:** An initial TTL near 64 is commonly associated with Linux/Unix systems. This is an estimate because routing can decrement TTL. It should be considered alongside Nmap OS detection rather than treated as definitive proof.

**Evidence:** ![Kali ping showing TTL 64](screenshots/05-ttl-kali.png)<img width="277" height="98" alt="05-ttl-kali" src="https://github.com/user-attachments/assets/fedd6a84-e09c-4162-a0c6-5abf281ffdfc" />




### 4.3 FTP Banner - Challenge 9

Command: `nc -nv 192.168.56.102 21`

**Observed result:** TCP/21 accepted a connection and returned `220 (vsFTPd 2.3.4)`.

**Interpretation:** The FTP service discloses its product and version in the unauthenticated banner. Version identification can help administrators inventory software, and it can help assessors determine whether a service requires further authorized review. A banner alone does not prove exploitability.

**Evidence:** ![FTP banner](screenshots/09-ftp-banner.png)<img width="176" height="35" alt="09-ftp-banner" src="https://github.com/user-attachments/assets/55fb0bbd-587e-4816-be18-bcf3d04aa750" />


### 4.4 Anonymous FTP Login - Challenge 10

Command: `ftp 192.168.56.102`

**Observed result:** The server accepted the username `anonymous` and returned `230 Login successful`. The `ls` command completed, but no filenames were displayed in the captured output.

**Interpretation:** Anonymous authentication is enabled. The captured listing did not show files, so the report does not claim that files were accessible. Anonymous access should be disabled unless there is a documented operational need, and any public FTP area should be restricted to intended content.

**Evidence:** ![Successful anonymous FTP login and empty directory listing](screenshots/10-anonymous-ftp.png)<img width="202" height="133" alt="10-anonymous-ftp" src="https://github.com/user-attachments/assets/0ec2d913-5f82-45fb-a0d4-ac0a9f2df382" />


### 4.5 SMB NSE Enumeration - Challenge 11

Command: `nmap -Pn -p445 --script smb-os-discovery,smb-enum-users 192.168.56.102`

**Observed result:** TCP/445 was open. The `smb-os-discovery` script identified `Unix (Samba 3.0.20-Debian)`, computer name `metasploitable`, domain `localdomain`, and FQDN `metasploitable.localdomain`. The screenshot did not show user results from `smb-enum-users`.

**Interpretation:** SMB exposes host and software identification without credentials. No user list was returned by this run; this is not evidence that the host has no user accounts.

**Evidence:** ![SMB NSE output](screenshots/11-smb-nse.png)<img width="330" height="269" alt="11-smb-nse" src="https://github.com/user-attachments/assets/b381bc6f-1389-44f2-ac89-a4751e8ff395" />


### 4.6 Enum4linux - Challenge 12

Command: `enum4linux -a 192.168.56.102`

**Observed result:** Enum4linux returned a list of local account names, including `root`, `msfadmin`, `postgres`, `mysql`, `www-data`, `ftp`, `nobody`, and service accounts. It also listed shares `print$`, `tmp`, `opt`, `IPC$`, and `ADMIN$`. Share mapping showed listing access to `tmp`; listing was denied for `print$` and `opt`, and the server returned `NT_STATUS_NETWORK_ACCESS_DENIED` for IPC listing. The groups output showed RID-cycled entries including `Domain Admins`, `Domain Users`, and `Domain Guests`. These are enumeration results; they do not establish that each account can authenticate.

**Interpretation:** The target disclosed account names, share names, and group information through SMB enumeration. Access to every listed share was not available; in particular, some listing requests were denied. This distinction matters: discovering a share does not mean its contents are readable.

**Evidence:** ![Enum4linux user enumeration](screenshots/12-enum4linux-users.png)<img width="463" height="452" alt="12-enum4linux-users" src="https://github.com/user-attachments/assets/b5582470-103e-4e1a-87bf-7831deb4be43" />


![Enum4linux share enumeration](screenshots/12-enum4linux-shares.png)<img width="428" height="246" alt="12-enum4linux-shares" src="https://github.com/user-attachments/assets/fb90a7de-0888-4208-a7fa-5e136d685dcc" />


![Enum4linux group and RID enumeration](screenshots/12-enum4linux-groups.png)<img width="440" height="441" alt="12-enum4linux-groups" src="https://github.com/user-attachments/assets/d4eab055-47d9-4879-8ba6-cfea52196da2" />


**Evidence:** 

### 4.7 NFS Exports - Challenge 13

Command: `showmount -e 192.168.56.102`

**Observed result:** The export list showed `/` with allowed client pattern `*`.

**Interpretation:** The root filesystem export appears available to any client matching the wildcard in this isolated lab. This is a high-risk configuration if exposed beyond a controlled test network because broad NFS access can disclose files and, depending on export and client settings, may permit additional actions. Restrict exports to specific trusted hosts and the minimum required paths; avoid exporting `/` broadly.

**Evidence:** ![NFS export listing](screenshots/13-nfs-exports.png)<img width="141" height="48" alt="13-nfs-exports" src="https://github.com/user-attachments/assets/f81eaf1a-d549-4b4a-9011-7fc300c5f178" />


### 4.8 Version Detection - Challenge 16

Command: `nmap -sV 192.168.56.102`

**Observed result:** Nmap identified these services and versions in the screenshot: `21/tcp` vsftpd 2.3.4; `22/tcp` OpenSSH 4.7p1 Debian 8ubuntu1; `23/tcp` Linux telnetd; `25/tcp` Postfix smtpd; `53/tcp` ISC BIND 9.4.2; `80/tcp` Apache httpd 2.2.8 (Ubuntu) DAV/2; `139/tcp` and `445/tcp` Samba smbd 3.X-4.X; `3306/tcp` MySQL 5.0.51a-3ubuntu5; `5432/tcp` PostgreSQL DB 8.3.0-8.3.7; `6667/tcp` UnrealIRCd; `8009/tcp` Apache JServ Protocol v1.3; and `8180/tcp` Apache Tomcat/Coyote JSP engine 1.1. Nmap also identified RPC, NFS, VNC, X11, and other services; consult the screenshot for the complete output.

**Interpretation:** Several services disclose old software versions. This makes patch and configuration review a priority, but version banners alone do not prove exploitability. The screenshot contains the detailed Nmap output.

**Evidence:** ![Nmap version detection output](screenshots/16-version-detection.png)<img width="332" height="308" alt="16-version-detection" src="https://github.com/user-attachments/assets/98c5913e-ef75-4636-90da-e50a5d9c3318" />




### 4.9 OS Detection - Challenge 17

Command: `nmap -O 192.168.56.102`

**Observed result:** Nmap reported `No exact OS matches for host`. TCP/IP fingerprinting was performed and the network distance was one hop.

**Interpretation:** TTL 64 suggested Linux/Unix, and service detection identified Unix/Linux services, but this OS-detection scan did not produce an exact OS match. The evidence therefore supports a Linux/Unix-like inference, not a definitive OS/version identification.

**Evidence:** ![Nmap OS detection output with no exact match](screenshots/17-os-detection.png)<img width="331" height="335" alt="17-os-detection" src="https://github.com/user-attachments/assets/3adff87e-d422-4721-8007-cef0b27d78c4" />




### 4.10 RPC Info - Challenge 19

Command: `rpcinfo -p 192.168.56.102`

**Observed result:** `rpcinfo -p` listed portmapper (program 100000) on TCP/UDP port 111; NFS (program 100003) on port 2049 over TCP/UDP; status (100024); nlockmgr (100021); and mountd (100005), among other registered versions.

**Interpretation:** RPC registration exposed NFS-related services and mountd to the lab network. Restrict RPC/NFS access to trusted hosts and disable services that are not needed.

**Evidence:** ![RPC program and port listing](screenshots/19-rpc-info.png)<img width="178" height="208" alt="19-rpc-info" src="https://github.com/user-attachments/assets/61bfd107-1140-4bfa-91d1-3fb3d2c79926" />




## 5. Findings and Risk Discussion

| Finding | Security significance | Recommended defensive action |
|---|---|---|
| Many TCP services are exposed | Larger attack surface and more services to maintain | Disable unnecessary services; restrict required ports to trusted networks |
| FTP banner identifies `vsFTPd 2.3.4` | Reveals product/version to unauthenticated clients | Replace unsupported software; restrict FTP access; prefer secure file-transfer methods |
| Anonymous FTP login succeeds | Allows unauthenticated access to the FTP service | Disable anonymous login unless required; isolate and restrict any public content |
| SMB reveals Samba and host/domain details | Provides unauthenticated system information | Restrict SMB to trusted hosts; disable obsolete protocols; update Samba |
| NFS exports `/` to `*` | Broad filesystem exposure to clients allowed by the wildcard | Remove root export; export only necessary paths to explicit trusted clients |
| TTL equals 64 | Useful OS clue, but not definitive identification | Treat as a fingerprinting hint; verify using multiple sources |

## 6. Limitations

- Results reflect the VM configuration and network state at the time of testing.
- TTL-based OS identification is approximate and may be affected by routing.
- Nmap service/version and OS detection may be incomplete or inaccurate.
- The SMB NSE screenshot identified the Samba host but did not show user-enumeration results; Enum4linux independently returned account and group information.
- OS detection returned no exact match; conclusions are therefore qualified rather than definitive.
- Testing was limited to enumeration; no exploit validation was performed.

## 7. Conclusion

The enumeration identified an active Metasploitable 2 target with numerous exposed services. The strongest observed configuration concerns were the successful anonymous FTP login, SMB service identification, and an NFS export of `/` to `*`. These findings demonstrate why services should be limited to required functions and trusted clients. Final conclusions about enumerated accounts, exact service versions, OS-detection confidence, and RPC services should be added from the corresponding captured outputs before submission.

8. Evidence Index

Place the screenshots in the `screenshots/` directory using these filenames:

```text
screenshots/
├── target-ip.png
├── 02-fast-scan.png
├── 05-ttl-kali.png
├── 09-ftp-banner.png
├── 10-anonymous-ftp.png
├── 11-smb-nse.png
├── 12-enum4linux-users.png
├── 12-enum4linux-shares.png
├── 12-enum4linux-groups.png
├── 13-nfs-exports.png
├── 16-version-detection.png
├── 17-os-detection.png
└── 19-rpc-info.png

## References

1. Course handout, *IKB21403 Vulnerability Analysis, Chapter 5 Enumeration*.
2. Rapid7, [Metasploitable 2 documentation](https://docs.rapid7.com/metasploit/metasploitable-2/).
3. Nmap Project, [Nmap Reference Guide](https://nmap.org/book/man.html).
4. Nmap Project, [Port Specification and Scan Order](https://nmap.org/book/man-port-specification.html).

---

**Before publishing:** review your name and student ID, confirm the report matches your course requirements, and keep the screenshots together with this README in the repository.


