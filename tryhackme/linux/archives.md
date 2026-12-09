\# File types and archives



\## file



What it does: shows the real type of a file. It reads the first bytes (magic bytes) and ignores the extension.



Syntax:

`file \[options] \[file]`



Example:

```bash

file temp\_data

temp\_data: gzip compressed data, was "data2.bin"

```



Options:

\- `-z` looks inside a compressed file



\## xxd



What it does: shows a file as a hexdump, byte by byte in hex. With `-r` it turns a hexdump back into the real file.



Syntax:

`xxd \[options] \[file]`



Example:

```bash

echo "Hello World" > hello.txt

xxd hello.txt

00000000: 4865 6c6c 6f20 576f 726c 640a  Hello World.

```



Each line has three parts:

\- offset: the number of the first byte in the line (`00000000:`)

\- bytes in hex: two hex digits for each byte (`48` = H, `65` = e)

\- the same bytes as text: unreadable bytes show up as a dot (`0a` is a new line)



Options:

\- `-r` turns a hexdump back into a file: `xxd -r dump.txt > file`

\- `-p` prints only hex, without the offset and the text column

\- `-r -p` turns plain hex back into bytes: `echo "4869" | xxd -r -p` gives `Hi`

\- `-l N` shows only the first N bytes, useful to check magic bytes: `xxd -l 8 file`

\- `-s N` skips the first N bytes

\- `-c N` puts N bytes in one line instead of 16



Note: `-r` needs a full dump in xxd format (with offsets). `-r -p` needs plain hex with nothing else. If you mix them up, you get an empty or broken file.



Note: save binary output to a file with `>`. Binary bytes on the screen look like garbage and can break the terminal. If it breaks, type `reset`.



Magic bytes I can check with `xxd -l`:

\- gzip: `1f 8b`

\- bzip2: `42 5a 68` (BZh)

\- PNG: `89 50 4e 47`



\## gzip



What it does: compresses or decompresses one file. Compressed files end with `.gz`.



Syntax:

`gzip \[options] \[file]`



Example:

```bash

mv temp\_data temp\_data.gz

gzip -d temp\_data.gz

ls

temp\_data

```



Options:

\- `-d` decompresses the file (same as `gunzip`)

\- `-k` keeps the original file

\- `zcat file.gz` shows the content without decompressing



Note: `gzip -d` needs the `.gz` extension, so rename the file with `mv` first. After you decompress it, the `.gz` file is gone.



Magic bytes: `1f 8b`





\## bzip2



What it does: compresses or decompresses one file. Compressed files end with `.bz2`.



Syntax:

`bzip2 \[options] \[file]`



Example:

```bash

mv temp\_data temp\_data.bz2

bzip2 -d temp\_data.bz2

ls

temp\_data

```



Options:

\- `-d` decompresses the file (same as `bunzip2`)

\- `-k` keeps the original file

\- `bzcat file.bz2` shows the content without decompressing



Note: bzip2 works without the `.bz2` extension too, but then it names the result `file.out`.



Magic bytes: `42 5a 68` (BZh)





\## tar



What it does: packs several files into one archive. tar does not compress files by itself.



Syntax:

`tar \[options] \[archive]`



Example:

```bash

tar -xf temp\_data

ls

data5.bin  temp\_data

```



Options:

\- `-x` extracts files

\- `-f` points to the archive file

\- `-t` lists the files inside without extracting them

\- `-v` prints the names of extracted files

\- `-c` creates a new archive: `tar -cf archive.tar file1 file2`



Note: tar keeps the archive after extracting. You get a new file with the name stored inside the archive, so run `ls` to find it.



