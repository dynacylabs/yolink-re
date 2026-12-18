# Reverse Engineering the YoLink LoRa Ecosystem: Hardware, Firmware, and Protocol Analysis

**A technical white paper consolidating the findings of the `yolink-re` project**

Repository: [github.com/dynacylabs/yolink-re](https://github.com/dynacylabs/yolink-re)

---

## Abstract

YoLink is a consumer LoRa sensor/hub platform sold by YoSmart Inc. (FCC grantee code `2ATM7`) with no first-party local-control option for most of its product lifetime. This paper documents an independent reverse-engineering effort to determine whether the hardware could be operated without the vendor's cloud, and reports what that effort found along the way: hardware identification across four hub hardware generations and five sensor products (via FCC filing photography and physical teardown); native-code firmware analysis of ARM Cortex-M0+ (STM32L0) sensors and Xtensa (ESP32) hubs, and manual de-minification of the AArch64 (Rockchip) hub's Node.js application layer rather than native disassembly; the LoRa and HTTP application-layer protocol as implemented by the newest hub generation's embedded ChirpStack-based control plane, and empirical network tests against physical hub hardware.

Firmware analysis recovered a from-scratch AES/MD5 cryptographic implementation on the sensor side (Section 7.2), the newest hub generation's entire custom Node.js application logic via manual de-minification (Section 6.2), and a per-device-type LoRa/HTTP command protocol spanning 29 and 26 device-type handlers respectively (Section 8). Several security-relevant findings are reported and ranked by severity in Section 10, the most significant being a credential/authentication chain that, if its network reachability is confirmed, would permit unauthenticated code execution on the hub. Disclosure status for these findings is addressed once, in Section 11.2.

---

## 1. Introduction

### 1.1 Scope and Objectives

YoLink is a consumer LoRa (Long Range radio) sensor ecosystem consisting of battery-powered sensors and actuators, a network hub, and a cloud backend reachable through a mobile application and a published cloud API. The platform advertises multi-mile LoRa range and long battery life, but offered no first-party mechanism for fully local control independent of the vendor's cloud infrastructure for most of the product's lifetime.

This project set out to determine the feasibility of operating the YoLink hub and sensor hardware without a dependency on YoSmart's cloud servers. Over the course of the work, the scope expanded to a general reverse-engineering effort covering:

- Hardware identification and chip-level teardown of four hub hardware generations (five hardware revisions across them, Table 4.1) and five sensor products;
- Extraction and static analysis of firmware across three processor architectures (ARM Cortex-M0+, Xtensa, and AArch64);
- Recovery of the LoRa and HTTP application-layer protocol used between sensors, hubs, and the cloud, including the lineup's IR-blaster device type (`InfraredRemoter`, Section 8.1);
- Recovery of the newest hub generation's internal application architecture, including its embedded LoRaWAN network server;
- Empirical, hardware-based testing of hub network behavior.

### 1.2 Document Organization

Section 2 describes the methodology used throughout the project. Section 3 presents the system architecture, with a figure. Section 4 documents hardware identification findings. Sections 5–7 present firmware analysis results for each of the three hardware/processor platforms encountered, with figures for the ESP32 boot flow and the P1606 routing logic. Section 8 catalogs the recovered application-layer protocol as an opcode-presence matrix, with full per-device tables in Appendix B. Section 9 presents the full test procedures and results of empirical network-behavior testing. Section 10 ranks security-relevant findings by severity. Sections 11–13 discuss implications, disclosure, limitations, and conclusions. Appendices provide an FCC ID mapping, full device-command tables, a repository/tooling map, hardware debug-pinout reference tables, references, and a reproducibility table of analyzed artifacts with checksums (in that order, matching Appendices A–F).

---

## 2. Methodology

### 2.1 OSINT and FCC Filing Research

Every device that intentionally radiates RF and is sold in the United States must undergo FCC certification, and the supporting filings are public. YoSmart's filings are indexed under FCC grantee code `2ATM7`. Depending on how much of a given filing the manufacturer requested be withheld as confidential, filings can include internal teardown photographs, block diagrams, and test-setup descriptions. These filings were used for two purposes: pre-purchase triage, to avoid buying and destructively tearing down hardware that was already a known variant of previously analyzed hardware, and chip identification, by rasterizing internal-photo exhibits at up to 1200 DPI and reading printed part markings directly from the resulting images. A purpose-built tool, `fccid_downloader`, was used to bulk-download filing exhibits (79 files, approximately 69 MB, across 7 filings relevant to this project).

Patent research was used as a secondary, earlier-stage OSINT source, prior to any hardware purchase: searches of the vendor's name together with the hub-and-sensor LoRa concept surfaced filings that, in deliberately broad legal rather than engineering language, gave early architectural hints about the general hub-to-sensor relationship as described by the vendor itself. This informed purchase prioritization alongside the FCC-filing research above. Specific filing numbers were not retained from this early-stage pass and are not cited here.

### 2.2 Hardware Acquisition and Teardown

Physical units were purchased and disassembled to expose debug interfaces (UART, SWD/JTAG headers) and to photograph board revisions not adequately covered by FCC exhibits. A dedicated carrier board (built around an Orange Pi Compute Module) was fabricated to re-host a desoldered YL09 sensor chip for repeatable, focused analysis independent of the original product PCB.

### 2.3 Firmware Extraction

Firmware extraction methods varied by platform:

- **ESP32-based hubs:** flash dumped directly over the exposed UART debug header using standard ESP32 flashing tools; both factory-state and intercepted OTA-update images were captured for P1603. No firmware image was obtained for P1604 (purchased primarily for teardown photography) or P1605 (Section 12); P1605 uses an unrelated MediaTek SoC and was not pursued for firmware extraction in this project.
- **STM32L0-based sensors:** flash and, where present, data-EEPROM regions dumped over SWD.
- **Rockchip-based hub (P1606):** two methods were evaluated. A Maskrom-mode read via `rkdeveloptool rl` completed without protocol errors but was found, on cross-comparison, to return silently corrupted data beyond the first several megabytes of the eMMC (an empty FAT32 volume where a populated one was expected, and a single repeating byte value across the entire ~27.8 GB root partition). The verified-correct method instead booted the SoC into a live Linux userspace from an SD card and read the eMMC block device directly through the kernel's own driver, streaming the image off-device over a network `dd`/`ssh` pipeline. A bulk read completing cleanly at the protocol level was, in this case, not sufficient evidence of data integrity; cross-validation against a second, independent acquisition path was necessary before the dump could be treated as ground truth. See Appendix F for the resulting artifact's checksum.

### 2.4 Static Analysis

Firmware images were analyzed in Ghidra 11.3.1 (sensor-firmware projects) and 12.1.2 (ESP32/automation-tooling projects). For the STM32L0 sensor firmware, analysis used the `ARM:LE:32:Cortex:default` language with the vendor's CMSIS-SVD peripheral map loaded prior to auto-analysis; this pipeline was driven in part through `gaia`, an MCP (Model Context Protocol)-driven Ghidra automation session that exposes Ghidra's analysis functions as callable tools, used to script the sensor-firmware workflow rather than drive it entirely through Ghidra's GUI.

For the ESP32 hub firmware, a custom toolchain was assembled: a ported/maintained Xtensa processor module and ESP32-aware loader plugin (originally sourced from third-party research, Appendix E, and substantially reworked), combined with **Rizzo** function-signature libraries and Ghidra Data Type archives. Rizzo is a Ghidra scripting format for fingerprinting and matching functions across binaries by structural signature rather than byte-exact comparison; it and the accompanying type archives were generated by building stock `esp-idf` so that known vendor-SDK code could be identified and separated from YoLink's own application code, concentrating manual analysis effort on custom code.

The Rockchip hub's primary application logic was not amenable to this approach, since it is a user-space Node.js application rather than native code; it was instead de-minified and manually restructured directly from its bundled JavaScript source (Section 6).

### 2.5 Dynamic Network Testing

A written test plan (reproduced in full in Section 9) was executed against physical hub hardware to validate hypotheses formed during static analysis, including hub factory-reset/reflash recovery, default test-mode AP behavior, and whether a hub forwards LoRa traffic to the cloud regardless of the originating sensor's account association.

### 2.6 Network Traffic Interception

As a complement to firmware static analysis, a man-in-the-middle HTTP/TLS proxy (`mitmproxy`'s web UI, `mitmweb`) was deployed on a dedicated single-board-computer workbench to intercept traffic between a hub and the vendor's cloud. This provided a network-layer cross-check against the configuration-retrieval and MQTT-registration behavior inferred from firmware strings and serial logs (Section 5.1).

### 2.7 Ethics and Scope of Testing

All hardware analyzed was purchased by the author. No testing in this project targeted YoSmart's live cloud infrastructure directly (no load testing, no attempts to access other users' accounts or devices, no interaction with production servers beyond what the author's own hardware would generate in ordinary or researcher-modified operation); all substitution of custom configuration, brokers, and access points (Section 9) was performed against the author's own physical hub hardware on the author's own network. Disclosure status for the findings in Section 10 is addressed once, in Section 11.2, rather than repeated through this document.

### 2.8 Related Work

This paper does not attempt a systematic literature review of prior LoRaWAN or consumer-IoT reverse-engineering research; the direct technical sources this project's tooling was built from are credited in Appendix E (the ESP32/Ghidra tooling pipeline) and cited inline where a specific open-source project (ChirpStack) was identified as embedded in the firmware. Readers looking for the broader academic and industry literature on LoRaWAN security and consumer-IoT teardown methodology should treat that as a gap in this document rather than an implied absence of prior art.

---

## 3. System Architecture

### 3.1 Overview

The platform follows a three-tier architecture (Figure 1):

![Figure 1 - YoLink platform architecture: LoRa end devices, hub (two hardware generations shown), and cloud backend](diagrams/architecture-overview.svg)

1. **End devices** - battery-powered sensors and actuators communicating over a proprietary LoRa application-layer protocol (Section 7.3, Section 8.1);
2. **Hub** - a mains-powered gateway device that receives LoRa traffic, relays it over MQTT to the vendor's cloud, and, in the newest hardware generation, also runs an embedded LoRaWAN network server and local MQTT broker;
3. **Cloud backend** - YoSmart's hosted infrastructure (`api.yolink.com`, `us.yosmart.com`), providing device registration, the published Open API, and the MQTT endpoint hubs register with.

### 3.2 Device Taxonomy

Four hub hardware generations and five sensor hardware designs were identified and analyzed, summarized in Section 4. A P1603 firmware image was dumped and analyzed in depth (Sections 5, 12); no P1604 firmware image was obtained (Appendix F lists no P1604 artifact), so P1604 is presumed, based on hardware similarity (Section 4.1) and the shared ESP32/LLCC68 platform, to run firmware architecturally close to P1603's - not confirmed by a direct firmware comparison. The two differ in enclosure, Ethernet presence, and, in P1604's case, a WROVER module with PSRAM for audio. The newest hub generation (P1606, Rockchip-based) represents a substantial architectural departure: a Linux-based device whose application logic runs as a Node.js process built on an embedded ChirpStack LoRaWAN network server (Section 6).

The sensor lineup is architecturally uniform with one confirmed exception and one open question: every sensor whose radio chip was positively identified via FCC teardown photography, except YS8003, uses the YL09 system-in-package (a YoLink-branded module combining an STM32L0 microcontroller die with an integrated SX1276-family LoRa radio); YS8003 instead uses the same STM32L0 core as a discrete MCU paired with a separate SX1276 radio module. P7805's radio chip was not visually confirmed in either source (Section 4.2) and is treated as unidentified rather than assumed to be a YL09.

---

## 4. Hardware Analysis

### 4.1 Hub Hardware

**Table 4.1 - Hub hardware summary (five revisions across four generations).**

| Product | Nickname | SoC / Platform | Radio | Notes |
|---|---|---|---|---|
| P1603 V1.0 | "mini hub" | ESP32-D0WD-V3 (bare die) | Semtech LLCC68 | Ethernet-capable; FCC `2ATM71603M` |
| P1603 V2.4 | "big hub" | ESP32-D0WD-V3 (bare die) | Semtech LLCC68 | Same electrical design as V1.0, larger enclosure; FCC `2ATM71603M` (shared) |
| P1604 V2.2 | "speaker hub" | ESP32-WROVER-E module (same die + PSRAM) | Semtech LLCC68 | No Ethernet; onboard PSRAM presumed for audio buffering; FCC `2ATM71604` |
| P1605 V1.3 | "Hub 3" | MediaTek MT7628NN (MIPS) | Unidentified (separate daughter card) | Architecturally unrelated to the ESP32 hubs; FCC `2ATM71605`; on-board 18650 Li-ion backup cell |
| P1606 V1.0 | "Hub 4" / "Local Hub" (model `YS1606`) | Rockchip (ARM, RK3568-class; ARM Trusted Firmware boot) | Semtech LLCC68 (confirmed via firmware log string) | Linux-based; no FCC ID located despite search; LTE-capable |

All hub hardware exposes a 1.27 mm-pitch debug header carrying UART RX/TX, VCC, and GND at minimum (full pinouts: Appendix D). External peripheral chips identified via FCC teardown photography and datasheet cross-reference include an external SPI flash (GigaDevice GD25Q32/GD25VQ32 family on P1603; GD25Q64E plus PSRAM64H on P1604) and HanRun HR913550A Ethernet magnetics on the Ethernet-capable P1603. One small QFN package on P1603, the audio amplifier on P1604, and the LoRa radio chip on P1605's daughter card could not be identified; all three were confirmed to be out of focus in the FCC filings' own source photography at every rasterization resolution attempted, rather than a limitation of the analysis process.

P0603, a daughter board present across all hub products and suspected to be a commercial-off-the-shelf component, could not be further identified and has no FCC filing of its own.

### 4.2 Sensor Hardware

**Table 4.2 - Sensor hardware summary.**

| Product | Description | Radio Platform | FCC ID |
|---|---|---|---|
| P0706 | Door/reed-switch sensor board (base design) | YL09 SiP | `2ATM77704` (shared with YS7704) |
| YS7704 | Door sensor (built on P0706 board family) | YL09 SiP | `2ATM77704` |
| YS7804 | Outdoor motion sensor (PIR, weatherproof, two-board) | YL09 SiP | `2ATM77805` |
| YS8003 | Temperature/humidity sensor (on-device LCD) | Discrete STM32L073RBT6 + separate SX1276 module | `2ATM78003` |
| P7805 | PIR motion sensor (round PCB, two-board) | Unidentified (no visible YL09 marking) | Not located (Section 12) |

### 4.3 Chip Identification Summary

Chips visible in FCC internal-photo exhibits were identified and cross-referenced against purchased hardware: Espressif ESP32-D0WD-V3 (bare die, P1603) and ESP32-WROVER-E module (P1604); Semtech LLCC68 LoRa transceiver (both ESP32 hub generations); MediaTek MT7628NN (P1605); YoLink YL09 SiP (confirmed in every sensor in Table 4.2 except YS8003 and, per Section 3.2, P7805); and discrete STMicroelectronics STM32L073RBT6 plus a separate Semtech SX1276 module (YS8003 specifically). Manufacturer datasheets were sourced and archived for every identified part (Appendix F lists checksums for firmware; datasheets are tracked separately under `reference_data/datasheets/`). An initial identification linking P1605's FCC filing (`2ATM71605`) to the architecturally distinct P1606 hub was made in error during early-stage research and was corrected by direct examination of P1606's own UART boot log, which shows ARM Trusted Firmware boot stages and an LPDDR4 DDR-training sequence inconsistent with P1605's MIPS-based SoC.

---

## 5. Firmware Analysis: ESP32 Hub Platform (P1603 / P1604)

### 5.1 Boot and Provisioning Flow

Serial-log analysis (firmware built on `esp-idf 3.2-dirty`) reconstructed the factory boot sequence shown in Figure 2:

![Figure 2 - ESP32 hub boot and provisioning flow](diagrams/esp32-boot-flow.svg)

In summary: the hub starts its Ethernet interface (if present) and simultaneously broadcasts a WiFi access point; if Ethernet DHCP succeeds it proceeds directly to cloud configuration retrieval, otherwise it serves a local web configuration page over its own AP, accepts WiFi credentials, and retries on failure; once online, it fetches its operating configuration from `api.yolink.com` (an endpoint that appears to require no authentication beyond the hub's own UUID/serial number), registers with YoLink's cloud MQTT broker using credentials derived from that configuration (`gwConfig`/`gwConfigMD5`), and begins forwarding every received LoRa message over MQTT.

The factory-default test-mode access point credentials, extracted from NVS, are fixed, identical-across-units values rather than per-device generated:

| Hub | Default AP SSID | Default AP Password |
|---|---|---|
| P1603 V2.4 ("big hub") | `YoSmart_Test` | `4009618609` |
| P1603 V1.0 ("mini hub") | `ATE` | `12345678` |

### 5.2 Cloud Registration and `gwConfig`

The hub's cloud authentication material is stored in NVS (non-volatile storage) under a `gwConfig` key, validated against a companion `gwConfigMD5` digest. Both the unauthenticated configuration-fetch endpoint and the `gwConfig`/`gwConfigMD5` authentication mechanism were independently confirmed present in the ESP32 firmware binary, consistent with the behavior observed in serial logs.

### 5.3 LoRa-to-MQTT Relay Behavior

Static analysis suggested, and empirical testing (Section 9.2, Test 4) confirmed, that the hub forwards every LoRa message it receives over the air to the cloud via MQTT, independent of whether the transmitting sensor is registered to the hub's own YoLink account. The practical implication is that a hub can observe and relay LoRa traffic from sensors it has no account relationship with, provided they are within radio range.

### 5.4 Ghidra Tooling Pipeline

Because stock Ghidra historically lacked direct support for the ESP32's segmented flash-image format - and, even once native Xtensa processor support shipped, still lacks ESP32-image-aware loading for it - a dedicated tooling pipeline was constructed around the Xtensa processor module, loader plugin, and Rizzo/GDT artifacts described in Section 2.4, with a CMSIS-SVD loader used to resolve peripheral memory-mapped I/O prior to auto-analysis. This pipeline produced an annotated Ghidra project for the P1603 mini-hub's intercepted OTA firmware build; analysis of the hub's as-shipped factory-state firmware build was in progress at the time of writing (Section 12).

### 5.5 Onboarding Key Recovery Attempt (Unresolved)

During the original analysis phase, an attempt was made to recover the encryption key(s) used during a hub's initial device-onboarding exchange with the vendor's cloud. This effort reached a partial recovery sufficient to confirm the general shape of the key-derivation approach, but was never closed out to a complete, reproducible key-recovery procedure. It is presented here as an incomplete result and carried forward as an open item (Section 12).

---

## 6. Firmware Analysis: Rockchip "Hub 4" Platform (P1606)

### 6.1 Acquisition

See Section 2.3. The verified-correct full flash image (29.1 GB raw; checksum in Appendix F) was obtained by booting the SoC into a live Linux environment from an SD card and reading the eMMC block device directly through the kernel driver.

### 6.2 Application Architecture

Unlike the ESP32 hubs, P1606's application logic is not native code but a webpack/Terser-bundled Node.js application (a single 3.2 MB, single-line `index.js` file; checksum of the source archive in Appendix F). The bundle was minified but not obfuscated - variable names were shortened, but string literals, `require()` calls, and property names survived intact. The bundle was split into its constituent 1,206 webpack modules and each module was fingerprinted against known third-party libraries (Express and its internal dependencies, MQTT.js, gRPC, protobuf/`jspb`, Redis, Luxon, the embedded `aedes` MQTT broker, and others). This process isolated 216 modules (approximately 13,600 lines) of application logic authored by YoSmart, which were hand-transcribed into documented source with original behavior - including original bugs - preserved faithfully.

The resulting architecture is an embedded **ChirpStack** deployment (an open-source LoRaWAN network server [Appendix E]), identified through four pieces of evidence: a configuration file matching ChirpStack's own config schema; an MQTT topic convention (`application/+/device/+/event/up`) matching ChirpStack's default; a gRPC authentication JWT whose decoded claims identify `chirpstack` as both issuer and audience; and an active gRPC client managing ChirpStack Tenants, DeviceProfiles, Applications, and Devices as part of normal operation, rather than as a passive integration.

### 6.3 Device Catalog, Command Routing, and Protocol Provenance

The hub decodes a connecting device's model identity from its LoRaWAN AppEUI via an internal product-numbering table, and routes uplinks to either the embedded local ChirpStack instance or the cloud bridge depending on message type and network address, as shown in Figure 3:

![Figure 3 - P1606 local-vs-cloud routing logic](diagrams/p1606-routing-logic.svg)

Devices using a "locally administered" LoRaWAN NetID range are handled entirely locally, which is also the mechanism by which a bridged legacy (P1605) hub's traffic is kept from ever leaving the P1606 device. Every LoRa-layer device-type handler and every HTTP-API-layer device handler present in the bundle was cataloged and hand-transcribed (Section 8, Appendix B).

**Provenance note.** The per-device opcode tables in Section 8 and Appendix B describe the hub's own LoRa-payload codec - what the P1606 firmware expects to send and receive for each product type - recovered entirely from the hub's JavaScript, not from independent analysis of each end device's own firmware. Physical firmware was obtained and independently analyzed in this project only for the door/motion/temperature-humidity sensor families (P0706, YS7704, YS7804, YS8003; Section 7), and the downlink/uplink framing recovered there is consistent with what Section 8 describes for the `DoorSensor` and `THSensor` entries specifically. For the remaining catalog entries (locks, thermostats, sirens, outlets, sprinklers, and others), no physical unit was torn down or firmware-dumped in this project; their protocol description is hub-side-only and has not been cross-validated against the corresponding end device's own firmware.

### 6.4 Authentication and Credential Schemes

Several authentication and credential schemes were recovered in full:

- **Local MQTT broker credentials.** The hub's own embedded MQTT broker (`aedes`, bound to port 18080 with no explicit host restriction specified in the code) is gated by a static, hardcoded username/password table for four internal client identities, present identically in every hub running this firmware build. A second, independent hardcoded credential pair for one of these identities was found in a separate module, and a third hardcoded credential pair gates an internal JWT issuer that further analysis confirmed to be unreachable dead code in this build.
- **Local HTTP API (LCSubnet) authentication.** "LCSubnet" ("local control subnet") is the firmware's own internal name for this API, found verbatim in its module and route names (e.g. the `/lcsubnet/dpf/...` HTTP path, Section 6.7). The local HTTP API implements a standard-looking OAuth2/JWT flow, but every credential value in it - client secret, access-token signing key, refresh-token signing key - reduces to `MD5(subnetId:familyId[:loraNetId])`. Both `subnetId` and `familyId` are visible in ordinary cloud API responses, meaning a valid local-API access token can be computed for a given hub without ever contacting that hub. Whether `subnetId`/`familyId` are exposed to any authenticated cloud user or only to the hub's own owner was not independently tested against the live cloud API in this project.
- **Cloud registration signing key.** The hub's own cloud-registration flow signs a JWT over its hardware identifier (itself an MD5 hash of the CPU serial number and eMMC CID, not a secure-element-backed value) using a key computed as `MD5("ys.YoSmart.appId/d88b4c1606000000")` - a fixed value rather than a per-device negotiated secret.

### 6.5 Firmware Update Mechanism

The firmware update command is one of roughly 25 administrative RPC commands (alongside reboot, WiFi configuration, and a raw shell-command passthrough) registered in the hub's internal command dispatcher. That dispatcher is reachable via either of the two MQTT connections described in Section 6.4 - the embedded local broker (gated by the hardcoded credentials of Finding 2) or the outbound connection to the vendor's cloud broker (gated by a per-gateway password derived from `gwConfig`, not hardcoded) - meaning either channel, if reachable by an unauthorized party, can reach the update command. The update mechanism itself downloads an operator-specified URL to local storage, optionally verifies an MD5 checksum (verification can be bypassed entirely by supplying the literal string `"ignore"` as the checksum parameter), and then installs the result by invoking `dpkg -i` on any bundled Debian packages and executing any bundled shell scripts directly. No cryptographic signature verification of the update payload is performed at any stage.

### 6.6 Legacy Hub Bridging

The firmware explicitly represents a connected legacy hub (matched by a device-ID pattern corresponding to P1605) as a managed device in its own right, indicating that P1606 was designed, at least in part, to bridge the prior hub generation into the same ChirpStack-backed backend rather than to operate purely as an independent replacement.

### 6.7 Additional LAN-Reachable Surfaces

Three HTTP surfaces reachable from the local network without a token, gated only by a hostname/IP allowlist check, were identified: a diagnostics endpoint exposing hub and per-device state; a WiFi-configuration endpoint (consistent with use during AP-mode onboarding); and the Express mount point serving the hub's local implementation of the public Open API. Whether the embedded MQTT broker (Section 6.4) is reachable beyond localhost was not verified against physical hardware at the time of writing.

---

## 7. Firmware Analysis: Sensor Platform (YL09 / STM32L0)

### 7.1 Boot Chain and Flash Layout

All YL09-based sensors (and the discrete-MCU YS8003) are built on the STM32L0 Cortex-M0+ core, differing in integrated versus discrete radio packaging and in flash/EEPROM capacity. Firmware for each sensor was combined from separately dumped flash and (where present) data-EEPROM regions into a single flat image at the chip's real base address for static analysis, with the gap between regions padded with the erased-flash value (`0xFF`) to preserve correct absolute addressing. Checksums for every combined image analyzed are listed in Appendix F.

### 7.2 Cryptography

Function-level analysis of the P0706 and YS7704 sensor firmware recovered a from-scratch cryptographic implementation matching a LoRaWAN-style encrypt-and-authenticate pipeline: an AES key schedule and ECB core, an AES-128-CMAC implementation (per RFC 4493), and AES-CTR payload encryption. A separate MD5-based digest chain was also identified, using a non-standard, seeded initialization vector rather than the standard MD5 constants, making the resulting digest device- and key-specific by construction rather than a generic MD5 hash. This recovery covers the P0706/YS7704 firmware specifically (585 and a comparable function count respectively); it was not independently re-verified against YS7804 or YS8003 beyond the function-level pass noted in Section 7.4.

### 7.3 Downlink Command Protocol and Supporting Subsystems

Beyond cryptography, analysis of the same two firmware images recovered: a downlink command protocol, including an OTA-style block-transfer sub-protocol and a privileged provisioning/erase command; a wear-leveled flash journal for persistent state; a software timer subsystem in the style of the LoRaMac-node reference implementation; and an identified SX1276 radio driver. Firmware strings confirm the codebase is built from an ST vendor SDK tree with a YoLink-authored application layer on top, including an AT-command table consistent with debug-log output observed elsewhere in the project.

### 7.4 Cross-Device Architectural Consistency

Independent analysis of the YS7704 sensor (585 functions analyzed, renamed, and exported) found it architecturally near-identical to P0706 at the function level - the same boot chain, cryptographic routines, LoRaWAN-style MAC layer, SX1276 driver, flash journal, and AT-command engine - despite being a byte-different firmware build, indicating both products share a common vendor-SDK-plus-application-layer codebase rather than being independently engineered. Function-level analysis (naming and export, without the architectural synthesis pass performed for P0706/YS7704) was also completed for YS7804 and both available YS8003 firmware dumps; whether YS8003's discrete-MCU design or YS7804's PIR-specific logic diverge architecturally from the shared codebase remains open (Section 12).

### 7.5 Data Integrity Note: An Excluded Invalid Dump

One captured image, `sensors/YS7704/V0418`, is explicitly excluded from this analysis and from the repository's combined-firmware pipeline. Its source capture (128 bytes, nominally a flash dump at address `0x08000000`) decodes as plain ASCII - `"k \r\n...ATE reed open ok \r\n"` - a captured UART/AT-command debug log, not a vector table or executable code. Whatever capture procedure produced this file did not actually read the chip's flash. It is retained in the repository unmodified, as capture evidence (checksum in Appendix F), but was never combined into a loadable firmware image or analyzed as such - a concrete instance of the methodological point raised in Section 2.3: a completed capture procedure is not, by itself, evidence that the captured data is what it was assumed to be.

---

## 8. Protocol Catalog

### 8.1 LoRa-Layer Device Command Protocol

Analysis of the P1606 hub's embedded application logic (Section 6) recovered the command protocol implemented by the platform for **29 LoRa-layer device-type handlers**, counted as one entry per distinct opcode-table implementation - a `CommandRegister` instance or a `DataPacket` `switch` body - independent of how many product-key aliases route to it (for example, `P7616Register` is one entry covering product keys `7616`/`7617`/`7618`; `P5006Register`, `P5007Register`, and `P5009Register` are counted as three entries because each has its own distinct opcode table, even though they are implemented in one source module and `P5006Register` itself additionally covers aliased keys `5008`/`5018`). Two structural patterns coexist: an older `switch`-statement pattern (`DataPacket` subclasses, keyed on a raw opcode byte, reference example `DoorSensor`) and a newer table-registration pattern (`CommandRegister` instances, reference example `SwitchRegister`) that provides a uniform set of "common" commands (state query, firmware version query, factory reset) automatically for every device using it. See Section 6.3 for what this catalog is, and is not, independent evidence of.

Table 8.1 below shows opcode presence across every device type for the opcodes discussed in the text; full per-device command tables (method names, bugs, and notes) are in Appendix B.

**Table 8.1 - Opcode presence matrix (LoRa layer, 29 device types).** `●` = present, `—` = absent.

| Device Type | 4 `factoryReset` | 22 `getVersion` | 23 `getState` | 26 `setState` | 34/35 schedules | 36 `setTimeZone` | 40 `Alert` | 129/131 Status/Report |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| DoorSensor | — | ● | ● | — | — | — | ● | ● |
| Siren | — | ● | ● | ● | ● | ● | ● | ● |
| SwitchRegister | — | — | ● | ● | ● | — | — | ● |
| P5029Register | — | — | ● | ● | — | — | — | ● |
| Finger | — | ● | ● | ● | — | — | — | ● |
| PowerFailureDetector | — | ● | — | — | — | — | ● | ● |
| Thermostat | ● | ● | ● | — | ● | ● | — | ● |
| MultiOutlet | ● | ● | ● | ● | ● | ● | — | ● |
| InfraredRemoter | ● | ● | ● | — | ● | ● | — | ● |
| P7616Register (lock) | — | — | ● | ● | — | ● | ● | ● |
| VibrationSensor | — | ● | ● | — | — | — | ● | ● |
| WaterDepthSensor | — | ● | ● | — | — | — | ● | ● |
| LeakSensor | — | ● | ● | — | — | — | ● | ● |
| VapeSoundDetector | — | ● | ● | — | — | — | ● | ● |
| GasSmokeSensor | — | ● | ● | ● | ● | ● | ● | ● |
| Lock | — | ● | ● | ● | — | ● | ● | ● |
| Sprinkler | ● | ● | ● | ● | ● | ● | — | ● |
| OutletRegister | — | — | ● | ● | ● | — | — | ● |
| GarageDoor | ● | ● | ● | ● | ● | — | — | ● |
| Manipulator | ● | ● | ● | ● | ● | ● | ● | ● |
| P5005Register | — | — | ● | ● | ● | ● | ● | ● |
| SmartRemoter | — | ● | ● | — | — | — | ● | ● |
| P5006Register | — | — | ● | ● | ● | ● | ● | ● |
| P5007Register | — | — | ● | — | — | — | ● | ● |
| P5009Register | — | — | ● | ● | — | ● | ● | ● |
| BodySensor | — | ● | ● | — | — | — | ● | ● |
| THSensor | ● | ● | ● | — | — | — | ● | ● |
| CSDevice | — | — | — | — | — | — | — | ●* |
| Dimmer | ● | ● | ● | ● | ● | ● | ● | ● |

\* `CSDevice` is a generic passthrough handler with no structured decoding at all; its `Report`/`sendCommand` methods wrap the whole buffer as an opaque payload rather than using the universal envelope.

Patterns visible in the matrix: opcodes `129`/`131` (StatusChange/Report) are present for every device type; `22`/`23` (getVersion/getState) are present for all but one or two actuator-only types; `4` (factoryReset) and `34`/`35`/`36` (schedules/timezone) track local, hub-independent scheduling capability; `40` (Alert) is present for every sensor-class device and absent from the purely actuator-class devices (`SwitchRegister`, `P5029Register`, `OutletRegister`), consistent with the latter being command targets rather than event sources.

Several real firmware defects were identified only through full, line-by-line transcription of every handler - a catalog-only pass, recording opcodes without reading decode/encode logic, would not have surfaced these:

**Table 8.2 - Firmware defects identified during transcription.**

| Device | Defect | Impact | Confidence |
|---|---|---|---|
| LeakSensor | Decoder calls a non-existent `Buffer` method (`readUint16BE`, lowercase) in the "7904" product-key branch | Raises a runtime exception; affects a specific product variant's Report/setInterval path | High - confirmed against Node.js `Buffer` API |
| P5029Register | `setState` encoder builds its valve-selection and open/close bitmasks with `&=` against non-zero seed values | Masks actually transmitted are effectively always zero; command likely has no effect | High - confirmed by reading the encoder logic |
| P7616Register (lock) | Outbound "Fob" credential-type marker byte (238) does not match the inbound detection byte for Fob credentials (216) | Asymmetry between what is sent and what is expected on decode; likely causes Fob credentials to be misclassified on one side | Medium - byte values confirmed; live behavioral effect not tested against hardware |
| OutletRegister | `getState` is missing the pulseMode/led/battery decode branch present in SwitchRegister's `getState` and in this module's own `Report` | Inconsistent state reporting between methods that should be equivalent | High - confirmed by direct comparison |
| COSmokeSensor (HTTP API layer) | `nsDeviceType` constructor argument is `"hub"` instead of a smoke-sensor-specific string | Likely misroutes commands to a `hub.*` namespace; not confirmed against a live device | Medium - code-level copy-paste pattern, live effect untested |

### 8.2 HTTP API Layer

A parallel HTTP-based API surface, used by the hub's local and cloud-facing `APIHandler` framework, was cataloged across 26 device-type handler classes (two of which, `Home` and `Hub`, are account/gateway-level endpoints rather than end-device types in the usual sense). Every class extends a common `APIHandler` base and is registered by a type-key string in a master registry; the boilerplate (`fetchState`/`common` wrapping a device-token check plus cached-state fetch, then stripping `location`) is nearly identical across most of them. The full catalog, with methods and per-handler notes, is in Appendix B. This catalog uses its own naming convention (e.g. `Switch`, `Lock`, `LockV2`) that does not map one-to-one onto Table 8.1's LoRa-layer names (e.g. `SwitchRegister`, `P7616Register`); no correspondence between the two catalogs' entries by physical device type was established in this research (Appendix B.2).

Cross-handler analysis found: `WaterMeterController` and `MultiWaterMeterController` are byte-for-byte identical modules, matching `SwitchRegister`/`OutletRegister`'s near-identical command tables at the LoRa layer; `Finger` and `GarageDoor`'s `toggle` methods both send a hardcoded `state: "open"` command regardless of caller-supplied parameters; cache-freshness windows vary by sensor type (16 hours default, 3 hours for `THSensor`), consistent with how frequently that sensor class is expected to report; and tracing every handler's message-dispatch call site surfaced and allowed correction of a parameter-order bug in the shared base class's own dispatch method (all 26 call sites were already correct; only the base implementation was wrong).

---

## 9. Empirical Network Behavior Testing

### 9.1 Methodology and Full Test Procedures

A written test plan was executed in a fixed order against physical hub hardware, each test building on the confirmed result of the prior one. After Test 4, new flash dumps were taken from both hubs before proceeding, since both had by then connected to the vendor's cloud and may have taken a firmware update.

**Test 1 - Factory-state restoration.** Dump flash from Hub 1; compare against the original factory-state dump for differences (noting a firmware update could obscure the comparison); reflash the original factory-state dump; a successful reflash is taken as confirmation that restoring to factory state is possible.

**Test 2 - Default test-mode AP.** From the factory-default `gwConfig`, the device attempts to connect to a `YoSmart_Test` AP. Stand up an AP with that SSID and the password recovered from NVS (Section 5.1); power the hub with serial logging attached; confirm the device connects.

**Test 3 - Custom AP.** Using whichever hub the prior tests identify as appropriate, stand up a new AP with arbitrary SSID/credentials; write a new NVS/flash image containing those AP credentials to Hub 1; power with serial logging attached; confirm connection to the custom AP; re-attempt with Hub 2 if results are unremarkable.

**Test 4 - LoRa relay-all behavior.** Prerequisite: factory-state restoration (Test 1) must be possible. Before starting, remove Hub 1 from the researcher's own YoLink account, and start both hubs from factory state with serial logging running on each. Procedure: create two new email addresses and two new YoLink accounts from them; pair Hub 1 to the first account and Hub 2 to the second; with both hubs powered and connected, add a sensor to the first account; power off Hub 1 entirely; observe whether Hub 2 (paired to the second, unrelated account) still receives LoRa messages from the sensor.

**Test 5 - Custom `gwConfig`, no prior cloud activation.** Prerequisite: the hub must be capable of receiving LoRa messages (a possible confound is whether YoLink's own activation procedure is itself required for this). Stand up a local MQTT broker; write a new NVS/flash image containing WiFi credentials and a custom `gwConfig` (using a purpose-built script to compute the matching `gwConfigMD5`) pointing at that local broker; flash to Hub 2; power with serial logging attached; monitor both the serial log and the local broker's own logs for received messages.

**Test 6 - Custom `gwConfig`, with prior cloud activation.** Same prerequisite as Test 5. Connect the hub to a YoLink account and add a sensor to it first; then write and flash the same kind of custom `gwConfig`/WiFi NVS image as Test 5; power with serial logging attached; monitor serial log and local broker logs for received messages.

**Test 7 - Custom `gwConfig` as a bridge to the vendor's cloud.** Configure the local MQTT broker as a bridge to YoLink's servers, using the connection parameters recovered from a stock `gwConfig`; write an NVS/flash image combining a custom AP and a `gwConfig` pointed at the local, bridging broker; flash to a hub; power with serial logging attached; verify via serial log, network capture, and broker logs that messages are received locally and forwarded onward; if bridging works, attempt to add a sensor through the vendor's mobile app; if that succeeds, stop the broker from forwarding to the vendor's cloud and verify messages are still received locally.

### 9.2 Results

| Test | Outcome | Evidence |
|---|---|---|
| Test 1: Factory-state restoration | **Confirmed** | Reflash of original factory dump succeeded |
| Test 2: Default test-mode AP | **Confirmed** | Hub joined the recovered-credential AP, observed via serial log |
| Test 3: Custom AP | **Performed; outcome not separately recorded** | The retained test log does not mark an explicit pass/fail for this test the way it does Tests 1, 2, and 4 |
| Test 4: Indiscriminate LoRa-to-cloud relay | **Confirmed** | Hub 2, paired to an account unrelated to the sensor, received and relayed the sensor's LoRa traffic over MQTT while Hub 1 (the sensor's own paired hub) was powered off |
| Tests 5-7: Custom `gwConfig` (no activation / with activation / cloud-bridge) | **Performed; outcome not separately recorded** | As with Test 3, the retained test log does not carry an explicit pass/fail marker for these three tests; the narrative project record describes them as informing "what passed, and what it unlocks" without a preserved log-level confirmation. This is the main evidentiary gap in the empirical record (Section 11.1) |

A separate, untested theory - whether the hub's initial network/credential provisioning could be performed over Bluetooth Low Energy, by analogy to the BLE-based onboarding flow used by the Emporia Vue energy monitor - remains open (Section 12).

---

## 10. Security-Relevant Findings

Findings are ranked by estimated severity, with a verification-status column distinguishing what was confirmed against physical hardware or live traffic from what was established only through static firmware analysis. Disclosure status is addressed once, in Section 11.2.

| # | Finding | Device | Severity | Verification |
|---|---|---|---|---|
| 1 | **Unsigned firmware update mechanism.** The remote update command downloads an operator-specified URL, optionally checks an MD5 checksum that can be bypassed entirely by supplying the literal string `"ignore"` as the checksum parameter, then installs the result via `dpkg -i`/`bash` with no signature verification at any stage. | P1606 | **High** (Critical if reachable by an unauthorized party - see "The chain" below) | Static-only |
| 2 | **Hardcoded local MQTT broker credentials.** A static, identical-across-devices username/password table (found in three separate locations in the firmware) gates the hub's embedded MQTT broker. | P1606 | **High** (Critical if the broker is LAN-reachable) | Static-only; network reachability (localhost-only vs. LAN) not verified against physical hardware |
| 3 | **Computable local-API authentication tokens.** Every credential in the local HTTP API's OAuth2/JWT scheme is an MD5 hash of two identifiers (`subnetId`, `familyId`) visible in ordinary cloud API responses, allowing a valid token to be minted offline without contacting the target hub. | P1606 | **High** | Static-only; whether these identifiers are exposed to any cloud-authenticated party or only the hub's owner was not independently tested |
| 4 | **Computable cloud-registration signing key.** The signing key authenticating a hub's cloud-registration request is `MD5("ys.YoSmart.appId/d88b4c1606000000")` - a fixed, publicly-derivable value rather than a per-device secret. | P1606 | Medium | Static-only |
| 5 | **Multiple LAN-reachable HTTP surfaces with only hostname-based access control.** A diagnostics endpoint, a WiFi-provisioning endpoint, and the local mount point for the public Open API are all reachable from the same network segment with no token required. | P1606 | Medium | Static-only |
| 6 | **Indiscriminate LoRa-to-cloud relay.** A hub forwards all received LoRa traffic to the vendor's cloud regardless of the sending sensor's account registration. An architectural property rather than an implementation bug, and not disclosed in any user-facing documentation encountered during this research. | P1603/P1604 (ESP32 generation) | Medium (privacy) | **Hardware-confirmed** (Section 9.2, Test 4) |
| 7 | **Unauthenticated hub configuration retrieval.** The hub's own cloud-configuration fetch endpoint appears to require no credential beyond the hub's own (unauthenticated-to-obtain) UUID/serial number. | P1603/P1604 | Medium | Hardware-confirmed (observed in serial logs and intercepted traffic, Section 2.6) |
| 8 | **Weak PIN handling in the lock device class.** PIN codes are transmitted in the outbound LoRa command payload as plaintext strings with no additional application-layer encryption beyond whatever the LoRa MAC layer itself provides, and PIN readback is only partially masked. | P1606 application layer | Low-Medium | Static-only |
| 9 | **Firmware-level logic defects.** See Table 8.2. | Various | Low | Static-only |

**The chain.** Two findings compose into a single attack path into the administrative command dispatcher described in Section 6.5: an attacker who can reach the local embedded MQTT broker authenticates with the hardcoded credentials of Finding 2, then issues the firmware-update command with its checksum check bypassed (Finding 1) - arbitrary code execution as whatever user runs the hub's Node.js process. Finding 3 (computable local-API tokens) is a related but separate concern: it grants unauthenticated access to the local HTTP/LCSubnet API specifically, which was not established in this research to also reach the administrative command dispatcher - so it is not treated here as an alternate step in this specific chain, only as its own independent finding. Every step in the Finding 1 + 2 chain is established from static analysis; the single open variable determining real-world severity is whether the local MQTT broker is reachable from the LAN rather than localhost-only, which was not verified against physical hardware (Section 12).

---

## 11. Discussion

### 11.1 Implications for Local Control

The project's original objective - local, cloud-independent control of YoLink hardware - has mixed evidentiary support. The hub's cloud-registration and MQTT-authentication mechanisms were fully recovered from firmware (Sections 5.2, 6.4), and the newest hub generation's local ChirpStack instance and local MQTT broker were independently confirmed to exist via static analysis (Section 6). What is directly confirmed against physical hardware is narrower: Test 4 (Section 9.2) establishes that a hub relays LoRa traffic regardless of account, which is adjacent to but not the same question as whether a hub can be made to operate entirely without any cloud round-trip. The custom-`gwConfig` tests most directly relevant to that question (Tests 3, 5-7) were performed, but their outcomes are not preserved in the retained test log as explicit pass/fail results, and the project's narrative record describes them only in terms of what they "unlock" without a confirmed log entry to point to. Local control is therefore assessed here as **plausible and partially supported by protocol-level findings**, not as empirically confirmed to the same standard as Finding 6 in Section 10. The vendor has since shipped an official local-control product offering (the P1606/`YS1606` "Local Hub" analyzed in Sections 4, 6, and 10), which reduces the practical motivation for completing this specific line of testing.

### 11.2 Disclosure

As of this revision, the findings in Section 10 had not been reported to YoSmart. P1606/`YS1606` is the vendor's current-generation, actively-shipping "Local Hub" product, and no evidence of a fix for any of these findings was located during this research. Given that, the default and more defensible path is coordinated disclosure to the vendor ahead of any wide circulation of this document with exploit-level detail (the exact signing-key derivation, the checksum-bypass sentinel value, and similar specifics) - not because publication is legally restricted, but because the chain in Section 10 affects every unit of a product line still being sold. The current disclosure status for this document should be checked against the project repository rather than assumed from this paragraph, which reflects the state at time of writing.

### 11.3 Representativeness of the Published Record

More physical hardware units were examined over the course of this project than are represented in the underlying repository or in this paper; the repository and this document represent a curated, reproducible subset of the full body of work.

---

## 12. Limitations and Open Items

- **No P1605 or P1604 firmware analysis.** P1605 and P1604 are both counted among the four hub hardware generations (Table 4.1) but contribute nothing to the firmware findings in Sections 5–7: no firmware image was obtained for either. P1605 (MediaTek MT7628NN, architecturally unrelated to the ESP32/Rockchip hubs covered here) has had teardown photography only, with no debug-header analysis or flash extraction attempted; P1604 was purchased primarily for teardown comparison against P1603 and its firmware is presumed, not confirmed, to match (Section 3.2).
- **P1606 FCC identification.** No FCC ID has been located for the P1606/`YS1606` hub despite an exhaustive search of the `2ATM7` grantee listing, direct ID guessing, and third-party FCC mirror sites. It is possible this device is certified under a modular/LTE certification rather than a standalone device ID, consistent with its advertised cellular capability.
- **P7805 FCC identification and radio-chip identity.** No FCC ID has been located for the P7805 motion sensor, and its radio chip was never visually confirmed as a YL09 or otherwise (Section 3.2); an initial numeric-similarity FCC-ID guess was checked and found to correspond to a different, unrelated product.
- **Three unidentified hub components.** A QFN package on the P1603 board, the audio amplifier on P1604, and the LoRa radio chip on P1605's separate daughter card remain unidentified; this was confirmed to be a limitation of the available FCC source photography rather than the analysis method.
- **YS8003 flash-size discrepancy.** Two firmware dumps for the same discrete-MCU sensor report different flash capacities (128 KB and 192 KB), inconsistent with a single physical part; the cause has not been determined.
- **P1606 local MQTT broker and HTTP API network exposure.** Whether these are reachable from the LAN or only from localhost has not been verified against physical hardware - this is the single open variable in the Section 10 severity chain.
- **YS7804/YS8003 architectural synthesis.** Function-level firmware analysis (naming/export) is complete for both products, but the kind of architecture-level synthesis performed for P0706/YS7704 (Section 7.4) has not been done for these two, including whether YS8003's discrete-MCU design or YS7804's PIR-specific logic diverge from the shared codebase.
- **P1603 factory-state firmware analysis.** Analysis of the hub's as-shipped (non-OTA) firmware build was in progress at the time of writing; the OTA-intercepted build has been analyzed.
- **ESP32 hub automated-loading gap.** Automated loading of the ESP32 hub's segmented flash image into the project's Ghidra automation tooling (`gaia`) remains unsolved and currently requires the manual GUI-based workflow referenced in Section 5.4. This applies to the ESP32 hubs (P1603/P1604) only and has no bearing on P1606, which is Linux-based and analyzed as a JavaScript application rather than through Ghidra.
- **Untested BLE onboarding theory.** Whether hub initial-configuration could be performed over Bluetooth Low Energy was never tested.
- **Unresolved onboarding key recovery.** An attempt to recover the encryption key(s) used during a hub's initial onboarding exchange with the cloud (Section 5.5) reached a partial result but was never completed to a reproducible procedure.
- **YS7704 V0418 excluded dump.** This capture is not a flash dump (Section 7.5) and no replacement capture has been taken for this specific firmware version.
- **Custom-`gwConfig` test outcomes.** Tests 3 and 5-7 (Section 9) were performed but their pass/fail outcomes were not preserved in the retained test log; this is the main gap behind the qualified local-control assessment in Section 11.1.

---

## 13. Conclusion

This paper has presented a technical account of the YoLink LoRa ecosystem across hardware, firmware, and network analysis: a three-tier architecture of LoRa end devices, a hub that has evolved from a LoRa-to-MQTT relay (ESP32 generation) into an embedded LoRaWAN network server deployment (Rockchip generation), and a cloud backend whose authentication and provisioning mechanisms were recovered from firmware. The sensor platform's cryptographic and command-protocol implementation was recovered through static analysis of two firmware families in depth (Section 7), and the newest hub generation's custom application logic was recovered through manual JavaScript bundle analysis, together yielding a device-command protocol catalog spanning 29 LoRa-layer and 26 HTTP-API-layer device-type handlers (Section 8) - recovered from the hub's own codec implementation, not independently verified against every listed end device's firmware (Section 6.3). Nine security-relevant findings are ranked by severity in Section 10, the most significant being a three-step credential-and-update chain whose real-world impact turns on a single, currently unverified network-reachability question. The project's original motivating question - whether local, vendor-independent control of this hardware is achievable - is answered as plausible and partially supported by the protocol-level findings in Sections 5-6, with the strongest empirical confirmation (Section 9.2, Test 4) bearing on a related but distinct privacy property of the ESP32-generation hub rather than on cloud-independent operation directly.

---

## Appendix A: FCC ID to Device Mapping

**Table A.1 - FCC ID to device mapping.**

| FCC ID | Vendor Listing | Repository Device(s) |
|---|---|---|
| `2ATM71603M` | YoLink Hub | P1603 (V1.0, V2.4) |
| `2ATM71604` | Speaker Hub | P1604 |
| `2ATM71605` | Hub 3 | P1605 only |
| `2ATM77704` | Door Sensor | P0706, YS7704 |
| `2ATM77805` | Outdoor Motion Sensor | YS7804 |
| `2ATM78003` | Temperature Humidity Sensor | YS8003 |
| *(not located)* | - | P1606 |
| *(not located)* | - | P7805 |

## Appendix B: Full Device Command Tables

### B.1 LoRa-Layer Device Command Catalog (29 device types)

**Table B.1 - Full LoRa-layer device command catalog.**

| Device Type | Pattern | Commands (opcode → method) | Notes |
|---|---|---|---|
| DoorSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setOpenRemind | |
| Siren | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 26→setState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setMute, 41→setDuation | `setDuation` is a typo in the original firmware, preserved faithfully |
| SwitchRegister | CommandRegister | 11→setInitState, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 39→setDeviceAttributes, 48→DevEvent, 129→StatusChange, 130→powerReport, 131→Report | CommandRegister pattern reference implementation |
| P5029Register | CommandRegister | 23→getState, 26→setState, 39→setAttributes, 41→setMeterAttributes, 129→StatusChange, 131→Report | See Table 8.2 defect entry |
| Finger | DataPacket | 129→StatusChange, 131→Report, 22→getVersion, 23→getState, 26→setState | |
| PowerFailureDetector | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 39→setOption | |
| Thermostat | DataPacket | 129→StatusChange, 131→Report, 4→factoryReset, 22→getVersion, 23→getState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setCorrection, 41→setProperties, 48→getDREvents, 50→setDREvents, 51/53/54→setECO-family | Opcode 51 (`anasysGetECO`) sets `method = "setECO"` rather than a get-variant - identical to the real setECO decoder |
| MultiOutlet | DataPacket | 129→StatusChange, 130→powerReport, 131→Report, 4→factoryReset, 11→setInitState, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 36→setTimeZone | |
| InfraredRemoter | DataPacket | 131→Report, 4→factoryReset, 21→learn, 22→getVersion, 23→getState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 161-164→send (multiple IR-send opcodes) | The platform's IR-blaster device type |
| P7616Register (lock) | CommandRegister | 23→getState, 26→setState, 36→setTimeZone, 39→setAttributes, 40→Alert, 48→userManagement (9 sub-commands), 49→userManagementEvent, 129→StatusChange, 131→Report | Covers product keys 7616/7617/7618. See Table 8.2 defect entry |
| VibrationSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setOpenRemind | |
| WaterDepthSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setAttributes | |
| LeakSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setInterval | See Table 8.2 defect entry |
| VapeSoundDetector | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setProperties/setState | |
| GasSmokeSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 26→setState, 34→getSchedule, 35→setSchedule, 36→setTimeZone, 39→setInterval | |
| Lock | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 26→setState, 36→setTimeZone, 48→getUsers, 0-6→addPassword/delPassword/updatePassword/clearPassword/addTemporaryPWD family | Password readback only partially masked; PINs transmitted as plaintext (Section 10, Finding 8) |
| Sprinkler | DataPacket | 129→StatusChange, 131→Report, 4→factoryReset, 22→getVersion, 23→getState, 26→setState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 42→waterReport, 64→setManualWater | |
| OutletRegister | CommandRegister | 11/23/26/29/34/35/39/48/129/130/131, same table as SwitchRegister | See Table 8.2 defect entry |
| GarageDoor | DataPacket | 129→StatusChange, 130→powerReport, 131→Report, 4→factoryReset, 11→setInitState, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules | |
| Manipulator | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 4→factoryReset, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setOpenRemind | |
| P5005Register | CommandRegister | 23→getState, 26→setState, 29→setDelay, 34→getValveSchedules, 35→setValveSchedules, 36→setTimeZone, 37→getLeakSchedules, 38→setLeakSchedules, 39→setAttributes, 40→Alert, 41→setLeakAttributes, 48→clearAlarmState, 49→calibrate, 129→StatusChange, 131→Report | Valve/leak-controller combo device |
| SmartRemoter | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setSettings | |
| P5006Register | CommandRegister | 23→getState, 26→setState, 29→setDelay, 34→getValveSchedules, 35→setValveSchedules, 36→setTimeZone, 37→getLeakSchedules, 38→setLeakSchedules, 39→setAttributes, 40→Alert, 41→setMeterAttributes, 53→getValveMaintance, 54→setValveMaintance, 129→StatusChange, 131→Report | Most complete of the three P500x registers; also covers aliased product keys 5008/5018 |
| P5007Register | CommandRegister | 23→getState, 37→getLeakSchedules, 38→setLeakSchedules, 39→setAttributes, 40→Alert, 41→setMeterAttributes, 129→StatusChange, 131→Report | Leanest of the three - no valve delay, no valve maintenance |
| P5009Register | CommandRegister | 23→getState, 26→setState, 36→setTimeZone, 39→setAttributes, 40→Alert, 41→setMeterAttributes, 53→getValveMaintance, 54→setValveMaintance, 129→StatusChange, 131→Report | Different valve/alarm bit layout than the other two; the only handler whose encoders write back to local device-state storage as a side effect |
| BodySensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setInitState/setOpenRemind | Motion sensor |
| THSensor | DataPacket | 129→StatusChange, 131/5→Report, 40→Alert, 4→factoryReset, 22→getVersion, 23→getState, 39→setAlarm, 37→setProperties, 41→setCorrection, 42→DataRecord | Matches YS8003 (Section 4.2) |
| CSDevice | DataPacket (raw passthrough) | Report, sendCommand | Generic catch-all for devices with no dedicated codec; "CS" itself was not identified |
| Dimmer | DataPacket | 129→StatusChange, 130→powerReport, 131→Report, 40→Alert, 4→factoryReset, 11→setInitState, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setDeviceAttributes, 41→setAlarm | |

### B.2 HTTP API Handler Catalog (26 device types)

**Table B.2 - Full HTTP API handler catalog.** No declared 1:1 correspondence exists between this catalog and Table B.1 (naming conventions differ, e.g. `SwitchRegister` vs. `Switch`, and several LoRa-layer entries such as the P500x valve/leak registers have no obvious HTTP-API counterpart at all); matching a given physical device's entries across both layers was not attempted in this research and should not be assumed from similar names alone.

| Type Key | `nsDeviceType` | Methods | Notes |
|---|---|---|---|
| COSmokeSensor | `"hub"` | getState (→fetchState), fetchState | See Table 8.2 defect entry |
| Dimmer | `"Dimmer"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedules, setDelay, setInitState | |
| DoorSensor | *(unset)* | fetchState (strips `alertType`, not `location`), getState (→fetchState) | |
| Finger | `"finger"` | fetchState, getState (direct), toggle (hardcoded `state: "open"`) | |
| GarageDoor | `"garageDoor"` | fetchState, getState (direct), toggle (hardcoded `state: "open"`) | |
| Home | *(unset)* | getDeviceList, getDeviceList2, getGeneralInfo | Account-level aggregate endpoint, not an end-device type |
| Hub | `"hub"` | getState (renames `lte`→`cellular`), setWiFi, scanWiFiList (16s timeout), resetCellular | The gateway itself, not an end-device type |
| InfraredRemoter | `"infraredRemoter"` | fetchState, common, learn (15s timeout), getState, setTimeZone, getSchedules, setSchedules, send | |
| LeakSensor | `"leakSensor"` | fetchState, common, setSettings (→setInterval), getState | |
| Lock | *(unset)* | getState, setState, listPasswords, generateOTP, addPassword, delPassword, updatePassword, clearPassword, setTimeZone | |
| LockV2 | `"MFLock"` | fetchState, common, getState, setState, setTimeZone, userManagement, setAttributes | "MF" = multi-factor; uses the P7616Register family internally |
| Manipulator | `"manipulator"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedules, setDelay, setInitState | |
| MotionSensor | *(unset)* | fetchState, getState (→fetchState) | |
| MultiOutlet | `"multiOutlet"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedules, setDelay, setInitState | |
| MultiWaterMeterController | *(unset)* | fetchState, common, setTimeZone, getState, setAttributes, setState, setDelay, getValveSchedules, setValveSchedules, getLeakSchedules, setLeakSchedules, setMeterAttributes | Byte-identical to WaterMeterController below |
| Outlet | `"outlet"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedule (singular, →setSchedules), setSchedules, setDelay, setInitState | |
| PowerFailureAlarm | `"PFSensor"` | fetchState, getState (→fetchState) | |
| Siren | `"siren"` | fetchState, common, getState, setState, setDuration (→setDuation) | Matches the LoRa-layer `setDuation` typo |
| SmartRemoter | *(unset)* | fetchState, getState (→fetchState) | |
| Sprinkler | `"sprinkler"` | fetchState, common, getState, setState, setManualWater, getSchedules, setSchedules | |
| Switch | `"switch"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedules, setDelay, setInitState | |
| Thermostat | `"thermostat"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedules, setECO, setProperties, getDREvents, setDREvents | |
| THSensor | *(unset)* | fetchState (3-hour cache freshness, vs. 16-hour default elsewhere), getState (→fetchState) | |
| VibrationSensor | *(unset)* | fetchState, getState (→fetchState) | |
| WaterDepthSensor | *(unset)* | fetchState, common, getState (direct, not via common), setAttributes (→common) | |
| WaterMeterController | *(unset)* | fetchState, common, setTimeZone, getState, setAttributes, setState, setDelay, getValveSchedules, setValveSchedules, getLeakSchedules, setLeakSchedules, setMeterAttributes | Byte-identical to MultiWaterMeterController above |

## Appendix C: Repository and Tooling Map

- `chips/` - shared silicon documentation (YL09 SiP, P0603 daughter board)
- `hubs/` - per-hub-revision hardware/firmware/analysis artifacts
- `sensors/` - per-sensor-product hardware/firmware/analysis artifacts
- `fcc_filings/` - downloaded FCC filings and derived chip-identification writeups
- `reference_data/` - vendor SVDs, ROM ELFs, Rockchip boot binaries, datasheets
- `tools/` - Ghidra processor/loader/signature tooling, `fccid_downloader`, `rkdeveloptool`, analysis scripts, and `gaia` (Section 2.4)
- `docs/testing_methodology.md` - full network-behavior test plan and procedure (Section 9 source)
- `docs/writeup.md` - the project's original chronological narrative account, superseded for formal reference purposes by this paper
- `docs/diagrams/` - source SVG for Figures 1-3

## Appendix D: Hardware Debug Reference

**Table D.1 - ESP32 hub debug header (P1603 / P1604), 1.27mm pitch.**

| Pin | Shape | Normal Signal | Bootloader Signal |
|---|---|---|---|
| 0 | Square | GND | GND |
| 1 | Circle | VCC | VCC |
| 2 | Circle | ESP RX | ESP RX |
| 3 | Circle | ESP TX | ESP TX |
| 4 | Circle | ESP EN (unconfirmed) | VCC |
| 5 | Circle | ESP GPIO0 (unconfirmed) | GND |

P1605 (MediaTek MT7628NN) is architecturally unrelated to these two hubs and has not had its own debug header analyzed; this pinout does not apply to it.

**Table D.2 - Sensor debug header (P0706 board family), 5-pin.**

| Pin | Shape | Signal |
|---|---|---|
| 0 | Square | VCC/GND |
| 1 | Circle | SWDIO |
| 2 | Circle | SWCLK |
| 3 | Circle | VCC/GND |
| 4 | Circle | RESET |

These boards cannot be powered through the SWD debug probe itself (e.g. an ST-Link) and require an external power source while debugging.

**Table D.3 - YL09 SiP, SPI pins to the integrated radio.**

| Port | Bit | Signal |
|---|---|---|
| GPIOB | 0x8000 | MOSI |
| GPIOB | 0x4000 | MISO |
| GPIOB | 0x2000 | SCK |
| GPIOB | 0x1000 | NSS |
| GPIOB | 0x0800 | DIO0 |

**Table D.4 - YS7704 door sensor, GPIO assignments.**

| Port | Pin | Signal |
|---|---|---|
| GPIOA | 0x0100 | Reed switch sensor |
| GPIOC | 0x0200 | Red LED (active low) |
| GPIOC | 0x0100 | Green LED (active low) |
| GPIOC | 0x0080 | Button |

**Table D.5 - P1606 ("Hub 4") debug/USB harness connector.**

| Pin Label | Numbered Pin |
|---|---|
| ATE_RX | - |
| ATE_TX | - |
| ATE_GND | - |
| DEBUG_RX | - |
| DEBUG_TX | - |
| DEBUG_GND | - |
| USB0_DM | 1 |
| USB0_DP | 2 |
| SYS_5V | 3 |
| GND | GND |
| +3.3V | 4 |
| GND | GND |
| BURN | 5 |
| RESET | 6 |

The numbered-pin column refers to the specific breakout/probe fixture used to access this connector during the debug session, not a standardized signal pinout; it is retained here because it is what the original session notes recorded, but should not be treated as a universal pin numbering for this connector family.

Serial baud rate for this device (determined by brute-force probing while powering the board's 5V pin from the serial interface itself, not the board's DC jack) is 1,500,000. The board presents a login prompt on normal boot, consistent with the full Linux userspace confirmed in Section 2.3.

## Appendix E: References

1. Astrand, O. "Analyzing an ESP32 flash dump with Ghidra." *Medium*, 2020 (mirrored locally at `docs/references/`).
2. Astrand, O. "Reverse engineering of ESP32 flash dumps with Ghidra or IDA Pro." *Medium*, 2020 (mirrored locally at `docs/references/`). These two articles were the starting point for the ESP32/Xtensa Ghidra tooling pipeline described in Section 5.4; the processor-module and loader-plugin work referenced there substantially extended an existing, stalled community pull request building on this prior art.
3. YoSmart Inc. YL09 SiP Product Specification (datasheet). `https://www.yosmart.com/wp-content/uploads/userguide/YL09_SIP_Product-Specification.pdf` (mirrored locally at `chips/YL09/`).
4. Federal Communications Commission. Equipment Authorization filings under grantee code `2ATM7`. `https://fccid.io/2ATM7`.
5. ChirpStack (open-source LoRaWAN Network Server). `https://www.chirpstack.io/` - identified as embedded in the P1606 firmware (Section 6.2).
6. LoRa Alliance. LoRaWAN specification (version referenced informally during protocol comparison; not independently re-verified against a specific spec revision for this paper).

No broader literature review of prior consumer-IoT or LoRaWAN reverse-engineering research was performed for this paper (Section 2.8); patent filing numbers referenced during early-stage OSINT research (Section 2.1) were not retained and are not cited.

## Appendix F: Analyzed Artifacts (Reproducibility)

Every firmware image referenced by section above, with its exact size and SHA-256 checksum as committed to the repository. Recomputing these against a fresh checkout is the fastest way to confirm a given analysis claim is being checked against the same bytes this paper describes, **with one explicit exception**: the P1606 eMMC dump below was sanitized (live WiFi/MQTT credentials replaced) before publication, so its checksum verifies only that the *published, redacted* file is unmodified - it cannot be used to independently re-derive or spot-check the credential-dependent findings in Section 6.4/Section 10 (notably Finding 2), since the original unsanitized bytes are not published. No artifact is listed for P1604 or P1605 because none was captured (Section 12).

**Table F.1 - Analyzed firmware artifacts.**

| Artifact | Repository Path | Size (bytes) | SHA-256 |
|---|---|---|---|
| P0706 combined sensor firmware | `sensors/P0706/V1.0/firmware/factory_state/factory_state.bin` | 196,608 | `bf59b88ee733e4f7ec6209c78247fdb1d03f5b469ae688d86a7501a401ae810b` |
| YS7704 combined sensor firmware (Vx.x) | `sensors/YS7704/Vx.x/firmware/factory_state/factory_state.bin` | 196,608 | `fdea1eb36a3d4b6b3bea45f58125d20e5eef4865fa56bb9dda7aef8c44d7386e` |
| YS7704 V0418 excluded capture (not firmware, Section 7.5) | `sensors/YS7704/V0418/firmware/factory_state/0x08000000.bin` | 128 | `beae7d40f56f71ae96f6889aad29884793a289f35a7664b9eced0ea927ed2326` |
| YS7804 combined sensor firmware (V0464) | `sensors/YS7804/V0464/firmware/factory_state/factory_state.bin` | 532,480 | `f9a2618c6aff0823fa3021e0bab6276751e9d0e8192dfd646e41e27221bce42f` |
| YS8003 combined sensor firmware (V0309) | `sensors/YS8003/V0309/firmware/factory_state/factory_state.bin` | 131,072 | `0e2fff3fae6188a823444f525f96caf902e63963b1a643f141a0537192f17461` |
| YS8003 combined sensor firmware (Vx.x) | `sensors/YS8003/Vx.x/firmware/factory_state/factory_state.bin` | 196,608 | `77542d7d6b8b49f01d094c90afec32d177105a54ff1fc1bde97943b984a27993` |
| P1603 V1.0 factory-state hub firmware | `hubs/P1603/V1.0/firmware/factory_state/factory_state.bin` | 4,194,306 | `2e986ff7d633d2c3ea282a4dc5f0a58cc1d2dbaceb24bda82d5123f185bbf121` |
| P1603 V2.4 factory-state hub firmware | `hubs/P1603/V2.4/firmware/factory_state/factory_state.bin` | 16,777,224 | `77865c0d25d4cad7e2f41ef82cef8079eadd858190f8130522a9a4fef8d02765` |
| P1603 V1.0 intercepted OTA hub firmware | `hubs/P1603/V1.0/firmware/YS1603_0368_202312111745/YS1603_0368_202312111745.bin` | 931,680 | `0ee29f06c08fb1c75c13030ea5c9063c307957b0de16c26f6a59a1a0a1824a08` |
| P1606 application logic source (webpack bundle) | `hubs/P1606/V1.0/firmware/YS1606-UC_v0604/usr/lib/p1606/p1606mq-dev.tar.gz` | 749,544 | `aba5ccb919c1ff4f0f519dedfcaf80bab233dd2341a37d9d859492804c7f20d1` |
| P1606 eMMC dump (compressed; sanitized of live credentials prior to publication) | `hubs/P1606/V1.0/firmware/factory_state/factory_state.bin.xz` | 554,668,608 | `b814746a4f18236ace385319ef30dfb0fadd7982638dc5a20976cd6b53d9fe74` |

Tool versions: Ghidra 11.3.1 (sensor-firmware projects) and 12.1.2 (ESP32/`gaia`-automation projects), per Section 2.4. Exact versions of ancillary scripts (`js-beautify`, the Python-based dump-combination and NVS-parsing tools under `tools/scripts/`) were not separately recorded and should be assumed current-at-time-of-use rather than pinned.

---

*This paper consolidates findings as of its most recent revision. It supersedes the narrative account in `docs/writeup.md` for reference purposes; that document is retained for its chronological and methodological detail.*
