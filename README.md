# yolink-re

A reverse-engineering project covering YoLink's consumer LoRa hub/sensor ecosystem: hardware teardown, firmware extraction, Ghidra-based static analysis, and network-behavior testing, across four hub hardware generations and five sensor products. This repo consolidates and supersedes the earlier `yolink` and `yolink_re` repos.

**Start here:**
- [docs/whitepaper.md](docs/whitepaper.md) - formal technical write-up of every finding in this repo (architecture, firmware, protocol, and security analysis), including a **Limitations and Open Items** section for anyone picking this up
- [docs/writeup.md](docs/writeup.md) - the original chronological narrative account of the project
- [docs/testing_methodology.md](docs/testing_methodology.md) - the test plan behind the hub/LoRa/MQTT behavior findings

## Scope, disclaimer, and disclosure

This is independent research, not affiliated with or endorsed by YoSmart/YoLink. It exists to document how the hardware and firmware actually work, including some security-relevant findings (see the white paper's Security Findings section). Those findings were **not** reported to the vendor; they are published here as neutral technical results, consistent with this project's disclosure stance throughout. Everything here is provided as-is, for research and educational purposes, with no warranty - see [LICENSE](LICENSE).

Firmware images, FCC filing exhibits, and datasheets in this repo are the vendor's/manufacturers' own copyrighted material, captured and included here for research purposes; the MIT license below covers this repository's own original writeups, scripts, and tooling, not that third-party content.

## Cloning

```
git clone git@github.com:dynacylabs/yolink-re.git
cd yolink-re
git submodule update --init
```

**Do not** use `--recurse-submodules` (on the `clone` or `submodule update` command). Several submodules embed their own copies of other submodules already vendored directly in this repo (see [tools/ghidra/README.md](tools/ghidra/README.md)); recursing would check out duplicate copies. The command above initializes only this repo's direct submodules, which is what you want.

**Note:** `git submodule update --init` (with no path arguments) also pulls three multi-gigabyte submodules (`tools/esp-idf/esp-idf_elfs`, `tools/esp-idf/esp-idf_gdt`, `tools/esp-idf/esp-idf_rizzo`, ~15GB combined) - there is no `.gitmodules` setting that makes plain `--init` skip them. If you don't need those, initialize everything else explicitly instead:

```
git submodule update --init -- $(git config -f .gitmodules --get-regexp path | awk '{print $2}' | grep -vE 'esp-idf_(elfs|gdt|rizzo)')
```

See [tools/README.md](tools/README.md) for what those three submodules are for if you do need them.

## Structure

- [chips/](chips) - shared components used across multiple products (e.g. the YL09 SiP)
- [hubs/](hubs) - one directory per hub product/revision: board photos, firmware dumps, Ghidra projects, serial logs
- [sensors/](sensors) - one directory per sensor product/revision, same layout as hubs
- [docs/](docs) - writeup, testing methodology, Ghidra setup notes, reference articles
- [fcc_filings/](fcc_filings) - downloaded FCC certification filings per device, plus chip identification writeups sourced from their internal-photos exhibits
- [reference_data/](reference_data) - vendor SVDs/ELFs/boot binaries shared across devices
- [tools/](tools) - Ghidra plugins, esp-idf-based artifact generators, flashing tools, misc scripts, `fccid_downloader`

Each hardware directory has its own `README.md` describing what's there; `firmware/<name>/factory_state` is always the as-shipped dump, other names indicate OTA/intercepted updates.

## Status and open items

Hardware identification and firmware analysis are substantially complete for most devices in this repo; a few items remain open for whoever picks this up next - unidentified FCC filings (P1606, P7805), three unidentified chips, two sensors (YS7804, YS8003) whose completed function-level analysis hasn't yet been written up as architecture findings, and the ESP32 hub's segmented flash image still needing a proper automated-loader fix. See the white paper's [Limitations and Open Items](docs/whitepaper.md#12-limitations-and-open-items) section for the full, current list.

## License

This repository's own original content (writeups, documentation, and the scripts/tooling authored here) is released under the [MIT License](LICENSE). Vendored third-party tooling under `tools/` retains its own upstream license (see each submodule's own repository); firmware, FCC filing exhibits, and datasheets are vendor/manufacturer copyrighted material included here for research purposes only.

## Background
- FCC filings for YoSmart devices: https://fccid.io/2ATM7
