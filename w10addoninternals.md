# NVDA Add-on internals: Windows 10 App Essentials

Author: Joseph Lee

## Introduction

Supporting new technologies can be fun and challenging, especially a new operating system version that changes how people perform certain tasks and introduces new ways of keeping up with changes. This is more so when it comes to letting screen readers support new operating systems such as Windows 10, which brings new ways of interacting with a computer, new set of apps and technologies, and accessibility improvements and challenges. NVDA includes solid support for Windows 10, including Microsoft Edge, the new Start menu, navigation in universal apps and so on, all made possible thanks to collaboration between users, Microsoft, NV Access and others, part of which involves the add-on we will meet in this article.

In NVDA Add-on Internals: Windows 10 App Essentials, we'll look at how this add-on came about, how it works, and go over recommendations from the add-on author (me) regarding accessibility practices. You'll also glimpse how UI Automation works at a high level, how features start out as an add-on component and end up as an NVDA feature and so on.

To download the add-on, visit https://addons.nvda-project.org/addons/wintenApps.en.html. The source code for this add-on can be found at https://github.com/josephsl/wintenApps. As Windows 10 and universal apps are UI Automation universes, it is essential that you know some things about UIA, which are covered later.

Disclaimer: Despite the article text and knowledge that's contained within, I (Joseph Lee, the add-on author) do not work for NV Access nor Microsoft.

Copyright: Microsoft Windows, Windows 10, Windows API, UI Automation, Microsoft Edge, Universal Windows Platform (UWP) and related technologies are copyright Microsoft Corporation. NVDA is copyright NV Access.

## Introducing Windows 10

Windows 10 is the "last major" version of Windows for the foreseeable future. It introduces a completely new way of keeping track of changes through Windows Insider Program and Windows as a Service (WaaS, a fancy term for continuous delivery), new application development framework, unification strategy in terms of user experience across devices and a new web browser. In addition, it features the return of an older style of Start menu, virtual desktops, Action Center to centralize notifications, a way to run command-line Linux utilities, and revamped Narrator that continues to receive refinements.

Windows 10 made its maiden flight in October 2014. Back then, it was called Windows Technical Preview, and after several weeks, it was renamed to Windows Insider Program. Between October 2014 and July 2015 when Windows 10 Version 1507 (build 10240) shipped, more than five million users became Insiders, testing new builds and apps, submitting feedback and so on.

I call the October 2014 preview (build 9841) a maiden flight for several reasons. First, this is the first time where Microsoft did show interest in user-level feedback. Although betas existed for earlier versions such as Windows 7 and 8.1, Windows 10 is the first attempt from Microsoft at connecting with users and taking comments seriously. Second, build 9841 (the first Insider Preview build) hailed the start of Windows as a Service, a completely different approach to upgrading Windows where Microsoft wanted to provide two things: continuous delivery and feedback loop, and a unified configuration that works well with most devices. There were setbacks, such as privacy concerns due to telemetry, but for the most part, Windows 10 was received positively.

There is another, more personal reason for calling October 2014 release a maiden flight: I became one of the first Windows Insiders, and due to my work on NVDA, I have decided to make sure screen reader users were treated with respect. This included sending accessibility-related feedback, getting other screen reader users onboard as Insiders, and releasing NVDA try builds that resolved important issues for Windows Insiders. This culminated in the release of Windows 10 App Essentials add-on in November 2015 (in time for Windows 10 Version 1511/build 10586 release) that provided basic support for Insider Hub (now Feedback Hub) and other workarounds, which translated to superb user experience for NVDA users when it comes to using Windows 10 and various universal apps. My work on championing accessibility continues today, especially when it comes to making sure third-party universal apps are usable by many.

## Purposes of Windows 10 App Essentials

Windows 10 App Essentials add-on is built on top of four pillars:

* New features support: part of making sure screen reader users were treated with respect was showcasing new Windows 10 features early through this NVDA add-on. These include support for really old versions of Feedback Hub app, emoji panel in Fall Creators Update and so on.
* Essential features and announcements: Until early 2017, NVDA did not announce important information such as status of Windows Update installations in Settings app. This is about to change (see notes on live region change event for details).
* UI Automation and accessibility workarounds: every day, new features and bug fixes are added to various universal apps or Windows 10 itself. At the same time, there is at least one app where accessibility, particularly UI Automation, gets broken. Some of the add-on code is devoted to providing workarounds for odd UIA implementations.
* Demonstrating commitment to accessibility advocacy: some accessibility champions, including I, have recently stressed that accessibility is important in app designs, and that developers should take accessibility feedback seriously. Through workarounds and features, the add-on provides a way to demonstrate this commitment and advocacy.

## Add-on contents

The Windows 10 App Essentials add-on consists of a global plugin and app modules for various universal apps that comes with Windows 10. The Windows 10 Objects (shortened to WinTenObjs), the global plugin portion of this add-on, provides foundations such as overlay classes for frequently encountered controls in Windows 10 an universal apps, UIA event tracking and logger, as well as the add-on update facility. Details of how the add-on updater works is covered in the article on StationPlaylist Studio add-on, as both add-ons use the same update facility.

In regards to app modules, these were included to either provide workarounds or enhance the user experience. For example, the app module for Settings app (systemsettings) allows NVDA to announce Windows Update download and installation progress, and app module for UWP frame host (shellexperiencehost) includes a workaround for menu expanded status problem in Start menu. We'll meet some of these app modules in subsequent sections.

### A note on feature parity with NVDA screen reader

Some features discussed in this article (such as suggestion sound playback and live region change event handler) are being integrated into NVDA screen reader itself. I will point out some of these, as well as provide how these were integrated, including planning involved and some tips on modifying add-on features to fit into NVDA's code base.

## Features overview

### Windows 10 Objects

#### Fun with UI Automation

#### Spotting issues with controls

### App modules for universal apps

#### Giving feedback to app developers

#### A tale on app module names

### Accessibility best practices for universal apps

## Conclusion

