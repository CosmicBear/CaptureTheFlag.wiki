## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78608534-66cb9400-7861-11ea-95f3-c4b08c0958c3.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Lame/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Vulnerability Identification - FTP (false-positive)]()  
[Vulnerability Identification - Distcc]()  
[Attack and Exploit - Remote Code Execution]()  
[File System Enumeration - Find User Flag]()  
[SMB Enumeration - Determine the SMB Version]()  
[Vulnerability Identification - SMB]()  
[Attack and Exploit - Remote Code Execution]()  
[File System Enumeration - Find Root Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans
As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (lame.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/79236763-63c13c80-7e3b-11ea-9b8e-e5415d4f0362.png)

```
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 2.3.4
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to 10.10.14.32
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      vsFTPd 2.3.4 - secure, fast, stable
|_End of status
22/tcp  open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
| ssh-hostkey: 
|   1024 60:0f:cf:e1:c0:5f:6a:74:d6:90:24:fa:c4:d5:6c:cd (DSA)
|_  2048 56:56:24:0f:21:1d:de:a7:2b:ae:61:b1:24:3d:e8:f3 (RSA)
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: broadband router|remote management|WAP|printer|general purpose|power-device
Running (JUST GUESSING): Arris embedded (92%), Dell embedded (92%), Linksys embedded (92%), Tranzeo embedded (92%), Xerox embedded (92%), Linux 2.4.X|2.6.X (92%), Dell iDRAC 6 (92%), Raritan embedded (92%)
OS CPE: cpe:/h:dell:remote_access_card:6 cpe:/h:linksys:wet54gs5 cpe:/h:tranzeo:tr-cpq-19f cpe:/h:xerox:workcentre_pro_265 cpe:/o:linux:linux_kernel:2.4 cpe:/o:linux:linux_kernel:2.6 cpe:/o:dell:idrac6_firmware
Aggressive OS guesses: Arris TG862G/CT cable modem (92%), Dell Integrated Remote Access Controller (iDRAC6) (92%), Linksys WET54GS5 WAP, Tranzeo TR-CPQ-19f WAP, or Xerox WorkCentre Pro 265 printer (92%), Linux 2.4.21 - 2.4.31 (likely embedded) (92%), Linux 2.4.27 (92%), Linux 2.6.8 - 2.6.30 (92%), Dell iDRAC 6 remote access controller (Linux 2.6) (92%), Raritan Dominion PX DPXR20-20L power control unit (92%), ZyXEL NSA-200 NAS device (92%), LifeSize video conferencing system (Linux 2.4.21) (92%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Host script results:
|_ms-sql-info: ERROR: Script execution failed (use -d to debug)
|_smb-os-discovery: ERROR: Script execution failed (use -d to debug)
|_smb-security-mode: ERROR: Script execution failed (use -d to debug)
|_smb2-time: Protocol negotiation failed (SMB2)
```

This time, we can discover one more port if we run a Nmap scan on all ports.

![image](https://user-images.githubusercontent.com/43524744/79237257-f366eb00-7e3b-11ea-8b06-1302718c0e42.png)

```
PORT     STATE SERVICE     VERSION
3632/tcp open  distccd     distccd v1 ((GNU) 4.2.4 (Ubuntu 4.2.4-1ubuntu4))
```

<br>

### Vulnerability Identification - FTP (false-positive)

Connecting to FTP on port 21 using anonymous and arbitrary password. No files.

![image](https://user-images.githubusercontent.com/43524744/79237560-4e004700-7e3c-11ea-8fdc-8ce00988d3b4.png)

The Nmap scan gives us the FTP service version, _vsftpd 2.3.4_.

![image](https://user-images.githubusercontent.com/43524744/79237720-79833180-7e3c-11ea-8f24-77a3bf64ca0b.png)
 
Researching we found [exploit-db](https://www.exploit-db.com/exploits/17491) and [rapid7](https://www.rapid7.com/db/modules/exploit/unix/ftp/vsftpd_234_backdoor).  
After spending time trying to exploit it, it seems that the exploit has been patched on the target.

<br>

### Vulnerability Identification - Distcc

From the second Nmap scan, we can see a service called distcc running on port 3632.

![image](https://user-images.githubusercontent.com/43524744/79238649-a1bf6000-7e3d-11ea-850b-1ba113df31ce.png)

Researching we found [exploit-db](https://www.exploit-db.com/exploits/9915) and [rapid7](https://www.rapid7.com/db/modules/exploit/unix/misc/distcc_exec).  
We can use this Metasploit module

![image](https://user-images.githubusercontent.com/43524744/79238551-82c0ce00-7e3d-11ea-8734-a1307d24b4c1.png)

<br>

### Attack and Exploit - Remote Code Execution

We need to setup the Metasploit exploit module and run it.

![image](https://user-images.githubusercontent.com/43524744/79238821-d6cbb280-7e3d-11ea-9b52-a6446ef31ea8.png)

And baam - we have a foothold into the target.

<br>

### File System Enumeration - Find User Flag

After getting a foothold into the target, we can try to find the flags. Starting with the user flag.

![image](https://user-images.githubusercontent.com/43524744/79239068-227e5c00-7e3e-11ea-9843-0c985a02a0a1.png)

Instead of pursuing privilege escalation, we are going back to enumerate SMB and see if we can attack this.

<br>

### SMB Enumeration - Determine the SMB Version

From the Nmap scan, we know that SMB is running on port 139 and the version is between 3 and 4 (Samba smbd 3.X - 4.X).

![image](https://user-images.githubusercontent.com/43524744/79239518-a7697580-7e3e-11ea-9fa8-75c6d483f5ad.png)

So we need to enumerate more. We can use a Metasploit auxiliary module.

![image](https://user-images.githubusercontent.com/43524744/79239680-d97ad780-7e3e-11ea-8544-65788bb01a1b.png)

And we obtain the actual version, _Samba 3.0.20-Debian_.

<br>

### Vulnerability Identification - SMB

Researching we found [exploit-db](https://www.exploit-db.com/exploits/16320) and [rapid7](https://www.rapid7.com/db/modules/exploit/multi/samba/usermap_script).  
We can use this Metasploit module

![image](https://user-images.githubusercontent.com/43524744/79240016-3d050500-7e3f-11ea-951d-6b275a41b021.png)

<br>

### Attack and Exploit - Remote Code Execution

We need to setup the Metasploit exploit module and run it.

![image](https://user-images.githubusercontent.com/43524744/79240157-64f46880-7e3f-11ea-9b78-7aa1836d3e0c.png)

And baam - we are in - this time as root.

<br>

### File System Enumeration - Find Root Flag

Now we just need to find the root flag.

![image](https://user-images.githubusercontent.com/43524744/79240288-93724380-7e3f-11ea-8070-044e3cc22da1.png)

And we successfully completed the box.