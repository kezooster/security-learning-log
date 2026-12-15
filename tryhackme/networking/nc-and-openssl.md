# NC and OpenSSL 

# NC (Netcat)

What is NC?

NC is a Linux command that helps set up network connections and debug them. We also use it to identify open ports and run our own TCP server.

Syntax: 
`nc [options] [host] [port]` 

Example:
```bash 
nc localhost 3000
```

Options:
- `-v` connect with detailed information
- `-z` check connection with out sending data
- `-l` waiting for incoming connections mode

# OpenSSL

What is OpenSSl? 

OpenSSL is a library that contains lots of cryptographick alghorithms and can provide us TLS and SSL connections. OpenSSL is also a command line tool  

Syntax:
`openssl s_client -connect [host]:[port]`

Example:
```bash
openssl s_client -connect localhost:30001
```

Options:
- `-quiet` turns off connected commands. Without it, a line starting with `k`, `R` or `Q` is treated as a command (key update, renegotiate, quit) and is not sent to the server.



