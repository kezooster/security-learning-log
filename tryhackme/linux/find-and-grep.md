## find

What it does: helps you find a file by several options.

Syntax:
`find [where] [option]`

Example:
```bash
find . -name "example.txt"
./documents/example.txt
```

Options:
- `-name` finds a file by the name (case sensitive).
- `-iname` finds a file by the name (not case sensitive).
- `-size` finds a file by its size. Suffixes: c (bytes), k (KB), M (MB), G (GB). We can also put a minus or a plus before the size to get all files that are smaller or bigger than the size we specified. For example, `find -size -1024c` will show all files smaller than 1024 bytes (not including 1024 bytes). The same goes for plus: `find -size +1024c` will show all files bigger than 1024 bytes (not including 1024 bytes). If we are looking for empty files/directories, we can simply type command `find -empty`.
- `-type` finds a file by the type: f (file), d (directory).
- `-perm` finds a file by permission: 4 (reading), 2 (writing), 1 (execute).
- `-user` finds a file by ownership.
- `-group` finds a file by group.
- `-[option]time` finds a file by the time: `-mtime -7` - modified in the last 7 days, `-atime +30` - accessed more than 30 days ago, `-ctime 1` - status changed 24-48 hours ago.

P.S. We can also use logical operations in find commands:
- `find . ! -executable` finds files that are not executable (`!` stands for NOT logical operator).
- `find . -name "example.txt" -o -name "example.md"` finds files that are example.txt or example.md (`-o` stands for OR logical operator).
- `find / -size 33c 2>/dev/null` in this case we use 2>/dev/null to hide all errors to make sure that we see only clean output.

## grep

What it does: finds a particular line in the file.

Syntax:
`grep [option] [text] [file]`

Example:
```bash
cat example.txt
admin
user
admin123
guest
grep admin example.txt
admin
admin123
```

Options:
- `-n` shows the number of the line.
- `-i` does not distinguish between uppercase and lowercase letters.
- `-r` tries to capture particular text from the whole folder.
- `-v` shows the rows that don't contain the specified text.
- `-c` displays the amount of lines that have the specified text.
- `-w` finds the precise word: `grep -w admin example.txt` won't give admin123.
- `-l` shows names of the files where there is a match.
- `-o` displays the specified word. The difference between -o and -w: let's take, for example, a file example.txt that contains these lines:
	1. superadmin
	2. admin
	3. admin is here
```bash
grep -w "admin" example.txt
admin
admin is here

grep -o "admin" example.txt
admin
admin
admin
```

P.S. We can use multiple options in one command, for example: grep -lr "admin" ., `grep -io "admin" example.txt`.

## strings

What it does: this command extracts readable text from the file and removes unreadable text from the output.

Syntax:
`strings [options] [file]`

Example:
```bash
cat example.txt
    ELF  >   Hello user!
strings example.txt
ELF
Hello user!
```

Options:
- `-n N` tells what the minimum length of the text has to be for strings to show it.

## sort

What it does: sorts a file by lines.

Syntax:
`sort [option] [file]`

Example:
```bash
cat file.txt
orange
banana
apple

sort file.txt
apple
banana
orange
```

Options:
- `-n` compares as numbers. When we are using the sort command, it sorts by the first letter/number in a row, for example:
```bash
cat example.txt
9
10
2
3
100

sort example.txt
10
100
2
3
9
```
To fix this problem, we need to use the -n option.
- `-r` makes the output opposite.
- `-u` deletes repetitions in the output.
- `-f` does not distinguish between uppercase and lowercase letters.
- `-k N` sorts a file by column. Example:
```bash
cat scores.txt
Michael 20
Rauf 90
Said 60

sort -k 2 -n -r scores.txt
Rauf 90
Said 60
Michael 20
```
## uniq

What it does: this command compares adjacent lines, and if they are the same, uniq removes one of them from the output.

Syntax:
`uniq [options] [file]`

Example:
```bash
cat example.txt
red
red
blue
red

uniq example.txt
red
blue
red
```

Options:
- `-u` keeps only unique lines in the output.
- `-d` shows only lines that were repeated.
- `-c` counts how many times each string appeared.
- `-i` does not distinguish between uppercase and lowercase letters.

P.S. When we use uniq, we always use it with sort, because sort resolves the problem of uniq, which is distinguishing adjacent lines.

## tr

What it does: replaces letters from the first set with letters at the same places in the second set.

Syntax:
`tr 'set1' 'set2'`

Note: tr can't read a file by name, so we give it text with a pipe: `cat file.txt | tr ...`

Example:
```bash
echo "cab" | tr 'abc' 'xyz'
zxy
```

Ranges:
- `a-z` means all lowercase letters, `A-Z` means all uppercase letters
- ranges can be joined: `a-cx-z` = abcxyz. Example:
```bash
echo "Hello" | tr 'A-Za-z' 'D-ZA-Cd-za-c'
Khoor
```

## diff

What it does: compares 2 files line by line and prints the lines that differ.

Syntax:
`diff [options] [file1] [file2]`

Example:
```bash
cat file1
apple
banana
cherry

cat file2
apple
orange
cherry

diff file1 file2
2c2
< banana
---
> orange
```

How to read it:
- `<` marks a line from file1, `>` marks a line from file2
- `2c2` tells you to change line 2 of file1 into line 2 of file2 (`a` means add, `d` means delete)

Options:
- `-y` puts both files side by side
- `-u` prints the changes in "unified" format, like git
- `-q` tells you if the files differ and skips the lines
- `-i` ignores upper and lower case




