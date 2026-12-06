# mKingdom

> **Note:** flags, passwords and hashes have been redacted on purpose.

## Infos 
- **site** : tryhackme.com
- **Difficulty** : medium

**Description** :

Beginner-friendly box inspired by a certain mustache man (mario).

# Solution:

I run an nmap scan first:

![alt text](Images/image.png)

Port 85 is open and a web server is running on it. I access it:

![alt text](Images/image-1.png)

After running gobuster, I find a hidden directory:

![alt text](Images/image-2.png)

![alt text](Images/image-3.png)

When I click on the button, it redirects me to this page which is Todd's blog:

![alt text](Images/image-4.png)

At the bottom of the page, a login button leads to the admin login panel.

![alt text](Images/image-5.png)

After trying SQL injection, brute-forcing, etc., I try default credentials like ``admin:password`` and it works:

![alt text](Images/image-6.png)

Now I need to obtain a reverse shell. I explore the admin panel and see that I can upload files:

![alt text](Images/image-7.png)

But only png, jpg, gif... I need to upload a .php file to obtain a reverse shell. As an admin I can change the upload settings, so I add ``.php`` to the allowed file extensions:

![alt text](Images/image-8.png)

I browse to the uploaded .php file, which executes it, and I obtain a reverse shell:

![alt text](Images/image-9.png)

Now I need to become root, but first I check which users exist:

![alt text](Images/image-10.png)

There are Mario and Toad, so I'll probably need to pivot through both users before becoming root.

I list SUID/SGID binaries, capabilities and the crontab, but find nothing:

![alt text](Images/image-11.png)

![alt text](Images/image-12.png)

So I decide to go back and check the CMS config files, where I find the database credentials of Toad, which are reused for his system account ``********``:

![alt text](Images/image-13.png)

Now I need to become Mario, then root. To do so, I check the running processes, the listening ports and the environment variables, and I find a base64-encoded variable called PWD_TOKEN. After decoding it I get Mario's password ``********``:

![alt text](Images/image-14.png)

Now I need to become root. After searching almost every directory, I see that ``/etc/hosts`` is writable, which is a critical misconfiguration:

![alt text](Images/image-15.png)

I also find that a job runs every minute, but there is nothing in the crontab I can read, which means it is probably root's crontab:

![alt text](Images/image-16.png)

So I look for .sh scripts:

![alt text](Images/image-17.png)

There is the script ``counter.sh``: every minute, root downloads it with curl from the web server and executes it. Since I have write permissions on /etc/hosts, I can point the hostname to my IP and serve my own malicious ``counter.sh`` from my machine:

![alt text](Images/image-18.png)

The server fetches the script from my machine:

![alt text](Images/image-19.png)

And I get root on my reverse shell:

![alt text](Images/image-20.png)

But as you can see cat is blocked so I use head to read both flags ``thm{REDACTED}``/``thm{REDACTED}``:

![alt text](Images/image-21.png)

![alt text](Images/image-22.png)

This challenge was pretty good, but it was more focused on privilege escalation than web exploitation. I like the idea of default credentials