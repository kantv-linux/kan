# Contributing to Kan-Linux

Thanks for helping improve Kan-Linux. This guide covers setting up a development checkout, the checks to run before a pull request, and how changes are reviewed. 

## Principles

Contributions should be conducted through GitHub Issues and PRs.

It is expected that contributions involve AI-generated content. However, to facilitate useful discussion, issues and PRs should include human-written descriptions. Ideally, designate human and AI written sections clearly.

Issues and PRs should be created to address a real, user-facing suggestion or concern - not arbitrary code quality or internal tooling problems, unless those actually affect you as a contributor and are pertinent to a contribution you are making.

If a PR involves an implementation that is one-shot by an agent with no meaningful human steering or validation, it is preferable to submit an Issue instead.

Any PR should involve:
- Clear justification for the change and the implemented approach
- A corresponding patch change-set with a brief single-line descriptor
- A human written description somewhere, AI written portion optional
- Implementation that is aligned with codebase patterns and high quality
- Explanation of testing conducted - preferably "AI-manual" or even better "Human-manual" rather than straw-man unit tests
- Do not include unit tests that do not demonstrate a meaningful property of the system

No particular domains of the codebase are necessarily on or off-limits for contributions, but targeted, clearly scoped changes that solve a specific bug are most likely to be accepted.

## How to contribute

#### Prerequisites

Download and install Kan-Linux v0.3.6(will be released on Dec 12, 2026) firstly


#### Build Kan-Linux LiveISO locally

This step is not essential, but we will provide a guide to help you/distro-creators build the Kan-Linux LiveISO locally via this repo, so you can build your own Kan-Linux-based OS. This is especially useful for potential contributors: you may submit a PR if you find bugs in Kan-Linux, even for components outside of the below 11 fully open-source projects.

TBD

#### Fully open-source projects in Project Kan-Linux

1. Kan-Agent(based on pi,  we maintain our standalone repo):  https://github.com/kan-linux/kan-agent
2. Kan-Desktop-Shell(based on Omarchy desktop shell, we maintain our standalone repo):     https://github.com/kan-linux/kan-desktop-shell
3. Hyprland(we maintain our own downstream fork):     https://github.com/kan-linux/Hyprland
4. strata:       https://github.com/kan-linux/strata
5. quickshell:   https://github.com/kan-linux/quickshell
6. screenshot(we maintain our own downstream fork): https://github.com/kan-linux/screenshot
7. ggml-hexagon(based on llama.cpp, we maintain our own downstream fork): https://github.com/kan-linux/ggml-hexagon
8. kernel: https://github.com/kan-linux/kernel
9. fcitx(we maintain our own downstream fork): https://github.com/kan-linux/fcitx5
10. shirudo: https://github.com/kan-linux/shirudo
11. linger(Linger is An Open-Source Personal Agent That Runs Fully on Your PC, TypeScript  + Go ): https://github.com/kantv-linux/linger

All of these fully open-source projects can be built and tested since Kan-Linux v0.3.6(will be released on Dec 12, 2026), pls refer to https://github.com/kantv-linux/kan/discussions/54 . **Feel free to join the corresponding projects according to your expertise.**


## Language policy and AI policy

- To facilitate clear and effective communication, all discussions, comments, documentation and PRs in this project **should be** conducted in English. **English and Chinese are both fine** for issues, discussions and wiki.
- Discussions, issues and PRs should include human-written content. AI-assisted polish is accepted and welcomed (many of us are non-native English speakers). What matters is not who typed the content but whether a human understands it.
-  A PR represents a long-term commitment — maintainers must review, integrate and support your code indefinitely. What matters is not who wrote the code but whether a human understands it: either fully, or at the 70–90% level, and is able to explain major changes to reviewers, even with AI assistance.
-  Fully automated AI-generated content and fully automated PRs are not permitted. We value human connection and communication over fully AI-driven interaction. In other words, Human in the Loop.


## License of contributions

By contributing, you agree to the contributor terms in [LICENSE](https://github.com/kan-linux/kan/blob/master/LICENSE.md): the producer may make the license stricter or more relaxed.

