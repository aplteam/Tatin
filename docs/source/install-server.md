---
title: "Install a registry server"
description: "How to install and update your own Tatin registry server"
keywords: 
---
# Install a registry server

!!! abstract "How to install and update your own Tatin registry server"


## Download

Download the Tatin Server ZIP from the [Releases](https://github.com/aplteam/Tatin/releases) page
and unzip it into the installation folder.


## Configure

!!! detail inline end "Local variable"

    Before the first section declaration (`[CONFIG]`),
    local variable `home` is assigned `'<INIFILE>'`.

    References to `{home}` get replaced by its value.

Edit the configuration file `Server/server.ini`.

Plodder INI files have unusual features. The most important are

-   **typed data**: put text in quotes; anything else is numeric
-   you can define **local variables**

For details, see [aplteam/IniFiles](https://github.com/aplteam/IniFiles).

When the Tatin Server loads the INI file, it replaces `<INIFILE>` with the fully qualified path of the INI file.

See [aplteam/Plodder](https://github.com/aplteam/Plodder) for INI file settings.
Here are those you are likely to change for your Tatin server.


### `APP`

Connect Plodder to the Tatin logic: see [Plodder](https://github.com/aplteam/Plodder).

The `On*` handlers are Tatin-specific entry points.
You might want to add something to `OnHouseKeeping`,
or add a handler `OnHeader`, but this is uncommon.


### `CERTIFICATES`

A certificate is required to use HTTPS.
(Recommended for public-facing servers.)

!!! tip "On the Web, use a reverse proxy to hide Tatin behind a Web server"

    If you use a [reverse proxy](secure-server.md#reverse-proxy), you might not need encryption (HTTPS) and certificates.


### `CONFIG`

---|---
AppName | Name used by Tatin for logging into the Windows Event Log.<br><br>The setting has no meaning on non-Windows platforms, and is ignored if `[LOGGING]WindowsEventLog` is 0.
BaseURL | The URL the outside world uses to reach this Registry, for example `https://tatin.dev`.<br><br>Leave it empty to have Tatin work the URL out from the request. That is reliable only while Tatin faces the Web itself: behind a [reverse proxy](secure-server.md#reverse-proxy) either set this or make the proxy send an `X-Forwarded-Proto` header, because otherwise `robots.txt` and `sitemap.xml` name the wrong scheme.
Caption | `H1` element for HTML pages.
DeletePackages | Deleting packages is: 0 – not allowed; 1 – allowed; 2 – allowed only for [betas](glossary.md).<br><br>The [Principal Registry](https://tatin.dev) will not delete anything. A build can always be reproduced.
GoogleSiteVerification | The token Google Search Console offers for verifying the site with a meta tag. Unless empty, every page carries `<meta name="google-site-verification" content="…">` with it. See [Search engines](search-engines.md#site-verification).
NoIndexing | Flag: whether every page tells search engines not to index it.<br><br>Switch this on for a test or a staging Registry: it stops those pages competing with the real one in search results. Note that `robots.txt` alone cannot achieve this, because a page that is never crawled is never seen to say so.
Registry | Path to the registry.
ReloadWS | Flag: whether Tatin frequently checks for and reloads new versions of workspace `Server.dws`, meaning it will effectively restart itself.<br><br>Not recommended in production, but can be helpful in development.
Secure | Flag: whether certificates are used (HTTPS) or not (HTTP).
Sitemap | Flag: whether `/sitemap.xml` is served and `robots.txt` points at it.<br><br>If the entry is missing or 0 then a request for `/sitemap.xml` gets a 404.
Title | Browser window or tab title for HTML pages.
UsageData | Flag: whether the server collects and publishes [usage data](user-commands.md#usage-data).<br><br>Usage data is off by default: if the entry is missing or 0 then Tatin neither collects nor publishes any, the footer has no "Usage data" link, and the usage data page as well as the files return a 404.<br><br>Set it to 1 to have Tatin turn its log into usage data files once a month and offer them for download. This requires `[LOGGING]Log` to be 1, because the usage data is compiled from that log.


### `LICENSE`

Names of the licenses (and URLs to their definitions) the server accepts.

The INI section is optional. If absent, the website shows no _Licensing_ menu item, and the server accepts any license, including packages that lack a `license` property.

The text on the server web page is defined in `Assets/snippets/Licensing.md`.


### `LOGGING`

Control how much information Tatin logs.

--------------------------------|---------------------------
Log                             | Flag: log at high level. Keep set.
LogHTTP<br>LogConga<br>LogRumba | Flags: log at low level.
WindowsEventLog                 | Flag: write to the Windows Event Log. (Recommended, but Windows only.)

IP addresses are not logged at the high level.
They are logged at the low level, which can be useful for development,
but in some jurisdictions may not be legal on internet servers.


### `MSG`

Inject a message into every HTML page; for example
to announce downtime due to maintenance.

-----|----------------------------------------------------
Text | Unless empty, inject as `<div><p>{text}</p></div>`
CSS  | Unless empty, inject into the Text `<div>` as `style="{css}"`


### `NOTIFICATIONS`

Your Tatin server reports a crash, a published package and a deleted package by appending a record to a file. It does not deliver the records itself: a separate program reads the file and passes them on, by email for example.

-------|----------------------------------------------------
Active | Flag: whether records are written. If the entry is missing or 0, nothing is written.
Folder | The folder that holds the files.
Period | `'year'` (the default), `'month'`, `'week'` or `'day'`: a new file is started each period.
Stem   | The first part of the file names, `'notifications'` by default. With the defaults, the records of 2026 go into `notifications-2026.txt`.
Domain | The name of this server, used in the subject of every record.

Each record is one line of JSON. It has the fields `type` (`crash`, `published` or `deleted`), `subject`, `body`, `domain` and `created`, a UTC timestamp.

A crash record names the crash's HTML report in `attachments`. Point `[TRAP]Folder` at the sub-folder `reports/` of `Folder`: then a program that sees only `Folder`, in a Docker container of its own for example, can reach the reports as well.


### `TRAP`

-------|----------------------------------------------------
Folder | The folder that keeps the crash files: the HTML report, the component file and the request that caused the crash. See [`NOTIFICATIONS`](#notifications) for where to put it.
Policy | Flag: whether errors are trapped in a development session. In a runtime errors are always trapped, whatever the setting: an untrapped error would end the server without leaving a trace.<br><br>From 0.129.0 onwards `¯1`, which older INI files carry, is treated the same way as 1.


## Static files

Some files must be reachable at the root of the site, and are specific to it: the verification files of search engines, like `BingSiteAuth.xml` for Bing Webmaster Tools, are an example. Put such files into the folder `StaticFiles/`, a sibling of `Assets/`. The server returns them as they are: `StaticFiles/BingSiteAuth.xml` is the answer to a request for `/BingSiteAuth.xml`.

-   The folder is optional. If it does not exist or is empty, nothing is served from it.
-   Only the top level counts: sub-folders are ignored, and so are files whose name starts with a dot.
-   A file that is added or removed while the server is running is noticed at the next housekeeping, so within a few seconds and without a restart.
-   Files the server creates itself, `robots.txt`, `sitemap.xml`, `favicon.ico`, `index.html` and the IndexNow key file, cannot be replaced this way. A file of such a name is ignored.

Unlike `Assets/`, the folder does not come with a release, so an update of the server leaves it alone.


## Start a local Tatin server

Start an instance of Dyalog with ample memory, and load the workspace `Server.dws`.
The Latent Expression starts the server.

Most foreseeable errors (bugs in Tatin etc.) are trapped
and return a 500 (Internal Server Error) response
but do not stop the server.
However, errors such as an aplcore or a WS FULL could bring the server down.

!!! tip inline end "On Windows"

    Running the server as a Windows Service gives you the best performance, but running it in a Docker container is still surprisingly fast, given that it runs a (very basic) version of Linux in a virtual machine.

To have the server restarted automatically after a failure, run it

-   on Windows as a Windows Service
-   on Linux and Windows in a Docker container

To run the Tatin server as a Windows Service, use the workspace `InstallAsWindowsService.dws`,
which installs Tatin as a Windows service. (Requires admin rights.)


## Configure Docker

To run Tatin in a Docker container,
first adjust the Docker configuration to your environment and needs.

### `Dockerfile`

This file defines what Docker should put into the container.

In particular, it must point to the desired version of Dyalog APL, so check the variables `DYALOG_RELEASE`, `DYALOG_VERSION` and `DYALOG_DEBFILE`.
Copy the appropriate version of Dyalog APL into the folder that holds the Docker-related files.

--------------|-----------------------
FROM          | Name of the desired Linux distribution and the version number.
MAINTAINER    | Your Docker username and email address.
WORKDIR       | Do **not** change this!
DYALOG_SERIAL | Do **not** change this! The license number is explicitly reserved for Tatin servers.

### `entrypoint`

Environment variables
`TRACE_ON_ERROR`, `SINGLETRACE` and `CLASSICMODE`
might need adjusting to your taste.


### `CreateTatinDockerContainer.sh`

Change the `source` to the folder that hosts the Tatin server data.

!!! detail inline end ""

    Ports 80 and 443 respectively are the standard ports for HTTP and HTTPS.

The server listens to port 9090, which the default configuration exposes.
It is unsafe to remap this to ports 80 or 443 except on an isolated machine:
run a public Tatin server on the Web [behind a web server](secure-server.md#reverse-proxy) such as Apache or Nginx.

The second port exposed in the script is for connecting to the interpreter with Ride,
if permitted by the INI file.


## Docker workflow

Call:

1. `./BuildImage.sh` to create the image
1. `./CreateTatinDockerContainer.sh` to create the container from the image
1. `./start-tatin.sh` to start the container; the script ensures the container is restarted after a crash or auto-started after a reboot


## Testing and debugging

For testing and debugging you might want to change in `server.ini`
the settings in the `LOGGING` section,
and these flags in `CONFIG`:

-----------------|-----------------------------------------
DisplayRequests  | Make Rumba display every request.
LogHTTPToSession | Print HTTP requests to the session.
TestFlag         | Accept extra commands as REST requests.
ReloadWS         | Reload the server workspace if you detect a new one.

