---
title: "Release notes"
description: "Version release history"
keywords: 
---
# Release notes


The notes contain 

-   actions to take before using a new version
-   important information regarding compatibility

For a complete list of fixes, added features, etc. see [Tatin on GitHub](https://github.com/aplteam/Tatin).

 
---

## v0.130.0 ⋄ 2026-12-12

* A server now serves the files in the new, optional folder `StaticFiles/`, a sibling of `Assets/`, as they are from the root of the site: `StaticFiles/BingSiteAuth.xml` is returned for `/BingSiteAuth.xml`, for example. Unlike `Assets/`, the folder does not come with a release, so an update leaves it alone. See [Static files](install-server.md#static-files).
* XML files under `Assets/` are now served as `application/xml` instead of `text/html`.
* A maintenance job on the server now rewrites the configuration and the ZIP file only of the packages it changes. Before, every package in the Registry was rewritten, whatever the job did.
* New INI entry `CONFIG:GoogleSiteVerification`: when it is not empty, every page carries Google's verification meta tag with that token. Before, every Tatin server carried the token that verifies tatin.dev; a server that relies on the meta tag needs the entry now.
* The home page and the pages "Packages", "Groups", "Deprecated" and "Licenses" now carry a `<meta name="description">`, as package pages already did. Bing Webmaster Tools reports a page without one as an error.
* The INI template now sets `CONFIG:Title` to `'Tatin APL package registry'` instead of `'Tatin'`. The title ends every page's `<title>`, so it shows in browser tabs and search results, and Bing reports `'Tatin'` on its own as too short. An update does not touch an existing `server.ini`: change the entry there if you want the new title.
* More changes to the INI template, which again leave an existing `server.ini` alone:
  * `[HTMLBACKGROUND]color` is gone; it has been ignored since 0.128.0.
  * `[MSG]CSS` is empty and deprecated: the page design styles the message.
  * `CONFIG:MinimumTatinVersion` is `'0.129.0'`, so a server set up from the template refuses requests from older clients.
* Only the latest major version of a package is offered for indexing. The package pages of older major versions carry `noindex` and are no longer listed in the sitemap: to a search engine they looked like near-duplicates of the latest one, and it often kept none of them. See [noindex on older major versions](search-engines.md#noindex-on-older-major-versions).
* The package page of an older major version starts with a band that names the latest major version and links to it.
* When a package has more than one major version, its package pages list all of them in the side column.
* The package page of an older major version no longer shows a README fetched from the project's default branch. That README describes the project as it is today, which is a newer major version. A README fetched from the release's own tag is shown as before.
* A README fetched from the project's default branch, because the release's tag could not be found, now stands in only until the tag turns up: the tag is looked for again 24 hours and one week after the first attempt, as after a failure. Meanwhile the page keeps showing the README of the default branch. Before, that README was kept for good, although the tag is often missing only because the release was published after the package.
* The server now waits ten minutes after a package has been published before it fetches READMEs. Right after a release its tag is often not visible on GitHub yet.
* The new maintenance file `ResetUntaggedReadmes.aplf` makes every README that was not fetched from its release's tag due again, and so gives packages whose three attempts had all failed three new ones. It comes with the server in `Maintenance/`; copy it into the Maintenance folder of your server as described in [Maintenance folder](maintenance.md#maintenance-folder). The server runs it only when `CONFIG:MaintenancePath` in its INI file names that folder.
* Bug fixes
  * README: when GitHub refused a request because of too many requests (403 or 429) or failed with a server error (5xx), the package was recorded as having no README. A server error now counts as a failed attempt, and the package is tried again later. When GitHub refuses a request because there were too many, the server stops fetching READMEs until the next housekeeping run, and the package keeps all its attempts.
  * IndexNow: the home page was never announced. Instead, every character of its URL was sent as a URL of its own.
  * IndexNow: when IndexNow could not be reached, the pages of that announcement were never announced. They are now announced at the next attempt.
  * When a package could not be fetched via HTTP, `LoadPackages` and `InstallPackages` returned an empty result without saying why: `LoadPackages` returned 0. They now throw an error that carries the reason, for example `Server error on <URL> RC=<status code>`.
  * An error during the server's housekeeping made HandleError report it over and over, in an endless loop, instead of letting the server carry on.

## v0.129.0 ⋄ 2026-12-02

* BREAKING CHANGE (server only): Notifications replace emails
  * A server no longer sends emails, and the `[EMAIL]` section of the INI file is gone. Instead the server appends a record for every crash, published package and deleted package to a file, for a separate program to deliver; see the new INI section [`[NOTIFICATIONS]`](install-server.md#notifications).
  * If you run a server, replace `[EMAIL]` with `[NOTIFICATIONS]` and point `[TRAP]Folder` at the sub-folder `reports/` of `[NOTIFICATIONS]Folder`: a crash record names the crash's HTML report.
  * Every record written is reported in the log file, and so is a failure to write one.
  * A crashed maintenance file is now reported in the log file as well.
  * When the server crashes while serving a request, that request is now saved next to the crash files as `<crash>.request.json`, and the HTML report summarises it.
* BREAKING CHANGE (server only): New INI entry `CONFIG:UsageData`: a server collects and publishes usage data only when it is 1. Usage data is off by default, so a server that should carry on collecting it needs `UsageData=1` in the `[CONFIG]` section of its INI file.
* `[TRAP]Policy` applies to development sessions only: in a runtime errors are always trapped. Before, `Policy=0` in a runtime meant that any error ended the server without leaving a trace: no crash files, no log entry and no notification. `¯1`, which older INI files carry, is now treated the same way as 1.
* `]Tatin.CopyRegistry` and its API equivalent `CopyRegistry` now work as designed:
  * By default the latest version of every major version of every package is copied. Before, every version was copied.
  * The new flag `-full` copies all versions of all packages.
  * `-latest` copies the latest version of the highest major version of every package. Before, it copied the latest version of every major version, which is now the default.
  * Deprecated packages are not copied any more, unless a copied package depends on one.
  * `-list=` accepts complete package IDs as well; such a package ID copies just that version.
  * Dependencies of dependencies are copied as well. Before, only the direct dependencies of the selected packages were copied.
  * `-dependencies=0` is now `-noDeps`, and the API parameter `dependencies` is now `noDeps`.
  * With `dry` set, the API function returns a vector of package IDs, and packages already available in the target folder are not listed unless `force` is set.
  * `-verbose=` was ignored; it now works as documented. Without it, the IDs of the packages copied are printed, followed by error messages, if any.
  * `CopyRegistry` requires the server it copies from to run at least version 0.129.0.
* Bug fixes
  * When a dependency tree required two versions of the same major version of a package, the better one was established by comparing the version numbers character by character. That made 4.9.0 better than 4.10.0, and a beta better than the release it led up to.
  * When the build list was merged with a newly compiled one, a beta and the release it led up to compared as equal, so which of the two survived depended on the order they arrived in.
  * A dependency tree or a build list that requires two different beta versions of the very same version number is now refused. The beta part of a version number carries no order: "1.1.1-feature" is neither better nor worse than "1.1.1-foo", so which of the two was chosen depended on the order they arrived in. Where the publishing dates are known they do settle the question, and those paths are unaffected.
  * A browser asking for a package, a release, its configuration or its dependencies that the Registry does not have was shown a bare "404: Not Found" rather than Tatin's error page. It now gets the error page, which names what was asked for.
  * When a server answered a request for a package with an error page, the whole HTML page became the error message. It is now `Server error on <URL> RC=<status code>`.
  * A folder in a Registry whose name starts with a dot, like `.git`, is now ignored: a local Registry listed it as a package, and a server logged an error for it when building the index.
  * The usage data could lose a valid download and keep an invalid request instead when both happened on the same day.
  * A request for a path under `/v1/` that does not exist was answered with a 400 ("Invalid Request"), as if the request itself were malformed. It is now answered with a 404.
  * Deleting a package on a server could stop half-way, for example at a read-only file, and leave a folder without its `apl-package.json` behind. The package folder is now renamed first, which either works or changes nothing, and removed afterwards, read-only files included. Should anything be left behind, it is logged.
  * A folder in a server's Registry without an `apl-package.json` made the server fail on start and on most requests. Such a folder is not a package; it is now ignored, and reported in the log when the server starts.

## v0.128.1 ⋄ 2026-10-25

* The configuration page and the dependencies page of a release are no longer indexed by search engines: they carry "noindex" rather than a canonical link naming the package page, which search engines ignored. Both pages stay reachable and linked.
* The tags page, the credential report and the version information are no longer indexed either, and "robots.txt" does not disallow anything any more. The two go together: a crawler must fetch a page in order to see its "noindex", and a page it may not fetch can still be indexed by its URL alone, with no title and no description. All three are linked from the menu or the footer of every page, which is what made them candidates.
* Every tag of every package on the package list links to that list filtered by the tag, and the filtering happens in the browser, so all those URLs return the same page. The page now carries a canonical link naming the URL without the tag, so that a search engine treats them as one page rather than crawling hundreds of them and indexing none.
* A request that changes something on a Registry (publishing a package, deleting one, deprecating one) is no longer sent a second time when the connection dies. A dead connection looks the same whether the request never arrived or whether its answer was lost on the way back, so re-sending it may carry out the same change twice. Such a request now reports that the connection was lost and that whether it was carried out is unknown; requests that only read are still retried as before.
* A server now tells the gatekeeper about a newly published package in a thread of its own rather than before it answers the client. An SMTP server that was slow or unreachable used to hold up the answer long enough for the connection to be closed as idle, whereupon the client sent the same request again and got "The package has already been published" for a package it had in fact just published.


## v0.128.0 ⋄ 2026-10-03

The web pages of a Tatin server were redesigned. This concerns whoever runs a server; for anybody using a Registry nothing changes but the looks of the pages.

**Server**

Replace the `Assets/` folder as a whole, as usual. The new pages need the fonts and the scripts that come with it, and the files of jQuery and DataTables, which no page uses any more, go with the old folder.

One warning from 0.126.1 still applies: if the keys `PublicCertFile` and `PrivateKeyFile` under `[CERTIFICATES]` in your `server.ini` point into `Assets/`, put your certificate into the root of the server folder first and point those keys there. Everybody else can simply replace the folder.

Two INI entries behave differently:

* `[HTMLBACKGROUND]color` is ignored now. The background of the pages is part of the design.
* `[HTMLBACKGROUND]watermark` is shown in a strip at the top of every page rather than as a diagonal watermark behind the text. That is what marks a test server.

One more change in behaviour:

* `/v1/copy-registry` and `/v1/all_packages` answer a browser with a 406 instead of a page listing every release. They serve the user command `]Tatin.CopyRegistry`, which is not affected.

**Fixes**

Three of them are worth an update on their own:

* The "View" tab of the usage data page counted the rows of the newest usage data file, one per version and month, and called the result "Downloads". The figures were therefore far too low, and a package whose name was requested in different spellings was counted twice. The data files themselves were always right.
* Shutting down a server ran a clean-up belonging to the server test suite. On a production server that meant an error on every shutdown.
* The list of packages crashed with an INDEX ERROR when the package ID in the URL carried a version number, as in `/v1/packages/aplteam-Tatin-1`, and also when the URL carried one of the API parameters `aggregate`, `latest`, `date` or `since`. Bots try such URLs, so it happened without anybody asking for it.

The other fixes concern the web pages: the MIME types of the fonts, a missing `[MSG]` entry in the INI file breaking every page, the order of the major versions of a package, the links on the dependencies page, the comma lost on the configuration page and a few more.

## v0.127.0 ⋄ 2026-09-20

Minor change in behaviour in order to fix a problem: When scanning registries, if a registry is unreachable and skipped, a dependency that lives only there now causes an error. Before, it produced an incomplete build list.

Two more changes in behaviour, both of them about versions going backwards:

* `]Tatin.ReInstallDependencies -update` now refuses, and changes nothing, when it would replace an installed package by an earlier version of it. 
  That used to happen silently to a package whose installed version had been withdrawn from the Registry it came from, or had never been published: the version was widened to its major version line, and whatever the Registry offered as the best version of that line was installed over it.

* `]Tatin.CheckForLaterVersion` compares versions now instead of just checking whether they differ, so such a package is no longer reported as updatable to an earlier version. 

   When the installed version is not hosted by any Registry it says "Not available any more", which means that install cannot be reproduced by anybody.

**Server**

This release fixes the server answering a request for several packages' dependencies with a 404 when it hosts only some of them, which cost clients the dependencies it *did* host. 

Older clients benefit from that fix as well, so it is worth updating a Registry even if nobody using it has upgraded their client.

## v0.126.2 ⋄ 2026-09-15

* Version 0.126.1 came with a bug that stopped housekeeping from doing its job, so every server running 0.126.1 should update. As long as 0.126.1 was running:

  * READMEs of newly published packages were not fetched.
  * IndexNow was not told about new or changed pages.
  * Changes to `Credentials.csv` and `server.ini` were not picked up.
  * Usage data was not processed.

  READMEs and IndexNow catch up on their own once 0.126.2 is running. A change made to `Credentials.csv` or `server.ini` while 0.126.1 was running takes effect with the update to 0.126.2.

No breaking changes, no user actions required. Usage data files that are not needed any more, like the monthly files of a year that has a file for the whole year, are deleted automatically by the first housekeeping run: there is no need to delete them by hand.

This is a server-only release, the client has not changed.

## v0.126.1 ⋄ 2026-09-12

* This is a server-only release, and it fixes a serious security problem. Everybody who runs a Tatin server should update right away.

  Until this version the server handed out files it must never serve:

  * Everything in `Assets/Runtime/`, including the certificates that come with Tatin.
  * Any file the server process was able to read. Such a file could be reached with `..` from `/Assets/` or from `/usage-data/` and through the download of usage data; among them are `server.ini` and the `Credentials.csv` file of the Registry.
  * The application log, which lives in the same folder as the usage data files.

  All of these now get a 404, just like a file that does not exist.

  There is no telling whether anybody took advantage of this, so assume that everything the server process was able to read has been read:

  * Change the password in the `[EMAIL]` section of `server.ini` and `[CONFIG]IndexNowKey`, if you use them.
  * API keys are kept in `Credentials.csv` as salted hashes rather than in plain text, but you might consider issuing new ones anyway.

* Replace the `Assets/` folder in the root of your Tatin server with the one that comes with this version, as described in [Assets](maintenance.md#assets).

  This needs more care only if your server serves HTTPS itself (`[CONFIG]Secure=1`) _and_ `[CERTIFICATES]PublicCertFile` or `[CERTIFICATES]PrivateKeyFile` point anywhere into `Assets/`. That certificate was there for anybody to download, and replacing the folder would delete it anyway. In that case, before replacing `Assets/`:

  1. Put a new certificate and its private key into the root of your Tatin server, where `server.ini` lives, but not anywhere in `Assets/`.
  2. Point `[CERTIFICATES]PublicCertFile` and `[CERTIFICATES]PrivateKeyFile` to the new files.

* Packages turned out to be far messier in real life than anticipated; this release brings in the required adjustments:
  * When a project carries no tags at all, or none that fits the version, the README is now fetched from the project's default branch instead. The package page says so: such a README describes the project as it is today, not that particular release.
  * The README is now looked for as "README.md", "README.MD", "ReadMe.md" and "readme.md": GitHub serves file names case sensitively, so the spelling matters.

## v0.126.0 ⋄ 2026-09-09

* This is a server-only release: the client side of Tatin has not changed at all.

* The INI entry `CONFIG:MenuItemBefore` is gone. It used to put a prefix in front of some of the links on the home page; those links now live in a menu carried by every page, where a prefix repeated on each item would be noise.

  Nothing needs doing. An entry left in the INI file is ignored, so it can be removed at leisure or left where it is.

* Replace the `Assets/` folder in the root of your Tatin server with the one that comes with this version. Replace rather than copy over, and see [Assets](maintenance.md#assets) for how to go about it: files were added in this version, and a plain copy leaves whatever it does not overwrite behind.

  Until now jQuery and the DataTables extension were loaded from a CDN. They are now served from `Assets/` instead, so that a Registry without access to the internet gets working tables as well. Two new files are involved and they live in two different folders:

  ```
  Assets/CSS/datatables-1.12.1.min.css
  Assets/JS/datatables-1.12.1.min.js
  ```

  Copying only one of them fails quietly: with the JavaScript in place but the CSS missing, tables still sort and the filter box still works, while the sort markers in the column captions have disappeared.

* Package pages now carry the README of the package, and a number of changes were made so that search engines can make sense of a Registry at all. What these are and what each of them is for is described in [Search engines](search-engines.md).

  Two things are worth doing after the upgrade:

    * Run `Server.BackfillReadmes` once. READMEs are otherwise fetched by housekeeping, which walks the Registry when something has been published or once a day, so an established Registry would take a while to fill up on its own.

    * If your server sits behind a reverse proxy, make sure `CONFIG:BaseURL` is set. It was introduced in 0.125.1 for the sitemap, and the canonical links added with this version need it just as much: without it they would name the wrong protocol.

  Note also that every page carries a title of its own now. Until this version all pages of a Registry shared one and the same title, which left anybody looking at a column of identical search results with no way of telling them apart.

* URLs pointing to a help page that does not exist anymore are now correctly answered by a 301 (Redirect),



