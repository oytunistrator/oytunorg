---
title: "OnixOS Development with AI Agents: Preparing for 2612-ELTS"
layout: post
categories: [Development, Linux, OpenSource, Infrastructure]
tags: [onixos, ai, engineering, jenkins, packages, profiles]
comments: true
toc: true
---

OnixOS development has reached a point where one person working through every package, profile, and integration by hand is a poor fit for the amount of maintenance involved. I have started using several AI agents as contributors to bounded tasks, with a chain of repository rules and review steps around their work. The aim is to increase the amount of code and configuration I can inspect, not to hand release decisions to an agent.

This change comes while I am preparing the next OnixOS milestone, `2612-ELTS`. Package updates and profile fixes are still moving, and I am asking developers to finish any remaining corrections they own. I expect to announce the release when the final review and validation are complete. This post describes the development workflow and current direction, not a release acceptance report.

## Agents work inside a rules chain

The key change is not simply that I can ask an AI to edit a file. An operating system project spans many independent Git repositories. A package recipe can be valid while a profile still omits the package, and a clean source diff does not prove that an ISO boots or installs correctly. Each task needs to respect the repository boundary and leave evidence that another person can review.

The OnixOS workspace now has a root set of instructions that defines repository boundaries, protected areas, and the difference between source work, static checks, builds, and runtime QA. More specific instructions apply inside repositories such as the build system and individual packages. Workspace context and the active plan keep task scope and status visible. The agents can help inspect and change the source they are assigned, but the same rules require them to preserve unrelated work, avoid restricted build operations, and report only checks that actually ran.

In practice, the work moves through a few distinct steps:

1. I define a bounded package, profile, or build-system task and identify its repository.
2. An agent inspects the applicable instructions and source, then proposes or makes a focused change.
3. The change is reviewed against its related package metadata, profile integration, and static checks.
4. Jenkins runs the configured repository or image pipeline when a build is needed. Its logs and recorded state help identify what succeeded, failed, or needs another pass.
5. I decide whether the evidence is enough to accept the change or whether it needs further source work or runtime QA.

This keeps the responsibility clear. Agents can accelerate inspection and implementation, but source review, build evidence, hardware behavior, and release acceptance are separate things.

## Jenkins is an integration gate

The OnixOS build system has separate Jenkins pipelines for package repositories and profile images. Both include static validation before the longer build work. The repository pipeline then builds and synchronizes packages by configured architecture. The image pipeline prepares the required workers, checks that the published base repository is reachable, and processes profile images. Failures are recorded so that a run can report an unstable result instead of hiding a failed package or profile behind later work.

That structure matters for AI-assisted changes. A generated edit is not useful just because it looks plausible. Package metadata, dependencies, architecture declarations, profile package lists, and image behavior all have to agree. Jenkins gives the project a place to exercise the configured integration path, while source review and targeted runtime checks answer different questions.

I am not using a Jenkins pipeline definition as proof that a particular recent run passed. Release readiness still depends on the actual build records and the remaining installation and boot checks. The current goal is to keep these states explicit while the 2612-ELTS work converges.

## Recent changes show the size of the review surface

The repositories have continued to change across both packages and profiles. Recent package work includes [Linux kernel updates](https://gitlab.com/onix-os/onixos-packages/linux-onix-generic/-/commit/1421a0b), [CLI installer source checks](https://gitlab.com/onix-os/onixos-packages/onixos-cli-installer/-/commit/d5f7662), and changes to [Onix AI Core](https://gitlab.com/onix-os/onixos-packages/onix-ai-core/-/commit/3c7076a). Profile commits have adjusted [GNOME defaults](https://gitlab.com/onix-os/onixos-profiles/onixos-gnome-edition/-/commit/c743962), credential support, installer behavior, and boot configuration. Each change can touch more than one repository, which is why I want the task boundaries and validation evidence to stay visible.

O Language remains a related project with its own source and release history. Its language repository is separate from the OnixOS package and profile repositories; packaging or profile work should not be presented as a new language release. I am keeping that boundary explicit as the projects evolve alongside one another.

## Preparing the 2612-ELTS release

I am gradually bringing the OnixOS work toward `2612-ELTS`. The milestone involves more than collecting recent commits: package changes need to be integrated, profiles need to consume the intended packages, and the resulting build and installation paths need to be checked. The AI-agent workflow helps me handle more of that review and correction work in parallel, while Jenkins and runtime validation remain necessary parts of the release process.

If you are maintaining a package, profile, or installer change for this milestone, please complete the remaining corrections and make the current state clear. In particular, distinguish source changes from completed builds and runtime checks. I will share the release announcement after the remaining work has been reviewed and the acceptance evidence supports it.

## References

- [OnixOS build system](https://gitlab.com/onix-os/onix-build-system), including the [repository pipeline](https://gitlab.com/onix-os/onix-build-system/-/blob/main/jenkins/Jenkinsfile.repobuild) and [profile image pipeline](https://gitlab.com/onix-os/onix-build-system/-/blob/main/jenkins/Jenkinsfile.isobuild)
- OnixOS profile repositories: [Core](https://gitlab.com/onix-os/onixos-profiles/onixos-core-edition), [GNOME](https://gitlab.com/onix-os/onixos-profiles/onixos-gnome-edition), [KDE](https://gitlab.com/onix-os/onixos-profiles/onixos-kde-edition), [Server](https://gitlab.com/onix-os/onixos-profiles/onixos-server-edition), [Security](https://gitlab.com/onix-os/onixos-profiles/onixos-security-edition), and [XFCE](https://gitlab.com/onix-os/onixos-profiles/onixos-xfce-edition)
- Package repositories: [OnixOS base](https://gitlab.com/onix-os/onixos-packages/onix-base), [CLI installer](https://gitlab.com/onix-os/onixos-packages/onixos-cli-installer), [Onix AI Core](https://gitlab.com/onix-os/onixos-packages/onix-ai-core), and [Onix AI GUI](https://gitlab.com/onix-os/onixos-packages/onix-ai-gui)
- [O Language source repository](https://gitlab.com/olanguage/olang)
- [2612-ELTS milestone issues](https://gitlab.com/onix-os/onix-build-system/-/milestones/1#tab-issues)
