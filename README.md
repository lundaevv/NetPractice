*This project has been created as part of the 42 curriculum by vlundaev.*

# NetPractice

## Description

NetPractice is a practical networking exercise from the 42 curriculum. The goal is to configure 10 broken network diagrams so that all devices can communicate correctly. Each level presents a non-functioning network and requires the student to fill in missing IP addresses, subnet masks, and routing rules until the configuration is valid.

Through this project, students gain hands-on understanding of how small-scale TCP/IP networks operate, including the role of routers, switches, and gateways.

## Instructions

### Running the training interface

1. Download and extract the NetPractice archive from the project page.
2. Open `index.html` in your web browser.
3. Enter your 42 intranet login in the field to load your personal configuration.
4. Select a level and fix the network diagram by modifying the unshaded fields.
5. Click **Check again** to validate your configuration.
6. Once a level is complete, click **Get my config** to download the configuration file.
7. Click **Next level** to proceed.

### Exporting and submitting

- After completing each level, export the configuration using the **Get my config** button.
- **10 configuration files** (one per level) must be placed at the root of the Git repository before submission.
- File names must match the expected format (e.g., `level1.json` … `level10.json`).
- It is important to enter your login in the interface before exporting, so that the files are generated for your personal configuration.

> During the defense, you will have to solve 3 random levels under a time limit without external tools (a basic calculator such as `bc` is tolerated).

## Resources

### Networking concepts studied

- **TCP/IP addressing** — how IPv4 addresses are structured and assigned
- **Subnet mask** — defines the network and host portions of an address; used to determine which devices share a subnet
- **Default gateway** — the router interface a host sends packets to when the destination is outside its subnet
- **Routers and switches** — routers forward packets between different subnets; switches connect devices within the same subnet
- **OSI layers** — conceptual model describing network communication (Layer 3 = Network/IP, Layer 2 = Data Link/MAC, etc.)
- **CIDR notation** — compact representation of an address and its mask (e.g., `192.168.1.0/24`)
- **Routing tables** — rules that determine where a packet is forwarded based on its destination address

### References

- [Cisco — IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [Subnet Calculator](https://www.subnet-calculator.com/)
- [Wikipedia — Classless Inter-Domain Routing (CIDR)](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

### AI usage

Claude (claude.ai/claude-code) was used to:
- Generate the initial structure and content of this README based on the subject requirements.
- Explain networking concepts (subnetting, CIDR, routing) during the learning phase.

All content was reviewed and understood before inclusion. The network configurations themselves (level1–level10 JSON files) were solved manually using the training interface.
