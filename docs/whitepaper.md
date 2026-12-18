# Reverse Engineering the YoLink LoRa Ecosystem: Hardware, Firmware, and Protocol Analysis

**A technical white paper consolidating the findings of the `yolink-re` project**

---

## Abstract

This paper presents a consolidated technical analysis of the YoLink home-automation ecosystem, a LoRa-based sensor and hub platform sold by YoSmart Inc. (FCC grantee code `2ATM7`). The analysis spans four hub hardware generations and five sensor product lines, covering hardware identification via public FCC certification filings, firmware extraction via UART/JTAG/eMMC access, static analysis of ARM Cortex-M0+ (STM32L0) sensor firmware and Xtensa (ESP32) and AArch64 (Rockchip) hub firmware, and empirical validation of network behavior. The system architecture is shown to consist of battery-powered LoRa end devices reporting to a hub that bridges LoRa traffic to an MQTT-based cloud backend built on an embedded ChirpStack LoRaWAN network server. Firmware-level analysis recovered the complete downlink/uplink command protocol for 25 sensor and actuator device classes, a from-scratch AES/MD5 cryptographic implementation on the sensor side, and the full application architecture of the newest hub generation's Node.js control-plane software. The analysis further documents several security-relevant findings, including hardcoded broker credentials, a computable local-API authentication token scheme, an unsigned firmware update mechanism, and a hub behavior that relays all received LoRa traffic to the vendor's cloud regardless of device ownership. None of these findings were disclosed to the vendor; they are presented here as neutral technical results.

---

## 1. Introduction

### 1.1 Scope and Objectives

YoLink is a consumer LoRa (Long Range radio) sensor ecosystem consisting of battery-powered sensors and actuators, a network hub, and a cloud backend reachable through a mobile application and a published cloud API. The platform advertises multi-mile LoRa range and long battery life, but offers no first-party mechanism for fully local control independent of the vendor's cloud infrastructure for most of the product's lifetime.

This project set out to determine the feasibility of operating the YoLink hub and sensor hardware without a dependency on YoSmart's cloud servers. Over the course of the work, the scope expanded to a general reverse-engineering effort covering:

- Hardware identification and chip-level teardown of four hub hardware revisions and five sensor products;
- Extraction and static analysis of firmware across three distinct processor architectures (ARM Cortex-M0+, Xtensa, and AArch64);
- Recovery of the LoRa application-layer protocol used between sensors, hubs, and the cloud;
- Recovery of the hub's internal application architecture, including its embedded LoRaWAN network server;
- Empirical, hardware-based testing of hub network behavior.

### 1.2 Document Organization

Section 2 describes the methodology used throughout the project. Section 3 presents the system architecture as understood at the conclusion of the analysis. Section 4 documents hardware identification findings. Sections 5–7 present firmware analysis results for each of the three hardware/processor platforms encountered (ESP32 hubs, the Rockchip-based hub, and STM32L0-based sensors). Section 8 catalogs the recovered application-layer protocol in full, including complete opcode-level command tables. Section 9 presents the full test procedures and results of empirical network-behavior testing. Section 10 consolidates security-relevant findings. Sections 11–13 discuss implications, limitations, and conclusions. Appendices provide an FCC ID mapping, a device-type name index, a repository/tooling map, complete hardware debug-pinout reference tables, and a list of references.

---

## 2. Methodology

### 2.1 OSINT, Patent, and FCC Filing Research

Every device that intentionally radiates RF and is sold in the United States must undergo FCC certification, and the supporting filings are public. YoSmart's filings are indexed under FCC grantee code `2ATM7`. Depending on how much of a given filing the manufacturer requested be withheld as confidential, filings can include internal teardown photographs, block diagrams, and test-setup descriptions. These filings were used for two purposes: (1) pre-purchase triage, to avoid buying and destructively tearing down hardware that was already a known variant of previously analyzed hardware, and (2) systematic chip identification, by rasterizing internal-photo exhibits at up to 1200 DPI and reading printed part markings directly from the resulting images. A purpose-built tool, `fccid_downloader`, was used to bulk-download filing exhibits (79 files, approximately 69 MB, across 7 filings relevant to this project).

Patent research was used as a secondary, earlier-stage OSINT source, prior to any hardware purchase. Searches of the vendor's name together with the hub-and-sensor LoRa concept surfaced patent filings that, while written in deliberately broad legal language rather than engineering specificity, gave early architectural hints about the general hub-to-sensor relationship as described by the vendor itself - informing purchase prioritization alongside the FCC-filing research above, before any of those hints were verified against real hardware.

### 2.2 Hardware Acquisition and Teardown

Physical units were purchased and disassembled to expose debug interfaces (UART, SWD/JTAG headers) and to photograph board revisions not adequately covered by FCC exhibits. A dedicated carrier board (built around an Orange Pi Compute Module) was fabricated to re-host a desoldered YL09 sensor chip for repeatable, focused analysis independent of the original product PCB.

### 2.3 Firmware Extraction

Firmware extraction methods varied by platform:

- **ESP32-based hubs (P1603/P1604):** flash dumped directly over the exposed UART debug header using standard ESP32 flashing tools; both factory-state and intercepted OTA-update images were captured.
- **STM32L0-based sensors:** flash and, where present, data-EEPROM regions dumped over SWD.
- **Rockchip-based hub (P1606):** two methods were evaluated. A Maskrom-mode read via `rkdeveloptool rl` completed without protocol errors but was found, on cross-comparison, to return silently corrupted data beyond the first several megabytes of the eMMC (an empty FAT32 volume where a populated one was expected, and a single repeating byte value across the entire ~27.8 GB root partition). The verified-correct method instead booted the SoC into a full Linux userspace from an SD card and read the eMMC block device directly through the kernel's own driver, streaming the image off-device over a network `dd`/`ssh` pipeline. This discrepancy between the two acquisition methods is treated as a methodological finding in its own right: a bulk read that completes cleanly at the protocol level is not sufficient evidence of data integrity, and cross-validation against a second, independent acquisition path is necessary before treating a dump as ground truth.

### 2.4 Static Analysis

Firmware images were analyzed in Ghidra (≥ 11.3.1 / 12.1.2 depending on project). For the STM32L0 sensor firmware, analysis used the `ARM:LE:32:Cortex:default` language with the vendor's CMSIS-SVD peripheral map loaded prior to auto-analysis. For the ESP32 hub firmware, a custom toolchain was assembled: a ported/maintained Xtensa processor module and ESP32-aware loader plugin (originally sourced from third-party research and substantially reworked), combined with Rizzo function-signature libraries and Ghidra Data Type archives generated by building stock `esp-idf` so that known vendor-SDK code could be identified and separated from YoLink's own application code. The Rockchip hub's primary application logic was not amenable to this approach, since it is a user-space Node.js application rather than native code; it was instead de-minified and manually restructured directly from its bundled JavaScript source (see Section 6).

### 2.5 Dynamic Network Testing

A written test plan (reproduced in full in Section 9) was executed against physical hub hardware to validate hypotheses formed during static analysis, including hub factory-reset/reflash recovery, default test-mode AP behavior, and - most significantly - whether a hub forwards LoRa traffic to the cloud regardless of the originating sensor's account association.

### 2.6 Network Traffic Interception

As a complement to firmware static analysis, a man-in-the-middle HTTP/TLS proxy (`mitmproxy`'s web UI, `mitmweb`) was deployed on a dedicated single-board-computer workbench to intercept traffic between a hub and the vendor's cloud. This provided a network-layer cross-check against the configuration-retrieval and MQTT-registration behavior inferred from firmware strings and serial logs (Section 5.1), rather than a replacement for the firmware-level analysis.

---

## 3. System Architecture

### 3.1 Overview

The platform follows a three-tier architecture:

1. **End devices** - battery-powered sensors and actuators communicating over a proprietary LoRa application-layer protocol (Section 7.2–7.3, Section 8.1);
2. **Hub** - a mains-powered gateway device that receives LoRa traffic, relays it over MQTT to the vendor's cloud, and (in the newest hardware generation) also runs a complete, embedded LoRaWAN network server and local MQTT broker;
3. **Cloud backend** - YoSmart's hosted infrastructure (`api.yolink.com`, `us.yosmart.com`), providing device registration, the published Open API, and the MQTT endpoint hubs register with.

### 3.2 Device Taxonomy

Four hub hardware generations and five sensor hardware designs were identified and analyzed, summarized in Section 4. All ESP32-based hubs (P1603, P1604) were found to run architecturally identical firmware (differing in enclosure, Ethernet presence, and in P1604's case a WROVER module with PSRAM for audio). The newest hub generation (P1606, Rockchip-based) represents a substantial architectural departure: a Linux-based device whose application logic runs as a Node.js process built on an embedded ChirpStack LoRaWAN network server (Section 6). The sensor lineup is architecturally uniform with one exception: all sensors except the YS8003 temperature/humidity sensor use the YL09 system-in-package (a YoLink-branded module combining an STM32L0 microcontroller die with an integrated SX1276-family LoRa radio); YS8003 instead uses the same STM32L0 core as a discrete MCU paired with a separate SX1276 radio module.

---

## 4. Hardware Analysis

### 4.1 Hub Hardware

| Product | Nickname | SoC / Platform | Radio | Notes |
|---|---|---|---|---|
| P1603 V1.0 | "mini hub" | ESP32-D0WD-V3 (bare die) | Semtech LLCC68 | Ethernet-capable; FCC `2ATM71603M` |
| P1603 V2.4 | "big hub" | ESP32-D0WD-V3 (bare die) | Semtech LLCC68 | Same electrical design as V1.0, larger enclosure; FCC `2ATM71603M` (shared) |
| P1604 V2.2 | "speaker hub" | ESP32-WROVER-E module (same die + PSRAM) | Semtech LLCC68 | No Ethernet; onboard PSRAM presumed for audio buffering; FCC `2ATM71604` |
| P1605 V1.3 | "Hub 3" | MediaTek MT7628NN (MIPS) | Unidentified (separate daughter card) | Architecturally unrelated to the ESP32 hubs; FCC `2ATM71605`; on-board 18650 Li-ion backup cell |
| P1606 V1.0 | "Hub 4" / "Local Hub" (model `YS1606`) | Rockchip (ARM, RK3568-class; ARM Trusted Firmware boot) | Semtech LLCC68 (confirmed via firmware log string) | Linux-based; no FCC ID located despite exhaustive search; LTE-capable |

All hub hardware exposes a 1.27 mm-pitch debug header carrying UART RX/TX, VCC, and GND at minimum. External peripheral chips identified via FCC teardown photography and datasheet cross-reference include an external SPI flash (GigaDevice GD25Q32/GD25VQ32 family on P1603; GD25Q64E plus PSRAM64H on P1604) and HanRun HR913550A Ethernet magnetics on the Ethernet-capable P1603. One small QFN package on P1603, the audio amplifier on P1604, and the LoRa radio chip on P1605's daughter card could not be identified; all three were confirmed to be genuinely out of focus in the FCC filings' own source photography at every rasterization resolution attempted, rather than a limitation of the analysis process.

### 4.2 Sensor Hardware

| Product | Description | Radio Platform | FCC ID |
|---|---|---|---|
| P0706 | Door/reed-switch sensor board (base design) | YL09 SiP | `2ATM77704` (shared with YS7704) |
| YS7704 | Door sensor (built on P0706 board family) | YL09 SiP | `2ATM77704` |
| YS7804 | Outdoor motion sensor (PIR, weatherproof, two-board) | YL09 SiP | `2ATM77805` |
| YS8003 | Temperature/humidity sensor (on-device LCD) | Discrete STM32L073RBT6 + separate SX1276 module | `2ATM78003` |
| P7805 | PIR motion sensor (round PCB, two-board) | Unidentified (no visible YL09 marking) | Not located (see Section 12) |

P0603, a daughter board present across all hub products and suspected to be a commercial-off-the-shelf component, could not be further identified and has no FCC filing of its own.

### 4.3 Chip Identification Summary

Systematic identification of chips visible in FCC internal-photo exhibits, cross-referenced against purchased hardware, resolved the following components with high confidence: Espressif ESP32-D0WD-V3 (bare die, P1603) and ESP32-WROVER-E module (P1604); Semtech LLCC68 LoRa transceiver (both ESP32 hub generations); MediaTek MT7628NN (P1605); YoLink YL09 SiP (confirmed in every sensor except YS8003); and discrete STMicroelectronics STM32L073RBT6 plus a separate Semtech SX1276 module (YS8003 specifically). Manufacturer datasheets were sourced and archived for every identified part. Notably, an initial identification linking P1605's FCC filing (`2ATM71605`) to the architecturally distinct P1606 hub was made in error during early-stage research and was later corrected by direct examination of P1606's own UART boot log, which shows ARM Trusted Firmware boot stages and an LPDDR4 DDR-training sequence inconsistent with P1605's MIPS-based SoC.

---

## 5. Firmware Analysis: ESP32 Hub Platform (P1603 / P1604)

### 5.1 Boot and Provisioning Flow

Serial-log analysis (firmware built on `esp-idf 3.2-dirty`) reconstructed the following factory boot sequence:

1. The hub starts its Ethernet interface (if present) and simultaneously broadcasts a WiFi access point.
2. If Ethernet link-up and DHCP succeed, the hub proceeds directly to cloud configuration retrieval.
3. If Ethernet is unavailable, the hub waits for a client to join its broadcast AP, serves a local web configuration page, accepts WiFi credentials, and attempts to join the specified network - looping back to AP-broadcast on failure.
4. Once network connectivity is established, the hub fetches its operating configuration from `api.yolink.com`. This endpoint appears to require no authentication beyond the hub's own UUID/serial number.
5. The hub registers with YoLink's cloud MQTT broker using credentials derived from the fetched configuration (`gwConfig` / `gwConfigMD5`).
6. The hub begins listening for LoRa traffic and forwards every received message over MQTT to the cloud, which may return an acknowledgment that is selectively relayed back to the reporting sensor over LoRa.

The factory-default test-mode access point credentials, extracted from NVS, are fixed, identical-across-units values rather than per-device generated:

| Hub | Default AP SSID | Default AP Password |
|---|---|---|
| P1603 V2.4 ("big hub") | `YoSmart_Test` | `4009618609` |
| P1603 V1.0 ("mini hub") | `ATE` | `12345678` |

### 5.2 Cloud Registration and `gwConfig`

The hub's cloud authentication material is stored in NVS (non-volatile storage) under a `gwConfig` key, validated against a companion `gwConfigMD5` digest. Both the unauthenticated configuration-fetch endpoint and the `gwConfig`/`gwConfigMD5` authentication mechanism were independently confirmed present in the ESP32 firmware binary, consistent with the behavior observed in serial logs.

### 5.3 LoRa-to-MQTT Relay Behavior

Static analysis suggested, and empirical testing (Section 9) later confirmed, that the hub forwards every LoRa message it receives over the air to the cloud via MQTT, independent of whether the transmitting sensor is registered to the hub's own YoLink account. The practical implication is that a hub can observe and relay LoRa traffic from sensors it has no account relationship with, provided they are within radio range.

### 5.4 Ghidra Tooling Pipeline

Because stock Ghidra historically lacked (and, even once native Xtensa support shipped, lacked ESP32-image-aware loading for) direct support for the ESP32's segmented flash-image format, a dedicated tooling pipeline was constructed: an Xtensa processor module and flash-image loader plugin, Rizzo function-signature libraries, and Ghidra Data Type archives - the latter two generated by building stock `esp-idf` so that vendor-SDK code could be fingerprinted and separated from YoLink's own application logic, concentrating manual analysis effort on custom code. A CMSIS-SVD loader was used to resolve peripheral memory-mapped I/O prior to auto-analysis. This pipeline produced a complete, annotated Ghidra project for the P1603 mini-hub's intercepted OTA firmware build; analysis of the hub's as-shipped factory-state firmware build was in progress at the time of writing.

### 5.5 Onboarding Key Recovery Attempt (Unresolved)

During the original analysis phase, an attempt was made to recover the encryption key(s) used during a hub's initial device-onboarding exchange with the vendor's cloud. This effort got close - enough partial recovery to confirm the general shape of the key-derivation approach - but was never fully closed out to a complete, reproducible key-recovery procedure. It is presented here honestly as an incomplete result rather than a confirmed finding, and is carried forward as an open item (Section 12).

---

## 6. Firmware Analysis: Rockchip "Hub 4" Platform (P1606)

### 6.1 Acquisition

See Section 2.3. The verified-correct full flash image (29.1 GB raw) was obtained by booting the SoC into a live Linux environment from an SD card and reading the eMMC block device directly through the kernel driver.

### 6.2 Application Architecture

Unlike the ESP32 hubs, P1606's application logic is not native code but a webpack/Terser-bundled Node.js application (a single 3.2 MB, single-line `index.js` file). The bundle was minified but not obfuscated - variable names were shortened, but string literals, `require()` calls, and property names survived intact. The bundle was split into its constituent 1,206 webpack modules and each module was fingerprinted against known third-party libraries (Express and its internal dependencies, MQTT.js, gRPC, protobuf/`jspb`, Redis, Luxon, the embedded `aedes` MQTT broker, and others). This process isolated 216 modules (approximately 13,600 lines) of application logic authored by YoSmart, all of which were hand-transcribed into clean, documented source with original behavior - including original bugs - preserved faithfully.

The resulting architecture is an embedded **ChirpStack** deployment (an open-source LoRaWAN network server), confirmed through four independent pieces of evidence: a configuration file matching ChirpStack's own config schema; an MQTT topic convention (`application/+/device/+/event/up`) matching ChirpStack's default; a gRPC authentication JWT whose decoded claims identify `chirpstack` as both issuer and audience; and an active gRPC client managing ChirpStack Tenants, DeviceProfiles, Applications, and Devices as part of normal operation, rather than as a passive integration.

### 6.3 Device Catalog and Command Routing

The hub decodes a connecting device's model identity from its LoRaWAN AppEUI via an internal product-numbering table, and routes uplinks to either the embedded local ChirpStack instance or the cloud bridge depending on the device's network address range - devices using a "locally administered" LoRaWAN NetID range are handled entirely locally, which is also the mechanism by which a bridged legacy (P1605) hub's traffic is kept from ever leaving the P1606 device. Every LoRa-layer device-type handler (25 total) and every HTTP-API-layer device handler (26 total) present in the bundle was fully cataloged and hand-transcribed; see Section 8 and Appendix B.

### 6.4 Authentication and Credential Schemes

Several authentication and credential schemes were recovered in full:

- **Local MQTT broker credentials.** The hub's own embedded MQTT broker (`aedes`, bound to port 18080 with no explicit host restriction specified in the code) is gated by a static, hardcoded username/password table for four internal client identities, present identically in every hub running this firmware build. A second, independent hardcoded credential pair for one of these identities was found in a separate module, and a third hardcoded credential pair gates an internal JWT issuer that further analysis confirmed to be unreachable dead code in this build.
- **Local HTTP API (LCSubnet) authentication.** The local HTTP API implements a standard-looking OAuth2/JWT flow, but every credential value in it - client secret, access-token signing key, refresh-token signing key - reduces to `MD5(subnetId:familyId[:loraNetId])`. Both `subnetId` and `familyId` are visible in ordinary cloud API responses, meaning a valid local-API access token can be computed for a given hub without ever contacting that hub.
- **Cloud registration signing key.** The hub's own cloud-registration flow signs a JWT over its hardware identifier (itself an MD5 hash of the CPU serial number and eMMC CID, not a secure-element-backed value) using a key computed as `MD5("ys.YoSmart.appId/d88b4c1606000000")` - a fixed value rather than a per-device negotiated secret.

### 6.5 Firmware Update Mechanism

The hub's remote update mechanism, reachable via the same command channel gated by the credentials in Section 6.4, downloads an operator-specified URL to local storage, optionally verifies an MD5 checksum (verification can be bypassed entirely by supplying the literal string `"ignore"` as the checksum parameter), and then installs the result by invoking `dpkg -i` on any bundled Debian packages and executing any bundled shell scripts directly. No cryptographic signature verification of the update payload is performed at any stage.

### 6.6 Legacy Hub Bridging

The firmware explicitly represents a connected legacy hub (matched by a device-ID pattern corresponding to P1605) as a managed device in its own right, strongly indicating that P1606 was designed, at least in part, to bridge the prior hub generation into the same ChirpStack-backed backend rather than to operate purely as an independent replacement.

### 6.7 Additional LAN-Reachable Surfaces

Three HTTP surfaces reachable from the local network without a token, gated only by a hostname/IP allowlist check, were identified: a diagnostics endpoint exposing hub and per-device state; a WiFi-configuration endpoint (consistent with use during AP-mode onboarding); and the Express mount point serving the hub's local implementation of the public Open API. Whether the embedded MQTT broker (Section 6.4) is reachable beyond localhost was not verified against physical hardware at the time of writing.

---

## 7. Firmware Analysis: Sensor Platform (YL09 / STM32L0)

### 7.1 Boot Chain and Flash Layout

All YL09-based sensors (and the discrete-MCU YS8003) are built on the STM32L0 Cortex-M0+ core, differing only in integrated versus discrete radio packaging and in flash/EEPROM capacity. Firmware for each sensor was combined from separately dumped flash and (where present) data-EEPROM regions into a single flat image at the chip's real base address for static analysis, with the gap between regions padded with the erased-flash value (`0xFF`) to preserve correct absolute addressing.

### 7.2 Cryptography

Full function-level analysis of the P0706 and YS7704 sensor firmware recovered a complete, from-scratch cryptographic implementation matching a LoRaWAN-style encrypt-and-authenticate pipeline: a full AES key schedule and ECB core, a complete AES-128-CMAC implementation (per RFC 4493), and AES-CTR payload encryption. A separate MD5-based digest chain was also identified; notably, it uses a non-standard, seeded initialization vector rather than the standard MD5 constants, making the resulting digest device- and key-specific by construction rather than a generic MD5 hash.

### 7.3 Downlink Command Protocol and Supporting Subsystems

Beyond cryptography, full analysis recovered: a complete downlink command protocol, including an OTA-style block-transfer sub-protocol and a privileged provisioning/erase command; a wear-leveled flash journal for persistent state; a complete software timer subsystem in the style of the LoRaMac-node reference implementation; and a fully-identified SX1276 radio driver. Firmware strings confirm the codebase is built from an ST vendor SDK tree with a YoLink-authored application layer on top, including a complete AT-command table consistent with debug-log output observed elsewhere in the project.

### 7.4 Cross-Device Architectural Consistency

Independent full analysis of the YS7704 sensor (585 functions analyzed, renamed, and exported) found it architecturally near-identical to P0706 at the function level - the same boot chain, cryptographic routines, LoRaWAN-style MAC layer, SX1276 driver, flash journal, and AT-command engine - despite being a byte-different firmware build, confirming both products share a common vendor-SDK-plus-application-layer codebase rather than being independently engineered. Function-level analysis of YS7804 and both available YS8003 firmware dumps was completed, though a full architectural findings write-up for those two products (in particular, whether YS8003's discrete-MCU design diverges from the shared codebase, and whether YS7804's PIR-specific logic represents meaningful divergence) remained open at the time of writing.

### 7.5 Data Integrity Note: An Excluded Invalid Dump

One captured image, `sensors/YS7704/V0418`, is explicitly excluded from this analysis and from the repository's combined-firmware pipeline. Its source capture (128 bytes, nominally a flash dump at address `0x08000000`) decodes as plain ASCII - `"k \r\n...ATE reed open ok \r\n"` - a captured UART/AT-command debug log, not a vector table or executable code. Whatever capture procedure produced this file did not actually read the chip's flash. It is retained in the repository unmodified, as capture evidence, but was never combined into a loadable firmware image or analyzed as such. This is noted here as a concrete instance of the general methodological point raised in Section 2.3: a completed capture procedure is not, by itself, evidence that the captured data is what it was assumed to be.

---

## 8. Protocol Catalog

### 8.1 LoRa-Layer Device Command Protocol

Analysis of the P1606 hub's embedded application logic (Section 6) recovered the complete command protocol for all 25 LoRa-layer device-type handlers implemented by the platform, spanning two structural patterns: an older, `switch`-statement-based pattern keyed on a raw opcode byte, and a newer, table-registration-based pattern that provides a uniform set of "common" commands (state query, firmware version query, factory reset) automatically for every device using it.

Certain opcodes are near-universal across device types and therefore form the shared protocol envelope: opcode `129` (`StatusChange`) and `131` (`Report`) appear in every device-type handler; `22` (`getVersion`), `23` (`getState`), and `4` (`factoryReset`) are near-universal; `34`/`35` (`getSchedules`/`setSchedules`) and `36` (`setTimeZone`) appear on every device type capable of local, hub-independent scheduling; and `40` (`Alert`) is universal among sensor-class devices but absent from pure actuator-class devices, consistent with the latter being command targets rather than event sources. The complete per-device table appears below as Table 8.1.

Several real firmware defects were identified only through full, line-by-line transcription of every handler (a catalog-only pass, recording opcodes without reading decode/encode logic, would not have surfaced these): a call to a non-existent buffer method in the leak-sensor decoder that would raise a runtime exception for a specific product variant; an encoder in a valve-controller handler that constructs its command bitmask using an AND-assignment against a seed value instead of an OR-assignment, rendering the transmitted bitmask effectively always zero; a mismatch between the credential-type marker byte used when encoding versus decoding "fob" credentials in a lock handler; a missing decode branch in one outlet-register handler's state-query method, present in the otherwise-identical switch-register handler and in the outlet handler's own report method; and a device-type routing field hardcoded to the wrong value in the carbon-monoxide/smoke-sensor HTTP handler, most likely a copy-paste error.

Two structural patterns coexist in the bundle: **CommandRegister-based** handlers (`register(opcodeId, "methodName", decode, encode)` calls - cleaner, more structured, and defined in both directions at once) and **DataPacket-subclass** handlers (a raw `switch(opcode)` with a separate `method = "..."` assignment per `case` - the older pattern). `DoorSensor` is the reference example of the DataPacket pattern; `SwitchRegister` is the reference example of the CommandRegister pattern.

**Table 8.1 - Complete LoRa-layer device command catalog (25 device types):**

| Device Type | Pattern | Commands (opcode → method) | Notes |
|---|---|---|---|
| DoorSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setOpenRemind | |
| Siren | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 26→setState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setMute, 41→setDuation | `setDuation` is a typo in the original firmware, preserved faithfully |
| SwitchRegister | CommandRegister | 11→setInitState, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 39→setDeviceAttributes, 48→DevEvent, 129→StatusChange, 130→powerReport, 131→Report | CommandRegister pattern reference implementation |
| P5029Register | CommandRegister | 23→getState, 26→setState, 39→setAttributes, 41→setMeterAttributes, 129→StatusChange, 131→Report | **Bug:** `setState`'s encoder builds its valve-selection and open/close bitmasks with `&=` (AND-assign) from non-zero seed values, which can only clear bits, never set them - the masks actually transmitted are effectively always zero |
| Finger | DataPacket | 129→StatusChange, 131→Report, 22→getVersion, 23→getState, 26→setState | |
| PowerFailureDetector | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 39→setOption | |
| Thermostat | DataPacket | 129→StatusChange, 131→Report, 4→factoryReset, 22→getVersion, 23→getState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setCorrection, 41→setProperties, 48→getDREvents, 50→setDREvents, 51/53/54→setECO-family | **Bug:** opcode 51 (`anasysGetECO`) sets `method = "setECO"` rather than a get-variant - identical to the real setECO decoder |
| MultiOutlet | DataPacket | 129→StatusChange, 130→powerReport, 131→Report, 4→factoryReset, 11→setInitState, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 36→setTimeZone | |
| InfraredRemoter | DataPacket | 131→Report, 4→factoryReset, 21→learn, 22→getVersion, 23→getState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 161-164→send (multiple IR-send opcodes) | The IR-blaster device type referenced in Section 1 |
| P7616Register (lock) | CommandRegister | 23→getState, 26→setState, 36→setTimeZone, 39→setAttributes, 40→Alert, 48→userManagement (9 sub-commands: getUserList/getUserCredentials/addUserCredential/delUserCredential/delUser/addTemporaryCredential/delTemporaryCredential/getTemporaryCredentials/none), 49→userManagementEvent, 129→StatusChange, 131→Report | Most complex handler in the bundle; registered under product keys "7616", "7617", "7618". **Bug:** outbound "Fob" credential-type marker byte (238) does not match the inbound detection byte for Fob credentials (216) |
| VibrationSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setOpenRemind | |
| WaterDepthSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setAttributes | |
| LeakSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setInterval | **Bug:** calls `buffer.readUint16BE` (lowercase - not a real method on Node's `Buffer`) in the "7904" product-key branch of both Report and setInterval decoding; would throw at runtime |
| VapeSoundDetector | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setProperties/setState | |
| GasSmokeSensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 26→setState, 34→getSchedule, 35→setSchedule, 36→setTimeZone, 39→setInterval | |
| Lock | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 26→setState, 36→setTimeZone, 48→getUsers, 0-6→addPassword/delPassword/updatePassword/clearPassword/addTemporaryPWD family | **Finding:** password readback only partially masked (first+last digit shown, middle starred); PINs set/updated as plaintext strings with no additional encryption beyond the LoRa MAC layer's own (see Section 10, item 8) |
| Sprinkler | DataPacket | 129→StatusChange, 131→Report, 4→factoryReset, 22→getVersion, 23→getState, 26→setState, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 42→waterReport, 64→setManualWater | |
| OutletRegister | CommandRegister | 11/23/26/29/34/35/39/48/129/130/131, same table as SwitchRegister | **Bug:** `getState` is missing the pulseMode/led/battery decode branch present in both SwitchRegister's `getState` and this module's own `Report` |
| GarageDoor | DataPacket | 129→StatusChange, 130→powerReport, 131→Report, 4→factoryReset, 11→setInitState, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules | |
| Manipulator | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 4→factoryReset, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setOpenRemind | |
| P5005Register | CommandRegister | 23→getState, 26→setState, 29→setDelay, 34→getValveSchedules, 35→setValveSchedules, 36→setTimeZone, 37→getLeakSchedules, 38→setLeakSchedules, 39→setAttributes, 40→Alert, 41→setLeakAttributes, 48→clearAlarmState, 49→calibrate, 129→StatusChange, 131→Report | Valve/leak-controller combo device |
| SmartRemoter | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setSettings | |
| P5006/P5007/P5009Register | CommandRegister | P5006: 23/26/29/34/35/36/37/38/39/40/41/53/54/129/131 (most complete of the three, also covers product keys "5008"/"5018"); P5007: 23/37/38/39/40/41/129/131 (leanest, no valve delay/maintenance); P5009: 23/26/36/39/40/41/53/54/129/131 (different valve/alarm bit layout) | **Finding:** P5009's `setAttributes`/`setMeterAttributes`/`setValveMaintance` encoders write their just-set values back into local device-state storage as a side effect - the only handler in the bundle where an encoder isn't a pure function |
| BodySensor | DataPacket | 129→StatusChange, 131→Report, 40→Alert, 22→getVersion, 23→getState, 39→setInitState/setOpenRemind | Motion sensor |
| THSensor | DataPacket | 129→StatusChange, 131/5→Report, 40→Alert, 4→factoryReset, 22→getVersion, 23→getState, 39→setAlarm, 37→setProperties, 41→setCorrection, 42→DataRecord | Matches YS8003 (Section 4.2) |
| CSDevice | DataPacket (raw passthrough) | Report, sendCommand | Generic passthrough/catch-all for devices with no dedicated codec (no structured field decoding - wraps the whole buffer as an opaque payload array); likely for private-label/OEM devices. "CS" itself was not identified |
| Dimmer | DataPacket | 129→StatusChange, 130→powerReport, 131→Report, 40→Alert, 4→factoryReset, 11→setInitState, 22→getVersion, 23→getState, 26→setState, 29→setDelay, 34→getSchedules, 35→setSchedules, 36→setTimeZone, 39→setDeviceAttributes, 41→setAlarm | |

Cross-table patterns: opcodes `129`/`131` (StatusChange/Report) are universal; `22`/`23`/`4` (getVersion/getState/factoryReset) are near-universal; `34`/`35`/`36` (schedules/timezone) appear on every device with local scheduling capability; `40` (Alert) is universal among sensor-class devices but absent from pure actuator-class devices (SwitchRegister, OutletRegister, GarageDoor). `WaterMeterController` and `MultiWaterMeterController` (HTTP-API layer, Table 8.2) are byte-for-byte identical modules, matching `SwitchRegister`/`OutletRegister`'s near-identical command tables at the LoRa layer.

### 8.2 HTTP API Layer

A parallel HTTP-based API surface, used by the hub's local and cloud-facing APIHandler framework, was fully cataloged across 26 device-type handler classes. Every class extends a common `APIHandler` base and is registered by a type-key string in a master registry; the boilerplate (`fetchState`/`common` wrapping a device-token check plus cached-state fetch, then stripping `location`) is nearly identical across most of them.

**Table 8.2 - Complete HTTP API handler catalog (26 device types):**

| Type Key | `nsDeviceType` | Methods | Notes |
|---|---|---|---|
| COSmokeSensor | `"hub"` | getState (→fetchState), fetchState | **Bug:** `nsDeviceType` of `"hub"` is almost certainly a copy-paste error - would misroute commands to a `hub.*` namespace |
| Dimmer | `"Dimmer"` | fetchState, common, getState, setState, setTimeZone, getSchedules, setSchedules, setDelay, setInitState | |
| DoorSensor | *(unset)* | fetchState (strips `alertType`, not `location`), getState (→fetchState) | |
| Finger | `"finger"` | fetchState, getState (direct), toggle (hardcoded `state: "open"`) | |
| GarageDoor | `"garageDoor"` | fetchState, getState (direct), toggle (hardcoded `state: "open"`) | |
| Home | *(unset)* | getDeviceList, getDeviceList2, getGeneralInfo | |
| Hub | `"hub"` | getState (renames `lte`→`cellular`), setWiFi, scanWiFiList (16s timeout), resetCellular | |
| InfraredRemoter | `"infraredRemoter"` | fetchState, common, learn (15s timeout), getState, setTimeZone, getSchedules, setSchedules, send | |
| LeakSensor | `"leakSensor"` | fetchState, common, setSettings (→setInterval), getState | |
| Lock | *(unset)* | getState, setState, listPasswords, generateOTP, addPassword, delPassword, updatePassword, clearPassword, setTimeZone | |
| LockV2 | `"MFLock"` | fetchState, common, getState, setState, setTimeZone, userManagement, setAttributes | "MF" = multi-factor; no corresponding LoRa-layer table entry under this exact key - uses the P7616Register family (Table 8.1) internally |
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

Additional cross-handler findings: `Finger` and `GarageDoor`'s `toggle` methods both send a hardcoded `state: "open"` command regardless of caller-supplied parameters. Cache-freshness windows vary meaningfully by sensor type (16 hours default, 3 hours for THSensor), consistent with how frequently each sensor class is expected to report. Several handlers never set `nsDeviceType` at all, relying on the request's own `method` field already carrying the correct device-family prefix. Tracing every handler's message-dispatch call site also surfaced and allowed correction of a parameter-order bug in the shared base class's own dispatch method (the 26 call sites were all already correct; only the base implementation was wrong).

---

## 9. Empirical Network Behavior Testing

### 9.1 Methodology and Full Test Procedures

A written test plan was executed in a fixed order against physical hub hardware, each test building on the confirmed result of the prior one. After the LoRa-relay test (Test 4), new flash dumps were taken from both hubs before proceeding, since both had by then connected to the vendor's cloud and may have taken a firmware update.

**Test 1 - Factory-state restoration.** Dump flash from Hub 1; compare against the original factory-state dump for differences (noting a firmware update could obscure the comparison); reflash the original factory-state dump; a successful reflash is taken as confirmation that restoring to factory state is possible.

**Test 2 - Default test-mode AP.** From the factory-default `gwConfig`, the device attempts to connect to a `YoSmart_Test` AP. Stand up an AP with that SSID and the password recovered from NVS (Section 5.1); power the hub with serial logging attached; confirm the device connects; use the serial log and network capture to inform next steps.

**Test 3 - Custom AP.** Using whichever hub the prior tests identify as appropriate, stand up a new AP with arbitrary SSID/credentials; write a new NVS/flash image containing those AP credentials to Hub 1; power with serial logging attached; confirm connection to the custom AP; re-attempt with Hub 2 if results are unremarkable.

**Test 4 - LoRa relay-all behavior.** Prerequisite: factory-state restoration (Test 1) must be possible. Before starting, remove Hub 1 from the researcher's own YoLink account, and start both hubs from factory state with serial logging running on each. Procedure: create two new email addresses and two new YoLink accounts from them; pair Hub 1 to the first account and Hub 2 to the second; with both hubs powered and connected, add a sensor to the first account; power off Hub 1 entirely; observe whether Hub 2 (paired to the second, unrelated account) still receives LoRa messages from the sensor; if so, check the first account's own mobile-app view to see whether the sensor's data continued updating despite Hub 1 being offline.

**Test 5 - Custom `gwConfig`, no prior cloud activation.** Prerequisite: the hub must be capable of receiving LoRa messages (a possible confound is whether YoLink's own activation procedure is itself required for this). Stand up a local MQTT broker; write a new NVS/flash image containing WiFi credentials and a custom `gwConfig` (using a purpose-built script to compute the matching `gwConfigMD5`) pointing at that local broker; flash to Hub 2; power with serial logging attached; monitor both the serial log and the local broker's own logs for received messages.

**Test 6 - Custom `gwConfig`, with prior cloud activation.** Same prerequisite as Test 5. Connect the hub to a YoLink account and add a sensor to it first; then write and flash the same kind of custom `gwConfig`/WiFi NVS image as Test 5; power with serial logging attached; monitor serial log and local broker logs for received messages.

**Test 7 - Custom `gwConfig` as a bridge to the vendor's cloud.** Configure the local MQTT broker as a bridge to YoLink's servers, using the connection parameters recovered from a stock `gwConfig`; write an NVS/flash image combining a custom AP and a `gwConfig` pointed at the local, bridging broker; flash to a hub; power with serial logging attached; verify via serial log, network capture, and broker logs that messages are received locally and forwarded onward; if bridging works, attempt to add a sensor through the vendor's mobile app; if that succeeds, stop the broker from forwarding to the vendor's cloud and verify messages are still received locally.

### 9.2 Results

| Test | Result |
|---|---|
| Test 1: Factory-state restoration via flash dump/reflash | **Confirmed** |
| Test 2: Default test-mode AP (`YoSmart_Test` / `ATE`) behavior | **Confirmed** - device connects to the factory-default AP as described |
| Test 3: Custom AP | Tested |
| Test 4: Hub relays all received LoRa traffic over MQTT regardless of registered account | **Confirmed** - using two independent hubs, each paired to a separate test account, a sensor registered only to the first account was observed by the second hub (powered, but with its paired account's own hub offline), with evidence the data still reached the first account's view in the vendor's mobile application |
| Tests 5-7: Custom `gwConfig` (no activation / with activation / bridge-to-cloud) | Tested; see Section 11.1 for the practical implications of these results for local control |

A separate, untested theory - whether the hub's initial network/credential provisioning could be performed over Bluetooth Low Energy, by analogy to a precedent set by another consumer IoT device's onboarding flow - remains open (Section 12).

---

## 10. Security-Relevant Findings

The following findings are presented as neutral technical results. None were disclosed to YoSmart; this is consistent with the project's disclosure stance throughout (see Section 11.2).

1. **Hardcoded local MQTT broker credentials** (P1606). Static, identical-across-devices credentials gate the hub's embedded MQTT broker, found in three separate locations in the firmware. The real-world network exposure of this broker (localhost-only versus LAN-reachable) was not verified against physical hardware.
2. **Computable local-API authentication tokens** (P1606). The local HTTP API's OAuth2/JWT scheme derives every credential from an MD5 hash of two identifiers that are visible in ordinary, unprivileged cloud API responses, allowing a valid local-API token to be minted offline without contacting the target hub.
3. **Unsigned firmware update mechanism** (P1606). The remote update command installs arbitrary downloaded content via `dpkg -i`/`bash` with no cryptographic signature check, and its own checksum verification step can be bypassed entirely.
4. **Computable cloud-registration signing key** (P1606). The signing key used to authenticate a hub's cloud-registration request is a fixed, publicly-derivable value rather than a per-device secret.
5. **Multiple LAN-reachable HTTP surfaces with only hostname-based access control** (P1606): a diagnostics endpoint, a WiFi-provisioning endpoint, and the local mount point for the public Open API, none requiring a token to reach from the same network segment.
6. **Indiscriminate LoRa-to-cloud relay** (P1603/P1604, and by extension any ESP32-generation hub): a hub forwards all received LoRa traffic to the vendor's cloud regardless of the sending sensor's account registration, which was empirically confirmed (Section 9.2). This is a privacy-relevant architectural property rather than an implementation bug, but one not disclosed in any user-facing documentation encountered during this research.
7. **Unauthenticated hub configuration retrieval** (P1603/P1604): the hub's own cloud-configuration fetch endpoint appears to require no credential beyond the hub's own (unauthenticated-to-obtain) UUID/serial number.
8. **Weak PIN handling in the lock device class** (P1606 application layer): PIN codes are transmitted in the outbound LoRa command payload as plaintext strings with no additional application-layer encryption beyond whatever transport-level encryption the LoRa MAC layer itself provides, and PIN readback is only partially masked.
9. **Firmware-level logic defects** with security or reliability relevance, summarized in Section 8.1 (leak-sensor runtime exception, valve-controller bitmask defect, lock credential-type mismatch, outlet state-query omission, device-routing misconfiguration).

---

## 11. Discussion

### 11.1 Implications for Local Control

The project's original objective - local, cloud-independent control of YoLink hardware - is shown by this analysis to be technically achievable along several paths: direct substitution of a custom `gwConfig` pointing at a self-hosted MQTT broker (confirmed to produce locally-received LoRa messages without a round trip to the vendor's cloud, Section 9.2), or, on the newest hub generation, direct interaction with its already-embedded ChirpStack instance and local MQTT broker, subject to the credential and authentication properties documented in Section 10. The vendor has since shipped an official local-control product offering (the P1606/`YS1606` "Local Hub" analyzed in Sections 4, 6, and 10), which substantially reduces the practical motivation for a from-scratch local-control implementation but does not diminish the technical findings themselves.

### 11.2 Disclosure Stance

Consistent with the project's position throughout its history, none of the findings in Section 10 - nor the earlier-stage findings concerning unauthenticated configuration retrieval and indiscriminate LoRa relay - were reported to YoSmart. They are presented in this paper purely as technical research results.

### 11.3 Scope Honesty

More physical hardware units were examined over the course of this project than are represented in the underlying repository or in this paper; the repository and this document represent a curated, reproducible subset of the full body of work.

---

## 12. Limitations and Open Items

- **P1606 FCC identification.** No FCC ID has been located for the P1606/`YS1606` hub despite an exhaustive search of the `2ATM7` grantee listing, direct ID guessing, and third-party FCC mirror sites. It is possible this device is certified under a modular/LTE certification rather than a standalone device ID, consistent with its advertised cellular capability.
- **P7805 FCC identification.** No FCC ID has been located for the P7805 motion sensor; an initial numeric-similarity guess was checked and found to correspond to a different, unrelated product.
- **Three unidentified components.** A QFN package on the P1603 board, the audio amplifier on P1604, and the LoRa radio chip on P1605's separate daughter card remain unidentified; this was confirmed to be a limitation of the available FCC source photography rather than the analysis method.
- **YS8003 flash-size discrepancy.** Two firmware dumps for the same discrete-MCU sensor report different flash capacities (128 KB and 192 KB), inconsistent with a single physical part; the cause has not been determined.
- **P1606 local MQTT broker exposure.** Whether the hub's embedded broker is reachable from the LAN or only from localhost has not been verified against physical hardware.
- **YS7804/YS8003 findings synthesis.** Function-level firmware analysis is complete for both products, but a full architectural findings write-up (of the kind completed for P0706/YS7704) remains outstanding.
- **P1603 factory-state firmware analysis.** Analysis of the hub's as-shipped (non-OTA) firmware build was in progress at the time of writing; the OTA-intercepted build has been fully analyzed.
- **P1606 ESP32-equivalent ESP32-image loading gap for the sensor platform.** Not applicable to P1606 (Linux-based), but noted for completeness: automated loading of the ESP32 hub's segmented flash image into the project's Ghidra automation tooling remains unsolved and currently requires a manual GUI-based workflow.
- **Untested BLE onboarding theory.** Whether hub initial-configuration could be performed over Bluetooth Low Energy was never tested.
- **Unresolved onboarding key recovery.** An attempt to recover the encryption key(s) used during a hub's initial onboarding exchange with the cloud (Section 5.5) got partway there but was never completed to a reproducible result.
- **YS7704 V0418 excluded dump.** This capture is not a flash dump (Section 7.5) and no replacement capture has been taken for this specific firmware version.

---

## 13. Conclusion

This paper has presented a complete technical picture of the YoLink LoRa ecosystem as understood through multi-year hardware, firmware, and network analysis: a three-tier architecture of LoRa end devices, a hub that has evolved from a comparatively simple LoRa-to-MQTT relay (ESP32 generation) into a full embedded LoRaWAN network server deployment (Rockchip generation), and a cloud backend whose authentication and provisioning mechanisms were recovered in detail. The sensor platform's complete cryptographic and command-protocol implementation was recovered through static analysis, and the newest hub generation's entire custom application logic was recovered through manual JavaScript bundle analysis, together yielding a full device-command protocol catalog spanning 25 LoRa-layer and 26 HTTP-API-layer device-type handlers. Several security-relevant findings were identified and are documented neutrally in Section 10. The project's original motivating question - whether local, vendor-independent control of this hardware is achievable - is answered affirmatively, with multiple viable technical paths identified and, for the LoRa-relay path, empirically confirmed.

---

## Appendix A: FCC ID to Device Mapping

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

## Appendix B: Device-Type Handler Index

The complete opcode-level command tables for all 25 LoRa-layer device types and all 26 HTTP-API-layer device types are reproduced in full in Tables 8.1 and 8.2 (Section 8). This appendix is retained only as a flat name index:

**LoRa-layer device types (25):** DoorSensor, Siren, SwitchRegister, P5029Register, Finger, PowerFailureDetector, Thermostat, MultiOutlet, InfraredRemoter, P7616Register (lock), VibrationSensor, WaterDepthSensor, LeakSensor, VapeSoundDetector, GasSmokeSensor, Lock, Sprinkler, OutletRegister, GarageDoor, Manipulator, P5005Register, SmartRemoter, P5006/P5007/P5009Register, BodySensor, THSensor, CSDevice (generic passthrough), Dimmer.

**HTTP-API-layer device types (26):** COSmokeSensor, Dimmer, DoorSensor, Finger, GarageDoor, Home, Hub, InfraredRemoter, LeakSensor, Lock, LockV2, Manipulator, MotionSensor, MultiOutlet, MultiWaterMeterController, Outlet, PowerFailureAlarm, Siren, SmartRemoter, Sprinkler, Switch, Thermostat, THSensor, VibrationSensor, WaterDepthSensor, WaterMeterController.

## Appendix C: Repository and Tooling Map

- `chips/` - shared silicon documentation (YL09 SiP, P0603 daughter board)
- `hubs/` - per-hub-revision hardware/firmware/analysis artifacts
- `sensors/` - per-sensor-product hardware/firmware/analysis artifacts
- `fcc_filings/` - downloaded FCC filings and derived chip-identification writeups
- `reference_data/` - vendor SVDs, ROM ELFs, Rockchip boot binaries, datasheets
- `tools/` - Ghidra processor/loader/signature tooling, `fccid_downloader`, `rkdeveloptool`, analysis scripts, and `gaia` (an MCP-driven Ghidra automation session used for the sensor-firmware analysis pipeline in Section 7)
- `docs/testing_methodology.md` - full network-behavior test plan and procedure (Section 9 source)
- `docs/writeup.md` - the project's original chronological narrative account, superseded for formal reference purposes by this paper

## Appendix D: Hardware Debug Reference

**ESP32 hub debug header (P1603 / P1604 / P1605), 1.27mm pitch:**

| Pin | Shape | Normal Signal | Bootloader Signal |
|---|---|---|---|
| 0 | Square | GND | GND |
| 1 | Circle | VCC | VCC |
| 2 | Circle | ESP RX | ESP RX |
| 3 | Circle | ESP TX | ESP TX |
| 4 | Circle | ESP EN (unconfirmed) | VCC |
| 5 | Circle | ESP GPIO0 (unconfirmed) | GND |

**Sensor debug header (P0706 board family), 5-pin:**

| Pin | Shape | Signal |
|---|---|---|
| 0 | Square | VCC/GND |
| 1 | Circle | SWDIO |
| 2 | Circle | SWCLK |
| 3 | Circle | VCC/GND |
| 4 | Circle | RESET |

These boards cannot be powered through the SWD debug probe itself (e.g. an ST-Link) and require an external power source while debugging.

**YL09 SiP, SPI pins to the integrated radio:**

| Port | Bit | Signal |
|---|---|---|
| GPIOB | 0x8000 | MOSI |
| GPIOB | 0x4000 | MISO |
| GPIOB | 0x2000 | SCK |
| GPIOB | 0x1000 | NSS |
| GPIOB | 0x0800 | DIO0 |

**YS7704 door sensor, GPIO assignments:**

| Port | Pin | Signal |
|---|---|---|
| GPIOA | 0x0100 | Reed switch sensor |
| GPIOC | 0x0200 | Red LED (active low) |
| GPIOC | 0x0100 | Green LED (active low) |
| GPIOC | 0x0080 | Button |

**P1606 ("Hub 4") debug/USB harness connector:**

| Pin Label | BitMagic Pin |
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

Serial baud rate for this device (determined by brute-force probing while powering the board's 5V pin from the serial interface itself, not the board's DC jack) is 1,500,000. The board presents a login prompt on normal boot, consistent with the full Linux userspace confirmed in Section 2.3.

## Appendix E: References

1. Astrand, O. "Analyzing an ESP32 flash dump with Ghidra." *Medium*, 2020 (mirrored locally in the repository at `docs/references/`).
2. Astrand, O. "Reverse engineering of ESP32 flash dumps with Ghidra or IDA Pro." *Medium*, 2020 (mirrored locally in the repository at `docs/references/`). These two articles were the starting point for the ESP32/Xtensa Ghidra tooling pipeline described in Section 5.4; the processor-module and loader-plugin work referenced there substantially extended an existing, stalled community pull request building on this prior art.
3. YoSmart Inc. YL09 SiP Product Specification (datasheet). `https://www.yosmart.com/wp-content/uploads/userguide/YL09_SIP_Product-Specification.pdf` (mirrored locally at `chips/YL09/`).
4. Federal Communications Commission. Equipment Authorization filings under grantee code `2ATM7`. `https://fccid.io/2ATM7`.
5. ChirpStack (open-source LoRaWAN Network Server). `https://www.chirpstack.io/` - referenced throughout Section 6 as the embedded LoRaWAN stack identified in the P1606 firmware.

---

*This paper consolidates findings as of the most recent analysis pass recorded in the `yolink-re` repository. It supersedes the narrative account in `docs/writeup.md` for reference purposes; that document is retained for its chronological and methodological detail.*
