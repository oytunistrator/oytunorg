---
title: "Taking Pride in Other People's Success While Overlooking Your Own Potential"
layout: post
categories: [Life, Development]
tags: [life, startups, work, potential]
comments: true
toc: true
---

I have started and closed so many startups that I have lost count. Making money and living in luxury have never mattered much to me. Over the years, I have worked at many companies and served as CEO of several without making those roles public. I have often been involved as an investor and, at other times, helped bring investors and businesses together.

What I find difficult to understand is how some people take pride in other people's success while remaining unaware of their own potential. They talk about what others have achieved, but never seem to ask what they could build themselves. My own experience has taught me how much can come from starting something, failing, and trying again. That is why I find it frustrating to see people dismiss their own abilities while taking pride in achievements they had no part in.

## Startups without a safety net

I started my first company in a busy part of a major city with a large foreign presence. At the time, wealthy businesspeople and businesspeople with political connections were flocking to the textile industry. We started a small venture there. It ended badly when people connected to politicians stole our projects. The resulting losses were serious enough that we had to close the startup.

After a long period of working, saving, and investing, I opened an agency in the heart of the city. It lasted a year or two before we closed it because of the tax burden. We had money, but we were paying taxes even when we had no business coming in. Continuing to pay simply to keep the company open made no sense to us.

Some friends and I later made a game. It sold very few copies in its first year. We did not give up. With an investor from abroad, we moved the company overseas. Over the next five to ten years, it brought us a good return, though there were times when we hit rock bottom.

I was often working a job while monitoring the company's performance remotely and pursuing new business opportunities. We collaborated remotely with other companies on several games too. After the pandemic, when the company hit another low, we tried to use the moment to build two or three alternative projects. Alongside my job and those projects, I kept developing solutions at home. We worked in summer and winter while people around us got married, had children, and went on holidays.

There is nothing wrong with choosing family life or taking a holiday. What hurt was being treated as lesser because our life looked different. We were not the grandchildren of CEOs, and we had not inherited millions from our grandparents. We did not inherit an easy start. We kept working with what we had, even when other people dismissed the choice.

## What years of building made possible

For years, we continued producing projects and looking for investors while dealing with Turkey's political problems. While everyone was looking for funding, one or two of our projects gained traction with companies in our business circles. Those companies bought the projects, took over the work, and developed them further. After that, I felt as if I had stepped away from software, even though some of the things we built continued to operate.

While others always wanted more, I spent twenty years being content with less and building work that would last. The projects I have developed or supported over that time are too many to count. I have also accumulated savings and investments through that work. I owe the financial stability that has helped me withstand the country's crisis to those years of working on projects day and night. That is not a claim that every project succeeded. That stability came from years of developing projects, making use of opportunities, and learning to be content with less.

After all those years, I feel mentally exhausted. Even after improving my financial situation, my attempts to take a holiday in Turkey repeatedly ran into gender-based discrimination. Money alone does not make a person feel free or at ease.

## Deciding what deserves my time

I now make my living by providing consulting and support to a number of companies. I have stopped supporting projects that I see no future in, projects with no real substance, and copies of other people's projects. I grew tired of disrespectful people constantly making worthless criticisms and selling empty promises. I also grew tired of sharing spaces with people who never did any work themselves, created nothing, and kept passing their responsibilities to others. That is why I distanced myself from those circles and groups.

I decided to shape my life on my own terms. I do not need to be seen by everyone, and I do not need a rich, luxurious, showy life. I would rather have a comfortable and peaceful one. People around me have often pressured me to care more about money, but I prefer sitting in my room and building projects. I now spend some of my time playing games I already own, developing OnixOS and O Language, and maintaining my small homelab.

## The development behind those project names

The work on [O Language](https://gitlab.com/olanguage/olang) has included typed values, structs, generics, variants, pattern matching, contracts, and exception recovery. Runtime development has covered concurrency, asynchronous values, managed byte views, compile-time evaluation, and reactive watches. I have also worked on making behavior more consistent across the Interpreter, bytecode VM, and Native Compiler. These engines have different implementation boundaries, so sharing a language feature does not automatically mean every application behaves identically across them.

Project tooling has developed alongside the language. Projects can declare their entry point and dependencies in `olang.json`, with installed packages loaded through `lib/loader.olm`. Web tooling includes project loading and typed route scaffolding. Native development has also included HTTP routing and SQLite support. O Language Framework is another part of that work, connecting the language to web application development. The [December development update]({{ site.baseurl }}/p/olanguage-and-onixos-development-update/) contains the feature examples and implementation details.

On [OnixOS](https://gitlab.com/onix-os/onix-build-system), the work reaches from the build system to installation profiles and desktop integration. The build system gained resolution of transitive dependencies between local package repositories. The O Language package was pinned to an upstream revision, `onix-meta` gained an `olang` dependency and a desktop launcher for `.ola` files, and OLF Deployment Manager moved to a project manifest and lock file with paths aligned to its packaged service.

Installer work covered validation of locale, keyboard layout, timezone, and hostnames, repository signature requirements, and protection against choosing the live installation medium as the destination disk. Server profile changes included cloud-init support and corrections to the unattended installation profile path. Core, GNOME, KDE, XFCE, and Security profiles received defaults and package integration changes. QVM work included storage and supervisor input handling and an ARMv7 package target, while updater work improved reporting and cancellation.

Other ongoing OnixOS projects include local inference through `onix-ai-core` and `onix-ai-gui`, isolated userspace sessions through `onixos-isolated-vm`, and package management through the updater. I described those projects in [an earlier OnixOS update]({{ site.baseurl }}/p/onixos-core-work-and-profile-update/). These are development and source changes with their own unfinished work. They do not establish that a newly built image or every installed-system scenario has been validated.

I also created [Gürültü Dedektifi](https://gurultudedektifi.com/) to collect reports about environmental noise. The noise where I live has been difficult to deal with, so I wanted to do something useful about it as a social responsibility project.

## Peace matters more than status

Taking pride in other people's success can become a substitute for recognizing your own potential and deciding what to do with it. I would rather put my energy into the work and life I choose for myself. After everything I have developed and supported, being noticed and living in luxury hold little appeal for me. I want a comfortable, peaceful life.

Getting up before dawn, going to work, coming home in the evening, and still struggling to reach the end of the month is not my idea of living. The possibility of being laid off makes dependence on a bad workplace feel even more fragile. Depending on a bad employer and putting up with that situation offers only temporary security. I cannot call it happiness. A bad job or a bad relationship does not have to be permanent either.

Life is not as long as we imagine. Try to enjoy each day. Keep your distance from people who make your life miserable, drag you into their own misery, and present it as a normal way to live.

What matters in life is living in peace, rather than becoming rich. You cannot be happy somewhere you do not feel at peace.

## References

- [OnixOS build system](https://gitlab.com/onix-os/onix-build-system)
- [OnixOS profile sources](https://gitlab.com/onix-os/onixos-profiles)
- [O Language repository](https://gitlab.com/olanguage/olang)
- [O Language documentation](https://gitlab.com/olanguage/docs)
- [O Language Framework](https://gitlab.com/olanguage/web/framework)
- [OnixOS O Language package](https://gitlab.com/onix-os/onixos-packages/olang)
- [OnixOS desktop metadata](https://gitlab.com/onix-os/onixos-packages/onix-meta)
- [OLF Deployment Manager](https://gitlab.com/onix-os/onixos-packages/olf-deployment-manager)
- [OnixOS local inference core](https://gitlab.com/onix-os/onixos-packages/onix-ai-core) and [desktop clients](https://gitlab.com/onix-os/onixos-packages/onix-ai-gui)
- [OnixOS isolated userspace sessions](https://gitlab.com/onix-os/onixos-packages/onixos-isolated-vm)
- [OnixOS updater](https://gitlab.com/onix-os/applications/onixupdater)
- [Gürültü Dedektifi](https://gurultudedektifi.com/)
