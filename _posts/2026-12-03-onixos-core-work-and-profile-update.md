---
title: "OnixOS Core Work, New Packages, and Retired Profiles"
layout: post
categories: [Development, Linux, OnixOS, OLanguage, OpenSource, Infrastructure]
tags: [onixos, profiles, multiarch, packages, local-ai, olanguage, infrastructure]
comments: true
toc: true
---

OnixOS has changed considerably since I started it as a hobby project. I still work on it in the time I have, follow the automated builds, and try to report the current state honestly. The project is moving forward, but that does not mean every profile is ready or every package has finished its development.

I want to use this update to explain what is changing in the core profiles, why several editions are being retired, and how recent work on packages and my own network fits into that direction.

## Fewer profiles, more attention to the core

The current build configuration lists six profiles: Core, KDE, XFCE, Server, Security, and GNOME. I am standardizing around this smaller set so that build and test effort goes into profiles we intend to keep maintaining.

The multi-architecture builder has reached a more stable stage in my workflow. The build system currently defines repository and profile-image targets for `x86_64`, `aarch64`, and `armv7h`. The `x86_64` target runs natively, while the ARM targets use Docker and QEMU workers. `armv6h` remains declared but disabled because there is no configured worker image. Having a target in the configuration is not the same as having a completed hardware validation for every profile and architecture.

I still have to rebuild repositories and profiles as small defects turn up. Installer behavior, boot output, guest tools, desktop startup, and profile-specific settings all need attention. A source fix or a successful package build does not prove that an ISO installs and works correctly on a machine. Long build and test cycles are part of the work, so I will keep sharing progress without presenting incomplete acceptance as a finished release.

The latest profile changes include guest-tools service integration across Core and the desktop profiles, XFCE wallpaper and session fixes, more security discovery and reporting tools, and additional checks in the Server installer. These changes are still part of an ongoing validation cycle. I have open runtime checks for installer completion, boot behavior, guest-service startup, and desktop behavior, so I am not calling the profiles fully accepted yet.

## Editions leaving active support

I am deprecating these editions as separate supported profiles:

- **Kubernetes Edition:** its server use case is being handled through the Server profile.
- **Doomsay Edition:** the separate edition is no longer needed for the offline reference use case. The `onix-doomsay` command is available through the package manager instead.
- **TV Edition:** this is a possible future direction, not an edition I am maintaining now.
- **Raspberry Pi Edition:** the RPi version is on hold. I may revisit ARM support later when I can develop and validate it properly.
- **Retro Edition:** retro hardware support has been removed from the active profile set.
- **Floppy Edition:** floppy-specific support has also been removed.

The same maintenance rule applies to packages. There are more deprecated packages than I can list usefully in this update. When a temporary profile or package is no longer maintained, it cannot remain a supported public offering just because it once existed. Some items are removed; others may be archived. The point is to make the active scope match what can receive ongoing work.

## Packages moving into the core set

Several tools are now included in the build system's base package sources. Their maturity differs, and some are still under development.

- **`onix-doomsay`** is an offline-first reference and search application. It can download Kiwix resources and an optional GGUF model for later use without internet access, and search local documents. AI chat is optional; local search and the library remain useful without an AI provider. A remote provider can be configured, but that is not required for offline reference access.
- **`qvm-cli`** is a quantum simulation command-line project built around QVFile jobs and QCore machine images. Work is continuing on its process isolation and resource handling. I am treating it as a project in development.
- **`onix-ai-core` and `onix-ai-gui`** provide a local inference service and desktop clients. The core runs models through llama.cpp and communicates with clients over a local Unix socket. The intention is to make local AI functions available without depending on an outside AI service, subject to the user's hardware and model choice.
- **`onixos-isolated-vm`** provides isolated OnixOS userspace sessions. Its workspace is not shared with the guest by default; a user explicitly selects host paths to mount. It is still under development.
- **`onix-updater`** is the OnixOS update and package management application.

These projects have different constraints. A local model needs enough memory and compute. An isolated guest needs careful boundaries around files, processes, and networking. A package being present in the base source list means it is selected for packaging; it is not a claim that every feature is complete or that the package has passed every runtime scenario.

## O Language status

O Language continues alongside the operating system work, but there has not been a newer commit in my local `olang` repository since August 25, 2026. The latest visible work there centralized web project loading, added typed route scaffolding, and improved command progress output. I am including that status plainly rather than implying there has been a more recent language release.

OnixOS and O Language remain separate projects with different release and maintenance cycles. Some OnixOS packages use or distribute O Language, but that does not mean progress in one repository automatically represents a new update in the other.

## Cleaning up my own network

I have also been reducing the infrastructure I maintain. I removed services and components that I was not using, and I am preparing to move the network to another location. Some sites may be unreachable during that move.

I sold most of the machines that were taking up space without providing enough value. I am continuing with the Docker Swarm machines, web and firewall servers, and a development server. The smaller setup gives me more room to allocate resources to build machines. I also cleaned out unnecessary data and am trying to keep useful material available offline. The online Doomsay service is one part of that effort, so I can prepare information for offline access.

This is practical maintenance, not a claim that every dependency on a network or remote host has disappeared. It is a deliberate reduction in services and hardware that I no longer need.

## Keep the goal in view

Requests and ideas can be useful, but they do not replace the time required to understand a system, implement a change, and maintain it. I have become more careful about separating a feature request from a contribution. In my view, working with AI tools can help with development, but it does not remove the need to understand the architecture and take responsibility for the code.

OnixOS began as a hobby project. It has since become a distribution supported by a small group of people. I understand that some people will choose to work on other things. My energy is limited, and I have to spend it on goals I believe can grow into something useful beyond the immediate request in front of me.

Some projects improve my life for a long time; others serve a temporary purpose and then end. Letting go of work that no longer has a clear purpose is part of making room for the work that does. For OnixOS, that means maintaining a smaller profile set, continuing the core builds, and describing unfinished work as unfinished.

## References

- [OnixOS build system](https://gitlab.com/onix-os/onix-build-system)
- [OnixOS profile sources](https://gitlab.com/onix-os/onixos-profiles)
- Package sources: [onix-doomsay](https://gitlab.com/onix-os/onixos-packages/onix-doomsay), [qvm-cli](https://gitlab.com/onix-os/onixos-packages/qvm-cli), [onix-ai-core](https://gitlab.com/onix-os/onixos-packages/onix-ai-core), [onix-ai-gui](https://gitlab.com/onix-os/onixos-packages/onix-ai-gui), [onixos-isolated-vm](https://gitlab.com/onix-os/onixos-packages/onixos-isolated-vm), and [onix-updater](https://gitlab.com/onix-os/applications/onixupdater)
- [O Language repository](https://gitlab.com/olanguage/olang), including commits for [centralized web project loading](https://gitlab.com/olanguage/olang/-/commit/eb2301c), [typed route scaffolding](https://gitlab.com/olanguage/olang/-/commit/c5451b2), and [command progress output](https://gitlab.com/olanguage/olang/-/commit/866a79c)
