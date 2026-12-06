# Securing Edge-Enabled NDN-IoUT Systems: A Lightweight Certificateless Signature Scheme

> **Research Showcase & Technical Overview** | *Manuscript Under Peer Review at IEEE Transactions on Vehicular Technology (Submission ID: VTSI-2026-09427, Submitted Nov 9, 2026)*

[![Status](https://img.shields.io/badge/Manuscript-Under%20Review%20(IEEE%20TVT)-blue)](#5-publication-status)
[![Domain](https://img.shields.io/badge/Domain-NDN%20%7C%20IoUT%20%7C%20Edge%20Security-teal)](#1-overview--motivation)
[![Validation](https://img.shields.io/badge/Validation-Hardware%20%26%20Network%20Simulation-green)](#3-experimental-hardware--network-validation)


## 1. Overview & Motivation

The **Internet of Underwater Things (IoUT)** enables critical marine monitoring, offshore infrastructure inspection, and environmental sensing, while **Named Data Networking (NDN)** improves underwater data retrieval through in-network caching and name-based routing. Supporting architecture diagrams are available in [IP vs. NDN Protocol Stack](Fig_1.png) and [IoUT Deployment Topology](Fig_3.png). However, deploying cryptographic authentication in NDN-IoUT environments faces severe bottlenecks:

- **Extreme Resource Constraints:** Underwater sensor nodes operate on limited battery power, low CPU frequencies, and narrow acoustic bandwidths.
- **PKI & Key-Escrow Vulnerabilities:** Traditional Public Key Infrastructure (PKI) incurs heavy certificate transmission and verification overhead, while Identity-Based Cryptography (IBC) suffers from key escrow.
- **Edge-Assisted Offloading Needs:** Resource-constrained underwater sensors require lightweight signature generation, shifting heavy verification and aggregation workloads to edge-enabled surface gateways/buoys.

**Note on Code Availability:** *This repository provides a high-level architectural overview, protocol workflow, and validation summary for academic evaluation. Source code and simulation scripts are withheld pending peer-review completion.*


## 2. System Architecture & Protocol Design

![System Architecture](Fig_5.png)

### Key Architectural Components
1. **Underwater Sensor Nodes (Producers):** Resource-constrained acoustic nodes that sense marine telemetry and generate lightweight certificateless signatures without managing digital certificates.
2. **Edge-Enabled Surface Gateways / Buoys:** Intermediate edge nodes bridging acoustic underwater links and terrestrial/satellite backhaul, performing rapid signature verification and packet caching.
3. **Key Generation Center (KGC) & Consumers:** The KGC issues partial private keys without gaining full key-escrow knowledge, while end consumers verify content authenticity directly via NDN Data packets.

### NDN Interest / Data Security Workflow
![Interest and Data Packet Processing](Fig_6.png)

- **Certificateless Key Generation:** Combines a KGC-issued partial private key with a node-generated secret value, eliminating both certificate overhead and KGC key escrow.
- **Pairing-Free Lightweight Signing:** Avoids computationally expensive bilinear pairings so constrained microcontrollers can sign NDN Data packets with minimal latency and energy draw.
- **In-Network Verification:** Edge routers verify signatures before caching NDN Data packets, preventing cache poisoning and denial-of-service attacks in underwater links. See [NDN Router Forwarding Tables](Fig_4.png) for the underlying CS, PIT, and FIB packet-handling structure.


## 3. Experimental Hardware & Network Validation

To verify real-world feasibility beyond theoretical security proofs, the proposed scheme was evaluated across two complementary dimensions:

1. **Cryptographic & Hardware Benchmarking:** Measured primitive execution latency ($T_M$) across HECC Genus-2 (Affine), ECC (Affine), and ECC (Jacobian) at 80-bit and 128-bit security levels on both a Raspberry Pi 3B+ edge gateway and an ATmega2560 (AVR) constrained microcontroller.

![Hardware Scalar Multiplication Cost](Fig_7.png)

2. **Network-Level NDN Simulation:** Evaluated average end-to-end packet delay and packet delivery ratio across increasing sensor traffic loads ($1$, $4$, and $6\text{ Interests/s}$ per sensor) in simulated underwater topologies.

![Network Delay and Delivery Ratio](Fig_8.png)


## 4. Authors & Affiliation

- **Syed Rizwan Ullah** (First Author) — Department of Computer Science & IT, University of Malakand, Pakistan
- **Dr. Muhammad Faisal** (Corresponding Author) — Department of Computer Science & IT, University of Malakand, Pakistan
- **Dr. Syed Sajid Ullah** — School of Computer Science, University of Sydney, Australia
- **Dr. Saddam Hussain** — Faculty of Computing, Riphah International University, Islamabad, Pakistan
- **Dr. Hizbullah Khattak** — Department of Computer Science & IT, Hazara University, Mansehra, Pakistan
- **Numan Khan** — Department of Computer Science & IT, University of Malakand, Pakistan


## 5. Publication Status

@article{ullah2026ndniout,
  title   = {Securing Edge-Enabled NDN-IoUT Systems: A Lightweight Certificateless Signature Scheme with Experimental Hardware and Network Validation},
  author  = {Ullah, Syed Rizwan and Faisal, Muhammad and Ullah, Syed Sajid and Hussain, Saddam and Khattak, Hizbullah and Khan, Numan},
  journal = {IEEE Transactions on Vehicular Technology},
  year    = {2026},
  note    = {Under Review (Manuscript ID: VTSI-2026-09427, Submitted November 9, 2026)}
}
