# NC and OpenSSL 

# NC (Netcat)

What is NC?

NC is a Linux command that helps to set up network operation and debug it, we also use to indetify open ports and open our own TCP server. 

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

