# Day 15 — Network Traffic Analysis & Packet Forensics with Wireshark

## 📌 Overview & Scenario
During the Wareville blackout, McSkidy's SOC recorded the final minutes of network traffic before switching to backup power, saving it as `blackout.pcapng`. The objective of this challenge is to analyze packet captures using **Wireshark**, filter out background noise with display filters, inspect decoded HTTP `Authorization` headers (Base64), follow complete HTTP streams to reconstruct attacker actions, and identify the exact request, credentials, and `User-Agent` used by **The GET Bandits** to shut down the Wareville Power Grid.

## 🛠️ Tools & Concepts Used
* **Tools:** Wireshark (`training.pcapng` and `blackout.pcapng`)
* **Display Filters:** `http`, `http.request.uri == "/login"`
* **Concepts:** Packets & IP Addressing (Source/Destination), Protocols (`HTTP`, `DNS`, `TCP`), PCAP Analysis, Packet List/Details/Bytes Panes, `Follow > HTTP Stream`, HTTP `User-Agent` Fingerprinting, HTTP Basic Authentication (`Authorization` header / Base64 decoding)

---

## 🔍 Investigation & Walkthrough

### Step 1: Practicing Wireshark Workflows (`training.pcapng`)
Opened `training.pcapng` from the `artefacts` folder to establish baseline navigation across the three Wireshark panes (Packet List, Packet Details, Packet Bytes):
* Applied the **`http`** display filter to isolate web traffic from surrounding protocols.
* Used **`Destination`** column inspection to track target hosts.
* Right-clicked an HTTP request and selected **`Follow > HTTP Stream`** to reassemble the full request/response conversation, locating the `<title>` value (`welcome`).
* Filtered specifically for login attempts:
  ```text
  http.request.uri == "/login"
  ```
* Expanded **Hypertext Transfer Protocol → Authorization → Credentials** on the accepted request, where Wireshark automatically decoded the Base64 Basic Auth header into plain text: `townhall:gingerbread`.

### Step 2: Investigating the Blackout (`blackout.pcapng`)
Opened `blackout.pcapng` in Wireshark and applied the same filtering and stream-reconstruction workflow:
* Filtered with **`http`** to isolate web requests directed at the Wareville Power Grid admin interface.
* Inspected the HTTP request headers and identified a distinctive attacker **`User-Agent`**: `GET-Bandits/1.0`.
* Located the specific endpoint requested to trigger the town-wide blackout: `/admin/blackout`.
* Expanded the **`Authorization`** header on the authenticated request to decode the compromised credentials used on the Power Grid admin page: `gridops:black0ut`.
* Followed the HTTP streams across the attacker's conversation to recover the final flag: `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What do we call a single "envelope" of data sent across a network? | `packet` |
| What piece of information acts like the "from" and "to" address on that envelope? | `IP address` |
| What is the name for a saved recording of network traffic? (Four-letter term) | `PCAP` |
| Which display filter shows only web (website) traffic? | `http` |
| In the packet list, which column tells us which computer a packet was sent to? | `Destination` |
| Using Follow HTTP Stream on the training file, what single word appears in the page title? | `welcome` |
| The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in? | `townhall:gingerbread` |
| What User-Agent is the attacker using on their requests? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials did the attacker use to log into the Wareville Power Grid admin page? | `gridops:black0ut` |
| Following the streams, what flag did you find? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Enforce HTTPS (TLS) for All Admin & Control Interfaces:** Plain HTTP transmits credentials (`Authorization: Basic`), endpoints (`/admin/blackout`), and payloads in cleartext, allowing anyone on the network path to read them directly.
* **Replace Basic Authentication with Strong Auth & MFA:** Avoid relying on static credentials in HTTP Basic Auth headers for critical infrastructure control panels; enforce Multi-Factor Authentication and session-based controls.
* **Monitor Anomalous `User-Agent` Strings & Admin Endpoints:** Create SIEM/IDS alerts for non-standard `User-Agent` signatures (e.g., `GET-Bandits/1.0`) and unauthorized requests targeting sensitive paths such as `/admin/blackout`.