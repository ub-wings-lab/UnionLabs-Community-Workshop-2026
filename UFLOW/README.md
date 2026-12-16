# Inter- and Intra-Testbed Pod-to-Pod Communication

**UnionLabs Workshop | UFlow SDK Hands-on Session**

## Overview

Wireless experiments often involve multiple devices and applications running on different edge servers or testbeds. For example, one pod may collect radio measurements from a USRP, another may process the measurements, and a third may run a machine learning model. These applications need a way to exchange data even when they are hosted on different networks.

UFlow provides programmable pod-to-pod communication within UnionLabs. Each participating pod receives a virtual IP (VIP) through the platform. Experimenters can use these addresses and the Python SDK to exchange data using TCP, UDP or QUIC without manually configuring the underlying inter-testbed network.

The objective of this session is to explore this connectivity, understand how network settings affect communication, and build a small distributed data-streaming application. This is particularly useful for wireless researchers working on distributed signal processing, cooperative sensing, remote inference and real-time experiment monitoring.

## 1. Getting started

### 1.1. Prepare the experiment environment

1. Log in to UnionLabs using your workshop account.
2. Select an authorized testbed and launch an experiment container with UFlow support.
3. Launch a second container on the same testbed for the intra-testbed experiment. For the inter-testbed experiment, launch a container on another authorized testbed instead.
4. Open the terminal inside each running pod. For the mesh experiment, launch a third pod.

<!-- Add screenshot: UnionLabs container selection and running pods. -->

The workshop uses the following example topology. Replace all example VIPs with the addresses assigned to your own pods.

| Pod | Example VIP | Location |
| --- | --- | --- |
| A | `100.64.0.10` | Testbed 1 |
| B | `100.64.0.13` | Testbed 1 (intra) or Testbed 2 (inter) |
| C | `100.64.0.14` | Either authorized testbed |

```mermaid
flowchart LR
    subgraph T1[Testbed 1]
        A[Pod A]
        B[Pod B - intra-testbed]
    end
    subgraph T2[Testbed 2]
        C[Pod C]
    end
    A <-->|UFlow| B
    A <-->|UFlow| C
    B <-->|UFlow| C
```

The diagram shows logical application connectivity, not dedicated physical links or a direct peer-to-peer relay topology.

### 1.2. Install and verify the SDK

**Download the UFLOW SDK from the git repo, which is a ZIP file then extract inside your workspace Folder**. 

Run the following commands in **each pod**. The workshop assumes the instructor has placed the extracted SDK in `/workspace/UFLOW_SDK`. If it is elsewhere, change the directory accordingly. Python 3.10 or newer is required.

```bash
cd /workspace/UFLOW_SDK
python3 -m pip install '.[quic]'
```

If Python reports an externally managed environment, use a virtual environment instead:

```bash
python3 -m venv ~/uflow-env
source ~/uflow-env/bin/activate
python3 -m pip install '.[quic]'
```

Activate that environment in every new terminal used for this workshop.

```bash
python3 -c 'import unionlabs; print(unionlabs.__version__); print(unionlabs.current_session()); print(unionlabs.capabilities())'
```

Record `virtual_ip`, `session_id` and `testbed_id` for each pod. The supplied SDK version is `0.3.0rc1`. A recreated pod may have a different session ID or VIP. Do not reuse stale addresses.

### 1.3. Launch the UFlow console

On each pod:

```bash
cd /workspace/UFLOW_SDK
python3 unionlabs_console.py
```

Resize the terminal to at least 85 columns by 28 rows. The console checks for missing dependencies; installation may require internet access and administrator privileges. Ask the instructor if installation fails.

<!-- Add screenshot: UFlow console main screen. -->

| Key | Action |
| --- | --- |
| Up / Down | Select a parameter |
| Enter | Edit a value or cycle a choice |
| Ctrl+U | Clear an editable field |
| F5 | Start networking |
| F6 | Stop networking before changing parameters |
| Tab, then type and Enter | Send a message |
| F7 / F8 | Export / import a QUIC public invitation |
| F1 or ? | Open built-in help |
| F10 | Exit the console from the main screen |

Use Fn with function keys if required. For terminal copy/paste, use Ctrl+Shift+C / Ctrl+Shift+V or the noVNC clipboard facility.

## 2. Experiment 1: TCP communication

TCP provides reliable, ordered byte-stream delivery and is useful for transferring experiment results, control messages and files.

1. On both pods, press F6 if the console is running.
2. Use the arrow keys and Enter to configure the following fields.

| Parameter | Pod A | Pod B |
| --- | --- | --- |
| Mode | both | both |
| Application protocol | tcp | tcp |
| Outbound relay | udp | udp |
| Port (same on all pods) | 9000 | 9000 |
| Destinations, comma-separated | `100.64.0.13` | `100.64.0.10` |
| Managed flow admission | False | False |

3. Press F5 on both pods.
4. On A, press Tab, type `Hello from Pod A` and press Enter.
5. Check the RX message on B and ACK with round-trip time on A.
6. Send `Hello from Pod B` in the reverse direction.
7. Repeat with pods on different testbeds and record the observed RTT.

<!-- Add screenshot: TCP RX and ACK on both pods. -->

**Expected outcome:** Both pods exchange messages. RUNNING alone only indicates that the local service started; RX and ACK confirm application-level exchange.

## 3. Experiment 2: UDP communication

UDP preserves individual datagrams and does not guarantee delivery or ordering. It is useful for time-sensitive wireless measurements where late data may be less useful than fresh data.

1. Press F6 on both pods.
2. Keep the same destinations, port and mode as Experiment 1.
3. Set `Application protocol` to `udp` and `Outbound relay` to `udp`.
4. Set `UDP app datagram ceiling` to `1200` bytes.
5. Press F5 on both pods and exchange short messages in both directions.
6. Record the RX, ACK and any timeout messages.

<!-- Add screenshot: UDP communication. -->

The console adds a message envelope, so the maximum text size is smaller than the datagram ceiling. An ACK timeout may indicate loss of either the request or its reply. Use Experiment 7 for actual datagram loss measurements.

## 4. Experiment 3: QUIC communication

QUIC provides encrypted, reliable streams over UDP. It is useful for secure application communication and exploring transport behavior across distributed testbeds.

### 4.1. Configure the endpoints

Press F6 on both pods. Set `Mode=both`, `Application protocol=quic`, `Outbound relay=udp`, and port `9000`. Keep `Auto-create QUIC server certificate` enabled and the default certificate paths and server name. Clear old destinations using Enter, Ctrl+U, Enter.

### 4.2. Exchange public invitations

1. On A, press F7 and copy the complete `ULCONSOLE1:...` token. Note its SHA256 fingerprint. Press Enter to return to the main screen.
2. On B, press F8, paste A's token and press Enter. Compare the displayed fingerprint with A's fingerprint. Type `yes` and press Enter only if they match.
3. Repeat in reverse: export B's invitation using F7 and import it on A using F8.
4. Verify that each destination list contains the other pod's current session ID.

<!-- Add screenshot: QUIC invitation export and import. -->

The invitation contains public certificate information, not the private key. Do not share private keys or disable certificate verification. Refresh invitations if sessions or certificates change.

### 4.3. Exchange messages

Press F5 on both pods. Send messages using Tab and Enter in both directions. Look for `RX QUIC` and `ACK QUIC` in the logs.

<!-- Add screenshot: successful QUIC exchange. -->

## 5. Experiment 4: Application protocol and relay transport

UFlow separates the protocol used by an application from the transport used by the underlying relay. For example, a TCP application can communicate through a UDP, TCP or QUIC relay. Changing the relay does not change the application's delivery semantics.

For each row below, stop both consoles with F6, configure the indicated application protocol and outbound relay on both, start both with F5, and exchange messages in both directions. Complete the certificate exchange from Experiment 3 for application QUIC. TCP and UDP applications do not need that exchange even when using the QUIC relay.

| Application | Relay | Intra-testbed RTT | Inter-testbed RTT | RX/ACK status |
| --- | --- | --- | --- | --- |
| TCP | UDP | | | |
| TCP | TCP | | | |
| TCP | QUIC | | | |
| UDP | UDP | | | |
| UDP | TCP | | | |
| UDP | QUIC | | | |
| QUIC | UDP | | | |
| QUIC | TCP | | | |
| QUIC | QUIC | | | |

Send several messages per combination. Record the first exchange separately from later exchanges because connection establishment may affect timing. The relay must be supported and configured by the platform; a failed relay selection should be reported, not treated as a successful test.

## 6. Experiment 5: Multi-pod mesh communication

A mesh allows an experimenter to exchange data with multiple participating pods. Here we demonstrate application-level fan-out, where one message is sent separately to every configured destination.

1. Launch Pod C and complete Section 1 on it.
2. Stop all consoles with F6 and select `Mode=both`, `Application protocol=tcp`, `Outbound relay=udp`, port `9000`.
3. Configure destinations as follows, replacing example VIPs.

| Pod | Destinations, comma-separated |
| --- | --- |
| A | `100.64.0.13,100.64.0.14` |
| B | `100.64.0.10,100.64.0.14` |
| C | `100.64.0.10,100.64.0.13` |

4. Press F5 on all three pods before sending.
5. Send `Mesh message from A` from A. Verify RX on B and C and separate ACKs on A.
6. Repeat from B and C. Then repeat with UDP.
7. For QUIC, clear destinations and import every other pod's invitation on each initiating pod (six imports for three fully connected pods). Start and repeat the test.

<!-- Add screenshot: three consoles with mesh messages. -->

This is not IP multicast, multi-hop forwarding or a wireless routing protocol. The console sends to each destination individually (up to 16 destination entries).

## 7. Experiment 6: Programmable network parameters

Return to two pods and use the same testbed pair, message size and relay for each comparison. Change one parameter at a time, stop with F6 before editing, then F5 on both pods. Record the original settings so you can restore them.

| Console field | Suggested comparison | Purpose |
| --- | --- | --- |
| Send payload Mbps (0=unlimited) | 0.5 → 1 | Application send pacing; not guaranteed throughput |
| TCP MSS (0=default) | 1100 → 800 | Request smaller TCP segments; negotiated value may differ |
| Send buffer bytes (0=default) | 262144 → 65536 | Request different socket send buffering |
| Receive buffer bytes (0=default) | 262144 → 65536 | Request different socket receive buffering |
| TCP window clamp (0=default) | 131072 → 65536 | Request a TCP receive-window limit |
| TCP congestion (blank=default) | cubic → reno | Compare kernel-supported congestion algorithms |
| IP TTL | 64 → 32 | Inner IPv4 hop limit, not a time duration |
| UDP app datagram ceiling | 1200 → 256 | Compare permitted application datagram sizes |
| I/O timeout seconds (all protocols) | 30 → 5 | Change how long an I/O operation waits |
| QUIC receive window | 1048576 → 262144 | Change QUIC flow-control limits |
| QUIC congestion control | reno → cubic | Compare application QUIC client congestion algorithms |

Use TCP-specific settings only with TCP, UDP ceiling with UDP, and QUIC settings with QUIC. The console filters protocol-specific options. Short messages may show little or no difference in throughput, buffering or congestion behavior; use sustained workloads for meaningful comparisons. Unsupported kernel settings may be rejected.

### 7.1. QUIC idle connection test

On both pods select application QUIC, set transport idle timeout to 600 seconds, PING interval to 15 seconds, handshake timeout to 30 seconds and I/O timeout to 60 seconds. Start both, exchange a message, wait two minutes and exchange another. Compare with idle timeout 60 seconds and PING interval 0, waiting at least 90 seconds. The console may reconnect on a later send, so inspect logs rather than assuming the original connection survived. Transport PINGs are not application messages.

### 7.2. Optional managed flow admission

Only perform this step if the instructor confirms managed flows are available and capacity is allocated for the exercise. Check `unionlabs.capabilities()` first. With TCP and two pods, set `Managed flow admission=True`, `Managed Mbps per direction=1`, `Managed outer payload bytes=1000`, and admission wait to 35 seconds. Start and send a message; inspect the admission result. Compare with managed admission disabled. A request may be rejected; it is not an Internet bandwidth guarantee. Keep lease renewal at its default 15 seconds; do not increase it to match transport idle timers. Stop with F6 to release resources.

<!-- Add screenshot: parameter configuration and managed flow logs. -->

## 8. Experiment 7: Network performance measurement

Exit the consoles with F10 or open separate terminals. Run these tests using the ordinary mesh; they do not inherit console relay or pacing settings. Ensure `ping` and `iperf3` are installed.

On A (replace the example address):

```bash
ping -I ul0 -c 20 100.64.0.13
```

On B, start the receiver and leave it running:

```bash
iperf3 -s -B 100.64.0.13 -p 5201
```

On A, run each test separately:

```bash
# TCP: target 500 Kbit/s for 30 seconds
iperf3 -c 100.64.0.13 -p 5201 -b 500K -t 30
# UDP: 1000-byte datagrams at 500 Kbit/s
iperf3 -c 100.64.0.13 -p 5201 -u -b 500K -l 1000 -t 30
# Reverse-direction UDP
iperf3 -c 100.64.0.13 -p 5201 -u -b 500K -l 1000 -t 30 -R
```

Save results to the persistent workspace if `/workspace` is the mounted workspace in your container:

```bash
mkdir -p /workspace/uflow-results
iperf3 -c 100.64.0.13 -p 5201 -u -b 500K -l 1000 -t 30 -J > /workspace/uflow-results/udp-result.json
```

Record ping RTT, TCP receiver bitrate and retransmissions, and UDP receiver bitrate, jitter and lost/total datagrams. Repeat on the inter-testbed pair. TCP retransmissions are not a packet-loss percentage. Stock iperf3 does not measure application QUIC; use the SDK examples below for application-level QUIC measurements. Stop the receiver with Ctrl+C.

<!-- Add screenshot: iperf3 output. -->

## 9. Experiment 8: Python socket programming with UFlow

The console is a starting point. Researchers can also use the SDK directly in their Python applications. The following standalone examples use separate ports and are not wire-compatible with the console's message format.

### 9.1. TCP echo application

Need to copy both the files in the below directory :

```bash
cd /workspace/UFLOW_SDK
```

On Pod B, create `tcp_server.py` by copying this entire command into the terminal:

```bash
cat > tcp_server.py <<'PY'
import struct
import threading
import unionlabs

LIMIT = 65536
slots = threading.BoundedSemaphore(32)


def handle(conn, peer):
    try:
        with conn:
            while True:
                try:
                    first = conn.recv(1)
                except TimeoutError:
                    continue

                if not first:
                    return

                size = struct.unpack(
                    '!I',
                    first + conn.recv_exactly(3),
                )[0]

                if not 1 <= size <= LIMIT:
                    raise ValueError('Bad frame length')

                data = conn.recv_exactly(size)
                print('RX', peer, repr(data), flush=True)

                conn.send(
                    struct.pack('!I', len(data)) + data
                )

    except (EOFError, OSError, ValueError) as exc:
        print(
            'Client ended:',
            type(exc).__name__,
            str(exc),
            flush=True,
        )

    finally:
        slots.release()


me = unionlabs.current_session()

try:
    with unionlabs.listen(
        me['virtual_ip'],
        9002,
        options=unionlabs.Options(
            timeout=60,
            accept_timeout=2,
            keepalive=True,
            tcp_keepidle=30,
            tcp_keepintvl=10,
            tcp_keepcnt=3,
        ),
    ) as server:
        print('TCP READY', me, flush=True)

        while True:
            try:
                conn, peer = server.accept()
            except TimeoutError:
                continue

            if not slots.acquire(blocking=False):
                conn.close()
                continue

            threading.Thread(
                target=handle,
                args=(conn, peer),
                daemon=True,
            ).start()

except KeyboardInterrupt:
    pass
PY
```

Run:

```bash
python3 tcp_server.py
```

On Pod A, create `tcp_client.py` by copying this entire command into the terminal:

```bash
cat > tcp_client.py <<'PY'
import argparse
import struct
import time
import unionlabs

p = argparse.ArgumentParser()
p.add_argument('--vip', required=True)
p.add_argument(
    '--relay',
    choices=['udp', 'tcp', 'quic'],
    default='udp',
)
p.add_argument('--message', default='Hello TCP')
a = p.parse_args()

payload = a.message.encode('utf-8')

if not 1 <= len(payload) <= 65536:
    p.error('Message must contain 1..65536 UTF-8 bytes')

with unionlabs.connect(
    vip=a.vip,
    port=9002,
    protocol='tcp',
    relay_transport=a.relay,
    options=unionlabs.Options(
        timeout=60,
        connect_timeout=15,
        mss=1100,
        keepalive=True,
        tcp_keepidle=30,
        tcp_keepintvl=10,
        tcp_keepcnt=3,
        tcp_user_timeout_ms=60000,
    ),
) as conn:
    started = time.monotonic()

    conn.send(
        struct.pack('!I', len(payload)) + payload
    )

    size = struct.unpack(
        '!I',
        conn.recv_exactly(4),
    )[0]

    if size != len(payload):
        raise RuntimeError('Reply size mismatch')

    reply = conn.recv_exactly(size)

    if reply != payload:
        raise RuntimeError('Reply content mismatch')

    print(
        'TCP PASS',
        round((time.monotonic() - started) * 1000, 2),
        'ms',
    )
    print('Settings:', conn.settings())
    print('Policy:', conn.policy())
    print('Stats:', conn.stats())
PY
```

Run:

```bash
python3 tcp_client.py --vip 100.64.0.13 --relay udp
```

Check the receiver output and the client reply, RTT and statistics. Repeat the client command with `--relay tcp` or `--relay quic` to compare outer transports. Stop the server with Ctrl+C before moving on.

### 9.2. UDP echo application

Need to copy both the files in the below directory :

```bash
cd /workspace/UFLOW_SDK
```

On Pod B, create `udp_server.py` by copying this entire command into the terminal:

```bash
cat > udp_server.py <<'PY'
import unionlabs

me = unionlabs.current_session()

try:
    with unionlabs.bind_udp(
        me['virtual_ip'],
        9003,
        options=unionlabs.Options(
            timeout=30,
            max_datagram_bytes=1200,
        ),
    ) as sock:
        print('UDP READY', me, flush=True)

        while True:
            try:
                data, peer = sock.recv()
            except TimeoutError:
                continue

            print('RX', peer, repr(data), flush=True)
            sock.send(
                data,
                vip=peer[0],
                port=peer[1],
            )

except KeyboardInterrupt:
    pass
PY
```

Run:

```bash
python3 udp_server.py
```

On Pod A, create `udp_client.py` by copying this entire command into the terminal:

```bash
cat > udp_client.py <<'PY'
import argparse
import time
import uuid
import unionlabs

p = argparse.ArgumentParser()
p.add_argument('--vip', required=True)
p.add_argument(
    '--relay',
    choices=['udp', 'tcp', 'quic'],
    default='udp',
)
p.add_argument('--message', default='Hello UDP')
a = p.parse_args()

payload = (
    uuid.uuid4().hex.encode()
    + b':'
    + a.message.encode('utf-8')
)

if len(payload) > 1200:
    p.error('Message plus ID must fit 1200 bytes')

with unionlabs.connect(
    vip=a.vip,
    port=9003,
    protocol='udp',
    relay_transport=a.relay,
    options=unionlabs.Options(
        timeout=5,
        max_datagram_bytes=1200,
    ),
) as sock:
    started = time.monotonic()
    sock.send(payload)

    try:
        reply, peer = sock.recv()
    except TimeoutError:
        raise SystemExit(
            'No echo: request or reply may be lost; '
            'no automatic retry'
        )

    if reply != payload:
        raise RuntimeError('Echo mismatch')

    print(
        'UDP PASS',
        peer,
        round((time.monotonic() - started) * 1000, 2),
        'ms',
    )
    print('Policy:', sock.policy())
    print('Stats:', sock.stats())
PY
```

Run:

```bash
python3 udp_client.py --vip 100.64.0.13 --relay udp
```

Check the receiver output and the client reply, RTT and statistics. Repeat the client command with `--relay tcp` or `--relay quic` to compare outer transports. Stop the server with Ctrl+C before moving on.

### 9.3. QUIC echo application

Complete the public invitation exchange in Section 4 first, using the same Linux user and default certificate paths. Stop the consoles before running these scripts.

Need to copy both the files in the below directory :

```bash
cd /workspace/UFLOW_SDK
```

On Pod B, create `quic_server.py` by copying this entire command into the terminal:

```bash
cat > quic_server.py <<'PY'
import asyncio
import struct
from pathlib import Path
import unionlabs


async def echo(stream):
    try:
        while True:
            try:
                first = await stream.recv(1)
            except TimeoutError:
                continue

            if not first:
                return

            size = struct.unpack(
                '!I',
                first + await stream.recv_exactly(3),
            )[0]

            if not 1 <= size <= 65536:
                raise ValueError('Invalid frame size')

            data = await stream.recv_exactly(size)
            print('QUIC RX', repr(data), flush=True)

            await stream.send(
                struct.pack('!I', len(data)) + data
            )

    except (
        EOFError,
        asyncio.IncompleteReadError,
        OSError,
        ValueError,
    ) as exc:
        print(
            'Stream ended:',
            type(exc).__name__,
            str(exc),
            flush=True,
        )


async def main():
    me = unionlabs.current_session()
    home = (
        Path.home()
        / '.local/share/unionlabs-console/quic'
    )

    async with unionlabs.serve_quic(
        me['virtual_ip'],
        9004,
        echo,
        certificate=str(home / 'cert.pem'),
        private_key=str(home / 'key.pem'),
        timeout=60,
        idle_timeout=600,
        receive_window=1048576,
        max_streams=32,
    ):
        print('APPLICATION QUIC READY', me, flush=True)
        await asyncio.Event().wait()


try:
    asyncio.run(main())
except KeyboardInterrupt:
    pass
PY
```

Run:

```bash
python3 quic_server.py
```

On Pod A, create `quic_client.py` by copying this entire command into the terminal:

```bash
cat > quic_client.py <<'PY'
import argparse
import asyncio
import struct
import time
from pathlib import Path
import unionlabs

p = argparse.ArgumentParser()
p.add_argument('--vip', required=True)
p.add_argument(
    '--relay',
    choices=['udp', 'tcp', 'quic'],
    default='udp',
)
p.add_argument(
    '--message',
    default='Hello application QUIC',
)
p.add_argument(
    '--idle-test',
    type=float,
    default=0,
    help=(
        'Wait this many seconds before sending; '
        'keepalive remains active'
    ),
)
a = p.parse_args()

if not 0 <= a.idle_test <= 3600:
    p.error('--idle-test must be 0..3600 seconds')

payload = a.message.encode('utf-8')

if not 1 <= len(payload) <= 65536:
    p.error('Message must contain 1..65536 UTF-8 bytes')


async def main():
    ca = (
        Path.home()
        / '.local/share/unionlabs-console/quic/trusted-peers.pem'
    )

    async with unionlabs.connect_quic(
        vip=a.vip,
        port_number=9004,
        ca_file=str(ca),
        server_name='unionlabs-demo',
        timeout=60,
        handshake_timeout=30,
        idle_timeout=600,
        keepalive_interval=15,
        receive_window=1048576,
        congestion_control='reno',
        relay_transport=a.relay,
    ) as stream:
        if a.idle_test:
            print(
                'Connected; idle test:',
                a.idle_test,
                'seconds',
                flush=True,
            )
            await asyncio.sleep(a.idle_test)

            if stream.is_closed():
                raise ConnectionError(
                    'Stream closed during idle test'
                )

        started = time.monotonic()

        await stream.send(
            struct.pack('!I', len(payload)) + payload
        )

        size = struct.unpack(
            '!I',
            await stream.recv_exactly(4),
        )[0]

        if size != len(payload):
            raise RuntimeError('Reply size mismatch')

        reply = await stream.recv_exactly(size)

        if reply != payload:
            raise RuntimeError('Reply content mismatch')

        print(
            'APPLICATION QUIC PASS',
            round((time.monotonic() - started) * 1000, 2),
            'ms',
        )
        print('Policy:', stream.policy())
        print('Stats:', stream.stats())


asyncio.run(main())
PY
```

Run:

```bash
python3 quic_client.py --vip 100.64.0.13 --relay udp
```

Check the receiver output and the client reply, RTT and statistics. Repeat the client command with `--relay tcp` or `--relay quic` to compare outer transports. Stop the server with Ctrl+C before moving on.

## 10. Experiment 9: Stream wireless experiment data to multiple pods

In this example, Pod A acts as a measurement producer and Pods B and C act as independent consumers. The producer generates synthetic signal-power and SNR values for demonstration. These are not measurements from a real radio. In a real experiment, replace the synthetic values with measurements obtained from your USRP, GNU Radio flowgraph or another application.

### 10.1. Start the receiver on B and C

Need to copy both the files in the below directory :

```bash
cd /workspace/UFLOW_SDK
```

Copy the following command on both receiver pods. It creates a TCP receiver that saves newline-delimited JSON records to a CSV file. The receiver handles one producer connection at a time and acknowledges each saved record.

```bash
cat > stream_receiver.py <<'PY'
import csv
import json
from pathlib import Path
import unionlabs

vip = unionlabs.current_session()['virtual_ip']
output = Path('received_measurements.csv')
fields = ['sequence', 'timestamp', 'power_dbm', 'snr_db']
with output.open('a', newline='') as file:
    writer = csv.DictWriter(file, fieldnames=fields)
    if file.tell() == 0:
        writer.writeheader()
    with unionlabs.listen(vip, 9010, options=unionlabs.Options(timeout=60, accept_timeout=2)) as server:
        print('Receiver ready:', vip, flush=True)
        while True:
            try:
                conn, peer = server.accept()
            except TimeoutError:
                continue
            with conn:
                pending = b''
                try:
                    while True:
                        chunk = conn.recv(4096)
                        if not chunk:
                            break
                        pending += chunk
                        while b'\n' in pending:
                            line, pending = pending.split(b'\n', 1)
                            row = json.loads(line)
                            writer.writerow(row)
                            file.flush()
                            print(peer, row, flush=True)
                            conn.send(b'OK')
                        if len(pending) > 65536:
                            raise ValueError('Record too large')
                except (OSError, ValueError) as exc:
                    print('Connection ended:', exc, flush=True)
PY
python3 stream_receiver.py
```

### 10.2. Start the producer on A

```bash
cat > stream_sender.py <<'PY'
import argparse
import json
import random
import time
from datetime import datetime, timezone
from contextlib import ExitStack
import unionlabs

parser = argparse.ArgumentParser()
parser.add_argument('peers', nargs='+')
parser.add_argument('--relay', choices=['udp', 'tcp', 'quic'], default='udp')
args = parser.parse_args()

with ExitStack() as stack:
    connections = {
        vip: stack.enter_context(unionlabs.connect(
            vip, 9010, protocol='tcp', relay_transport=args.relay,
            options=unionlabs.Options(timeout=10, bandwidth_mbps=0.5)
        )) for vip in dict.fromkeys(args.peers)
    }
    for sequence in range(1, 21):
        row = {
            'sequence': sequence,
            'timestamp': datetime.now(timezone.utc).isoformat(),
            'power_dbm': round(random.uniform(-75, -45), 2),
            'snr_db': round(random.uniform(10, 30), 2),
        }
        payload = (json.dumps(row) + '\n').encode()
        for vip, conn in connections.items():
            conn.send(payload)
            if conn.recv_exactly(2) != b'OK':
                raise RuntimeError('Unexpected acknowledgement')
            print('Acknowledged:', vip, sequence, flush=True)
        time.sleep(1)
PY
```

For a single destination:

```bash
python3 stream_sender.py 100.64.0.13
```

For multiple destinations:

```bash
python3 stream_sender.py 100.64.0.13 100.64.0.14
```

The same record is sent to each receiver. This simple demonstration uses sequential sends and stops on an error; it is not a fault-tolerant or hard real-time streaming system.

### 10.3. Inspect and save the collected data

On B and C, open a second terminal in the directory where the receiver is running:

```bash
head -n 6 received_measurements.csv
wc -l received_measurements.csv
```

A fresh file should contain 21 lines after one complete run (one header and 20 records). The file is appended on later runs. Compare sequence numbers and values on both receivers. Stop the receiver with Ctrl+C before copying the completed file.

```bash
mkdir -p /workspace/uflow-results
cp received_measurements.csv /workspace/uflow-results/received_measurements.csv
```

Use distinct output filenames per receiver if the pods share a workspace. If the persistent workspace is mounted elsewhere, use that location instead. The collected CSV can be downloaded through the available workspace/file-transfer mechanism and analyzed offline.

<!-- Add screenshot: sender, receiver and collected CSV. -->

### 10.4. Extend the experiment

- Replace synthetic measurements with actual radio measurements or processed IQ data.
- Run a processing or inference application on one receiver and a visualization application on another.
- Compare intra- and inter-testbed performance with the same workload.
- Change the relay transport using `--relay tcp` or `--relay quic` while retaining TCP application semantics.

## 11. Troubleshooting

| Issue | What to check |
| --- | --- |
| SDK import fails | Correct Python environment and local package installation |
| Session unavailable | Pod registration, current session and instructor-managed network service |
| No RX or ACK | Both listeners started, correct VIP/session, matching application protocol and port |
| QUIC certificate failure | Correct public invitation, matching fingerprint, valid certificate and expected server name |
| Unsupported setting | Protocol compatibility, kernel support and valid parameter range |
| Managed admission rejected | Platform capabilities and available allocation; ask instructor |
| Port already in use | Stop the previous application or use a different matching port |
| Console too small | Resize to at least 85 columns by 28 rows |

## 12. Wrap-up

By the end of the session, experimenters should be able to establish intra- and inter-testbed connections, exchange TCP/UDP/QUIC messages, configure relay transports and network parameters, communicate with multiple pods, measure network performance and write their own distributed data-streaming applications.

Stop consoles using F6 and F10, stop standalone servers using Ctrl+C, save results, and release experiment containers through UnionLabs when finished.

For further details, open `UNIONLABS_CONSOLE_SDK_GUIDE.html` included with the SDK or press F1 in the console.
