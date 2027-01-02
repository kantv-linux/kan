<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="assets/kanlinux-banner.png"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="assets/kanlinux-banner.png"
    />
    <img
      src="assets/kanlinux-banner.png"
      alt="Kan-Linux — a **Simplicity**, **Source‑Built**, **Agent‑First** Linux distro."
      width="1086"
    />
  </picture>
</p>

<!--<h1 align="center">Kan-Linux</h1>-->

## Description

**Kan-Linux**(or KanLinux) is a **Concise**, **Security** and **Agent‑First** Linux distribution\. The name **Kan(勘)** derives from *Instructions for Practical Living* by [Wang Yangming](https://en.wikipedia.org/wiki/Wang_Yangming), representing the philosophy of breaking through technical obscurations and returning to the system’s original simplicity\. The name **Kan(勘)** also stands for "*see through the delusions and return to simplicity*".

The main goal of Kan-Linux is to build a <b>concise, secure and Agent-First</b> Linux distro at the edge --- locally and in the cloud.

#### Design Principles
- Simplicity --- Eliminate overly complex wrapper layers and overengineering, following the core philosophy of [ggml/llama.cpp](https://github.com/ggml-org/llama.cpp). **Kan-Linux is not dependent on any existing Linux distribution.**
  - Keep the LiveISO compact while supporting a rich set of modern desktop features.
  - The full self-hosting bootstrapping pipeline covers only the OS base system. Heavy desktop applications(chromium,[office suite](https://www.libreoffice.org/download-other/)...) are built separately on top of a fully bootstrapped Kan-Linux instance and distributed as optional artifacts (similar to the pinned official Firefox tar.gz/tar.xz releases).
  - **No GNOME or KDE desktop stacks.** While GTK and Qt are capable toolkits, Kan-Linux builds a lean, minimal desktop environment from scratch. Applications are pluggable, with no mandatory global metadata, introspection subsystems, or complex hidden runtime contracts.
  
- Hypr‑Arch --- Borrows Android’s core philosophy for Kan‑Linux OS, designed for **single-user desktop computing**.

- Monorepo --- Drawing lessons from many existing Linux distributions and the highly complicated [Yocto Project](https://www.yoctoproject.org/), Kan-Linux adopts an AOSP-style single-repository architecture. All source code resides in one repository to simplify development, builds, and maintenance.

- Secure --- Our goal is not an unbreakable system, but to shrink the TCB and attack surface, while maximizing SBOM clarity and supply-chain security.
  - Optimized for **single-user desktop workflows** to reduce attack surface.
  - Source-built --- The base OS and its components are compiled from source, with a small explicit exception list: prebuilt artifacts such as Go, Rust, Firefox, Vulkan SDK, and user-installed software. This maximizes SBOM transparency and supply-chain auditability.
  - **SELinux is excluded intentionally to keep the TCB minimal.**
  - AI-native security audit pipeline --- Kan-Linux embeds LLM-powered source-level security auditing (GLM-5.3 and other high-capability models) as a mandatory pre-compilation gate, complementing human review. Security validation shifts from post-hoc binary scanning to source-code admission review.
  - 100% full self-hosting; 100% reproducible builds.
  - No telemetry, no phoning home, no ads. Kan-Linux only talks when you tell it to. [**Verify it yourself with the bundled Wireshark**](https://github.com/kantv-linux/kan/discussions/49).

- Agent-First
  - **No traditional package manager (such as apt, dnf, pacman......) is included. Kan‑Agent is the native system component manager, and Flatpak is provided as supplementary app delivery (since v0.3.4).** AI agents are a core component of Kan-Linux: they autonomously compile, deploy, install components, run system health checks, and resolve issues.
  - llama.cpp-First --- A native, integrated llama.cpp edge inference engine is provided for local AI deployment.
  - Maintain a balance between Agent-first automation and plain human-readable interfaces and workflows.

- Windows-friendly

  - Windows still offers the largest desktop application and game ecosystem, the home of professional and commercial software such as Microsoft Office, Adobe tools and CAD.

  - Following the **technical evolution of Microsoft's Windows Subsystem for Linux (WSL)** --- from early Wine-like API translation to running a real kernel on top of Hyper-V full virtualization --- together with Google's Android Virtualization Framework (AVF) and the virtualization technology of the Linux community, we ship a VMware Workstation-like virtualization tool for Kan-Linux(since v0.9.0): **instead of an API compatibility layer such as Wine**, it runs a real Windows system for much fuller application compatibility; no multi-boot, no rebooting to switch systems, Kan-Linux users need not choose between the two worlds: **enjoy the native Linux experience while using the vast Windows application and tool library**. 


## Quick Start

#### Screenshots and LiveISO

Please refer to https://github.com/kan-linux/kan/releases/latest

#### Inclusion Request
Kan-Linux OS is built for developers and AI researchers. If you think your project is good/useful, you can [submit a request here](https://github.com/kan-linux/kan/issues) to have it included in the Kan-Linux OS image. We will review it and decide whether to ship it by default.

#### Mirror Request

If you run a site and would like to mirror Kan-Linux ISOs, please [submit a mirror request here](https://github.com/kan-linux/kan/issues). We will review your application and get back to you.

The [only official source for Kan-Linux ISO releases is GitHub](https://github.com/kan-linux/kan/releases/latest). All other mirror or distribution sites are unofficial, unless they have submitted a mirror request, passed review and been added to our official mirror list.


#### Living with Kan-Linux

[Quick start](https://github.com/kan-linux/kan/discussions/54)

#### Limitations
- Currently focus on x86-64 laptops, PCs and hardware
- [Kan-Agent](https://github.com/kan-linux/kan/discussions/52) and other Agent-First components are under development
- Tested and verified on limited x86-64 laptops and PCs, built-in support for AMD and Intel GPUs. Nvidia GPU support requires assistance from the built-in Agent or a domain specialist
- The installer supports only single-OS installation to a specified partition or a standalone disk among multiple disks, and LUKS full disk encryption is not supported(this is a design choice, pls refer to ["why we do not offer dual‑boot or multi‑boot installation modes and LUKS feature in Kan‑Linux"](https://github.com/kan-linux/kan/discussions/27))
- Security issues(potential undisclosed vulnerabilities in the Linux kernel and featured components)
- UI/UX issues(such as workspace focus issue, ...)
- Stability issues(such as rendering issue, fcitx issue, ...)

## Acknowledgements
- Inspired by Omarchy(**"Convention over Configuration"**) and [Omarchy's desktop shell](https://github.com/omacom/omarchy)
- Inspired by [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Thanks to [Hyprland](https://github.com/hyprwm/hyprland)
- Thanks to [quickshell](https://github.com/quickshell-mirror/quickshell)
- Thanks to [Omarchy Desktop Shell](https://github.com/omacom/omarchy) — this is the only component we reuse from Omarchy Linux, and KDS (Kan‑Desktop‑Shell) is **currently based on** Omarchy Desktop Shell.
- Thanks to [strata](https://github.com/lgse/strata)(the best file manager on Linux)
- Thanks to the entire Linux community(various tech orgs, such as Redhat(RHEL/Fedora/QEMU), SPI(Debian), Linux Foundation, Linaro, Canonical(Ubuntu), System76(Pop!_OS), UnionTech(Deepin/UOS)... and tech stacks)
- Thanks to [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Thanks to [Pi](https://github.com/earendil-works/pi)
- Thanks to [linger](https://heylinger.com/)([Linger](https://github.com/simplexai-labs/linger) is An Open-Source Personal Agent That Runs Fully on Your PC)
- Thanks to the entire local AI community
- The Kan-Linux project and Kan-Linux org wants to recognize and thank **the hard work of Linux community & local AI community put in**. We are grateful to be part of the Linux community & local AI community and provide this modern Desktop Linux operating system


## Feature Request

Have an idea? [Open a feature request](https://github.com/kan-linux/kan/issues) and describe the problem it would solve.

## License and Trademarks

This **repository** is licensed under the [License for Kan-Linux (Kan)](https://github.com/kan-linux/kan/blob/master/LICENSE.md).

This **repository** and **project** may include trademarks or logos belonging to third parties. Use of any third-party trademarks is governed by their respective policies.

We respect IPR(intellectual property rights), and we will continuously improve our compliance practices, actively contribute to the Linux community.

