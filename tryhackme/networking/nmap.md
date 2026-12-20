# Nmap

What is Nmap?

Nmap is a network scanner. It finds live hosts, open ports, the services behind them and their versions, and it can guess the OS.

Syntax:
`nmap [options] [host]`

Example:
```bash
nmap scanme.nmap.org
```

By default Nmap scans the 1000 most common TCP ports.

## Port states

- `open`: a program listens on the port
- `closed`: the host answers with RST, nobody listens
- `filtered`: no answer, a firewall probably blocks it
- `open|filtered`: Nmap can't tell which one, common with UDP

## Choosing ports

```bash
nmap -p 22 host          # one port
nmap -p 22,80,443 host   # a list
nmap -p 1-1000 host      # a range
nmap -p- host            # all 65535 ports
```

## Scan types

- `-sT` TCP connect scan: finishes the full handshake. Works without root, but servers log it.
- `-sS` SYN scan: sends SYN, gets SYN-ACK and answers with RST instead of ACK. Faster and quieter, needs sudo.
- `-sU` UDP scan: slow, because closed UDP ports often don't answer.

## Options

- `-sV` finds the service and its version (for example OpenSSH 8.9)
- `-O` guesses the OS, needs sudo
- `-sC` runs the default NSE scripts
- `-A` runs -sV, -O, scripts and traceroute together
- `-Pn` skips the ping check and scans anyway
- `-T0` to `-T5` sets the speed, `-T4` is a good default
- `-v` prints more details
- `-oN file.txt` saves the result to a file
