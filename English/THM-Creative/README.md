# Creative

> **Note:** flags, passwords and hashes have been redacted on purpose.

## Infos 
- **site** : tryhackme.com
- **Difficulty** : easy

**Description** :

Exploit a vulnerable web application and some misconfigurations to gain root privileges.

# Solution:

First, I start with an nmap scan to identify the services running on the server:

![alt text](Images/image.png)

``SSH`` is running, and HTTP is served by an ``nginx`` web server.

I access the website:

![alt text](Images/image-1.png)

It is a website for a development team. I notice that it redirects to ``creative.thm``, so I add it to /etc/hosts.

This challenge resembles another one, CMesS, where the key was a hidden subdomain. So before brute-forcing directories or looking for SQL injection or XSS, I enumerate the ``subdomains`` (virtual hosts):

![alt text](Images/image-2.png)

I indeed find one, ``beta.creative.thm``:

![alt text](Images/image-3.png)

This website checks whether a given URL is alive or not: the server itself sends a request to the URL we submit.

First, I try to make it reach my machine to obtain a shell.

![alt text](Images/image-5.png)

![alt text](Images/image-4.png)

It does not succeed.

Then I try to inject another command after the IP (command injection), without success:

![alt text](Images/image-6.png)

![alt text](Images/image-7.png)

The only option left is ``SSRF`` (Server-Side Request Forgery): making the server send requests to itself (localhost) on different ports to reach internal services.

Requesting it on port 80 does not give us more information than we already have.

![alt text](Images/image-8.png)

![alt text](Images/image-9.png)

Port 22 is unresponsive through the website:

![alt text](Images/image-10.png)

![alt text](Images/image-11.png)

So, I have to look for an internal port that was not visible during the nmap scan. For that, I use ffuf to fuzz every possible port (1-65535) and filter out the responses that return the "Dead" page:

![alt text](Images/image-14.png)

I find another port, ``1337``:

![alt text](Images/image-15.png)

![alt text](Images/image-16.png)

This internal service exposes the server's filesystem, so I can now read files through the SSRF. I start by listing all the users:

![alt text](Images/image-12.png)

There are 2 different users. I check ``saad``, the most promising one:

![alt text](Images/image-13.png)

There is a ``starter_server.py``. Let's check what it does:

![alt text](Images/image-19.png)

It is the script that runs the file server on port 1337.

Typing a different URL into the website each time is not efficient, so I try to obtain a shell on the server.

Since port 22 is open and I can read saad's files, I can retrieve his private SSH key (``id_rsa``) and connect over SSH.

The key is the following:

![alt text](Images/image-20.png)

But the key is protected by a passphrase that I don't have. That's why I convert the key into a crackable hash and use ``john`` with ``rockyou.txt`` to crack it:

![alt text](Images/image-21.png)

John cracked it: the passphrase is ``********``.

Now, I can connect over SSH with the private key and this passphrase:

![alt text](Images/image-22.png)

We get the first flag, user.txt:

> FLAG : ``THM{REDACTED}``

![alt text](Images/image-23.png)

Then I check the user's ``.bash_history`` and find saad's password in cleartext: ``********``

![alt text](Images/image-24.png)

I also see that he tried to connect to a ``mysql`` database that does not exist:

![alt text](Images/image-25.png)

Since I have his password, I check his sudo privileges with ``sudo -l``:

![alt text](Images/image-26.png)

I see that he can run ``ping`` as root with sudo, and that the ``LD_PRELOAD`` environment variable is kept (``env_keep+=LD_PRELOAD``), so I control its value.

Normally, sudo resets environment variables for security reasons. But since ``LD_PRELOAD`` is listed in env_keep, it keeps its value when ``ping`` is run with sudo.

So if I set ``LD_PRELOAD`` to the path of a malicious shared library, the dynamic linker will load it before any other library when ``ping`` runs, and my code will be executed as root.

I write the exploit and compile it as a shared object (.so):

![alt text](Images/image-27.png)

This exploit first unsets ``LD_PRELOAD`` (to avoid loading itself again), then sets the ``UID`` and ``GID`` to 0 (root), and finally spawns a shell.

The exploit works, I become root and I get the root flag:

> FLAG : ``THM{REDACTED}``

![alt text](Images/image-28.png)