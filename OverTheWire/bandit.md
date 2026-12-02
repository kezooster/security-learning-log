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



