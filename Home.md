1. <a href="#what">What is qnigma?</a>
1. <a href="#status">Project status</a>

<a name="what" />

## What is qnigma?

qnigma is a project that aims to make hardware network encryption possible for everyone.

The ability of individuals to securely transmit information to one another is an ongoing challenge. Over time, many vulnerabilities have been identified in communication systems. These vulnerabilities are not solely the result of bugs; in some instances, they have been deliberately introduced by developers. Most secure communications are carried out on computers operating under various operating systems. Although a system with the right configurations can offer a reasonable level of security, the same hardware (e.g. CPU) usually runs other software, potentially malicious. This is an inherent weakness associated with convenience of running user code alongside encryption.

qnigma takes a different approach to secure communication. Instead of implementing cryptographic schemes in software on the target computer, we use an FPGA for the purpose. The secret key material never leaves the qnigma device and is extremely hard for the attacker to acquire even if the target computer has been compromised.

With respect to risks imposed by quantum computers, post-quantum schemes should be implemented in the near future. 

That being said, qnigma still aims to provide full compatibility with software systems. More specifically, qnigma aims to implement full-hardware subset of the SSH protocol.

Hardware-wise, a device that implements qnigma RTL can be as simple as a single PCB with Ethernet connectivity and a user interface of choice. Here are some possible examples of such interfaces:
- A keyboard and a monitor for hardware-only chat over SSH
- Another Ethernet port to connect to a PC (2 qnigma cores implemented in FPGA)
- COM port input
- USB (Virtual COM-port, USB3)
- Sensors or control equipment
- CCTV Cameras

One can argue that the same problems may be addressed by simply using similar, but software-based devices. That is true, however, FPGA implementations offer much better performance-to-power ratio and latency. Relying on third-party software and toolchains for compilation of the mentioned software can introduce additional uncertainties regarding backdoors or vulnerabilities. A dedicated hardware solution can offer more control and transparency over the secure communication process.

<a name="status" />

## Project status

Currently, networking core has been tested in hardware over the Internet and seems to perform reliably. Encryption primitives are designed and simulated, but have limited tests in hardware.