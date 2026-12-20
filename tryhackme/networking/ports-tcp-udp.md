# Ports, TCP and UDP

## Ports

What is a port?

An IP address finds the computer, a port finds the program on it. A port is a number from 0 to 65535.

- 0-1023: well-known ports for standard services. On Linux only root can open them.
- 1024-49151: registered ports for specific programs, like MySQL.
- 49152-65535: ephemeral ports. Your system gives one to your side of a connection, for example when your browser connects to port 443.

Ports to remember:

TCP: 21 (FTP), 22 (SSH), 23 (Telnet), 25 (SMTP), 53 (DNS), 80 (HTTP), 110 (POP3), 143 (IMAP), 443 (HTTPS), 445 (SMB), 3306 (MySQL), 3389 (RDP)

UDP: 53 (DNS), 67/68 (DHCP), 123 (NTP), 161 (SNMP)

## TCP

What is TCP?

TCP is a Transport layer protocol that sets up a connection before it sends data. The two sides start with a 3-way handshake:

```
Client -> SYN     -> Server
Client <- SYN-ACK <- Server
Client -> ACK     -> Server
```

TCP resends lost segments, puts them in the right order and checks them for errors. FIN closes a connection politely, RST closes it right away.

We use TCP for HTTP, SSH and email, where one lost byte breaks everything.

## UDP

What is UDP?

UDP sends datagrams without a connection or a handshake. It doesn't resend lost data or keep the order, but it's faster.

We use UDP for DNS, online games, video calls and streaming, where speed matters more than a lost packet.

## TCP vs UDP

TCP:
- Connection: yes, with a handshake
- Delivery: guaranteed, in order
- Speed: slower
- Data unit: segment
- Examples: HTTP, SSH, SMTP

UDP:
- Connection: no
- Delivery: no guarantee
- Speed: faster
- Data unit: datagram
- Examples: DNS, DHCP, games