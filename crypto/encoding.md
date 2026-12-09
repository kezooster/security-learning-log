# Encoding



## The difference between Encoding, Encryption and Hashing



Encoding changes how data looks. For decoding, you don't need any key (base64, hex).



Encryption requires a password, without which anyone who doesn't know the password won't be able to access the information (AES, RSA).



Hashing: you can hash the information, but you can't turn it back, and the same information is going to give the same hash (MD5, SHA-256).



## base64



What it is: its an encoding that write any data (even binary) using only 64 safe text symbols, so it can be sent through systems that only accept text



How to recognize:

- Only A-Z, a-z, 0-9, +, /
- Often ends with `=` or `==`
- Length is divisible by 4



How it works: every 3 bytes of data become 4 base64 symbols. If there are not enough bytes at the end, `=` is added as an end 



Commads:

- encode: `echo -n "text" | base64`
- decode: `echo "dGV4dA==" | base64 -d` or `base64 -d file.txt`



Note: Without -n echo adds new line that gets encoded as well and can ruin encoding proccess



Example:

```bash

echo -n "password" | base64

cGFzc3dvcmQ=



echo "cGFzc3dvcmQ=" | base64 -d

password

```



Where it is used: email attachments, HTTP Basic Authentication, JWT tokens, CTF tasks, malware (to hide commands)



## ROT13



What it is: its a simple cipher and it gives no security because its work like encoding 



How to recongize:

- looks like a text but the letters are messed up
- spaces, numbers and symbols are in the same positions 



How it works: Basicly it moves all letters by 13 in case where we are out of range we continue from the start of the alphabet 



Note: If we will use this cipher twice we will get original text since english alphabet contains 26 numbers



command:



- encode/decode: `cat encode.txt | "abc" "fgh"`



Example:

```

Hello -> Uryyb

Uryyb -> Hello

```

## hex

What it is: a way to write bytes using base 16. It uses the digits 0-9 and the letters a-f. One byte (0-255) always takes two hex digits, from `00` to `ff`.

How to recognize:
- only `0-9` and `a-f` (or `A-F`)
- even length, because each byte is two symbols
- sometimes `0x` before a number (`0x48`) or spaces between pairs (`48 69`)

How it works: one hex digit holds 4 bits, so two digits hold 8 bits, one byte. To get a decimal number, multiply the first digit by 16 and add the second: `48` = 4 x 16 + 8 = 72, and 72 is `H` in ASCII.

Useful values:
- `41` = A, `61` = a, `30` = 0
- `20` = space, `0a` = new line

Commands:
- encode: `echo -n "Hi" | xxd -p`
- decode: `echo "4869" | xxd -r -p`

Example:
```bash
echo -n "password" | xxd -p
70617373776f7264

echo "70617373776f7264" | xxd -r -p
password
```

