## Level 0 -> 1

The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

1. Used the `ls` command to look for files
2. Found the `readme` file
3. Used `cat readme` to read the file and found the password

## Level 1 -> 2

The password for the next level is stored in a file called - located in the home directory

1. Used `ls` and found a file called `-`
2. We can't read the file with `cat -` because `-` has a special meaning for cat, so I used `cat ./-`, where the dot stands for the current folder and `/` is the separator

## Level 2 -> 3

The password for the next level is stored in a file called --spaces in this filename-- located in the home directory

1. Used `ls` and found a file called `--spaces in this filename--`
2. Then used `cat ./'--spaces in this filename--'` to get the password. You can also use `cat -- '--spaces in this filename--'`

Mistake: I tried `cat '--spaces in this filename--'` and it didn't work. When cat reads the filename, it sees `--` and expects an option, but there is no such option, so it gives an error.

Fix 1: `cat ./'--spaces in this filename--'` works because the argument starts with a dot

Fix 2: `cat -- '--spaces in this filename--'` works because `--` marks the end of options, so the command runs properly

## Level 3 -> 4

The password for the next level is stored in a hidden file in the inhere directory.

1. Used `ls -la` and found the `inhere` directory
2. Used `cd inhere` and `ls -la` again to look for the password and found the `...Hiding-From-You` file
3. Finally, I used `cat ...Hiding-From-You` to get the password

## Level 4 -> 5

The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the "reset" command.

1. Used `ls -la` and found the `inhere` directory, which contains 10 different files
2. Used `file ./-*` to find the only human-readable file (ASCII text)
3. Read the file with `cat ./-file07` to get the password

## Level 5 -> 6

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

human-readable
1033 bytes in size
not executable

1. Used the command `find inhere -size 1033c -type f ! -executable`
2. The output: inhere/maybehere07/.file2
3. Read the file with the `cat inhere/maybehere07/.file2` command

## Level 6 -> 7

The password for the next level is stored somewhere on the server and has all of the following properties:

owned by user bandit7
owned by group bandit6
33 bytes in size

1. I used the `ls -la` command, but I found nothing useful, so I decided to check the root folder.
2. Since I already had the properties of the file, the solution was simple: `find / -size 33c -type f -user bandit7 -group bandit6`
3. The output was full of errors, and to make it cleaner I used `find / -size 33c -type f -user bandit7 -group bandit6 2>/dev/null`
4. I received the path `/var/lib/dpkg/info/bandit7.password` and used the `cat` command to read it.

## Level 7 -> 8

The password for the next level is stored in the file data.txt next to the word millionth

1. The solution for this task is very simple: I used the command `grep 'millionth' data.txt`, and the output gave me the key.

## Level 8 -> 9

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

1. This task was also simple: all you need to do is to sort and combine it with uniq: `sort data.txt | uniq -u`

## Level 9 -> 10

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several '=' characters.

1. I used `cat data.txt` to check what the file looked like. The output gave me readable symbols mixed with unreadable ones.
2. Then I used the `strings` command, which helps us to clear unreadable symbols, and mixed it with grep, since I knew that the password starts with the '=' symbol.
3. The final command looks like this: `strings data.txt | grep "="`

Mistake: I tried to use `grep` on a binary file.

## Level 10 -> 11

The password for the next level is stored in the file data.txt, which contains base64 encoded data

1. Since we know that the file data.txt is encoded with base64, I used `base64 -d data.txt` and got the key for the next level.

## Level 11 -> 12

The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions 

1. The solution is very simple: all we have to do is to use `tr` command. To move the letters by 13 the command should look like this: `cat data.txt | tr "A-Za-z" "N

## Level 12 -> 13

The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command “mktemp -d”. Then copy the datafile using cp.	

1. I created a temporary directory with `mktemp -d` and copied data.txt into it: `cp ~/data.txt /tmp/tmp.LaheBzxj5w`
2. I read the file with `cat data.txt`. The hexdump starts with `1f 8b`, the gzip magic bytes.
3. I converted the hexdump back to binary: `xxd -r data.txt > temp_data`
4. I checked the result with `file temp_data`:
`temp_data: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 580`
5. `gzip -d` needs a `.gz` extension, so I renamed the file: `mv temp_data temp_data.gz`
6. I decompressed it: `gzip -d temp_data.gz`
7. `file temp_data` now reported a bzip2 archive.
8. I renamed and decompressed it: `mv temp_data temp_data.bz2`, `bzip2 -d temp_data.bz2`
9. `file` showed gzip again.
10. I repeated the gzip steps: `mv temp_data temp_data.gz`, `gzip -d temp_data.gz`
11. `file` showed `POSIX tar archive (GNU)`. I extracted it with `tar -xf temp_data` and got data5.bin.
12. data5.bin was another tar archive: `tar -xf data5.bin`
13. That gave me data6.bin, also a tar archive: `tar -xf data6.bin`
14. Out came data8.bin, a gzip file: `mv data8.bin data8.gz`, `gzip -d data8.gz`
15. The last file, data8, is ASCII text and contains the password.

## Level 13 -> 14

The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. Look at the commands that logged you into previous bandit levels, and find out how to use the key for this level.
If you need help with this level: a hint file can be found in the home directory.
Make sure to read the error messages as they are informative.

1. I checked home folder for some hidden files by using command `ls -la` and found file called `sshkey.private` that file contains a private key for ssh connection 
2. Then I have copied this file by using command `scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private "C:/Users/Michael/Downloads/bandit14.key"`
3. As the final step I have connect to bandit 14 by command `ssh -i C:/Users/Michael/Downloads/bandit14.key bandit14@bandit.labs.overthewire.org -p 2220` and recieved password by `cat /etc/bandit_pass/bandit14`

## Level 14 -> 15

The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

1. This level is quite simple all we need to do is to run command `nc localhost -p 30000` and enter password from level 13 -> 14 

## Level 15 -> 16

The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.

1. To connect through SSL/TLS we need to use command `openssl s_client -connect localhost:30001` 
2. After we enter this command we just enter password and thats it 

## Level 16 -> 17

The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.

1. I have used `nc -vz localhost 31000-32000`
2. Then I have copied the output into `echo` command and used pipe line with `grep` final command looked like this: `echo "[Output]" | grep "succeeded!"
3. Afterward I have got this output:
Connection to localhost (127.0.0.1) 31046 port [tcp/*] succeeded!
Connection to localhost (127.0.0.1) 31518 port [tcp/*] succeeded!
Connection to localhost (127.0.0.1) 31691 port [tcp/*] succeeded!
Connection to localhost (127.0.0.1) 31790 port [tcp/*] succeeded!
Connection to localhost (127.0.0.1) 31960 port [tcp/*] succeeded!
4. By using command openssl s_client -connect localhost:[port-from-the-output] -quiet (the correct one was 31790) 
5. Then I have recieved private key and by using ssh -i[copied-path-to-the-file-with-private-key] bandit17@bandit.labs.overthewire.org -p 2220 

## Level 17 -> 18

There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new

1. To compare 2 files between each other I have used command `diff password.new password.old` afterward output gave me password 

## Level 18 -> 19 

The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

1. When we connect with SSH, we can add another command at the end of the ssh command, and SSH runs it right away. So I ran `ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme` and got the password.

## Level 19 -> 20

To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

1. I ran `ls -la` and found a program called `bandit20-do` with the rights `-rwsr-x---`. Its owner is bandit20 and its group is bandit19.
2. The `s` stands for setuid: the program runs with its owner's rights, whoever starts it. The group rights `r-x` let me, as bandit19, run it.
3. Every command I put after `./bandit20-do` runs as bandit20. I checked it with `./bandit20-do id`, which showed `euid=11020(bandit20)`.
4. I got the password with `./bandit20-do cat /etc/bandit_pass/bandit20`.












