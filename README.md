<a href="https://github.com/Kolgrim33"><img src="assets/hero.svg" width="100%" alt="Selby Mashiki. Software engineer in Harare, Zimbabwe. I build Linux, Rust, security and astronomy software."></a>

I'm a software engineer at the Zimbabwean Astronomical Society, a student at the National University of Science and Technology (NUST), and a Linux instructor with Cisco Networking Academy. I also do AI research with Algoverse.

Most of what I build sits close to the operating system: a Linux distribution, a universal app portability engine in Rust, a privacy browser, terminal tools, and research on what language models can learn about people who think they are anonymous.

## Upstream — Linux Kernel, Rust & Open Source

Code I've sent to projects other people maintain.

<table>
  <tr>
    <td width="50%"><a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=21250426a8469d3bc43c2f0c69ed5497ee9ff7d4"><img src="assets/gifs/linux-kernel.gif" width="100%" alt="Linux Kernel patches: merged into mainline and linux-next"></a></td>
    <td width="50%"><a href="https://github.com/rust-lang/rust/pull/165518"><img src="assets/gifs/rust-upstream.gif" width="100%" alt="rust-lang/rust upstream contributions: merged PRs #165518 and #165618 plus open compiler and bootstrap PRs"></a></td>
  </tr>
</table>

| Project | Contribution | Status |
|---|---|---|
| [Linux kernel (`21250426a846`)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=21250426a8469d3bc43c2f0c69ed5497ee9ff7d4) | Fix `device_node` reference leak in `tegra186_mc_probe_device()`, NVIDIA Tegra memory-controller driver | Merged in mainline (`torvalds/linux`; backporting to `7.3-stable` & `6.18-stable` LTS) |
| [Linux kernel (`0d4315a5c8e7`)](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=0d4315a5c8e70f5e59088eec1b4542d112bddb92) | Fix `fwnode_handle` leaks in `npcm7xx_gpio_of()` and `npcm8xx_gpio_fw()`, Nuvoton pinctrl driver | Merged in `linux-next` |
| [Linux kernel (`be777629f979`)](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/commit/?id=be777629f979be639384d5d9dbca47b9ccebc7df) | Fix `device_node` leak when attaching node to changeset fails in `of: overlay` | Merged in `linux-next` |
| [rust-lang/rust #165518](https://github.com/rust-lang/rust/pull/165518) | Style guide: remove the rule that `extern` items must spell out their ABI, following a Style Team decision | Merged |
| [rust-lang/rust #165618](https://github.com/rust-lang/rust/pull/165618) | Implement `RangeIntersect` on `core::range` types | Merged |
| [hyprwm/hyprlock #1105](https://github.com/hyprwm/hyprlock/pull/1105) | Ignore null textures in `unload()` and unload label/image resources by `resourceID` | Merged |
| [rust-lang/rust #165619](https://github.com/rust-lang/rust/pull/165619) | Support boolean expressions in `is_*_feature_detected!` | Open |
| [rust-lang/rust #166573](https://github.com/rust-lang/rust/pull/166573) | Bootstrap: don't symlink `rustc-src` into stage0 sysroot | Open |

## Featured — AppBridge

<p align="center">
  <a href="https://github.com/Kolgrim33/appbridge"><img src="assets/gifs/appbridge-demo.gif" width="100%" alt="AppBridge: Run and convert apps across Linux, Windows and macOS with static inspection and reproducible bundles"></a>
</p>

**[AppBridge](https://github.com/Kolgrim33/appbridge)** is a Rust-powered universal application portability engine that statically inspects binaries, maps Debian-to-Arch dependencies, and produces verifiable `.appbridge` bundles — featured in *This Week in Rust* (`#678`). Contributors welcome: check out the [`good first issue`](https://github.com/Kolgrim33/appbridge/labels/good%20first%20issue) list!

## Projects

<table>
  <tr>
    <td width="50%"><a href="https://github.com/Kolgrim33/appbridge"><img src="assets/cards/appbridge.svg" width="100%" alt="AppBridge: Run and convert apps across Linux, Windows and macOS with pre-flight safety checks. Featured in This Week in Rust."></a></td>
    <td width="50%"><a href="https://omega-os.co.zw"><img src="assets/cards/omegaos.svg" width="100%" alt="OmegaOS: an offline-first Linux distribution for older hardware, built for cybersecurity learning. 2nd place, InnovatorsX Startup Sprint."></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://nyx.co.zw"><img src="assets/cards/nyx.svg" width="100%" alt="Nyx Browser: a privacy browser for Android with a tracker shield, private tabs, Tor mode and a lite mode. 100+ users."></a></td>
    <td width="50%"><a href="https://zas-explore-universe.web.app"><img src="assets/cards/zas.svg" width="100%" alt="ZAS: Explore the Universe, the Zimbabwean Astronomical Society app with 19 lessons, tonight's sky and certificates."></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://doi.org/10.5281/zenodo.23453955"><img src="assets/cards/tor.svg" width="100%" alt="Tor Hides Your IP, Not Your Words: free LLMs inferred anonymous users' personal attributes from their text at 64.3% accuracy."></a></td>
    <td width="50%"><a href="https://huggingface.co/Kolgrim/farzenith-small-v1"><img src="assets/cards/farzenith.svg" width="100%" alt="FarZenith: a from-scratch astronomy language model that turns questions into physics simulations."></a></td>
  </tr>
</table>

Source: [AppBridge](https://github.com/Kolgrim33/appbridge), [OmegaOS](https://github.com/Kolgrim33/OmegaOS), [Nyx Browser](https://github.com/Kolgrim33/Nyx-Browser-), [Tor paper code and data](https://github.com/Kolgrim33/tor-words-paper), [netscope](https://github.com/Kolgrim33/netscope).

### More

**Rust**
- [appbridge](https://github.com/Kolgrim33/appbridge), universal application portability engine for running and converting software across Linux, Windows and macOS
- [broom](https://github.com/Kolgrim33/broom), zero-dependency Rust CLI to find and sweep stale build artifacts and dev caches
- [netscope](https://github.com/Kolgrim33/netscope), a Rust terminal app that shows your interfaces, routes and devices as a graph
- [omega-lang](https://github.com/Kolgrim33/omega-lang), a small language for security scripting
- [linux_replay](https://github.com/Kolgrim33/linux_replay), a timeline of your Linux setup from system logs and package history
- [rulesmith](https://github.com/Kolgrim33/rulesmith), build firewall rules with the arrow keys instead of typing them

**Arch Linux and Hyprland**
- [hyprkit](https://github.com/Kolgrim33/hyprkit), a Hyprland toolkit with a Waybar module manager, a doctor and a config linter
- [centium](https://github.com/Kolgrim33/centium), a friendlier wrapper around Arch package management
- [pkgstory](https://github.com/Kolgrim33/pkgstory), your Arch install's history, told from `pacman.log`
- [arch-doctor](https://github.com/Kolgrim33/arch-doctor), health checks for a rolling-release system

**Security and AI**
- [HADES web watcher](https://github.com/Kolgrim33/HADES--WEB-WATCHER), find where a username appears across the web
- [R3KON](https://github.com/Kolgrim33/r3kon), an offline AI assistant for cybersecurity training
- [deepseek-cyber-eval](https://github.com/Kolgrim33/deepseek-cyber-eval), a cybersecurity evaluation suite for DeepSeek models
- [Centium VPN](https://github.com/Kolgrim33/centiumvpn), a Tor-based VPN

**Apps**
- [MyCharacter AI](https://mycharacterai.web.app), chat with original characters, including African storytellers from twelve countries
- [Aethar Tech](https://aethar-tech.web.app), the studio behind Nyx Browser

## Experience

- **Software Engineer**, Zimbabwean Astronomical Society, Oct 2026 to now
- **Linux kernel & Rust contributor**, `torvalds/linux` & `rust-lang/rust`, Aug 2026 to now
- **Linux Instructor**, Cisco Networking Academy, Jun 2026 to now
- **AI Research**, Algoverse
- **Student**, National University of Science and Technology

## Tools I use

| | |
|---|---|
| Languages | Rust, C, C++, Python, TypeScript, Kotlin |
| Systems | Linux, Arch, Ubuntu, Hyprland, Docker |
| ML | PyTorch, Hugging Face |
| Apps | Expo, React, Firebase, Android |

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/selby-mashiki-974a58229/) &nbsp; [Devpost](https://devpost.com/mashikiselby) &nbsp; [Hugging Face](https://huggingface.co/Kolgrim) &nbsp; [Research on Zenodo](https://doi.org/10.5281/zenodo.23453955)
