# NSF CIRC UnionLabs Community Workshop 2026

*Building a Global Federated Ecosystem for Experimental Wireless Research*

**December 18, 2026 | University of Florida, Gainesville, FL, USA**  
**Format:** Hybrid workshop — in-person and online via Zoom

![Conceptual illustration of the UnionLabs federated wireless research ecosystem](./assets/unionlabs-workshop-2026.png)

*Illustration of the federated experimentation concept; map markers are illustrative, not verified testbed locations.*

## About UnionLabs

Experimental wireless research requires more than simulation. Researchers need access to real radios, computing resources, diverse experimental environments, and tools that allow experiments to be repeated under comparable conditions. However, these resources are often distributed across institutions, with different hardware, software environments, and access mechanisms.

UnionLabs is a cloud-to-edge platform for experimental wireless research that brings distributed testbeds and heterogeneous research resources into a unified remote experimentation environment. Through a web-based interface, researchers can access available testbeds, launch containerized experiment environments, and work with software-defined radios (SDRs), computing servers, and other edge devices without being physically present at each laboratory.

By combining testbed federation, experiment orchestration, persistent workspaces, and intra- and inter-testbed connectivity, UnionLabs supports collaborative and reproducible experimentation across distributed resources. The platform provides a foundation for research in next-generation wireless networks, 5G/6G, spectrum sensing, Internet of Things (IoT), and AI-enabled wireless systems.

## Workshop scope

The NSF CIRC UnionLabs Community Workshop brings together researchers, educators, testbed operators, industry practitioners, and government stakeholders to advance an open and federated ecosystem for experimental wireless research. It provides a forum for discussing research challenges, technical approaches, operational experience, and community needs in remote experimentation and shared cyberinfrastructure.

The workshop covers testbed federation and interoperability, cloud-edge integration, experiment orchestration, software-defined wireless platforms, open-source tools, security and trust, resource discovery and scheduling, dataset sharing, reproducibility, education, and emerging wireless applications.

During the hands-on sessions, participants will explore how to access UnionLabs resources, deploy experiment containers, interact with real wireless hardware, establish communication between distributed environments, and collect experimental measurements for further analysis.

## Hands-on sessions

This repository contains experiment guides, configuration files, scripts, and supporting resources for the workshop. Open the corresponding session directory to follow its instructions.

| Session | Description | Materials |
| --- | --- | --- |
| StormWave | Explore software-defined waveform generation, spectrum monitoring, and RF data collection. | [StormWave](./StormWave/) |
| USRP P2P | Explore point-to-point wireless communication using USRP software-defined radios. | [USRP P2P](./USRP_P2P/) |
| LoRa | Explore low-power, long-range wireless communication using LoRa technology. | [LoRa](./LoRa/) |
| OAI 5G NR Standalone Baseline | Establish an end-to-end OpenAirInterface 5G SA network using two USRP X310 radios; verify UE registration, PDU session establishment, ping, and TCP/UDP throughput. | [OAI Baseline 5G SA](./OAI%20Baseline%205G%20SA/) |
| UFlow | Explore intra- and inter-testbed pod-to-pod communication using TCP, UDP, and QUIC, including mesh connectivity. | [UFLOW](./UFLOW/) |

The table is a directory of available topics, not the official chronological workshop agenda. Refer to the individual session guides for hardware assignments, software requirements, and experiment procedures.

## Getting started

1. Log in to the UnionLabs platform using your authorized workshop account.
2. Open the testbed and select the experiment container image specified in your session guide.
3. Launch the required pod or pods and access their remote experiment environments.
4. Follow the instructions in the corresponding hands-on session directory.
5. Save experimental results to your designated persistent workspace or transfer them to your local computer before releasing your session.
6. Stop the experiment and release the allocated resources when finished.

> [!IMPORTANT]
> Use only the testbeds, devices, and RF configurations authorized for your workshop session. Follow the session-specific instructions and the testbed operator's guidance before transmitting wireless signals or modifying shared resources.

## Learning objectives

- Understand the role of federated testbeds in experimental wireless research.
- Access real wireless and computing resources remotely through UnionLabs.
- Deploy and operate containerized wireless experiments.
- Explore radio communication, waveform generation, and network connectivity.
- Establish and evaluate a baseline 5G NR Standalone network.
- Collect and interpret experimental data to support reproducible research.

## Acknowledgments

UnionLabs is supported by the U.S. National Science Foundation (NSF) through the Community Infrastructure for Research in Computer and Information Science and Engineering (CIRC) program under Awards **CNS-2549413** and **CNS-2450419**.

We acknowledge the UnionLabs research community, participating institutions, testbed operators, collaborators, and the supporting research cyberinfrastructure community, including ACCESS and CloudBank.

---

*NSF CIRC UnionLabs Community Workshop 2026 — Building a Global Federated Ecosystem for Experimental Wireless Research.*
