# NVDA Add-on internals: Control usage Assistant

Author: Joseph Lee

## Introduction

Computer screens, or for that matter, apps such as web browsers and web pages, are filled with graphical controls. The intention is to let users quickly glance the screen and use devices such as keyboards and mice to interact with controls on screen. But what about screen reader users, or for that matter, how can new screen readers interact with controls on screen?

One approach to teaching new users about control interaction strategies is context-sensitive help. Screen readers such as JAWS provide a help command that offer users information on where they are and helpful commands to interact with the focused control. For example, when focused on a link, context-sensitive help in JAWS (JAWS Key+F1) identifies the control and offers tips to interact with a link such as pressing Enter to activate it.

Despite being a popular screen reader for Windows users, NVDA does not offer a native context-sensitive help feature for controls outside of NVDA (NVDA does open the user guide to relevant sections when pressing F1 from its own controls such as settings). Enter Control Usage Assistant, an add-on that adds a command to open context-sensitive help message for the focused control. In NVDA Add-on Internals: Control Usage Assistant, we will learn about how the add-on came to be and its mechanics.

## Control Usage Assistant overview

Control Usage Assistant, as the name suggests, assists users with interacting with the focused control through context-sensitive help messages. This is done by pressing NVDA+H (help) from the focused control which opens a browse mode document where NVDA provides tips on interacting with the control in question.

In October 2012, an issue was submitted that requested context-sensitive help functionality. Back then I (Joseph Lee) was a newbie to NVDA project, mostly concerned with translations. I heard about the context-sensitive help feature suggestion but didn't come back to it for several months.

In early 2013, I decided to venture into add-ons, and the first add-on I worked on was Control Usage Assistant after hearing rumors about a feature suggestion made a few months earlier. The first add-on release defined a control roles dictionary that mapped role identifiers to help messages (back then, roles were internally stored as integers). From the first release, NVDA+H command was defined to present help messages, although it only presented help text in speech and braille. Since roles were integers, several integer ranes were defined to presnet variations of existing help messages in contexts such as browse/focus modes in web browsers and in different programs such as Microsoft PowerPoint.

Control Usage Assistant went through a dramatic change in 2019. Not only roles to help messages map was completely rewritten (uses class names instead of role integers), a browse mode document was employed to present help messages. Another change took place in 2021 due to change of control roles from integers to enumerations (enum) in NVDA 2021.2. In 2022, a new maintainer now maintains this add-on.

## Add-on components and mechanics

Control Usage Assistant is a global plugin consisting of three components spread over four files:

* Help message presentation (__init__.py, helpmessages.py), responsible for displaying help messages upon request.
* Role-based help messages (controltypeshelp.py), records help messages for controls based on their roles.
* Messages from specific NVDA objects and apps (nvdaobjectshelp.py), presents help messages for specific NVDA objects such as table cells and in apps such as PowerPoint.

As described below, it is not merely enough to define help messages for different roles and objects - sometimes NVDA checks additoinal things such as whether browse mode is on or off before presenting the most appropriate message for the given situation.

### Help message presentation

### Help text: control roles

### Help text: objects and apps

### Special situations

## Conclusion

