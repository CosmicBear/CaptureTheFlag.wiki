## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/vulnos-2,147/)

**Pwned** - flag can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/VulnOSv2/flags.txt)

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later.

[nmap image]

```
[nmap content]
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

[nikto image]

```
[nikto content]
```

<br>

### Web Application Content Enumeration - Manual Browsing

When dealing with a web app, it is always a good idea to enumerate it manually by browsing around - starting at the landing page just gives us a link to the actual website.

[landing page image]

Now we just browsing around - nothing fishy.

When getting to the Documentation page, we notice that it is blank. Usually that means - check the source code.

[source code image]

We found credentials for a user named guest and a hint to a folder _/jabcd0cs/_. Let us login.

[OpenDocMan image]

After logging in, we see a list of some files and the logo of OpenDocMan.

<br>

### Vulnerability Identification - OpenDocMan

