# Malware Analysis Environment Setup

## Objective
Create a secure and isolated environment for analyzing ShadowV2 malware.

## Architecture
The malware analysis environment will use an isolated virtual machine hosted on a remote server.

Environment design:
- Remote home server host
- Virtual machine dedicated to malware analysis
- Network isolation to prevent outbound attacks

## Isolation Measures
To prevent the malware from affecting external systems:

- No direct connection to the home network
- Restricted internet access
- Firewall rules on host server
- Virtual machine snapshots for recovery

## Tools Used
The following tools will be installed in the analysis environment:

- Wireshark – network traffic monitoring
- Ghidra – disassembly and code analysis
- Strings – extract readable text from binaries
- Hash tools – generate MD5/SHA256 hashes
- Procmon / Process Explorer – runtime monitoring

## Evidence
Screenshots of the environment setup and VM configuration will be added here.