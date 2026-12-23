---
title: "Closing 2026 with OnixOS: Preparing for 2612-ELTS"
layout: post
categories: [Development, Linux, OLanguage, OpenSource]
tags: [onixos, olanguage, linux, open-source, engineering, community]
comments: true
toc: true
---

I am preparing to officially announce **OnixOS 2612-ELTS**, the December 2026 release carrying the **Efficient Long Term Support** name. As the year draws to a close, I want to bring the work behind it into one place: the build infrastructure, packages, desktop integration, offline tools, O Language, and the plans that follow this release.

This has been a year of returning to the same practical question: can someone else use, understand, maintain, and improve what I am building? An operating system involves far more than producing an image. The installer, package repositories, first login, updates, documentation, and applications have to agree with one another.

The official release announcement is still ahead. This is the year-end account of how we got here and where the work is going.

## Why did we put so much effort into this?

Because small failures accumulate into a system people cannot comfortably use. A package may compile but omit a runtime dependency. A desktop may look correct in a live session but lose its defaults after installation. A service may start manually yet fail when launched through the installed user unit. A build worker may exist without being able to resolve the packages needed by its target architecture.

Much of the OnixOS work this year lives in those connections. It is less visible than a new wallpaper, but it determines whether the wallpaper appears in the right session, whether the installer finishes, and whether an update leaves the system understandable.

The Git history reflects that progression. Earlier work expanded the build system and profile experiments. Later work concentrated on dependencies, architecture separation, package ownership, user configuration, installer completion, and application behavior. Some ideas became maintained components. Others were narrowed, retired, or moved into future plans.

I wrote about the infrastructure change in [Rewriting the OnixOS Build System from Scratch]({{ site.baseurl }}/p/rewriting-onix-build-system/). By December, the emphasis had shifted toward [core work, new packages, and a smaller active profile set]({{ site.baseurl }}/p/onixos-core-work-and-profile-update/). That shift matters. Every additional edition creates another installation path, package selection, desktop session, and maintenance responsibility.

I also started using AI agents for bounded development work, as described in [Preparing for 2612-ELTS]({{ site.baseurl }}/p/onixos-ai-assisted-development-and-2612-elts/). They help with source inspection and implementation. I still have to decide whether a change solves the actual problem and whether the evidence supports accepting it. A plausible patch cannot answer what happens after a real installation and reboot.

The effort has a straightforward purpose: make the projects useful beyond my own development machine, and leave enough of the reasoning visible for someone else to continue the work.

## Why does open source matter?

For OnixOS, open source gives people access to the decisions underneath the system. They can inspect a package recipe, follow an installer change, examine how a service stores its configuration, or understand why a profile includes a particular application.

That access is especially valuable when something fails. A binary alone cannot explain whether an error comes from an upstream application, packaging, a missing dependency, or a profile default. Public source and history let those questions be investigated. They also let people disagree with a decision and build something different.

There is a responsibility attached to that openness. Documentation should describe the implementation people can actually obtain. A roadmap should distinguish an intention from a delivered feature. Known limitations should remain visible. Contributions need review, licensing information, and someone willing to maintain them after the first merge.

This is also why I keep source projects and distribution packaging separate. The oDesk application source and its Arch package recipe serve different purposes. O Language development and its OnixOS package have separate histories. Making those boundaries clear helps contributors find the right place to work.

The repositories are available through [my GitHub account](https://github.com/oytunistrator), [my GitLab account](https://gitlab.com/oytunistrator), and the [OnixOS GitLab group](https://gitlab.com/onix-os). My intention is to keep the development and packaging work available for people to read, reuse under its respective licenses, question, and improve.

### The Community plan

The next step for [OnixOS Community](https://gitlab.com/onix-os/onixos-community-packages) is a clearer path for users and developers to submit missing applications. That requires a contribution process covering upstream sources, licensing, package review, supported architectures, updates, and maintenance ownership.

The candidate pool includes AI development tools such as Claude, OpenCode, aider, and Goose, alongside developer applications such as Bruno, VSCodium, lazydocker, and GitButler. Names in that pool are research candidates, not a promised package list. Each needs an actual Linux distribution path, suitable redistribution terms, and a reason to package it rather than duplicate something already available in Arch or OnixOS.

The plan gives priority to GPL- and MIT-licensed projects while allowing other suitable open-source licenses. Proprietary candidates require their own redistribution review. A useful Community repository needs maintainable packages and an honest account of what works on each architecture.

## What is new and updated in OnixOS 2612-ELTS preparation?

The work is spread across independent repositories. The following sections bring the development history together by the part of the system it affects, with the next plans beside the changes they extend.

### Build infrastructure: from scripts to coordinated repository and image workflows

The [build-system history](https://gitlab.com/onix-os/onix-build-system/-/commits/main) shows several stages during 2026. Spring work adjusted archiso integration and build visibility. The August rewrite introduced clean build environments, multiarchitecture configuration, and more explicit package and repository handling. September separated responsibilities further and added a dedicated firmware repository. October brought release selection and artifact naming. November added a standalone WebUI, followed by dependency, worker, and cache work in December.

Today, repository builds and profile image builds have distinct entry points and responsibilities. Jenkins has separate pipelines for these flows. The standalone WebUI supplies another operator interface with its own job queue and workers; it does not need to wrap the main CLI to start work.

The architecture configuration enables `x86_64`, `aarch64`, and `armv7h`. Native x86_64 work stays on the host, while the ARM paths use architecture-matched Docker/QEMU workers. An ARMv6 declaration remains disabled until a suitable worker image is available. An enabled architecture is a configured build target, not evidence that every package and image has passed on it.

December changes address practical integration problems: retaining bootstrap repositories for worker dependencies, selecting the intended target platform, preparing workers in the build system, and resolving local package dependencies transitively. If one local package depends on another local package, that dependency must be available before its consumer can build.

A recent addition is [reuse of validated package artifacts](https://gitlab.com/onix-os/onix-build-system/-/commit/31f3733). The cache considers build inputs such as recipes, local sources, resolved version-control sources, dependencies, architecture, and release scope. This gives the build system a basis for reusing an artifact when its inputs agree, with separate hit, miss, compilation, and publication reporting. It also makes source refresh and dynamic package versions part of the cache decision.

The December 24 configuration change enables the SourceForge image-sync destination. That is a publication configuration change; the official announcement still needs to identify the artifacts that were actually published and accepted.

**Next in this area:** the post-release roadmap calls for the repository sequence **Base → Kernel → Firmware → Community → bulk GPG signing → Publish**. Community is intended to build after the other repository groups. Signing is intended to occur after the selected architecture builds and repository creation stages, with signing failures blocking publication of the affected repository. This is the target workflow, not a claim that the entire sequence has already passed acceptance. ISO and image generation remain separate from repository signing.

### A more focused profile set

The current build profile list contains six entries:

| Profile | Main role in the current set |
| --- | --- |
| Core | A smaller foundation with command-line installation tooling |
| Server | Server-oriented packages and installation workflow |
| GNOME | GNOME desktop integration |
| KDE | Plasma desktop integration |
| XFCE | XFCE desktop integration and utilities |
| Security | A security-tool selection with its own desktop package policy |

The older Kubernetes, TV, Mobile, and corporate experiments remain part of the project's history. They should not be read as additional supported editions simply because their repositories or earlier articles exist. The [December profile update]({{ site.baseurl }}/p/onixos-core-work-and-profile-update/) explains the decision to concentrate maintenance.

Recent profile work moves defaults into the appropriate user setup paths, resolves the live user's home dynamically, removes personal paths from shell defaults, and aligns desktop-specific settings. GNOME, KDE, and XFCE include the Onix AI desktop components. Security deliberately omits those Core and GUI packages. Doomsay is listed across the six profiles, but its AI integration is optional.

Server changes include cloud-init integration, corrections around the unattended installer path, EFI filesystem readiness, and deferring first-install completion until validation. These are meaningful source changes. The image's boot and installation results still have to be judged from the actual acceptance run.

**Next in this area:** maintain this smaller set through the release, finish the remaining installation and desktop acceptance work, and avoid adding another edition before its underlying desktop is ready. The future oDesk Edition belongs later in the roadmap.

### Kernels, installation, and first boot

The Generic, RT, and Zen kernel recipes were updated to the Linux `7.3.8` series in December, with the Generic recipe carrying the Arch-specific version suffix. Follow-up changes declare build dependencies and correct package metadata. These kernel recipes currently declare x86_64; the wider build system's ARM configuration does not make these same recipes ARM kernels.

Installation work covers both [Calamares](https://gitlab.com/onix-os/onixos-packages/calamares-onix) and the [CLI installer](https://gitlab.com/onix-os/onixos-packages/onixos-cli-installer). Changes include Calamares 3.4.3 integration, helper packaging, desktop extension selection, and the point at which installed-user defaults are finalized. The CLI path adds BIOS/MBR layout support alongside validation of hostnames, locale, keymap, timezone, and the destination disk.

The installer work also separates development repository policy from release expectations. An explicitly allowed DEV repository policy is part of the development flow; it should not quietly become a blanket statement about release repository verification.

In [onix-base](https://gitlab.com/onix-os/onixos-packages/onix-base), recent changes centralize public keyring setup, populate the standard package-manager keyring before importing Onix keys, and preserve existing user defaults during configuration. First-boot network checks were also adjusted so a healthy check does not incorrectly fail the setup.

These changes address the transition from live media to an installed machine. The important outcome is that package trust, boot configuration, services, and user defaults have a coherent setup path.

**Next in this area:** close the remaining real installation and reboot checks with the image and firmware mode recorded. Source guards around EFI mounts or completion markers are useful, but the release decision still needs the resulting installed system.

### Desktop appearance and everyday behavior

The [graphics package](https://gitlab.com/onix-os/onixos-packages/onix-graphics) now contains a broader shared visual set: GTK light and high-contrast variants, cursor variants, standard icon sizes, terminal color schemes, and SDDM integration. Profile changes connect those assets to the relevant desktop. Plymouth has corresponding palette and dependency updates.

There is also work that users notice only when it goes wrong. XFCE Title preserves existing shortcuts and bounds saved window state. The dark-mode switcher has corrections for appearance options, runtime tools, and repeatable source staging during packaging. The updater now keeps transaction failures visible, handles cancellation more carefully, bounds subprocess output, and clears stale update results.

Those details belong in a year-end review because they are part of making OnixOS comfortable to live with. A theme needs readable states. A window helper must respect existing settings. An updater must tell the user whether the operation actually finished.

The [OnixOS website](https://onix-project.com) has also been reorganized around documentation, examples, and a shared profile gallery. Publishing clearer documentation is part of the same work as correcting the package that documentation describes.

### Onix AI Core and the desktop applications

[Onix AI Core](https://gitlab.com/onix-os/onixos-packages/onix-ai-core) has grown from a local server and client into a shared backend for model configuration, sessions, downloads, tools, and several interfaces. It runs as a user service and exposes a private Unix socket. Configuration and model storage follow XDG paths, with existing settings preserved rather than replaced during ordinary initialization.

The development history includes local GGUF model management, resumable downloads, integrity records, hardware information, named model roles, streaming, and cancellation. Local inference uses llama.cpp when selected. Remote provider configuration gives another execution path without requiring every machine to run a local model.

Agent work adds workspace operations, approval handling, session continuity, tool execution, and retrieval from workspace documents. Recent corrections bind resumed work to its original permission session and stop continuation after rejected approval. These are important application behaviors, and they remain subject to scenario-specific acceptance rather than a general claim that every agent task succeeds.

[Onix AI GUI](https://gitlab.com/onix-os/onixos-packages/onix-ai-gui) brings the backend into the IDE, standalone Assistant, configuration interface, and desktop panels. Recent changes include streaming conversations in GNOME, Plasma, and XFCE panels, clearer task progress, grouped configuration navigation, and a live overview based on Core state.

The IDE also has a trusted-workspace terminal and integration with already installed language servers. The terminal is the user's shell in the selected project directory. Its operation is independent of whether an AI model is available. Model configuration, tool output, editor diagnostics, and terminal activity need to remain understandable as separate sources of information.

**Next in this area:** complete the outstanding real model, task continuation, desktop, and browser scenarios. An API response or a package build cannot establish that a complete interactive workflow behaves correctly. The remaining work includes model-driven planning and recovery as well as what users actually see in the interfaces.

### Doomsay: useful material when connectivity is missing

[Onix Doomsay](https://gitlab.com/onix-os/onixos-packages/onix-doomsay) has developed into an offline-first application with a CLI, terminal dashboard, and local Web Console. Its work covers document search, ZIM archives, resource catalogs, resumable downloads, offline maps, preparedness material, and optional AI providers.

Recent changes add shared first-run settings, keyboard resource selection, bounded document indexes, map import registration, and clearer distinctions between downloaded files and installed resources. The offline library includes Turkish preparedness guides with source references and review information. Local document access and search remain useful without an AI backend.

Maps illustrate why coverage needs precise language. A world overview and a detailed regional map are different resources. The current work includes verified catalog entries and map-serving paths, but detailed Turkey coverage remains an open requirement. ZIM reading depends on the required Kiwix tools, and browser rendering has its own acceptance gate. I do not want a resource counter to imply that those gaps have disappeared.

**Next in this area:** obtain appropriately licensed, verifiable detailed map packages, complete the Kiwix-dependent workflows, and verify the actual browser experience. The goal is dependable access to local material when a network connection is unavailable.

### Isolation, development tools, and the smaller packages

Several other repositories contribute to the release preparation:

| Component | Development covered by the current history |
| --- | --- |
| Onix Isolated | Namespace-based disposable userspaces, packaged rootfs integrity, rootless startup, and rollback of failed instance creation |
| QVM CLI | Supervisor and storage input validation, workspace socket handling, command-specific flag checks, and explicit ARMv7 packaging |
| OLF Deployment Manager | O Language project manifests, managed-port updates, and alignment of service-user data and runtime paths |
| O Language package | Compiler provenance, ARM package targets, documentation and Starter book integration |
| onix-meta | O Language runtime dependency and desktop/MIME integration, with profile-owned files left to their profiles |
| llama-server compatibility package | User-service packaging and removal of an ineffective service-level group override |
| UDF signer | Source pinning, optional advanced-signature dependencies, and private permissions for generated certificate files |
| Special Eggs | License installation and stricter handling of links opened from the viewer |

Onix Isolated deserves a naming clarification: it uses Linux namespaces and bubblewrap for userspace isolation. It is separate from QVM, which is a CPU-first quantum simulation project. Neither name should be interpreted as a replacement for ordinary hardware virtualization.

There is also unfinished packaging work. The Community roadmap retains a Codex application task covering independent Desktop and CLI version discovery, official upstream inputs, and cache consistency. A recorded repository build encountered an upstream package-version mismatch, so that task should remain visible. oDesk's package source URL has already received a December 23 correction; application development and package/runtime acceptance are separate follow-ups.

The post-release order starts with reconciling moved source references, the repository build sequence, and these existing package corrections. Community expansion follows that foundation. The O Language AI model source is also being treated as a source project, rather than turning its relocation into an assumed new distribution package.

### Where oDesk fits after this release

The longer-term plan is an OnixOS-specific desktop environment under [the oDesk source repository](https://gitlab.com/onix-os/sources/odesk), with [distribution packaging](https://gitlab.com/onix-os/onixos-packages/odesk) maintained separately.

The proposed scope includes sessions, window management or compositing, panels, settings, notifications, file-manager integration, locking, power management, multiple displays, accessibility, localization, and Onix AI integration. The technical architecture is not settled. Earlier oDesk code and experiments give the project history, but they do not make this whole scope complete.

A dedicated oDesk Edition comes after the desktop becomes usable and stable. Its intended default would be oDesk itself, with its own profile integration and installation acceptance. It is outside the 2612-ELTS profile set.

## O Language: what changed, and how the pieces fit

O Language has its own development history alongside OnixOS. The operating system packages it, while the language, libraries, framework, documentation, and learning materials remain separate projects.

The year's history connects earlier portable compiler work and web tooling with a much larger December effort on execution engines, types, runtime behavior, native compilation, and package management. The published upstream history currently reaches [`fe46dd6a`](https://gitlab.com/olanguage/olang/-/commit/fe46dd6a), which moves examples and fixtures out of the source repository. The examples now have a clearer home in [the learning repository](https://gitlab.com/olanguage/others/o-language-learning), alongside [central documentation](https://gitlab.com/olanguage/docs).

### Three execution paths, with explicit boundaries

O Language offers an Interpreter, a bytecode compiler and VM, and a Native Compiler that emits C and links a standalone executable. The documentation describes Linux/amd64 and Linux/arm64 native targets with a matching C toolchain. Freestanding execution is a much narrower Linux/amd64 subset.

This short typed function illustrates the ordinary syntax:

```olang
def double = int fn(int value) {
    return value * 2
}
output(itostr(double(21)))
```

The documented execution paths are:

```sh
olang run --engine interpreter example.ola
olang run --engine vm example.ola
olang compile --file example.ola --output example
./example
```

These commands are usage examples. Matching behavior across the engines is checked feature by feature. Dynamic evaluation, FFI callbacks, resource lifetimes, and target libraries still have their own constraints.

### Types, generics, and explicit data shapes

December work expands optional typed declarations, named structs, enums, variants, generic types and functions, interfaces, nullable values, refinements, packed layouts, and bitfields. Typed boundaries help catch a value that does not fit the declared shape.

For example, a generic struct keeps the relationship between its fields explicit:

```olang
type Pair<T> = struct { T first, T second, }
Pair<int> pair = Pair<int> { first = 10, second = 20, }
output(itostr(pair->first))
```

A variant describes a result with distinct cases and payloads:

```olang
type Response {
    Success(string data),
    Error(int code, string message),
    Pending,
}

Response response = Response->Error(7, "offline")
match response {
    Response->Success(data) => output(data)
    Response->Error(code, message) => output(message)
    Response->Pending => output("pending")
}
```

The examples demonstrate the intended data model. Native support still depends on the representation of the types involved. The accompanying learning materials also include failure cases, which help explain the boundary as clearly as successful examples do.

### Closures, compile-time values, and derived state

Native closure work now covers captured mutable state and returned closures in the supported subset. For example:

```olang
def makeCounter = fn(int start) {
    int value = start
    return int fn() {
        value = value + 1
        return value
    }
}

def counter = makeCounter(0)
output(itostr(counter()))
output(itostr(counter()))
```

This describes a counter that retains its state between calls. Related changes address generic closure inference, synchronized Interpreter bindings, and consistent argument evaluation.

Compile-time evaluation and derived state address different needs. `comptime` evaluates supported expressions before execution, while `derive` expresses a value calculated from other bindings and `watch` observes changes:

```olang
const int PAGE_SIZE = 4096
comptime int BUFFER_SIZE = PAGE_SIZE * 16
comptime assert(BUFFER_SIZE == 65536)

int temperature = 20
derive int doubled = temperature * 2
watch doubled {
    output("doubled: %s -> %s\n", itostr(old), itostr(new))
}
temperature = 21
```

Compile-time expressions have a restricted, side-effect-free evaluation model. Interpreter and VM watches support global and local bindings; Native watches are limited to global bindings in the documented subset. Those details matter when choosing where a program will run.

Other work covers contracts and invariants, exception recovery, loop control, managed buffers and views, cleanup, tasks, channels, and Native FFI. Together they make O Language more useful for system-oriented programs, but each has its own examples and support limits. The [earlier detailed language update]({{ site.baseurl }}/p/olanguage-and-onixos-development-update/) walks through the broader feature set.

### Web, networking, and databases

Web work now extends across typed routing, request handlers, native HTTP services, client requests, streaming, multipart uploads, and TLS-related paths. A particularly important December correction is [JSON request-body access across engines](https://gitlab.com/olanguage/olang/-/commit/56130542). Earlier notes about empty parsed JSON fields describe an earlier revision; they should not be repeated as the current state after that fix.

The latest upstream compiler history also adds TCP support, PostgreSQL and MySQL backends, and internal LevelDB support, extending the earlier SQLite work. The implementations are visible in the [compiler source](https://gitlab.com/olanguage/olang/-/tree/master/compiler), including separate backend files. Some documentation still trails those additions. Database support also depends on the corresponding client libraries and, for remote databases, an actual server. Compile coverage and live database integration are different evidence.

The basic database API remains compact:

```olang
def db = database("sqlite3", "example.db")
def users = model(db, "users", {
    "name": "text",
    "email": "text"
})
migrate(users)
create(users, {"name": "Ada", "email": "ada@example.test"})
def result = fetch(users, {"name": "Ada"})
```

This example creates local data when executed. For SQL queries involving external values, the API provides parameterized queries. The internal store has its own operation set and search behavior, so it should not be treated as interchangeable with every SQL backend.

[OLF](https://gitlab.com/olanguage/web/framework) provides the application structure around these language features: a boot file, routes, controllers, templates, public assets, and application data code. Its latest examples include streaming, uploads, and SQLite. The starter's manifest selects `boot.ola` and a `start` entry function.

### Packages, libraries, editors, and learning materials

The project workflow now uses `olang.json` for dependencies, the main source, an optional entrypoint, and explicit scripts. Packages are installed under `lib/<name>/`, with a managed dependency section in `lib/loader.olm`. Legacy `library.olp` projects remain supported.

```sh
olang get olang-html https://gitlab.com/olanguage/libraries/olang-html.git
olang install
olang dump-autoload
olang start
```

The commands serve different purposes: installation reconciles dependencies, autoload regeneration updates the loader, and `start` invokes the project's configured entrypoint. Dependency installation does not execute dependency job metadata as application scripts.

The library repositories also received focused work: HTML component helpers and attributes, text utilities, queue key preservation and process arguments, and plotting helper paths and script formatting. Editor work expands keyword coverage and support around VS Code-compatible editors and Zed. The English and Turkish Starter materials, inline documentation examples, playground, and learning repository have been updated alongside the implementation.

The O Language AI dataset has been refreshed from the documentation and examples too. That is dataset maintenance, not evidence of a newly trained model's quality. Keeping examples accurate remains necessary whether their reader is a person or a training pipeline.

### Performance: what the recorded measurements actually show

The performance work includes specialized integer execution paths, lower allocation overhead, more direct formatting, smaller initial VM buffers, and reduced native setup costs. The history also includes removal of implicit recursive memoization. Preserving program behavior matters more than making one benchmark look better.

The [December 11 benchmark]({{ site.baseurl }}/p/benchmarking-o-language-against-installed-languages/) and [December 15 follow-up]({{ site.baseurl }}/p/olanguage-and-onixos-development-update/) document the measurements and their conditions. A few results from the latter give a useful historical reference:

| Measurement in the published Fibonacci(28) comparison | Earlier result | December 15 result |
| --- | ---: | ---: |
| Fresh-process `olang run` median in the language comparison | 178.781 ms | 27.629 ms |
| Interpreter engine timing | 150.111 ms | 15.041 ms |
| VM engine timing | 105.525 ms | 14.918 ms |
| Native engine timing | 2.545 ms | 2.149 ms |
| Bytecode compilation timing | 14.665 µs | 50.936 µs |

These are the earlier article's measurements, not new runs for this post. Engine timings and fresh-process timings measure different boundaries. Native compilation cost is separate from executable runtime. The bytecode compilation row increased, which is one reason to keep the stages visible instead of describing every change as a speedup.

The same follow-up contains a native executable comparison and loopback API measurements. Those are useful for the particular workload, compiler options, and host conditions recorded there. They do not establish a universal language ranking or a production server capacity figure.

**Next for O Language:** keep improving engine consistency, finish live integration checks for the newer networking and database paths, and bring documentation into line with the latest implementation. The language, packaged compiler provenance, library consumers, framework examples, Starter books, and dataset need to describe compatible behavior. Broader representative workloads will also be more useful than relying on recursive Fibonacci alone.

## The wider year: projects I developed and maintained

OnixOS and O Language took much of my attention, but they were part of a wider year of development. Some projects were new, while others continued work started earlier. Looking back at them together helps explain where the time went and why infrastructure, programming languages, models, and useful public websites kept appearing beside one another.

| Project or area | What it contributed to the year |
| --- | --- |
| **OnixOS** | The distribution, build infrastructure, package repositories, installers, profiles, desktop applications, and preparation for 2612-ELTS described above. |
| **O Language** | Work on the language and its execution engines, libraries, framework, documentation, examples, editor support, and OnixOS packaging. |
| **[Benimguzelulkem.com](https://benimguzelulkem.com)** | Continued development of another web project alongside the operating-system and language work. |
| **[Oytun.org](https://oytun.org)** | Engineering articles and project records, plus navigation, accessibility, theme controls, and site-maintenance improvements. The site's own history includes corrections to floating controls, scrolling behavior, stylesheet compatibility, and benchmark presentation. |
| **[O Language AI model](https://huggingface.co/oytunistrator/olang-language-model)** | A model project focused on O Language programming assistance, with documentation and code examples feeding the associated data work. Its intended tasks include explaining syntax and generating or debugging O Language programs. |
| **[AquaLLM](https://huggingface.co/oytunistrator/AquaLLM)** | Continued work on an aquarium-focused model and dataset covering subjects such as aquarium setup, equipment, water conditions, and care questions. |
| **[Şarküteri LLM](https://huggingface.co/oytunistrator/sarkuteri-llm)** | A Turkish food and delicatessen model project, published as a PEFT adapter for Qwen3-1.7B. It uses a separate base model and source-backed product material; the adapter is not a standalone set of base-model weights. |
| **Datasets and data preparation** | The public [O Language dataset](https://huggingface.co/datasets/oytunistrator/olang-dataset), [AquaLLM dataset](https://huggingface.co/datasets/oytunistrator/AquaLLM-Dataset), and [Şarküteri dataset](https://huggingface.co/datasets/oytunistrator/sarkuterillm-dataset), alongside other data preparation and model experiments. |
| **llama.cpp patches and loading work** | Patches and experiments around model loading, runtime compatibility, hardware handling, and large-data loading and preparation. I discussed the runtime side in [the earlier OnixOS AI research article]({{ site.baseurl }}/p/onixos-ai-research-llamacpp-ollama-and-cloud-ai/). |
| **[NoiseApp / Gürültü Dedektifi](https://gitlab.com/odznames/noiseapp)** | Continued work on the noise-map and reporting application behind [gurultudedektifi.com](https://gurultudedektifi.com), also covered in [the October project update]({{ site.baseurl }}/p/week-work-play-onixos-olang-noiseapp-games/). |

There was private work too: **CSAP (Cybersecurity Agent Platform)**, **Repoman**, and the CSAP-related **Nano SIEM model**. They belong in the year's account, although I am keeping their implementation details out of this public review. **Junior AI and Junior Dataset** were another part of that effort: a closed programming-focused model and its associated dataset.

The public repository history also includes smaller maintenance and infrastructure contributions. [OpenXenManager for XCP-ng](https://github.com/oytunistrator/openxenmanager-xcpng) received work on the Python 3/XCP-ng branch and project cleanup. The [custom SpamAssassin rules](https://github.com/oytunistrator/spamassassin-custom-list) cover mail filtering, including Turkish-language heuristics. [Global-BlockList](https://gitlab.com/odznames/global-blocklist) continued to receive list and processing updates. These projects are less prominent than an operating-system release, but they are part of the same year's work.

The model and dataset work deserves its own place in that record. Collecting material, retaining sources, preparing examples, and keeping those examples consistent with the software all take time. For Şarküteri LLM, the published card explicitly separates source-backed product information from what the adapter can explain. For O Language, changes to the compiler mean the examples and training material need attention too. Publishing an artifact is one stage; evaluating it against the intended task remains another.

The public collection is available through [my Hugging Face profile](https://huggingface.co/oytunistrator), alongside the code on [GitHub](https://github.com/oytunistrator) and [GitLab](https://gitlab.com/oytunistrator). The earlier articles preserve more of the background to the model, data, and runtime experiments as they developed during the year.

That is the wider context in which I am closing the year with OnixOS. The projects have different audiences and different levels of openness, but the purpose I brought to them was the same: build something that could be useful, learn from the work, and share what I could.

## Bringing this year to a close

We started this path by building an OnixOS community, and we have reached a point where the accumulated work can be brought together for a release. I am working toward closing [the 2612-ELTS preparation item](https://gitlab.com/onix-os/onix-build-system/-/work_items/14) and [the release milestone](https://gitlab.com/onix-os/onix-build-system/-/milestones/1#tab-issues). As of December 24, the parent item is still open and the milestone is active. Several package items remain marked for testing, so closing the release needs the remaining acceptance evidence as well as the source changes.

The official announcement will be the place for the accepted release artifacts and final release information. Here, I wanted to make the work, its history, and the next plans visible together. The repositories collected along the way are open for people to explore through [GitHub](https://github.com/oytunistrator) and [GitLab](https://gitlab.com/oytunistrator).

I spent this year working on OnixOS, O Language, many other projects, and AI models and applications such as [gurultudedektifi.com](https://gurultudedektifi.com). My purpose was to be useful to people. Some chose to take advantage of that effort. Some chose to step away. Everyone is responsible for their own decisions, and I cannot build my life around changing them.

The development and contributions I have shared have been for the open-source community. If something I made helped someone learn, solve a problem, maintain a machine, or regain a little independence, that effort had a purpose.

This year also reminded me to protect my own peace. Do not make yourself miserable so that someone else can remain comfortable. People are free to live as they choose. We cannot spend our lives chasing what everyone else is doing. I would rather focus on my own work and help the people I can reach, especially where a tool, some knowledge, or access to source can loosen a dependency that seemed unavoidable.

There is more to do in the new year: a release to announce, remaining checks to finish, a Community process to develop, and projects that still need patient engineering. For now, I am glad to close the year by sharing what has been built and being clear about what comes next.

I wish all of you happiness and peace in the new year.
