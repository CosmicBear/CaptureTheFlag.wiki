## Machine
Explanation will come soon. Alternative check out the notes.
The machine can be found at [VulnHub](https://www.vulnhub.com/entry/jis-ctf-vulnupload,228/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/JIS-CTF-VulnUpload/flags.txt)

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file quick reuse.

[Nmap scan image]

```
[nmap result]
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

[Nikto scan image]

```
[nikto result]
```

Interesting - we see that robot.txt file is found and there is some admin area and file upload area.

### Manual web browsing

When dealing with a web app, it is always a good idea to enumerate it manually by browsing around - starting by looking at the robot.txt file.

[Robot.txt image]

We see a flag page. Since this is a CTF, why not start there? Now we found the first flag.

[Flag image]

Now checking the uploaded_files page. Is is just blank - so no files pre-uploaded.

Now checking the admin_area page.

[Admin page image]

Not very useful but let us check the source code. It reveals the 2nd flag as well as some very interesting credentials.

[Admin page source code image]

