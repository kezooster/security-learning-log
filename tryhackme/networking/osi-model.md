# \# Network Concepts

# 

# \## OSI Model

# 

# \## What is the OSI model? 

# 

# The OSI model describes how data travels through a network. It splits this process into 7 layers, and each layer has its own job:

# 

# 

# \## 7. Application

# 

# \## 6. Presentation

# 

# \## 5. Session

# 

# \## 4. Transport

# 

# \## 3. Network

# 

# \## 2. Data Link

# 

# \## 1. Physical

# 

# Note: I memorized it as "All People Seem To Need Data Protection".

# 

# \## Let's see how each layer works.

# 

# \## Physical Layer

# 

# On this layer, bits travel as electrical signals through cables, as light through fiber, or as radio waves through Wi-Fi.

# 

# \## Data Link Layer

# 

# The Data Link layer groups bits into frames and delivers them inside one local network. It uses MAC addresses to find the right device. Switches work on this layer.

# 

# \## Network Layer

# 

# The Network layer chooses the path that data takes between different networks. It uses IP addresses, and routers work on this layer.

# 

# \## Transport Layer

# 

# The Transport layer delivers data between programs on two computers. It uses ports to find the right program and splits data into segments. TCP gives reliable delivery: it checks that every segment arrived and keeps them in order. UDP is faster, but it gives no guarantees.

# 

# \## Session Layer

# 

# The Session layer opens, keeps and closes a session between two computers while they communicate.

# 

# \## Presentation Layer

# 

# The Presentation layer puts data into a format both sides understand. It handles encoding (ASCII, UTF-8), encryption and compression.

# 

# \## Application Layer

# 

# The Application layer contains the network protocols that programs use, such as HTTP, DNS, SMTP and SSH. For example, your browser uses HTTP on this layer.

# 

# 



