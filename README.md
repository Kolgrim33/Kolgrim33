<p align="center">
  <a href="https://github.com/Kolgrim33">
    <img src="assets/hero.svg" width="100%" alt="Selby Mashiki // Kolgrim33 — Linux Kernel, Rust, LibreOffice, and Cybersecurity AI Engineer in Harare, Zimbabwe">
  </a>
</p>

<p align="center">
  <a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=21250426a8469d3bc43c2f0c69ed5497ee9ff7d4"><img src="https://img.shields.io/badge/LINUX%20KERNEL-3%20MERGED%20%2F%20LTS-00FF66?style=for-the-badge&logo=linux&logoColor=00FF66&labelColor=07140D" alt="Linux Kernel: 3 Merged / LTS"></a>
  <a href="https://gerrit.libreoffice.org/q/owner:mashikiselby@gmail.com"><img src="https://img.shields.io/badge/LIBREOFFICE-11%20VERIFIED%20PATCHES-39FF88?style=for-the-badge&logo=libreoffice&logoColor=39FF88&labelColor=07140D" alt="LibreOffice: 11 Verified Patches"></a>
  <a href="https://github.com/rust-lang/rust/pulls?q=author%3AKolgrim33"><img src="https://img.shields.io/badge/RUST--LANG%2FRUST-2%20MERGED-00D4AA?style=for-the-badge&logo=rust&logoColor=00D4AA&labelColor=07140D" alt="rust-lang/rust: 2 Merged"></a>
  <a href="https://huggingface.co/Kolgrim/hades"><img src="https://img.shields.io/badge/HADES%20AI-40.5M%20CYBER%20LLM-00FF66?style=for-the-badge&logo=huggingface&logoColor=00FF66&labelColor=07140D" alt="HADES AI: 40.5M Cybersecurity LLM"></a>
  <a href="https://committers.top/zimbabwe"><img src="https://img.shields.io/badge/ZIMBABWE-%231%20GITHUB%20COMMITTER-10B981?style=for-the-badge&logo=github&logoColor=10B981&labelColor=07140D" alt="#1 GitHub Committer in Zimbabwe"></a>
</p>

```text
kolgrim@harare:~$ whoami
Selby Mashiki (Kolgrim33) — Senior Software Engineer @ micro1 · Software Engineer @ Zimbabwean Astronomical Society
Linux Instructor @ Cisco Networking Academy · AI Research @ Algoverse · BSc IMT @ NUST
Focus: Linux kernel, Rust, LibreOffice (C++20 / rust_uno), offline-first security & defensive AI
```

---

## `[ 0x01 ]` HADES — From-Scratch Cybersecurity Foundation Model

<p align="center">
  <a href="https://huggingface.co/Kolgrim/hades">
    <img src="assets/gifs/hades-ai.gif" width="100%" alt="HADES 40.5M Cybersecurity LLM analyzing /var/log/auth.log with evidence-first citations and 0.0% invented IPs">
  </a>
</p>

**[HADES (`Kolgrim/hades`)](https://huggingface.co/Kolgrim/hades)** is an independent cybersecurity language model trained **from random initialization** (40.5M params · 10 layers · 8 heads · `d_model=512` · custom 16k BPE tokenizer · Apache-2.0) to turn Linux `/var/log/auth.log` windows into grounded, evidence-first incident reports with cited line numbers (`99.7%` in-distribution / `97.7%` held-out / `82.5%` real Loghub verdict accuracy · `100%` valid citations · `0.0%` invented IPs). Also ships a deterministic zero-model analyzer (`python -m hades.analyze /var/log/auth.log`).

---

## `[ 0x02 ]` Upstream Engineering — Linux Kernel, LibreOffice, Rust & SecOps

<table>
  <tr>
    <td width="50%">
      <a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=21250426a8469d3bc43c2f0c69ed5497ee9ff7d4">
        <img src="assets/gifs/linux-kernel.gif" width="100%" alt="Linux Kernel mainline, linux-next, 7.3-stable and 6.18-LTS contributions by Selby Mashiki">
      </a>
    </td>
    <td width="50%">
      <a href="https://gerrit.libreoffice.org/q/owner:mashikiselby@gmail.com">
        <img src="assets/gifs/libreoffice.gif" width="100%" alt="LibreOffice core contributions: merged tdf#97361, rust_uno FFI fix, and C++20 modernizations">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/rust-lang/rust/pull/165618">
        <img src="assets/gifs/rust-upstream.gif" width="100%" alt="rust-lang/rust merged PRs #165618 and #165518, hyprlock #1105, and Rust systems tools">
      </a>
    </td>
    <td width="50%">
      <a href="https://doi.org/10.5281/zenodo.23453955">
        <img src="assets/gifs/cybersecurity.gif" width="100%" alt="Cybersecurity & privacy arsenal: Tor attribute-inference paper, HADES, OmegaOS, R3KON GPT, Nyx Browser">
      </a>
    </td>
  </tr>
</table>

| Upstream Target | Contribution | Status |
|---|---|---|
| **[Linux Kernel (`21250426a846`)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=21250426a8469d3bc43c2f0c69ed5497ee9ff7d4)** | `memory: tegra`: fix `device_node` leak in `tegra186_mc_probe_device()` | **Merged in Mainline** (`7.3-stable` & `6.18-LTS` queued) |
| **[Linux Kernel (`0d4315a5c8e7`)](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=0d4315a5c8e70f5e59088eec1b4542d112bddb92)** | `pinctrl: nuvoton`: fix `fwnode_handle` leaks in `npcm7xx_gpio_of()` / `npcm8xx_gpio_fw()` | **Merged in `linux-next`** |
| **[Linux Kernel (`be777629f979`)](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=be777629f979be639384d5d9dbca47b9ccebc7df)** | `of: overlay`: fix `device_node` leak when attaching node to changeset fails | **Merged in `linux-next`** |
| **[LibreOffice `#214514`](https://gerrit.libreoffice.org/c/core/+/214514)** | `tdf#97361`: modernize `xstyleloader.py` & `check_flies.py` | **Merged** |
| **[LibreOffice `#214519` + 9 C++20/UNO](https://gerrit.libreoffice.org/q/owner:mashikiselby@gmail.com)** | `rust_uno` sequence FFI signature/leak fix + C++20 (`std::ranges`, `contains()`, `std::size()`, UNO errors) | **10/10 Jenkins `Verified +1`** (In Review) |
| **[`rust-lang/rust #165618`](https://github.com/rust-lang/rust/pull/165618)** | Implement `RangeIntersect` on `core::range` types | **Merged** |
| **[`rust-lang/rust #165518`](https://github.com/rust-lang/rust/pull/165518)** | Style guide: remove explicit ABI rule on `extern` items | **Merged** |
| **[`hyprwm/hyprlock #1105`](https://github.com/hyprwm/hyprlock/pull/1105)** | Ignore null textures in `unload()` and unload label/image resources by `resourceID` | **Merged** |
| **[`rust-lang/rust #165619` · `#166573`](https://github.com/rust-lang/rust/pulls?q=author%3AKolgrim33+is%3Aopen)** | Boolean expressions in `is_*_feature_detected!` · bootstrap stage0 `rustc-src` fix | **Open** |

---

## `[ 0x03 ]` Featured Build — AppBridge

<p align="center">
  <a href="https://github.com/Kolgrim33/appbridge">
    <img src="assets/gifs/appbridge-demo.gif" width="100%" alt="AppBridge: Run and convert apps across Linux, Windows and macOS with static inspection and reproducible bundles">
  </a>
</p>

**[AppBridge](https://github.com/Kolgrim33/appbridge)** is a Rust-powered universal application portability engine that statically inspects binaries, maps Debian-to-Arch dependencies, and builds verifiable `.appbridge` bundles — featured in ***This Week in Rust* (`#678`)**. Contributors welcome via [`good first issue`](https://github.com/Kolgrim33/appbridge/labels/good%20first%20issue).

---

## `[ 0x04 ]` Shipped Systems & Research

<table>
  <tr>
    <td width="50%"><a href="https://huggingface.co/Kolgrim/hades"><img src="assets/cards/hades.svg" width="100%" alt="HADES-40.5M: From-scratch PyTorch cybersecurity foundation model for Linux auth.log threat analysis"></a></td>
    <td width="50%"><a href="https://github.com/Kolgrim33/appbridge"><img src="assets/cards/appbridge.svg" width="100%" alt="AppBridge: Run and convert apps across Linux, Windows and macOS with pre-flight safety checks"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://omega-os.co.zw"><img src="assets/cards/omegaos.svg" width="100%" alt="OmegaOS: Offline-first Linux distro for older hardware & cybersecurity learning. Devpost Winner."></a></td>
    <td width="50%"><a href="https://doi.org/10.5281/zenodo.23453955"><img src="assets/cards/tor.svg" width="100%" alt="Tor Hides Your IP, Not Your Words: Free LLMs inferred anonymous authors' personal attributes at 64.3% accuracy"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Kolgrim33/broom"><img src="assets/cards/broom.svg" width="100%" alt="broom: Zero-dependency Rust CLI to find and sweep stale build artifacts and dev caches"></a></td>
    <td width="50%"><a href="https://nyx.co.zw"><img src="assets/cards/nyx.svg" width="100%" alt="Nyx Browser: Android privacy browser with tracker shield, Tor mode and lite mode. 100+ users."></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://huggingface.co/Kolgrim/farzenith-small-v1"><img src="assets/cards/farzenith.svg" width="100%" alt="FarZenith-v1: From-scratch astronomy language model that turns questions into physics simulations"></a></td>
    <td width="50%"><a href="https://zas-explore-universe.web.app"><img src="assets/cards/zas.svg" width="100%" alt="ZAS: Explore the Universe — Zimbabwean Astronomical Society mobile app live on Google Play"></a></td>
  </tr>
</table>

### Full Arsenal

**Security, Privacy & AI**
- **[HADES (`Kolgrim/hades`)](https://huggingface.co/Kolgrim/hades)** — 40.5M-parameter from-scratch cybersecurity log-analysis LLM + deterministic evidence-first CLI
- **[Tor Hides Your IP, Not Your Words](https://github.com/Kolgrim33/tor-words-paper)** ([DOI](https://doi.org/10.5281/zenodo.23453955)) — Open-code privacy paper evaluating free-LLM attribute inference against anonymity tools
- **[OmegaOS](https://github.com/Kolgrim33/OmegaOS)** — Offline-first Linux distro for cybersecurity education (Devpost Winner · 2nd place, InnovatorsX Startup Sprint)
- **[R3KON GPT](https://github.com/Kolgrim33/r3kon)** — Offline cybersecurity AI assistant (Devpost Winner)
- **[omega-lang](https://github.com/Kolgrim33/omega-lang)** — Rust-built scripting language for security automation
- **[HADES Web Watcher](https://github.com/Kolgrim33/HADES--WEB-WATCHER)** — Cross-web OSINT username reconnaissance tool
- **[deepseek-cyber-eval](https://github.com/Kolgrim33/deepseek-cyber-eval)** — Cybersecurity evaluation suite for DeepSeek models
- **[Centium VPN](https://github.com/Kolgrim33/centiumvpn)** — Tor-backed privacy VPN

**Rust & Linux Systems**
- **[appbridge](https://github.com/Kolgrim33/appbridge)** — Cross-OS binary portability engine (*This Week in Rust* `#678`)
- **[broom](https://github.com/Kolgrim33/broom)** — Zero-dependency Rust CLI for sweeping stale build artifacts & dev caches (Trendshift)
- **[netscope](https://github.com/Kolgrim33/netscope)** — Rust TUI that maps network interfaces, routes & devices as a live graph
- **[hyprkit](https://github.com/Kolgrim33/hyprkit)** — Hyprland toolkit with Waybar module manager, doctor & config linter
- **[centium](https://github.com/Kolgrim33/centium)** · **[pkgstory](https://github.com/Kolgrim33/pkgstory)** · **[arch-doctor](https://github.com/Kolgrim33/arch-doctor)** — Arch Linux UX, `pacman.log` timeline & rolling-release health diagnostics
- **[linux_replay](https://github.com/Kolgrim33/linux_replay)** · **[rulesmith](https://github.com/Kolgrim33/rulesmith)** · **[webterm](https://github.com/Kolgrim33/webterm)** — System timeline replay, interactive firewall builder & browser Linux terminal (`axum`)

---

## `[ 0x05 ]` Experience & Stack

- **Senior Software Engineer**, micro1 — *present*
- **Software Engineer**, Zimbabwean Astronomical Society (`ZAS`) — *Oct 2026 – present*
- **Upstream Contributor**, `torvalds/linux`, `rust-lang/rust`, `LibreOffice`, `hyprwm/hyprlock` — *Aug 2026 – present*
- **Linux Instructor**, Cisco Networking Academy — *Jun 2026 – present*
- **AI Research**, Algoverse · **BSc Information Management & Technology**, NUST (Zimbabwe)

| Layer | Stack |
|---|---|
| **Languages** | Rust · C · C++20 · Python · TypeScript · Kotlin |
| **Systems** | Linux Kernel · Arch Linux · Hyprland · LibreOffice UNO · Docker |
| **AI / Security** | PyTorch · Hugging Face · Log Analysis · Tor / OSINT · AppSec |
| **Apps** | Android · React Native / Expo · Firebase |

---

<p align="center">
  <a href="https://huggingface.co/Kolgrim"><img src="https://img.shields.io/badge/Hugging%20Face-Kolgrim-00FF66?style=flat-square&logo=huggingface&logoColor=00FF66&labelColor=07140D" alt="Hugging Face"></a>
  <a href="https://gerrit.libreoffice.org/q/owner:mashikiselby@gmail.com"><img src="https://img.shields.io/badge/LibreOffice-Gerrit-39FF88?style=flat-square&logo=libreoffice&logoColor=39FF88&labelColor=07140D" alt="LibreOffice Gerrit"></a>
  <a href="https://doi.org/10.5281/zenodo.23453955"><img src="https://img.shields.io/badge/Zenodo-Research%20DOI-00D4AA?style=flat-square&logo=zenodo&logoColor=00D4AA&labelColor=07140D" alt="Zenodo"></a>
  <a href="https://devpost.com/mashikiselby"><img src="https://img.shields.io/badge/Devpost-3x%20Winner-10B981?style=flat-square&logo=devpost&logoColor=10B981&labelColor=07140D" alt="Devpost"></a>
  <a href="https://www.linkedin.com/in/selby-mashiki-974a58229/"><img src="https://img.shields.io/badge/LinkedIn-Selby%20Mashiki-00FF66?style=flat-square&logo=linkedin&logoColor=00FF66&labelColor=07140D" alt="LinkedIn"></a>
</p>
