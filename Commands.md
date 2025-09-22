# Basic Cisco Packet Tracer Commands

```bash
# Enter Privileged EXEC Mode
enable

# Enter Global Configuration Mode
configure terminal

# Configure an Interface
interface FastEthernet0/0

# Assign IP Address to Interface
ip address 192.168.1.1 255.255.255.0

# Enable the Interface
no shutdown

# Save Configuration
write memory
# or
copy running-config startup-config

# View Current Configuration
show running-config

# View Interface Status
show ip interface brief


# Exit Configuration Mode
exit
```

> **Tip:** Use `?` after a command to see available options.
