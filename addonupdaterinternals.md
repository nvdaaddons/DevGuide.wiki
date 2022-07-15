# NVDA Add-on internals: Add-on Updater

Author: Joseph Lee

## Introduction

An ancient quote states that, "... the only constant thing in life is change ...". People grow older, countries rise and fall, and computer programs change all the time. The last point is important as it highlights the ever-changing nature of technology, more so when trying to keep up with hardware and software changes to comply with laws, add new features, fix bugs, and improve computer security.

NVDA is no stranger to change. Every year, NV Access updates NVDA, sometimes to add features, sometimes to fix bugs, and about once a year, to change workings of NVDA ad-ons. Add-ons do change from time to time - adding features, updating localizations, and meet new maintainers.

Whenever add-ons change, users are asked to visit NVDA Community Add-ons website to browse and download updates. But what if users wanted to apply add-on updates without having to visit add-on repositories? Enter Add-on Updater, an add-on designed to update add-ons, including Add-on Updater itself. The purpose of Add-on Updater is to check for, download, and install add-on updates while notifying users about updates, as well as offering settings such as update channel and not updating certain add-ons. While there has been calls to let NVDA itself check for add-on updates, Add-on Updater serves as a proof of concept in response to such requests.

In NVDA Add-on Internals: Add-on Updater, we will tour how this add-on works, as well as how design decisions and keeping up with changes can have an impact on add-on maintenance.

IMPORTANT: Add-on Updater is a proof of concept for an NVDA issue on add-on updating (NVDA issue 3208). Therefore, when NVDA itself supports add-on update feature, this add-on will be discontinued.

## Birth of Add-on Updater

Add-on Updater made its debut in 2018. Prior to this add-on, an add-on named NVDA Store was made available to browse and download add-ons hosted on a different website. Although several add-on repositories exist including the official community add-ons website hosted on addons.nvda-project.org, there was no add-on to download add-ons hosted on the official site. As a result, Add-on Updater was designed to obtain ad-on updates hosted on the official website while keeping its interface minimal.

In reality, the idea of updating add-ons from NVDA itself is not new. A few months after NVDA add-ons made their debut in 2012, several community members felt NVDA should add an "update add-ons" feature. This was officially recorded in early 2013 (NVDA issue 3208), and I (Joseph Lee) spent some time writing a client side implementation directly in NVDA source code while discussing details with several NVDA contributors and add-on authors.

The original plan was and still is to get NVDA to update add-ons. However since more important issues such as Python 3 transition and various code refactoring ideas came up over the years, I decided to transform the client side add-on update check routine I wrote for NVDA into a separate add-on. Thus Add-on Updater was born in August 2018 with initial code resembling NVDA source code. Since then many changes were made, the biggest being using a compatibility data provided by the add-ons community to decide if updates are available for installed add-ons (see below).

## Design and components

Add-on Updater is a collection of modules grouped under a global plugin. At the top of the hierarchy is __init__.py, the main module responsible for coordinating update checks at startup, defining the user interface, and providing settings interface. Other files in this global plugin are workers responsible for actual update checks, downloading and installing add-on packages, and from 2022, ways to locate update information from various sources and formats (called "update check protocol"). These worker modules are:

* Extended add-on helper (addonHelperEx.py): borrows somewhat from NVDA's own add-on handler package and coordinates automated update checks, as well as downloading and installing ad-on updates in the background if told to do so. Prior to 2022, this module housed internals of add-on update check facility.
* Extended add-on GUI (addonGuiEx.py): shows add-on updates dialog to let users choose which add-ons to update if updates are available, as well as coordinating add-on update download and installation.
* Add-on Updater utilities (addonUtils.py): mostly responsible for housing add-on settings, and prior to 2022, responsible for update root security certificates if SSL error is seen when accessing add-on update sources.
* Add-on URL's (urls.py, contributed by Luke Davis): houses an object returning various add-on update URL's.
* Add-on update procedures and processes (addonUpdateProc.py): split from extended add-on handler in 2022, this module defines actual internals of add-on update check, download, and installation steps. For update check facility, the below module provides actual internals but update proc modulc is tasked with presenting the actual updates. This module also defines an add-on update record class (see below) for recording update metadata.
* Add-on update protocols (addonUpdateProtocols.py): defines update check protocol, a family of classes allowing Add-on Updater to obtain update metadata from various sources in a variety of formats. See below for protocol internals.

### Add-on update record

Introduced in 2022, an add-on update record (addonUpdateProc.AddonUpdateRecord) is an object that records update metadata. These include add-on identifier/name, summary, installed and update versions, update channel, and other attributes for future use. Add-on Updater uses update records to communicate update availability (an update is available if the installed and update versions are different).

Prior to 2022, a dictionary was used to record update metadata. For each installed add-on, it records its summary, current (installed) version, update version, and update channel. Because it was a dictionary, it did not allow addition of new attributes easily, therefore add-on update record class was defined in 2022 to clean up the add-on internals and to prepare for future possibilities such as hash value checks.

### Update check protocols

An update check protocol (protocol for short) is a class defining routines to gather add-on update metadata from a variety of sources. While all sources (as of 2022) use JSON for data exchange, each source uses a different format to store update information. For example, community add-ons website uses a simple mapping between download key and URL, whereas an enhanced version of this protocol uses a different JSON file to store add-on name, summary, and compatibility information (minimum and last tested NVDA versions).

All protocol classes (housed in addonUpdateProtocols module) derive from a base protocol (protocol (0), a protocol that does nothing when asked to obtain update metadata. It's purpose is to give a blueprint and base services for other protocols, such as defining checkForAddonUpdates method, the heart of update check facility across protocols. Protocol implementations are responsible for defining the following methods for obtaining update information:

* checkForAddonUpdate(current add-ons list): accesses a source URL for the protocol, taking in a pseudo update record - a list of add-on update records based on installed add-ons with update version set to installed version. See below for details on its mechanics.
* fetchAddonInfo(add-on record, results, optional dictionary): locates actual update information based on different metadata formats. Among other things, it fetches update version if defined.

In addition to protocol 0, the following protocols are defined:

* NVDA community add-ons website (protocol 1): accesses addons.nvda-project.org to obtain update information. Due to the format used, compatibility check is impossible. This was the behavior of Add-on Updater 21.05 and earlier.
* Community add-ons website enhanced with compatibility information from the community (protocol 2): once a year, NV Access designates year.1 release as compatibility breaking release. NVDA will refuse to install add-ons if it is incompatible. To account for this, recent add-on packages include compatibility information (minimum and last tested NVDA versions) so NVDA can inform users about compatibility if the add-on about to be installed is deemed incompatible. In response, in 2021, I (Joseph Lee) launched a GitHub repository hosting add-on compatibility statements so Add-on Updater will not download incompatible add-on updates. As this protocol also accesses comunity add-ons website, this protocol is an enhanced version of protocol 1 with compatibility information coming from a JSON file hosted on the new GitHub repository. This is the default behavior in Add-on Updater 21.07 and later and is the default protocol.
* Spanish community add-ons catalog (protocol 3): not all add-ons created by the NVDA community can be found on community add-ons website. Therefore, a group of volunteers from Spain are maintaining a database of add-on metadata (accessed via nvda.es website) containing information on add-ons not hosted on community add-ons website. Unlike other protocols, a JSON-based list is returned, with each entry recording add-on information under an ID (integer) rather than add-on name (string). Supporting this catalog became the basis for introducing protocols.

Users can select between protocols 2 and 3 when checking for add-on update sources.

## Core add-on mechanics

### Startup and shutdown

In order for Add-on Updater to work, NVDA must be run in binary mode. In fact, this is one of the checks performed when starting the add-on (specifically, global plugin). Once this and security mode passes (Add-on Updater will not work in secure mode), the add-on will add varous user interface elements such as the update check entry in NVDA tools memu and Add-on Updater settings panel.

Once the user interface is ready, settings and other internal flags are loaded, then it will check if automatic updat check timer must be run. If it has been more than 24 hours since last update check, the auto-check timer will run, eventually calling addonUpdateProc.checkForAddonUpdates function to coordinate update check processes.

At shutdown, Add-on Updater will remove the user interface, terminate auto-check timer if running, then save settings.

### Add-on update check process

Add-on Updater can either check for add-on updates automatically or manually. Manual update check is initiated by the user by selecting "Check for add-on updates" item in NVDA tools menu. Once activated, Add-on Updater will turn off automatic update check timer if running, call update check function found in add-on update proc module, then present a dialog listing available add-on updates. While checking for updates, a progress dialog is displayed to inform the user about the overall progress.

In contrast, automatic update check uses a timer that calls update check routine. Once a day, , a timer is awakned to clal the update check routine, schedule the next automatic check, then goes to sleep. No progress dialog is shown to users, but update results dialog does appear if updates are available.

The core routine used for add-on update check is addonUpdateProc.checkForAddonUpdates. This function, formerly housed in extended add-on handler module, is responsible for gathering a list of installed ad-dons, asking various update check protocols for update information, then presenting results if any. When called from either automatic or manual update check mode, it performs the following:

1. Gathers a list of installed add-ons with specific conditions applied. While most add-ons can be updated, Add-on Updater will not check for add-ons if one or more of the following is true:
	* Updater add-ons: some add-ons include update check facility. As of time of this article, these include Braille Extender and Weather Plus.
	* Update check is disabled: if users inform Add-on Updater to not check for specific add-ons, these will be skipped.
2. Sets update channels. This is done by checking for 'updateChannel' key in add-on manifests, and if defined, sets appropriate update channels.
3. Builds preliminary add-on update records. Information from add-ons such as installed version and channel are used to define update record for each add-on. At this time, update version is set to installed version so update check protocols can specify the actual updat vesion later.
4. Calls checkForAddonUpdates method defined in the user configured update check protocol, passing in the just built update records, expecting to receive an updated add-on update records with update information filled in.
5. The chosen update check protocol's chekcForAddonUpdates method calls chekcForAddonUpdate method, the actual core update check method for each protocol. Taking a list of update records, this method will retrieve ad-dons metadata from an update source, ask another method (fetchAddonInfo) to check update eligibility, then return an updated list of update records containing update version information.
6. fetchAddonInfo checks update eligibility. checkForAddonUpdate function uses threads to call fetchAddonInfo, with each thread taking in the add-on to be examined and add-ons metadata obtained from the update source earlier.
7. fetchAddonInfo threads are run. First, fetchAddonInfo checks if add-on metadata contains definitions for the add-on to be checked, and if yes, NVDA compatibility is checked. If either of these fail, Add-on Updater leaves fetchAddonInfo, keeping installed and update versions the same i.e. no updates.
8. Retrieves version and update URL from different sources. Not all protocols and hence metadata include update version and URL as part of the metadata. If they are missing, fetchAddonInfo will retrieve actual update version and URL by accessing the pointer URL from add-ons metadata. If successful, version and URL are updated (for some, this involves a regular expression check to obtain actual version text).
9. Update version and URL are updated. In older add-on releases, version equality check (string comparison) was performed, and update information was defined if installed and update versions differ. Now it is update record objects that perform actual update availability checks (string comparison).
10. Back in checkForAddonUpdate method, list comprehension is used to build a list of add-on update records with available updates (AddonUpdateRecord.updateAvailable is True) and is passed back to checkForAddonUpdates method from the protocol, which in turn is retrieved by the overall checkForAddonUpdates function from add-on update proc module.

If add-on updates are available, manual update check route displays add-on updates dialog, and automatic update check route displays a toast message informing users of available updates.

### Add-on update download and installation

After the user selects add-ons to be updated or a toast is displayed depending on background update setting, Add-on Updater will download and install selected add-on updates. If this is a manual update process (add-on updates dialog), a progress dialog is shown while downloading and installing add-ons. The process followed include:

1. Add-ons are downloaded serially. In case of background updates, if the add-on to be downloaded is disabled by users, it is skipped, otherwise a temporary file path is generated to save add-on package contents.
2. addonUpdateProc.downloadAddonUpdate is called wrapped inside a try block, taking in download URL, temp path, and hash value if any 9hash is not checked a of time of this article). The try block is used to catch errors from the function such as runtime error and inability to access the given dowlnoad URL.
3. If download was successful, temp path and add-on update record for the add-on is added to a list of downloaded add-ons. If this is a manual update check, the download progress is updated.
4. Successfully downloaded add-ons are installed serialy. For each add-on, addonUpdateProc.installAddonUpdate is called, passing in temp path used to house package contents and add-on summary. In return, the just called function returns a value from add-on install status enumeration, indicating install success or failure reasons (compatibility issues, generic error while instlaling add-on, etc.). A counter is used to keep track of successful install count.
5. If successfully installed, install counter is incremented, otherwise error is recorded. If update progress is showing, an appropriate error message will be displayed depending on install error reason.
6. If at least one add-on is updated, Add-on Updater will either prompt users to review updates or ask to restart NVDA. If reviewing add-on updates, closing the resulting add-on updates dialog will prompt users to restart NVDA.
