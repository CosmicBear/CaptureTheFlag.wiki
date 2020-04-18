## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78947086-b8c02400-7ac4-11ea-9aee-7b8d4e937374.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Traverxec/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Vulnerability Identification - Nostromo]()  
[Attack and Exploit - Remote Code Execution]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (traver.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/79631240-dd03ac80-8125-11ea-89fb-4110a5b557d3.png)

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.9p1 Debian 10+deb10u1 (protocol 2.0)
| ssh-hostkey: 
|   2048 aa:99:a8:16:68:cd:41:cc:f9:6c:84:01:c7:59:09:5c (RSA)
|   256 93:dd:1a:23:ee:d7:1f:08:6b:58:47:09:73:a3:88:cc (ECDSA)
|_  256 9d:d6:62:1e:7a:fb:8f:56:92:e6:37:f1:10:db:9b:ce (ED25519)
80/tcp open  http    nostromo 1.9.6
|_http-server-header: nostromo 1.9.6
|_http-title: TRAVERXEC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Aggressive OS guesses: Linux 3.10 - 4.11 (92%), Linux 3.18 (92%), Linux 3.2 - 4.9 (92%), Crestron XPanel control system (90%), Linux 3.16 (89%), ASUS RT-N56U WAP (Linux 3.4) (87%), Linux 3.1 (87%), Linux 3.2 (87%), HP P2000 G3 NAS device (87%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (87%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

<br>

### Web Application Content Enumeration - Manual Browsing

We start by taking a look at the landing page. Nothing interesting.

![image](https://user-images.githubusercontent.com/43524744/79631286-3e2b8000-8126-11ea-8a45-338f373a9d2e.png)

<br>

### Vulnerability Identification - Nostromo

From the Nmap scan, we know that port 80 is running _nostromo 1.9.6_. After researching we found a vulnerability, [CVE-2019-16278](https://www.exploit-db.com/exploits/47837) we hopefully can use. Metasploit has a [module](https://www.rapid7.com/db/modules/exploit/multi/http/nostromo_code_exec) we can use.

![image](https://user-images.githubusercontent.com/43524744/79631384-15f05100-8127-11ea-84b1-be428a21db6b.png)

<br>

### Attack and Exploit - Remote Code Execution

We fire up Metasploit, select the module, configure and run it.
