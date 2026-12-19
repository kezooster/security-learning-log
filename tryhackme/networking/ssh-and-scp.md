# SSH and SCP



## SSH



What is SSH? 



SSH is a secure protocol that allows us to connect to different pc remotely via SSH connection 



Syntaxsis:

`ssh [option] [username]@[hostname or IP address] -p [port] [command]` 

At the end of an ssh command, we can add a Linux command, and SSH runs it immediately.



Exammple:

```bash 

ssh bandit0@bandit.labs.overthewire.org -p2220

```



Options:

- `-i [file-path]` allow us to insert private key from a file 



# SCP



What is scp? 



scp is a Linux command that allows us to download or upload files through SSH connection 



Syntaxsis:

to download: `scp -P [port] [username]@[hostname/IP address]:[file-path-to-download] [destination]` 

to upload: `scp -P [port] [file-we-want-to-upload] [username]@[hostname/IP address]:[remote-path]`



Exmple:

1) To Download:

```bash 

scp -P 2220 bandit13@bandit.labs.overthewire.org:\~/sshkey.private "C:/Users/Michael/Downloads/bandit14.key"

```

2) To Upload:

```bash

scp -P 2220 "C:/Users/Michael/Downloads/bandit14.key" bandit13@bandit.labs.overthewire.org:\~/sshkey.private

```

