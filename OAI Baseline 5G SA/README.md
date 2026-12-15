# OAI 5G NR Baseline — Hands-on Session

UnionLabs Community Workshop | WINGS Lab — UB-OAI 5G Testbed

## Overview

In this hands-on session, we will establish a complete **5G New Radio (NR) Standalone (SA)** connection using OpenAirInterface (OAI) and two USRP X310 software-defined radios (SDRs) on the UnionLabs platform. We will launch a 5G core and base station (gNB), connect a software-based user equipment (UE) over the radio link, and send real IP traffic through the 5G network.

This baseline provides a working reference for future wireless research experiments, including radio performance measurement, RAN monitoring, intelligent resource allocation and O-RAN xApp/dApp experiments. No E2, E3, RIC, xApp or dApp setup is required for this session.

### Learning objectives

- Launch the gNB and UE experiment containers remotely using UnionLabs.
- Identify and verify the two assigned USRP X310 radios.
- Configure and start the OAI 5G Core (5GC) and gNB.
- Synchronize and register the OAI UE and establish a PDU session.
- Verify the UE's IP connectivity through the 5G user plane using `ping`.
- Measure uplink and downlink throughput with TCP and UDP using `iperf3`.
- Collect the results, identify common failures and safely release testbed resources.

### Table of contents

- [Experiment architecture](#experiment-architecture)
- [Prerequisites and experiment parameters](#prerequisites-and-experiment-parameters)
- [Step 1 — Scale one gNB pod and one UE pod](#step-1--scale-one-gnb-pod-and-one-ue-pod)
  - [Install and verify required packages](#11-install-and-verify-required-packages--gnb-and-ue)
- [Step 2 — Verify the gNB and UE radios](#step-2--verify-the-gnb-and-ue-radios)
- [Step 3 — Install the gNB configuration](#step-3--install-the-gnb-configuration)
- [Step 4 — Start the OAI 5G Core](#step-4--start-the-oai-5g-core)
- [Step 5 — Start the OAI gNB](#step-5--start-the-oai-gnb)
- [Step 6 — Start the OAI UE](#step-6--start-the-oai-ue)
- [Step 7 — Verify the PDU session and IP connectivity](#step-7--verify-the-pdu-session-and-ip-connectivity)
- [Step 8 — Prepare the iperf3 server and client](#step-8--prepare-the-iperf3-server-and-client)
- [Step 9 — Measure TCP throughput](#step-9--measure-tcp-throughput)
- [Step 10 — Measure UDP throughput, jitter and packet loss](#step-10--measure-udp-throughput-jitter-and-packet-loss)
- [Step 11 — Save and interpret experiment results](#step-11--save-and-interpret-experiment-results)
- [Step 12 — Stop the experiment and release resources](#step-12--stop-the-experiment-and-release-resources)
- [Troubleshooting](#troubleshooting)
- [Completion checklist](#completion-checklist)
- [References](#references)

## Experiment architecture

The goal is to send real IP traffic from the **UE** to the **external data network** through the 5G wireless link. Read the diagram from left to right: blue components carry the experiment traffic, purple components manage the connection, and the green component is the traffic endpoint.

```mermaid
flowchart LR
    subgraph UE_HOST["1. UE side · Dell Precision 7920"]
        UE["<b>OAI UE</b><br/>UE pod · nr-uesoftmodem<br/>ping / iperf3 client<br/>oaitun_ue1"]
        XR_UE["<b>USRP X310</b><br/>192.168.40.2"]
        UE <-->|Ethernet / UHD| XR_UE
    end

    subgraph GNB_HOST["2. Base station side · PowerEdge R760xs"]
        XR_GNB["<b>USRP X310</b><br/>192.168.30.2"]
        GNB["<b>OAI gNB</b><br/>gNB pod · nr-softmodem"]
        XR_GNB <-->|Ethernet / UHD| GNB
    end

    subgraph CORE["3. OAI 5G Core · Docker on gNB host"]
        UPF["<b>UPF</b><br/>Forwards user data"]
        AMF["<b>AMF</b><br/>Registers the UE"]
        SMF["<b>SMF</b><br/>Manages data sessions"]
        AMF <-.->|N11| SMF
        SMF <-.->|N4 / PFCP| UPF
    end

    DN["<b>4. External Data Network</b><br/>oai-ext-dn · Docker on gNB host<br/>ping destination / iperf3 server"]

    XR_UE <-->|5G NR wireless link<br/>n78 · TDD| XR_GNB
    GNB <-->|N3 / GTP-U| UPF
    UPF <-->|N6 / IP| DN
    GNB <-.->|N2 / NGAP| AMF

    classDef data fill:#E0F2FE,stroke:#0284C7,color:#0C2940,stroke-width:1.5px;
    classDef control fill:#F3E8FF,stroke:#9333EA,color:#3B185F,stroke-width:1.5px;
    classDef endpoint fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px;
    class UE,XR_UE,XR_GNB,GNB,UPF data;
    class AMF,SMF control;
    class DN endpoint;
    linkStyle 0,1,4,5,6 stroke:#0284C7,stroke-width:2.5px;
    linkStyle 2,3,7 stroke:#9333EA,stroke-width:1.5px;
```

**How to read the diagram:**

| Visual element | Meaning |
| --- | --- |
| Blue boxes and solid arrows | Main path between the UE and external data network. The solid radio and Ethernet/UHD links carry radio samples or signals, including both user data and radio signaling. |
| Purple boxes and dashed arrows | Control-plane functions and interfaces that register the UE and establish its data session. |
| Green box | The external data network container where we send pings and run the iperf3 server. |
| Double-headed arrows | Communication in both directions (uplink and downlink on the user-data path). |

### What happens during the experiment?

1. **Start the network:** The 5G Core starts, and the gNB connects to the AMF over N2.
2. **Connect the UE:** The two X310 radios exchange 5G NR signals. The UE synchronizes with the gNB and establishes a radio connection.
3. **Establish a data session:** The UE registers with the core; the SMF manages the PDU session and configures the UPF. The UE receives an IP address on `oaitun_ue1`.
4. **Test the connection:** Run ping and iperf3 from the UE pod to `oai-ext-dn`. The packets travel through the UE modem, both radios, the gNB and the UPF. Replies and downlink traffic follow the reverse path.

The X310s are physical SDRs attached to their respective servers, not containers. Ethernet/UHD carries radio samples and device control between each modem and its radio; it is not a direct application IP path to the DN. N2 and N3 originate from the gNB software, not the X310. The UE's logical N1/NAS signaling to the AMF is relayed through the gNB. Other core functions (AUSF, UDM and UDR) are omitted from the diagram for clarity. The 5G Core and external DN run in Docker containers on the gNB side.

Core interface reference: [5G System Architecture (3GPP TS 23.501)](https://www.3gpp.org/dynareport/23501.htm).

| Component | Purpose in this experiment |
| --- | --- |
| UnionLabs | Provides remote access to the testbed, container environments and SDR resources. |
| OAI UE | Implements the 5G terminal/modem in software, acting like the modem in a smartphone. |
| USRP X310 (UE) | Transmits and receives radio signals for the UE. |
| OAI gNB | Implements the 5G base station, broadcasts synchronization signals and schedules radio resources. |
| USRP X310 (gNB) | Transmits and receives the base station's radio signals. |
| AMF | Handles UE registration, access and mobility-related signaling. |
| AUSF / UDM / UDR | Support authentication and subscriber information in the 5G core. |
| SMF | Manages the PDU session and coordinates the user-plane path. |
| UPF | Forwards user IP packets between the gNB and the external data network. |
| `oai-ext-dn` | External data network container used as the destination for ping and the iperf3 server. |
| `oaitun_ue1` | Virtual IP interface created by the OAI UE for application traffic through the established PDU session. |

**How it works:** The UE first detects the gNB's synchronization signal, then performs random access and establishes an RRC connection. The UE registers with the core, which authenticates the subscriber and establishes a PDU session. The UE receives an IP address and can exchange data with the DN through the radio link and UPF.

The two traffic directions used throughout this guide are:

```text
Uplink   (UL): UE → gNB → UPF → external DN
Downlink (DL): external DN → UPF → gNB → UE
```

## Prerequisites and experiment parameters

### Prerequisites

- A UnionLabs account with access to **WINGS Lab → UB-OAI 5G**.
- Both experiment servers are online and available for your session.
- The workshop container images are available and already contain the appropriate OAI builds. The gNB image includes the OAI core Compose deployment; the UE image must have access to its assigned radio and the privileges required to create the UE tunnel.
- Two distinct X310 radios with the workshop RF setup ready. Do not change antenna connections, RF attenuation, frequency or transmit power without the testbed operator's approval.
- Permission to use the workshop's designated RF setup.

> [!IMPORTANT]
> This is a controlled laboratory experiment. Band n78 is not generally license-free. Run the softmodems only on the testbed's authorized RF setup (for example, an approved shielded or properly attenuated conducted setup, or an authorized over-the-air setup). Do not transmit on an unapproved frequency or connect two RF transmit ports directly without suitable attenuation and operator approval. The supplied core/security settings are for the isolated workshop, not a production or public cellular network.

### Hardware and container assignments

| Role | Container image | Tag | Server | SDR address | Reference serial |
| --- | --- | --- | --- | --- | --- | --- |
| gNB + 5G Core | `UB-OAI5G-gNB` | `v1` | PowerEdge R760xs-UB-OAI5G-Server | `192.168.30.2` | `327D81E` |
| UE | `UB-OAI5G-UE` | `latest` | Dell Precision 7920-Desktop Server | `192.168.40.2` | `30AF225` |

### Baseline 5G NR parameters

| Parameter | Value used in this session | Purpose |
| --- | --- | --- |
| Operating mode | 5G SA | Uses a 5G core without an LTE anchor. |
| NR band | n78 | Workshop radio frequency band. |
| UE carrier frequency (`-C`) | 3,550,080,000 Hz (3550.08 MHz) | Tunes the UE to the configured NR carrier. |
| Channel bandwidth | 20 MHz nominal | Corresponds to the 51-RB configuration at 30 kHz SCS. |
| Number of resource blocks | 51 | Defines the configured carrier resources. |
| Numerology | 1 (30 kHz subcarrier spacing) | Defines the OFDM subcarrier spacing and slot timing. |
| UE SSB offset (`--ssb`) | 186 | Helps locate the synchronization signal within the carrier. |
| gNB absolute SSB frequency (NR-ARFCN) | 636672 | Identifies the synchronization signal frequency. |
| TDD periodicity | 5 ms | Repeating time-domain uplink/downlink pattern. |
| TDD pattern | 7 DL slots, 6 DL symbols; 2 UL slots, 4 UL symbols | Allocates downlink and uplink time resources, including a mixed slot. |
| gNB RF channels | 1 TX, 1 RX | Single-channel baseline. |
| PLMN | MCC `001`, MNC `01` | Test mobile network identity. |
| UE IMSI | `001010000000001` | Preconfigured workshop subscriber identity. |
| Tracking area code | 1 | Identifies the tracking area. |
| Slice service type | SST 1 | Configured network slice service type. |
| gNB minimum RX/TX timing | 6 | Provides turnaround time for UE processing and uplink scheduling. |
| PRACH detection threshold | 150 (configuration file) | Random access detection setting. |
| gNB receive gain setting | 90 (launch override) | Overrides `max_rxgain = 110` in the configuration file. |
| UE receive gain setting | 100 (launch argument) | UE receive gain parameter used in the supplied quick guide. |
| UE IP tunnel | `oaitun_ue1` | Carries UE application traffic. |
| iperf3 port | 5201 | Default port; verify and reuse an available existing iperf3 server. |

The OAI gain parameters are not necessarily the actual RF hardware gain in dB; the radio driver and calibration offsets affect the effective gain. Do not interpret these values as transmit power. Use the startup logs to inspect actual hardware gain.

### Core network reference addresses

| Network component | Reference setting |
| --- | --- |
| gNB N2/N3 interface | `oai-cn5g` |
| gNB N2/N3 IPv4 | `192.168.70.129/26` |
| AMF IPv4 | `192.168.70.132` |
| GTP-U (N3) port | UDP 2152 |
| External DN IPv4 | Discover at runtime (example: `192.168.70.135`) |
| UE PDU session IPv4 | Assigned by the core (example: `10.0.0.2`) |

The DN and UE addresses are examples only; always identify the actual addresses manually in Step 7. If the gNB interface or AMF address differs from the configuration, stop and consult the workshop operator before proceeding.

## Step 1 — Scale one gNB pod and one UE pod

1. Log in to the UnionLabs portal.
2. Open **WINGS Lab → UB-OAI 5G**.
3. Verify that both the PowerEdge R760xs and Dell Precision 7920 servers show **Online**.
4. Click **Select Container Image**, choose `UB-OAI5G-gNB` with tag `v1`, and click **Confirm**.
5. Click **Connect** on the **PowerEdge R760xs-UB-OAI5G-Server** row. Select **1 pod** if prompted.
6. Wait until the session shows **Running** and open its noVNC desktop. Keep this tab open.
7. Return to the testbed page and select `UB-OAI5G-UE` with tag `latest`.
8. Click **Confirm**, then click **Connect** on the **Dell Precision 7920-Desktop Server** row. Select **1 pod** if prompted.
9. Wait until the UE session shows **Running** and open its noVNC desktop in a second browser tab.

If both pods are already running for your reservation, reuse your existing desktops. Do not create additional pods or use a radio assigned to another participant.

### Terminal organization

Open the terminals inside the respective remote noVNC desktops, not on your local laptop. Use the following labels throughout the session:

| Terminal | Location | Purpose |
| --- | --- | --- |
| **gNB-T1** | gNB desktop | Package preparation, radio verification, configuration, core startup, then continuous gNB process. |
| **gNB-T2** | gNB desktop | Core health checks, DN address discovery and diagnostics. |
| **gNB-T3** | gNB desktop | Starts a foreground iperf3 server inside `oai-ext-dn` if needed. |
| **UE-T1** | UE desktop | Package preparation, radio verification, then continuous UE process. |
| **UE-T2** | UE desktop | UE IP checks, ping, iperf3 client and result collection. |

> All shell commands are provided as fenced Bash blocks. GitHub displays a copy button on these blocks. Copy the commands in order into the specified terminal. Output examples are not commands.

### 1.1 Install and verify required packages — gNB and UE

Complete this preparation immediately after opening both pods, before radio verification or starting either softmodem. The workshop images already include the OAI builds, UHD and (on the gNB side) Docker and Docker Compose. Do not reinstall or upgrade these components; the supplied versions are part of the baseline.

Run package installation commands only inside your assigned remote pods. The commands below assume a Debian/Ubuntu-based image and a root shell. If you are not root, prefix the `apt-get` commands with `sudo` if permitted. Skip installation if the required tools are already available. Do not run a full system upgrade.

#### gNB side — gNB-T1

Check the required tools:

```bash
command -v ip ping ps stdbuf tee uhd_find_devices uhd_usrp_probe docker
docker compose version
```

If any of the standard networking or process utilities are missing, install the following packages:

```bash
apt-get update
apt-get install -y iproute2 iputils-ping procps coreutils
```

Verify the tools again:

```bash
command -v ip ping ps stdbuf tee uhd_find_devices uhd_usrp_probe docker
docker compose version
```

Verify the supplied gNB executable:

```bash
ls -l /opt/openairinterface5g/cmake_targets/ran_build/build/nr-softmodem
```

The iperf3 server runs inside `oai-ext-dn`, not directly in the gNB pod. Its dependencies are checked in Step 4.4 immediately after the core starts and before launching the gNB.

#### UE side — UE-T1

Check the required tools:

```bash
command -v ip ping iperf3 tee uhd_find_devices uhd_usrp_probe
```

If any standard networking or traffic-generation tools are missing, install all required UE utilities now:

```bash
apt-get update
apt-get install -y iproute2 iputils-ping iperf3 coreutils
```

Verify the tools and the supplied UE executable:

```bash
command -v ip ping iperf3 tee uhd_find_devices uhd_usrp_probe
iperf3 --version
ls -l ~/openairinterface5g/cmake_targets/ran_build/build/nr-uesoftmodem
```

| Package | Purpose |
| --- | --- |
| `iproute2` | Provides `ip` for interface and route checks, and `ss` for socket inspection. |
| `iputils-ping` | Provides `ping` for radio reachability and end-to-end 5G connectivity checks. |
| `iperf3` | Generates TCP and UDP test traffic on the UE; the server is prepared separately inside the DN. |
| `procps` | Provides `ps` for process inspection. |
| `coreutils` | Provides standard utilities such as `stdbuf`, `tee` and `install`. |

**Checkpoint:** Verify that every listed command is available and both OAI executables exist. If UHD, Docker/Compose or an OAI executable is missing, or package installation fails, contact the workshop operator for the prepared image rather than installing a different OAI/UHD/Docker version. XForms is optional and is used only if supported by the supplied image.

## Step 2 — Verify the gNB and UE radios

### 2.1 Verify the gNB radio — gNB-T1

```bash
uhd_find_devices
```

Expected radio address: `192.168.30.2` (reference serial `327D81E`). Check reachability and device information:

```bash
ping -c 3 192.168.30.2
uhd_usrp_probe --args="addr=192.168.30.2"
```

### 2.2 Verify the UE radio — UE-T1

```bash
uhd_find_devices
```

Expected radio address: `192.168.40.2` (reference serial `30AF225`).

```bash
ping -c 3 192.168.40.2
uhd_usrp_probe --args="addr=192.168.40.2"
```

**Checkpoint:** Both devices should be detected, and each should have a different physical serial number. The probe should complete without a device access error. If a radio is missing or already in use, resolve the assignment before starting either softmodem. Do not run UHD probe or streaming benchmarks on a radio while its softmodem is active.

## Step 3 — Install the gNB configuration

The supplied [x310.conf](./x310.conf) contains the baseline gNB configuration and must be stored at:

```text
/opt/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf
```

Choose **one** of the following methods. Both install the same configuration. An existing configuration that differs is backed up before replacement; use this only in your assigned workshop pod.

### Option A — Download the configuration from this repository

1. Open [x310.conf](./x310.conf) in the same GitHub directory as this README.
2. Use GitHub's **Download raw file** button (or open **Raw** and save the file as `x310.conf`).
3. Make the downloaded file available inside your gNB pod, using your workshop file-transfer/workspace method. Alternatively, open the repository directly inside the remote desktop browser and download it there.
4. In **gNB-T1**, run the following block. Enter the actual path to the downloaded file when prompted (for example, `/root/Downloads/x310.conf`).

```bash
(
  read -rp "Path to downloaded x310.conf: " SRC
  CONF=/opt/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf
  [ -f "$SRC" ] || { echo "File not found: $SRC"; exit 1; }
  [ -d "$(dirname "$CONF")" ] || { echo "OAI config directory not found"; exit 1; }
  if [ -f "$CONF" ] && cmp -s "$SRC" "$CONF"; then
    echo "x310.conf already matches the downloaded file."
    exit 0
  fi
  if [ -e "$CONF" ]; then
    sudo cp -a "$CONF" "$CONF.bak.$(date +%Y%m%d-%H%M%S)" || exit 1
  fi
  sudo install -m 0644 "$SRC" "$CONF" && echo "Installed $CONF"
)
```

### Option B — Copy and paste the complete configuration

No download is necessary. Expand the section below and use GitHub's copy button to copy the **entire Bash block** into **gNB-T1**. It includes the full supplied `x310.conf` and installs it in the correct location. Do not copy only part of the block.

<details>
<summary><strong>Expand to copy the full x310.conf installation command</strong></summary>

```bash
(
  CONF=/opt/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf
  [ -d "$(dirname "$CONF")" ] || { echo "OAI config directory not found"; exit 1; }
  tmp=$(mktemp) || exit 1
  trap 'rm -f "$tmp"' EXIT
  cat > "$tmp" <<'X310_CONFIG'
Active_gNBs = ( "gNB-OAI" );

# Asn1_verbosity, choice in: none, info, annoying
Asn1_verbosity = "none";

gNBs =
(
  {
    ////////// Identification parameters:
    gNB_ID   = 0xe00;
    gNB_name = "gNB-OAI";

    // Tracking area code, 0x0000 and 0xfffe are reserved values
    tracking_area_code = 1;

    plmn_list = (
      {
        mcc = 001;
        mnc = 01;
        mnc_length = 2;

        snssaiList = (
          {
            sst = 1;
          }
        );
      }
    );

    nr_cellid = 12345678L;

    ////////// Physical parameters:
    # CHANGED: 2 -> 6. UE crashed with "K2 (2) needs to be higher than
    # DURATION_RX_TO_TX (3)" while scheduling Msg3 PUSCH. At mu=1 the UE needs
    # >=3 slots RX->TX turnaround; 6 is the standard value with margin.
    min_rxtxtime = 6;

    servingCellConfigCommon =
    (
      {
        #spCellConfigCommon

        # downlinkConfigCommon
        # frequencyInfoDL

        # Band 78, around 3.6 GHz
        absoluteFrequencySSB              = 636672;
        dl_frequencyBand                  = 78;
        dl_absoluteFrequencyPointA        = 636060;

        # scs-SpecificCarrierList
        dl_offstToCarrier                 = 0;

        # subcarrierSpacing
        # 0=kHz15, 1=kHz30, 2=kHz60, 3=kHz120
        dl_subcarrierSpacing              = 1;
        dl_carrierBandwidth               = 51;

        # initialDownlinkBWP
        # genericParameters
        initialDLBWPlocationAndBandwidth  = 13750;

        # subcarrierSpacing
        # 0=kHz15, 1=kHz30, 2=kHz60, 3=kHz120
        initialDLBWPsubcarrierSpacing     = 1;

        # pdcch-ConfigCommon
        initialDLBWPcontrolResourceSetZero = 11;
        initialDLBWPsearchSpaceZero        = 0;

        # uplinkConfigCommon
        # frequencyInfoUL
        ul_frequencyBand                  = 78;

        # scs-SpecificCarrierList
        ul_offstToCarrier                 = 0;

        # subcarrierSpacing
        # 0=kHz15, 1=kHz30, 2=kHz60, 3=kHz120
        ul_subcarrierSpacing              = 1;
        ul_carrierBandwidth               = 51;
        pMax                              = 20;

        # initialUplinkBWP
        # genericParameters
        initialULBWPlocationAndBandwidth  = 13750;

        # subcarrierSpacing
        # 0=kHz15, 1=kHz30, 2=kHz60, 3=kHz120
        initialULBWPsubcarrierSpacing     = 1;

        # rach-ConfigCommon
        # rach-ConfigGeneric
        prach_ConfigurationIndex          = 98;

        # prach_msg1_FDM
        # 0 = one, 1 = two, 2 = four, 3 = eight
        prach_msg1_FDM                    = 0;
        prach_msg1_FrequencyStart         = 0;
        zeroCorrelationZoneConfig         = 13;
        preambleReceivedTargetPower       = -96;

        # preambleTransMax
        # 0..10 = 3,4,5,6,7,8,10,20,50,100,200
        preambleTransMax                  = 6;

        # powerRampingStep
        # 0=dB0, 1=dB2, 2=dB4, 3=dB6
        powerRampingStep                  = 1;

        # ssb_perRACH_OccasionAndCB_PreamblesPerSSB_PR
        # 1=oneeighth, 2=onefourth, 3=half, 4=one, 5=two, 6=four, 7=eight, 8=sixteen
        ssb_perRACH_OccasionAndCB_PreamblesPerSSB_PR = 4;

        # oneHalf 0..15 = 4,8,12,16,...60,64
        ssb_perRACH_OccasionAndCB_PreamblesPerSSB    = 14;

        # ra_ContentionResolutionTimer
        # 0..7 = 8,16,24,32,40,48,56,64
        ra_ContentionResolutionTimer      = 7;

        rsrp_ThresholdSSB                 = 19;

        # prach-RootSequenceIndex_PR
        # 1 = 839, 2 = 139
        prach_RootSequenceIndex_PR        = 2;
        prach_RootSequenceIndex           = 1;

        # SCS for msg1
        msg1_SubcarrierSpacing            = 1;

        # restrictedSetConfig
        # 0=unrestricted, 1=restricted type A, 2=restricted type B
        restrictedSetConfig               = 0;

        msg3_DeltaPreamble                = 1;
        p0_NominalWithGrant               = -90;

        # pucch-ConfigCommon setup
        # pucchGroupHopping
        # 0 = neither, 1 = group hopping, 2 = sequence hopping
        pucchGroupHopping                 = 0;
        hoppingId                         = 40;
        p0_nominal                        = -90;

        ssb_PositionsInBurst_Bitmap       = 1;

        # ssb_periodicityServingCell
        # 0=ms5, 1=ms10, 2=ms20, 3=ms40, 4=ms80, 5=ms160
        ssb_periodicityServingCell        = 2;

        # dmrs_TypeA_position
        # 0 = pos2, 1 = pos3
        dmrs_TypeA_Position               = 0;

        # subcarrierSpacing
        # 0=kHz15, 1=kHz30, 2=kHz60, 3=kHz120
        subcarrierSpacing                 = 1;

        # tdd-UL-DL-ConfigurationCommon
        referenceSubcarrierSpacing        = 1;

        # pattern1
        # dl_UL_TransmissionPeriodicity
        # 0=ms0p5, 1=ms0p625, 2=ms1, 3=ms1p25, 4=ms2, 5=ms2p5, 6=ms5, 7=ms10
        dl_UL_TransmissionPeriodicity     = 6;
        nrofDownlinkSlots                 = 7;
        nrofDownlinkSymbols               = 6;
        nrofUplinkSlots                   = 2;
        nrofUplinkSymbols                 = 4;

        ssPBCH_BlockPower                 = -25;
      }
    );

    # ------- SCTP definitions
    SCTP :
    {
      # Number of streams to use in input/output
      SCTP_INSTREAMS  = 2;
      SCTP_OUTSTREAMS = 2;
    };

    ////////// AMF parameters:
    # This is the AMF container IP from show-oai-amf-ip.
    amf_ip_address =
    (
      {
        ipv4       = "192.168.70.132";
        ipv6       = "192:168:30::17";
        active     = "yes";
        preference = "ipv4";
      }
    );

    NETWORK_INTERFACES :
    {
      # gNB local interface/IP for N2 connection to AMF
      GNB_INTERFACE_NAME_FOR_NG_AMF = "oai-cn5g";
      GNB_IPV4_ADDRESS_FOR_NG_AMF   = "192.168.70.129/26";

      # gNB local interface/IP for N3 / NG-U connection to UPF
      GNB_INTERFACE_NAME_FOR_NGU    = "oai-cn5g";
      GNB_IPV4_ADDRESS_FOR_NGU      = "192.168.70.129/26";

      # GTP-U port
      GNB_PORT_FOR_S1U              = 2152;
    };
  }
);

MACRLCs =
(
  {
    tr_s_preference    = "local_L1";
    tr_n_preference    = "local_RRC";
    pusch_TargetSNRx10 = 200;
    pucch_TargetSNRx10 = 200;
  }
);

L1s =
(
  {
    tr_n_preference      = "local_mac";
    prach_dtx_threshold  = 150;
    pucch0_dtx_threshold = 100;
    ofdm_offset_divisor  = 8;
  }
);

RUs =
(
  {
    local_rf = "yes";
    nb_tx    = 1;
    nb_rx    = 1;
    att_tx   = 0;
    att_rx   = 0;
    bands    = [78];

    max_pdschReferenceSignalPower = -27;

    # CHANGED: 75 -> 110. UBX cal offset is 77, so max_rxgain=75 underflowed
    # to "Actual RX gain: 0.0" -> gNB deaf on UL, can't decode Msg3.
    # 110 lands the actual RX gain near 33 dB (77 + 33), matching the level
    # the UE already receives at. Watch the boot log: want ~33, not 0.
    max_rxgain                    = 110;

    eNB_instances = [0];

    # Selected X310 for gNB.
    # Detected X310s:
    # addr=192.168.30.2, serial=327D81E
    # addr=192.168.40.2, serial=30AF225
    #
    # Use only one X310 for this gNB.
    sdr_addrs = "addr=192.168.30.2";
  }
);

security =
{
  # preferred ciphering algorithms
  # valid values: nea0, nea1, nea2, nea3
  ciphering_algorithms = ( "nea0" );

  # preferred integrity algorithms
  # valid values: nia0, nia1, nia2, nia3
  integrity_algorithms = ( "nia2", "nia0" );

  # setting drb_ciphering to "no" disables ciphering for DRBs
  # setting drb_integrity to "no" disables integrity for DRBs
  drb_ciphering = "yes";
  drb_integrity = "no";
};

log_config :
{
  global_log_level = "info";
  hw_log_level     = "info";
  phy_log_level    = "info";
  mac_log_level    = "info";
  rlc_log_level    = "info";
  pdcp_log_level   = "info";
  rrc_log_level    = "info";
};
X310_CONFIG
  if [ -f "$CONF" ] && cmp -s "$tmp" "$CONF"; then
    echo "x310.conf already matches the supplied configuration."
    exit 0
  fi
  if [ -e "$CONF" ]; then
    sudo cp -a "$CONF" "$CONF.bak.$(date +%Y%m%d-%H%M%S)" || exit 1
  fi
  sudo install -m 0644 "$tmp" "$CONF" && echo "Installed $CONF"
)
```

</details>

### 3.1 Verify the configuration — gNB-T1

```bash
CONF=/opt/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf
ls -l "$CONF"
grep -E '^[[:space:]]*(sdr_addrs|prach_dtx_threshold|max_rxgain|min_rxtxtime|absoluteFrequencySSB|dl_carrierBandwidth|GNB_IPV4_ADDRESS_FOR_NG_AMF|GNB_IPV4_ADDRESS_FOR_NGU)[[:space:]]*=' "$CONF"
```

Check the following settings (among the output):

| Setting | Expected file value |
| --- | --- |
| `sdr_addrs` | `"addr=192.168.30.2"` |
| `min_rxtxtime` | `6` |
| `prach_dtx_threshold` | `150` |
| `max_rxgain` | `110` |
| `dl_carrierBandwidth` | `51` |
| `absoluteFrequencySSB` | `636672` |
| gNB N2/N3 address | `192.168.70.129/26` |

The gNB launch command in Step 5 intentionally overrides the file's `max_rxgain` value of 110 with 90. Do not change the file or launch arguments for this baseline unless instructed by the workshop operator.

## Step 4 — Start the OAI 5G Core

The 5G Core must be running before starting the gNB and UE. It handles network access, authentication, PDU session establishment and user data forwarding.

### 4.1 Start the core — gNB-T1

```bash
cd /opt/oai-cn5g && docker compose up -d
```

The `-d` option starts the core containers in the background. This allows the gNB to be launched from the same terminal once the core is ready.

### 4.2 Verify core services — gNB-T1

```bash
cd /opt/oai-cn5g && docker compose ps
```

Wait for the required services, including `oai-amf`, `oai-smf`, `oai-upf` and `oai-ext-dn`, to be running. Services with configured health checks should be healthy. Also check the authentication, subscriber database and other services required by the supplied Compose deployment.

If any services are restarting or unhealthy, inspect the logs before starting the gNB:

```bash
cd /opt/oai-cn5g && docker compose logs --tail=80
```

### 4.3 Verify the gNB core-facing interface — gNB-T2

Open a second terminal on the gNB desktop.

```bash
ip -br addr show oai-cn5g
docker inspect oai-amf --format='{{range $name, $net := .NetworkSettings.Networks}}{{printf "%s: %s\n" $name $net.IPAddress}}{{end}}'
ip route get 192.168.70.132
```

Verify that the gNB interface and AMF address match the settings in Step 3. The expected gNB IPv4 is `192.168.70.129/26` and the AMF IPv4 is `192.168.70.132`. If the named interface is absent or the addresses differ, consult the testbed operator rather than guessing replacement addresses.

### 4.4 Verify and prepare the external DN packages — gNB-T2

Now that the core is running, check the utilities inside the `oai-ext-dn` container, before starting the gNB or UE:

```bash
docker exec oai-ext-dn sh -c 'command -v iperf3; command -v ps; command -v ss'
docker exec oai-ext-dn iperf3 --version
```

If any of these tools are missing, and the workshop operator permits package installation in the Debian/Ubuntu-based DN container, run:

```bash
docker exec -u 0 oai-ext-dn apt-get update
docker exec -u 0 oai-ext-dn apt-get install -y iperf3 procps iproute2
```

Verify again:

```bash
docker exec oai-ext-dn sh -c 'command -v iperf3; command -v ps; command -v ss'
docker exec oai-ext-dn iperf3 --version
```

If the DN image has no `apt-get`, lacks package repository access, or installation is not permitted, contact the operator for a prepared DN image. Do not install these packages on an unrelated host. Do not start an additional iperf3 server yet; Step 8 checks and reuses an existing server if available.

**Checkpoint:** The core services are running, the gNB has a valid path to the AMF, and the DN traffic-generation and diagnostic tools are available.

## Step 5 — Start the OAI gNB

The gNB starts the base station software, initializes its USRP X310, connects to the 5G core over N2 and begins transmitting the 5G NR synchronization signals.

In **gNB-T1**, create a local results directory for the gNB log:

```bash
mkdir -p "$HOME/oai-baseline-results"
```

Choose **one** launch command below. Both use the same baseline configuration and parameters. Leave the process running for the remainder of the experiment.

### Option A — Without XForms scope (recommended for baseline)

```bash
cd /opt/openairinterface5g/cmake_targets/ran_build/build && \
  sudo stdbuf -oL -eL ./nr-softmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf \
  --usrp-tx-thread-config 0 -E --continuous-tx \
  '--gNBs.[0].min_rxtxtime' 6 '--RUs.[0].max_rxgain' 90 \
  2>&1 | tee "$HOME/oai-baseline-results/gnb.log"
```

### Option B — With XForms scope (optional visualization)

```bash
cd /opt/openairinterface5g/cmake_targets/ran_build/build && \
  sudo stdbuf -oL -eL ./nr-softmodem -d \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf \
  --usrp-tx-thread-config 0 -E --continuous-tx \
  '--gNBs.[0].min_rxtxtime' 6 '--RUs.[0].max_rxgain' 90 \
  2>&1 | tee "$HOME/oai-baseline-results/gnb.log"
```

The `-d` option enables the XForms scope when supported by the installed OAI build. The scope can help visualize radio-layer measurements; it is not required for connectivity. Use the headless command if the display is unavailable.

### What the gNB command does

| Argument | Purpose |
| --- | --- |
| `-O` | Loads the supplied gNB configuration. |
| `--usrp-tx-thread-config 0` | Selects the workshop's USRP TX threading configuration. |
| `-E` | Uses the OAI three-quarter sampling option for this build/configuration. |
| `--continuous-tx` | Enables continuous TX operation in the radio processing path. |
| `--gNBs.[0].min_rxtxtime 6` | Sets the minimum RX/TX timing parameter for scheduling. |
| `--RUs.[0].max_rxgain 90` | Overrides the gNB receive gain setting in `x310.conf` for this run. |
| `stdbuf -oL -eL` and `tee` | Show terminal logs while saving them to a file. |

### Verify gNB startup

Watch the logs in gNB-T1. Look for the following indicators (exact wording may vary by OAI build):

- Successful UHD initialization of the assigned X310 at `192.168.30.2`.
- `Received NGSetupResponse from AMF` (or equivalent successful NG setup indication).
- Advancing `Frame.Slot` values or periodic MAC statistics, indicating ongoing radio processing.
- No persistent fatal errors or radio streaming failures.

Optional check in **gNB-T2**:

```bash
grep -Ei 'NGSetupResponse|NG.?Setup|Frame\.Slot|Actual RX gain' "$HOME/oai-baseline-results/gnb.log" | tail -20
```

**Checkpoint:** The gNB is connected to the core and is running. Do not start the UE until this is confirmed. A successful NG setup alone does not prove that a UE is attached.

## Step 6 — Start the OAI UE

The UE uses its own X310 to detect the gNB signal, synchronize with the cell, perform random access, register with the core and obtain an IP address.

In **UE-T1**, create the results directory:

```bash
mkdir -p "$HOME/oai-baseline-results"
```

Choose **one** of the following commands. Leave the UE running after successful registration.

### Option A — Without XForms scope (recommended for baseline)

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build && \
  ./nr-uesoftmodem -r 51 --numerology 1 --band 78 \
  -C 3550080000 --ssb 186 --ue-fo-compensation -E \
  --usrp-args "addr=192.168.40.2" \
  --uicc0.imsi 001010000000001 --ue-rxgain 100 \
  2>&1 | tee "$HOME/oai-baseline-results/ue.log"
```

### Option B — With XForms scope (optional visualization)

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build && \
  ./nr-uesoftmodem -d -r 51 --numerology 1 --band 78 \
  -C 3550080000 --ssb 186 --ue-fo-compensation -E \
  --usrp-args "addr=192.168.40.2" \
  --uicc0.imsi 001010000000001 --ue-rxgain 100 \
  2>&1 | tee "$HOME/oai-baseline-results/ue.log"
```

### What the UE command does

| Argument | Purpose |
| --- | --- |
| `-r 51` | Configures 51 resource blocks. |
| `--numerology 1` | Selects 30 kHz subcarrier spacing. |
| `--band 78` | Selects NR band n78. |
| `-C 3550080000` | Configures the UE carrier frequency in Hz. |
| `--ssb 186` | Configures the SSB offset for synchronization. |
| `--ue-fo-compensation` | Enables UE frequency-offset compensation. |
| `-E` | Matches the gNB sampling configuration. |
| `--usrp-args` | Selects the UE's assigned X310. |
| `--uicc0.imsi` | Sets the UE's preconfigured subscriber identity. |
| `--ue-rxgain 100` | Sets the baseline UE receive gain parameter. |

### Verify the UE connection stages

| Stage | What happens | Indicators to look for |
| --- | --- | --- |
| 1. Cell synchronization | UE finds the gNB and aligns timing/frequency. | `Initial sync successful` or `UE synchronized` |
| 2. System information | UE decodes cell information needed for access. | `SIB1 decoded` |
| 3. Random access | UE sends a PRACH preamble and completes the access procedure. | PRACH followed by successful random access; PRACH scheduling alone is not success. |
| 4. RRC establishment | UE and gNB establish the radio control connection. | RRC setup/connected indication |
| 5. Registration | The core authenticates and accepts the UE. | `Registration Accept` or equivalent registration success |
| 6. PDU session | The core establishes a data session and assigns the UE an IP address. | `PDU Session Establishment Accept` and an IPv4 address on `oaitun_ue1` |

The exact messages vary by build; use the actual tunnel and end-to-end ping in Step 7 as the decisive user-plane checks.

Optional check in **UE-T2** (open a second terminal on the UE desktop):

```bash
grep -Ei 'sync successful|UE synchronized|SIB1|random access|RRCSetup|Registration Accept|PDU Session Establishment Accept|oaitun_ue1' "$HOME/oai-baseline-results/ue.log" | tail -30
```

**Checkpoint:** UE registration and PDU session establishment succeed. Keep both softmodems running. Do not start a second UE instance.

## Step 7 — Verify the PDU session and IP connectivity

Keep the gNB and UE softmodems running in **gNB-T1** and **UE-T1**. Open a separate terminal on each desktop for the following checks. Perform all checks manually; no shell variables need to be configured.

### 7.1 Check the UE network interfaces — UE-T2

```bash
ip a
```

Find the interface named `oaitun_ue1` and note its IPv4 address. For example:

```text
oaitun_ue1: ...
    inet 10.0.0.2/24 ...
```

In this example, the UE IP address is `10.0.0.2`. Your assigned address may be different (for example, `10.0.0.3`). Use the actual address shown by `ip a`, without the `/24` suffix, in all subsequent commands.

If `oaitun_ue1` is missing or has no IPv4 address, return to Step 6 and check whether the PDU session was established. An interface state of `UNKNOWN` is not by itself an error for a virtual tunnel.

### 7.2 Find the external data network IP address — gNB-T2

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn
```

Example output:

```text
192.168.70.135
```

Note the DN IP address manually. If more than one network is attached and this command produces concatenated addresses, use the following command to display them separately and confirm the correct UPF-facing data-network address with the operator:

```bash
docker inspect oai-ext-dn --format='{{range $name, $net := .NetworkSettings.Networks}}{{printf "%s: %s\n" $name $net.IPAddress}}{{end}}'
```

### 7.3 Verify routing through the 5G tunnel — UE-T2

Using the UE and DN addresses obtained above, run:

```bash
ip route get 192.168.70.135 from 10.0.0.2
```

The route should contain `dev oaitun_ue1`. This confirms that Linux selects the UE tunnel for traffic from the PDU session address to the DN.

> [!IMPORTANT]
> All commands from this point use `10.0.0.2` as the example UE IP, `192.168.70.135` as the example DN IP, and port `5201`. Replace these values manually in each command if your actual IP addresses or server port are different. Do not use the pod's management IP as the UE IP.

If the route does not use `oaitun_ue1`, check the policy routing rules:

```bash
ip -4 rule show
ip -4 route show table all
```

Do not proceed with throughput testing until the correct tunnel path is verified. Ask the workshop operator for help if the route is missing or selects another interface. Do not change the pod's default route.

### 7.4 Test end-to-end IP connectivity — UE-T2

Send five ping packets through the UE's 5G tunnel:

```bash
ping -c 5 -I oaitun_ue1 192.168.70.135
```

If successful, run a longer baseline ping test:

```bash
ping -c 20 -I oaitun_ue1 192.168.70.135
```

Record the packet loss and minimum, average and maximum round-trip time (RTT). RTT measures the complete round trip to the DN and back, not one-way radio latency.

**Checkpoint:** The UE has an IPv4 address on `oaitun_ue1`, the source-specific route selects that interface, and the DN responds to the tunnel-bound ping. This verifies end-to-end 5G user-plane connectivity.

## Step 8 — Prepare the iperf3 server and client

The `iperf3` server runs inside the external data network container (`oai-ext-dn`) on the gNB side. The client runs on the UE side and binds to the UE PDU session IP address. The same server supports both TCP and UDP, in both uplink and downlink directions.

### 8.1 Start or verify the iperf3 server — gNB-T3 / gNB-T2

Open a third terminal on the gNB desktop (**gNB-T3**) and attempt to start the iperf3 server:

```bash
docker exec -it oai-ext-dn iperf3 -s
```

If successful, the server listens on the default TCP port `5201`. Leave this terminal running.

If the command reports `Address already in use`, an existing server may already be listening. Open or switch to **gNB-T2** and check the existing processes:

```bash
docker exec -it oai-ext-dn ps aux | grep iperf3
```

In the reference experiment, the server was already running in daemon mode (`iperf3 -s -D`, PID 11). This is an example of an existing process, not a command you need to run again. The actual PID may differ.

Verify the TCP listening port in **gNB-T2**:

```bash
docker exec -it oai-ext-dn ss -lntp | grep iperf3
```

Confirm that `iperf3` is listening on TCP port `5201`. If the existing server is available for your experiment, reuse it; there is no need to start another one. Do not terminate an existing daemon or another participant's process.

If port `5201` is occupied by an unrelated process or the existing server is busy with another experiment, ask the operator before using another port. For example, an approved alternative is:

```bash
docker exec -it oai-ext-dn iperf3 -s -p 5202
```

If you use this alternative, manually replace `5201` with `5202` in every subsequent iperf3 client command. Keep any foreground server that you start running until the tests finish.

### 8.2 Verify the external DN address — gNB-T2

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn
```

Confirm that the address matches the one you recorded in Step 7. For the reference experiment, this was `192.168.70.135`.

### 8.3 Check iperf3 on the UE — UE-T2

```bash
iperf3 --version
```

The required UE tools were installed and verified in Step 1.1, and the DN tools in Step 4.4. If a command is unexpectedly unavailable, stop the traffic tests and consult the operator before modifying the running experiment.

### 8.4 Confirm the final experiment configuration

| Parameter | Reference value |
| --- | --- |
| UE tunnel interface | `oaitun_ue1` |
| UE IPv4 address | `10.0.0.2` |
| External DN container | `oai-ext-dn` |
| DN IPv4 address | `192.168.70.135` |
| iperf3 server port | `5201` |

```text
UE (10.0.0.2) <--> OAI 5G user plane (gNB / UPF) <--> DN (192.168.70.135:5201)
```

Use your actual runtime values if they differ. Proceed to Step 9 only when the route and ping checks in Step 7 succeed and the DN server is listening on the selected port.

## Step 9 — Measure TCP throughput

Run the following commands in **UE-T2**, one at a time. Manually replace the example UE IP, DN IP and port if your actual values differ. Wait for the test to finish before running the next one. Keep both softmodems and the DN iperf3 server running. The 30-second durations are workshop measurement defaults, not an OAI requirement.

### 9.1 TCP uplink — UE to external DN

```bash
iperf3 -c 192.168.70.135 -B 10.0.0.2 -p 5201 -t 30 -i 1
```

Traffic direction:

```text
UE (TCP sender) → gNB → UPF → DN (TCP receiver)
```

Record the final **receiver** bitrate in Mbit/s and the **sender** retransmission count, if shown. The receiver bitrate is the delivered application-layer throughput.

### 9.2 TCP downlink — external DN to UE

```bash
iperf3 -c 192.168.70.135 -B 10.0.0.2 -p 5201 -t 30 -i 1 -R
```

Traffic direction:

```text
DN (TCP sender) → UPF → gNB → UE (TCP receiver)
```

`-R` means reverse mode: the UE remains the client, but the DN sends the test data to the UE. The resulting throughput is downlink, not uplink.

### TCP command options

| Option | Meaning |
| --- | --- |
| `-c` | Connects to the DN iperf3 server. |
| `-p` | Selects the server port. |
| `-B` | Binds the client's local socket address to the UE's PDU session IPv4. |
| `-R` | Reverses the direction so the server sends the test traffic. |
| `-t 30` | Runs the test for 30 seconds. |
| `-i 1` | Prints intermediate statistics every second. |

**Checkpoint:** Both tests complete and display sender/receiver summaries with nonzero delivered throughput. Throughput can fluctuate with RF conditions, TDD allocation, retransmissions and host processing; there is no fixed minimum throughput claimed by this baseline.

## Step 10 — Measure UDP throughput, jitter and packet loss

Unlike TCP, UDP does not retransmit lost application datagrams or automatically reduce the offered rate to match the path capacity. Start with a modest offered load of 1 Mbit/s to characterize the baseline. The 1000-byte datagram payload is chosen as a conservative starting size to reduce fragmentation risk.

### 10.1 Verify the iperf3 server — gNB side (gNB-T2 / gNB-T3)

Reuse the same iperf3 server from Step 8. No separate UDP server is required. Check the running process and TCP control port:

```bash
docker exec -it oai-ext-dn ps aux | grep iperf3
```

```bash
docker exec -it oai-ext-dn ss -lntp | grep iperf3
```

Confirm that the server is listening on port `5201`. If it is not running and the port is free, start it in **gNB-T3** and leave the terminal open:

```bash
docker exec -it oai-ext-dn iperf3 -s
```

UDP tests still use a TCP control connection to the iperf3 server; do not add `-u` to the server command. The UDP data sockets are created during the test.

Confirm the external DN IP address in **gNB-T2**:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn
```

### 10.2 Verify the UE interface and route — UE side (UE-T2)

```bash
ip a
```

Find the IPv4 address of `oaitun_ue1` (example: `10.0.0.2`), then verify the route using the actual UE and DN addresses:

```bash
ip route get 192.168.70.135 from 10.0.0.2
```

Proceed only if the route uses `dev oaitun_ue1`. Run each UDP test separately in **UE-T2**. Manually replace the example UE IP, DN IP and port if your actual values differ (for example, port `5202` if that is the server you started in Step 8). No shell variables are required.

### 10.3 UDP uplink at 1 Mbit/s

```bash
iperf3 -c 192.168.70.135 -B 10.0.0.2 -p 5201 -u -b 1M -l 1000 -t 30 -i 1
```

Traffic direction: UE (UDP sender) → gNB → UPF → DN (UDP receiver).

### 10.4 UDP downlink at 1 Mbit/s

```bash
iperf3 -c 192.168.70.135 -B 10.0.0.2 -p 5201 -u -R -b 1M -l 1000 -t 30 -i 1
```

Traffic direction: DN (UDP sender) → UPF → gNB → UE (UDP receiver). The `-R` flag reverses the data direction.

### 10.5 Optional controlled-load experiment: increase to 2 Mbit/s

If the 1 Mbit/s tests complete successfully, repeat at 2 Mbit/s. Keep all radio settings unchanged so that the offered traffic rate is the only intentionally changed experimental variable.

**UDP uplink:**

```bash
iperf3 -c 192.168.70.135 -B 10.0.0.2 -p 5201 -u -b 2M -l 1000 -t 30 -i 1
```

**UDP downlink:**

```bash
iperf3 -c 192.168.70.135 -B 10.0.0.2 -p 5201 -u -R -b 2M -l 1000 -t 30 -i 1
```

| Additional option | Meaning |
| --- | --- |
| `-u` | Generates UDP traffic instead of TCP. |
| `-b 1M` / `-b 2M` | Sets the target sending bitrate to 1 / 2 Mbit/s. |
| `-l 1000` | Sets the UDP application datagram payload length to 1000 bytes. |

### 10.6 Observe and record the UDP results

If you started the server in the foreground, observe its output in **gNB-T3** during each test. If the server is already running as a daemon, use the final summaries printed in **UE-T2**; do not restart the daemon just to see its output.

For each test, read the final **receiver** summary to record:

- **Received bitrate:** actual delivered UDP throughput in Mbit/s.
- **Jitter:** variation in packet arrival timing, in milliseconds; it is not RTT or absolute latency.
- **Lost/total datagrams and loss percentage:** how many UDP datagrams did not reach the receiver.

The sender's target rate is not the same as the receiver's measured throughput. For example, a 1 Mbit/s offered load with 0.9 Mbit/s received and nonzero loss may indicate that some traffic was not delivered. Higher offered load does not necessarily produce higher delivered throughput.

**Checkpoint:** UDP tests complete in both directions and the receiver summaries report bitrate, jitter and packet loss. Record any losses rather than hiding unsuccessful measurements.

## Step 11 — Save and interpret experiment results

### 11.1 Confirm connectivity after traffic tests — UE-T2

```bash
ping -c 5 -I oaitun_ue1 192.168.70.135
```

This verifies that the PDU session is still usable after throughput testing.

### 11.2 Save the terminal results manually — UE-T2

Copy the ping and iperf3 output from the UE terminal into a text file or the measurement table below. Save the output of each test before starting the next one, including both the sender and receiver summaries. You can create a directory for the result files using:

```bash
mkdir -p ~/oai-baseline-results/traffic
```

Use your preferred text editor to save the outputs in that directory, with descriptive names such as `ping-baseline.txt`, `tcp-uplink.txt`, `tcp-downlink.txt`, `udp-uplink-1M.txt` and `udp-downlink-1M.txt`. Record the actual UE IP, DN IP and port used in each experiment.

If a test does not contain its final summary, check for an error or interrupted run. Do not interpret an incomplete result as a valid zero-throughput measurement.

### 11.3 Record the measurements

Fill this table using your actual terminal output. Use a dash for metrics not reported by that test.

| Test | Offered load | Receiver throughput (Mbit/s) | RTT average (ms) | Jitter (ms) | Loss (%) | TCP retransmissions |
| --- | --- | --- | --- | --- | --- | --- |
| Ping baseline (20 packets) | — | — | | — | | — |
| TCP uplink | TCP-controlled | | — | — | — | |
| TCP downlink | TCP-controlled | | — | — | — | |
| UDP uplink | 1 Mbit/s | | — | | | — |
| UDP downlink | 1 Mbit/s | | — | | | — |
| UDP uplink (optional) | 2 Mbit/s | | — | | | — |
| UDP downlink (optional) | 2 Mbit/s | | — | | | — |

For repeatable research measurements, repeat the same test three times (or more) using identical settings and record each trial separately. Save each complete run in a separately named folder or use distinct filenames so that previous results are not overwritten. Record the actual image/build versions, radio assignments, gain settings and experimental conditions. Compare average results and variability rather than selecting only the best interval.

### 11.4 Preserve configuration and core logs — gNB-T2

```bash
mkdir -p "$HOME/oai-baseline-results"
cp /opt/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/x310.conf \
  "$HOME/oai-baseline-results/x310.conf"
cd /opt/oai-cn5g && docker compose ps > "$HOME/oai-baseline-results/core-status.txt"
cd /opt/oai-cn5g && docker compose logs --no-color --tail=300 > "$HOME/oai-baseline-results/core.log"
```

The gNB and UE softmodem logs are being written to `~/oai-baseline-results/gnb.log` and `~/oai-baseline-results/ue.log` on their respective pods. The ping and throughput outputs are saved manually in the UE results directory as described in Step 11.2.

### 11.5 Save results to your persistent workspace

Copy the `oai-baseline-results` directory from **each** pod to your designated UnionLabs persistent workspace, or download the result files to your local computer using the available workshop file-transfer method. Do not assume that a container's home directory will persist after releasing the pod.

Optional: after stopping the softmodems in Step 12, package each pod's local results into a single archive by running this command separately in gNB-T2 and UE-T2:

```bash
tar -czf ~/oai-baseline-results.tar.gz -C ~ oai-baseline-results
ls -lh ~/oai-baseline-results.tar.gz
```

Save the archives from each pod with different filenames (for example, `gnb-results.tar.gz` and `ue-results.tar.gz`) before releasing the pods. Rename or move any earlier archive before repeating this command so it is not overwritten. Review logs for subscriber information and testbed-specific network details before publishing them to a public repository. Do not commit private authentication material or participant data.

### 11.6 Understand what the baseline demonstrates

- Successful cell synchronization shows the UE can receive and detect the gNB signal.
- Successful registration shows that the radio control connection and core subscriber access procedure are functioning.
- A PDU session and successful tunnel-bound ping show that the end-to-end user plane is operational.
- TCP throughput shows delivered reliable data performance in each direction; UDP throughput, jitter and loss show how the network responds to a controlled offered load.
- Uplink and downlink performance may differ because of TDD slot allocation, RF conditions, scheduling and host/radio processing. These application measurements alone do not determine the specific cause of a performance limitation.

## Step 12 — Stop the experiment and release resources

After collecting the results, stop the processes in the following order. Do not release either pod before saving its results.

1. **UE-T2:** Ensure that all iperf3 client tests have completed. If a client is still running, press **Ctrl+C**.
2. **gNB-T3:** If you started a foreground iperf3 server, press **Ctrl+C** to stop it. If you reused the existing daemon, leave it running. Do not stop unrelated server processes.
3. **UE-T1:** Press **Ctrl+C** to stop `nr-uesoftmodem` and release its radio.
4. **gNB-T1:** Press **Ctrl+C** to stop `nr-softmodem` and release the gNB radio.
5. **gNB-T2:** If you started a dedicated core for your experiment, stop it using the command below. Do not stop a shared core or remove shared volumes.

```bash
cd /opt/oai-cn5g && docker compose down
```

Verify that your dedicated core has stopped:

```bash
cd /opt/oai-cn5g && docker compose ps
```

6. Save or archive the final logs from both pods as described in Step 11.
7. Return to the UnionLabs portal and release/disconnect your UE and gNB experiment sessions using the available session controls. Verify that the sessions are no longer active.

> Do not use `docker compose down -v`, global process-kill commands, or host network reconfiguration as part of normal cleanup. Those actions may remove persistent data or interfere with other experiments.

## Troubleshooting

Use the following checks in order. Preserve the baseline settings until you have identified the failing stage.

| Symptom | Likely area to inspect | Recommended action |
| --- | --- | --- |
| Container fails to start | UnionLabs session or image assignment | Verify the server is online and the correct image/tag is selected. Contact the operator if the session remains pending. |
| X310 not detected or UHD initialization fails | Radio assignment, Ethernet link, another process using the SDR | Confirm the expected IP and serial in Step 2; ask the operator to check link/ownership. |
| Core service unhealthy | Core dependency, database or container networking | Run `docker compose ps` and inspect service logs; do not start the gNB until resolved. |
| No NG setup response | gNB-to-AMF N2 connection | Verify the gNB interface/address, AMF address, core logs and SCTP reachability/configuration. |
| Repeated synchronization failures | Frequency, RF connection or signal quality | Verify the exact UE carrier frequency, band, SSB offset, sample configuration and correct radio; ask the operator to check RF levels. |
| SIB1 decoded but PRACH/RRC fails | Uplink reception or random access | Inspect gNB/UE logs, `min_rxtxtime`, PRACH detection and effective RX gain. Do not randomly change gain or thresholds. |
| Registration rejected | Subscriber/core configuration | Confirm IMSI `001010000000001`, PLMN `001/01`, test subscriber credentials and core authentication logs with the operator. |
| No `oaitun_ue1` or no IPv4 | PDU session not established or insufficient privileges | Verify NAS/PDU session logs and UE container tunnel permissions. |
| Tunnel exists but DN ping fails | Source routing, UPF/DN path or RF user plane | Confirm actual DN address, UE source-specific route, UPF state and radio stability. |
| iperf3 connection refused | Server not listening or wrong port | Check the DN process and listening port in gNB-T2 as described in Step 8; use the same port in UE-T2. |
| UDP test cannot connect | iperf3 TCP control or UDP path unavailable | Verify the server, TCP control connection, port and allowed traffic in the testbed. |
| TCP/UDP throughput intermittent or low | RF link, scheduler, host processing or transport | Check both softmodem logs for RF/PHY errors, repeat at a lower UDP rate and preserve the logs. |
| XForms window unavailable | Graphical display or build support | Stop that softmodem instance and use the corresponding command without `-d`. |

### Core diagnostics — gNB-T2

```bash
cd /opt/oai-cn5g && docker compose ps
docker logs --tail 80 oai-amf
docker logs --tail 80 oai-smf
docker logs --tail 80 oai-upf
ip -br addr show oai-cn5g
```

### gNB radio and connection logs — gNB-T2

```bash
grep -Ei 'error|fatal|overflow|underflow|late|PRACH|NGSetup|Actual RX gain' \
  "$HOME/oai-baseline-results/gnb.log" | tail -40
```

### UE synchronization and session logs — UE-T2

```bash
grep -Ei 'error|fatal|sync|SIB1|PRACH|RRC|Registration|PDU Session' \
  "$HOME/oai-baseline-results/ue.log" | tail -40
```

### UE routing diagnostics — UE-T2

```bash
ip -br addr show oaitun_ue1
ip -4 rule show
ip -4 route show table all
ip route get 192.168.70.135 from 10.0.0.2
```

Replace the example addresses with your actual DN and UE IPs. If the UE uses a different source-specific routing table, inspect the actual rules rather than assuming a fixed table number. Do not manually change routes in a shared or managed pod without operator approval.

### Restarting after a failed run

Stop the UE first and then the gNB if a radio/configuration restart is required. Confirm the correct baseline configuration and core health, restart the gNB, wait for NG setup, then restart the UE. Manually recheck the DN address, UE tunnel address and iperf3 listening port, then use the actual values in the traffic commands. Restart the dedicated core only if necessary and authorized.

## Completion checklist

- [ ] Both UnionLabs pods are running on the correct servers.
- [ ] Required gNB and UE packages are verified before radio startup; DN packages are verified after core startup.
- [ ] Two distinct X310 radios are verified and assigned correctly.
- [ ] The supplied `x310.conf` is installed and checked.
- [ ] The 5G core services are running and ready.
- [ ] The gNB initializes its radio and completes NG setup with the AMF.
- [ ] The UE synchronizes, performs random access and registers with the core.
- [ ] The UE establishes a PDU session and has an IPv4 address on `oaitun_ue1`.
- [ ] The source-specific route and tunnel-bound ping verify the 5G user plane.
- [ ] TCP uplink and downlink tests complete and results are recorded.
- [ ] UDP uplink and downlink tests at 1 Mbit/s complete and results are recorded.
- [ ] Final connectivity check succeeds and logs/configuration are saved.
- [ ] Softmodems, dedicated core and experiment sessions are safely stopped/released.

Once these checks pass, the OAI 5G NR SA baseline is established and characterized. It can serve as the reference for subsequent monitoring, RAN-control and wireless research experiments.

## References

- [OpenAirInterface RAN](https://openairinterface.org/ran/)
- [OpenAirInterface Core Network](https://openairinterface.org/core-network/)
- [ESnet iperf3 — command reference](https://software.es.net/iperf/invoking.html)
- [Workshop gNB configuration — x310.conf](./x310.conf)

The container assignments, configuration and softmodem launch arguments are taken from the supplied workshop gNB and UE quick guides. The ping and throughput measurement procedure, logging, checkpoints and troubleshooting extend those guides. The example addresses and output are illustrative; follow the runtime checks on your assigned testbed.
