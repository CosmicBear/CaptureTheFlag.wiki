## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/jis-ctf-vulnupload,228/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/JIS-CTF-VulnUpload/flags.txt)

### Phases

[Information Gathering - Initial Scans](https://github.com/CosmicBear/CaptureTheFlag/wiki/JIS-CTF-VulnUpload/_edit#information-gathering---initial-scans)  
[Web Application Content Enumeration - Manual Browsing](https://github.com/CosmicBear/CaptureTheFlag/wiki/JIS-CTF-VulnUpload/_edit#web-application-content-enumeration---manual-browsing)  
[Web Application Functionality Enumeration - Uploading Files](https://github.com/CosmicBear/CaptureTheFlag/wiki/JIS-CTF-VulnUpload/_edit#web-application-functionality-enumeration---uploading-files)  
[Attack and Exploit - Local File Inclusion (LFI)](https://github.com/CosmicBear/CaptureTheFlag/wiki/JIS-CTF-VulnUpload/_edit#attack-and-exploit---local-file-inclusion-lfi)  
[File System Enumeration - Find Specific File](https://github.com/CosmicBear/CaptureTheFlag/wiki/JIS-CTF-VulnUpload/_edit#file-system-enumeration---find-specific-file)  
[File System Enumeration - Find the Last Flag](https://github.com/CosmicBear/CaptureTheFlag/wiki/JIS-CTF-VulnUpload/_edit#file-system-enumeration---find-the-last-flag)

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later.

![image](https://user-images.githubusercontent.com/43524744/69656006-04bf7e80-1078-11ea-8692-24fa5a792b08.png)

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.8 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
MAC Address: 98:01:A7:9B:37:67 (Apple)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/69656084-35071d00-1078-11ea-9bdb-5551bc7ef77f.png)

```
+ GET Cookie PHPSESSID created without the httponly flag
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ GET Entry '/admin_area/' in robots.txt returned a non-forbidden or redirect HTTP code (200)
+ GET Entry '/uploaded_files/' in robots.txt returned a non-forbidden or redirect HTTP code (200)
+ GET Entry '/flag/' in robots.txt returned a non-forbidden or redirect HTTP code (200)
+ GET "robots.txt" contains 8 entries which should be manually viewed.
+ HEAD Apache/2.4.18 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ OSVDB-3268: GET /css/: Directory indexing found.
+ OSVDB-3092: GET /css/: This might be interesting...
+ OSVDB-3233: GET /icons/README: Apache default file found.
+ GET /login.php: Admin login page/section found.
```

Interesting - we see that robot.txt file is found and there is some admin area and file upload area.

<br>

### Web Application Content Enumeration - Manual Browsing

When dealing with a web app, it is always a good idea to enumerate it manually by browsing around - starting by looking at the robot.txt file.

![image](https://user-images.githubusercontent.com/43524744/69656162-5405af00-1078-11ea-88b8-78dde6ca6961.png)

We see a flag page. Since this is a CTF, why not start there? Now we found the first flag.

![image](https://user-images.githubusercontent.com/43524744/69656204-6bdd3300-1078-11ea-9343-6c5059dbd141.png)

Now checking the uploaded_files page. Is is just blank - so no files pre-uploaded.

Now checking the admin_area page.

![image](https://user-images.githubusercontent.com/43524744/69656240-7bf51280-1078-11ea-9cac-6f2298697afa.png)

Not very useful but let us check the source code. It reveals the 2nd flag as well as some very interesting credentials.

![image](https://user-images.githubusercontent.com/43524744/69656277-8c0cf200-1078-11ea-811a-78c7a45c4043.png)

<br>

### Web Application Functionality Enumeration - Uploading Files

Now that we have some credentials, let us try use them in the login form. It worked.

Now we can start try uploading files. Starting be uploading an image. It gives us a "Success" message but no visual display or information about the location.

![image](https://user-images.githubusercontent.com/43524744/69657850-633a2c00-107b-11ea-9dfc-f5e7e1bee262.png)

Let us try the /uploaded_files from earlier. It is still blank. But what about providing the file name.

![image](https://user-images.githubusercontent.com/43524744/69657884-71884800-107b-11ea-80b4-acc2c3dcb860.png)

We now see the picture uploaded. Now let us try the same process but with a simple .php script (can be found [here](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/JIS-CTF-VulnUpload/Samples/check_version.php))

![image](https://user-images.githubusercontent.com/43524744/69657931-82d15480-107b-11ea-9d5b-f29b9e745ee3.png)

It works and give us the OS version. This means it is vulnerable.

<br>

### Attack and Exploit - Local File Inclusion (LFI)

Now that we found a vulnerability - let us exploit it to get a reverse meterpreter shell. Starting by generating the payload as a .php file using msfvenom.

![image](https://user-images.githubusercontent.com/43524744/69660969-b911d280-1081-11ea-98f1-6f0ad39e24ea.png)

Now we want to setup our listener in Metasploit.

![image](https://user-images.githubusercontent.com/43524744/69661016-dba3eb80-1081-11ea-80cd-ec96655e169e.png)

Lastly, we upload the payload and trigger it by accessing it through the url.

![image](https://user-images.githubusercontent.com/43524744/69661036-e8c0da80-1081-11ea-89d1-5ceddc52550a.png)

And now we see the exploit works - giving us a reverse meterpreter shell (meterpreter session)

![image](https://user-images.githubusercontent.com/43524744/69661058-f5453300-1081-11ea-831a-d8cd8f031380.png)

<br>

### File System Enumeration - Find Specific File

After looking around in the /var/www/html/ folder, we find a file named hint.txt. Displaying the content gives us - no surprise - a hint and the 3rd flag.

![image](https://user-images.githubusercontent.com/43524744/69670620-9937da00-1094-11ea-80fc-eaa941265267.png)

So we need to find a hidden file to obtain the user technawi's credentials. Therefore, we drop into a shell (from our meterpreter session), change directory to /etc and runs a recursive search for the username _technawi_.

![image](https://user-images.githubusercontent.com/43524744/69670654-a8b72300-1094-11ea-9da4-cfdf01933616.png)

Looking through the files, we find a interesting file named credentials.txt.

![image](https://user-images.githubusercontent.com/43524744/69670678-b5d41200-1094-11ea-816c-e57224d1098b.png)

Reading the file gives us technawi's credentials as well as the 4th flag.

<br>

### File System Enumeration - Find the Last Flag

Based on the hint found in hint.txt, we need to use the user technawi's credentials to read the last flag. Going back to our Nmap scan, we remember that SSH is open on port 22. Let us connect to it using the user technawi.

![image](https://user-images.githubusercontent.com/43524744/69671682-d604d080-1096-11ea-84a9-1ff656254184.png)

Now we just need to read the flag.txt file located in /var/www/html/ folder. Then we got the 5th and last flag.