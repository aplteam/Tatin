---
title: "API reference"
description: "Complete reference to the Tatin API, which lets you call the Dyalog APL package manager from your own code"
keywords: 
---
# API reference

!!! abstract "With the API you can execute Tatin functionality under program control."

The API functions are similar to the [user-commands](user-commands.md), but not identical.
Not all have equivalent user commands.

Unlike user commands, API function names are case-sensitive.

The Tatin API is in `⎕SE.Tatin`. Call an API function like this:

```
    ⎕SE.Tatin.BuildPackage parms
```

??? warning "API code cache"

    The Tatin code is loaded into `⎕SE._Tatin`, but the API is exposed via `⎕SE.Tatin`.

    Do not call functions in `⎕SE._Tatin`.





## Build package


      zipFilename←BuildPackage parms


Zips all files required for a package into a file at `parms.targetPath` and returns its name.

Parameter space `parms` is typically created with [`CreateBuildParms`](#create-build-parms) and specifies:

`dependencyFolder`
: Path to folder with packages the project depends on. Default is `''`.

: Tatin searches the project for dependencies in (in order of precedence)

    1.  the folder specified in `dependencyFolder`
    1.  `cider.config` (for projects managed by Cider)
    1.  `packages/apl-dependencies.txt`
    1.  `apl-dependencies.txt`

`projectPath`
: Path to folder from which to create the package. (Required.)

`projectspace`
: Namespace that is to contain the package contents.

    ??? warning "Until version 0.118.0 this was known as `tatinVars`"
        Now, Tatin signals an error if it finds a `tatinVars` parameter.

`targetPath`
: Path to folder in which to write the ZIP file. Default is `''`: use `projectPath`.

`version`

: String. One of:

    -   A rule to modify the version number in the package config file:
        -   `'+0.0.1'` bumps the patch number
        -   `'+0.1.0'` bumps the minor number and resets the patch number
        -   `'+1.0.0'` bumps the major number and resets both the patch number and the minor number
    -   An empty string
    -   A string that replaces `version` in the package config file

Note that by convention, `BuildPackage` copies any file named `LICENSE` from the root of the project to the root of a package.


## Check for later version

```
r←{flags} CheckForLaterVersion path
```

Scans all known registries (with priority >0) for later versions of the principal packages installed in `path` and returns a matrix with columns:

    1 - Original package ID
    2 - Latest package ID
    3 - Original URL
    4 - Flag: whether later version is available
    5 - URL of latest version; empty if unchanged

By default, only principal packages and minor and patch numbers are checked.
Change this with optional left argument `flags`: the sum of the following. (Defaults to 0: do neither.)

    1 - List later major versions
    2 - Check package dependencies as well


## Clear cache

```
(rc report)←ClearCache url
```

Clears the cache and returns a two-element vector:

1. Is either 0 (for success) or 1 (for failure)
2. Is either an empty vector or a simple string, possibly with injected LFs (`⎕UCS 10`).

If `url` is

-   empty, all subdirectories but `temp/` are removed
-   not empty, only the given domain is removed from the cache

The cache is the folder where [`GetPathToPackageCache`](#get-path-to-package-cache) points to.


## Copy registry

```
r←CopyRegistry parms
```

Copies packages from a Registry managed by a Tatin server to a local folder and returns a two-column matrix with package IDs in the first column and the corresponding messages in the second column: "Fetched", "Not fetched, already in Registry" or a message that starts with "ERROR:".

With `dry` set, nothing is copied and a vector with the IDs of the packages that would be copied is returned instead.

!!! warning "`CopyRegistry` requires the server to run at least version 0.129.0"

    Earlier versions do not understand what `CopyRegistry` asks for, so it refuses to copy from them.

By default the latest version of every major version of every package is copied, unless it is already available in the target folder. Use `full` or `latest` to change this.

Deprecated packages are never copied, except when a package that is copied depends on one.

Unless `noDeps` is set, the packages that the copied ones depend on are copied as well, no matter which group they belong to.

Argument `parms` is typically created with [CreateCopyRegistryParms](#create-copyregistry-parms), and then amended.

`dry`
: List all packages that would be copied, including dependencies, without actually copying anything.

    Packages already available in `path` are not listed unless `force` is set.

    If set you may omit `path`.

`force`
: Copy already available packages again.
    By default, packages already saved in the target folder are not requested again.

`full`
: Copy all versions of all packages.

    `full` and `latest` are mutually exclusive.

`group`
: Restrict the packages to be copied to a particular group.

`latest`
: Copy only the latest version of the highest major version of every package.

    When a package on `list` carries a major version number, the latest version of that major version is copied.

    `full` and `latest` are mutually exclusive.

`list`
: Packages to copy, as one of

    -   A comma-separated list of package IDs

    -   A vector of package IDs

    -   A file of package IDs, one per row, specified with the `file://` protocol

    -   The fully qualified name of a variable, prefixed by either `#.` or `⎕SE.`, that holds either a vector of package IDs or a simple text vector with comma-separated package IDs

    Specify all packages the same way: `<group>-<name>`, `<group>-<name>-<major>` or complete package IDs. A complete package ID copies just that version; `full` and `latest` do not apply to it.

    Packages that the Registry does not host, or that are deprecated, are ignored.

`noDeps`
: Flag. Default is 0. If 1, dependencies are not copied.

`path`
: A local folder in which to write the packages. Required unless `dry` is set.

`url`
: URL or alias of the Tatin Registry from which to copy. Defaults to `[tatin]`.

`verbose`
: Default is 0. With 2 or greater, the message for every package is printed as soon as it is known.

## Create API from CFG

```
{noOf}←{names} CreateAPIfromCFG (source cfg)
```

Where

-------|-------------|------------
source | _reference_ | namespace containing the package objects
cfg    | _namespace_ | package configuration as variables in a namespace
names  | _strings_   | (optional) names of objects in the namespace to be exposed in the API

then Tatin creates an API space as a child of `source` (with cover functions for the package’s public interface) and returns as a shy result the number of objects exposed.

Note that `cfg` must be a namespace with appropriate variables. Typically this is established in the WS by `GetPackageConfigFileAsNS`, which needs a path to a package config file.

If `names` is absent, the function looks for a constant `source.Public`.

!!! warning "Not for use with a scripted namespace."

See [Public Interface](public-interface.md) for more.



## Create build parms

```
parms←CreateBuildParms projectPath
```

Creates a parameter space for [`BuildPackage`](#build-package) with parameters:

```
dependencyFolder
projectPath
projectSpace
targetPath
version
```

## Create CopyRegistry parms

```
parms←CreateCopyRegistryParms y
```

Where `y` is either an empty vector or a parameter space, returns a parameter space for [`CopyRegistry`](#copy-registry).


## Create ReInstall parms

```
parms←CreateReInstallParms
```

Returns a parameter space with default parameters for the (optional) left argument of [`ReInstallDependencies`](#reinstall-dependencies), in particular, `noBetas`, `update` and `dry`.


## Delete packages

```
(statusCode errMsg)←DeletePackages (regID packageIDs)
```

Deletes `packages` from Tatin registry `regID` and returns HTTP `statusCode` and `errMsg`, empty if successful.

All packages specified are removed from the same registry.
Specify `regID` as either

-   a URL
-   a Registry alias
-   a Registry ID

Specify `packages` as a string or list of strings, with each package and version precisely identified:

    <group-name>-<package-name>-<precise_version_number>

A Tatin registry will delete packages only if its configured [Delete policy](#get-delete-policy) permits.

The principal Tatin server operates a `None` policy, meaning that you cannot delete anything from it.

??? info "Why can’t I delete a package from the Tatin server?"

    The main design objective is to ensure a build that includes packages from the principal Tatin registries can always be reproduced in precisely the same way.

    If deleting a package is allowed – even when it is a beta version – then this cannot be guaranteed.

    If you happen to publish a package and realise seconds later that you made a formidable mistake,
    Increase the patch number, fix the problem and publish a new version: that’s the only way.




## Deprecate package

```
msg←DeprecatePackage (registry comment package)
```

Where

-   `registry` is a URL or alias
-   `comment` is a string, such as `See package xyz instead`
-   `package` identifies a package with group name, package name, and (optionally) major version number

marks the package on the registry as deprecated.

If no major version number is provided, then _all_ major versions of the package are deprecated.

The registry must be specified; Tatin does not scan known registries.


## Find dependencies

```
r←{depth} FindDependencies (target pkgList [verbose])
```

Where

---|---|---
target | string | <p>one of:</p><ul markdown><li>a Registry alias</li><li markdown>`'[*]'` for all defined registries with a priority above 0</li><li>URL of a Tatin server</li><li>path to a folder where the packages of a registry are stored</li></ul>
pkgList | string | a list of package names separated by commas
verbose | flag | optional: whether to include more detail in the result; default 0
depth | integer | optional: limit on recursive search

then Tatin recursively scans the registry for the packages in `pkgList` and returns
a fully qualified list of all matches as a vector of strings.

By default, only the folder containing a file `apl-dependencies.txt` with at least one of the defined packages is returned. This can be changed with `-verbose`: then the actual package folders are returned instead of the hosting folder/s, revealing the precise version/s installed.

Specify packages in `pkgList` partially or in full. Name is required, but group and version can be omitted. You can specify a major version number, but minor and patch numbers are ignored if specified.

The function scans `folder` recursively for a file `apl-dependencies.txt`. Folders containing such a file are searched for the packages listed in `pkgList`.
The search is not case-sensitive.

!!! tip "Useful for discovering where packages are used."

Set optional left argument `depth` to limit the number of levels searched.
A server sets this to 1 because it knows it only needs to search the child folders of the Registry folder, which greatly reduces the search time.

You can use it similarly if you know exactly what is stored where.


## Get delete policy

```
r←GetDeletePolicy server
```

Where `server` is the alias or URL of a Tatin server, returns its delete policy:

----------|--------------------------------------
None      | a published package cannot be deleted
Any       | any package can be deleted
JustBetas | only beta versions can be deleted

```apl
      ⎕SE.Tatin.GetDeletePolicy 'https://tatin.dev'
None
      ⎕SE.Tatin.GetDeletePolicy '[tatin]'
None
```


## Get dependency tree

<!-- tree←{append} GetDependencyTree x Left argument is used internally when called recursively -->

```
tree←GetDependencyTree pkg
```

Where `pkg` is one of:

-   an HTTP request
-   a folder containing a package, e.g.<br>`file://C:\Temp\{group}-{name}-{major.minor.patch}\`
-   a path to a package in a local registry, e.g. `C:\MyReg\{packageID}`
-   a package ID (Tatin will search the registries defined in your config file)

Tatin returns a dependency tree as a matrix:

col | contains
----|---------
1   | flag: 1 – principal package; 0 – dependency
2   | ID of package that required the dependency
3   | full package ID
4   | full URL: either a local path (without protocol) or http(s)://...

This function requires the version number to be fully specified.

!!! danger "The function accepts an optional left argument for INTERNAL use only."

## Get package config file as namespace

```
ns←GetPackageConfigFileAsNS path
```

Where `path` is a local path to a package folder or a URL/alias with a package ID, Tatin reads the package config file (`apl-package.json`) and returns its fields as variables in a namespace.

If `path` points to a folder, Tatin appends `apl-package.json` automatically.
If the config file cannot be found, an empty vector is returned.

The result namespace has the same fields as those shown under [`ReadPackageConfigFile`](#read-package-config-file).

## Get NoCaching flag

    flag←GetNoCachingFlag registry

Where `registry` is a URI or alias, Tatin searches `MyUserSettings` for it.
If found, the value of the `noCaching` property is returned, otherwise 0.

```apl
      ⎕SE.Tatin.GetNoCachingFlag '[tatin]'  ⍝ actual
0
      ⎕SE.Tatin.GetNoCachingFlag '[fubar]'  ⍝ default
0
```


## Get path to package cache

```
path←GetPathToPackageCache
```

Returns `MyUserSettings.path2cache` if not empty, otherwise the standard path for caching, according to the operating system.

```apl
      ⎕SE.Tatin.GetPathToPackageCache     ⍝ macOS
/Applications/Dyalog/tatin-package-cache
```


## Get user home folder

```
path←{aplVersion} GetUserHomeFolder str
```

Returns the standard path for user-specific data, with string `str` appended.


=== "Windows"

        C:\Users\%USERPROFILE%\AppData\Roaming\Tatin

=== "Linux"

        /home/{⎕AN}/Tatin

=== "macOS"

        /Users/{⎕AN}/Tatin

```apl
      ⎕SE.Tatin.GetUserHomeFolder 'foo'    ⍝ macOS
/Users/sjt/Library/Application Support/Tatin/foo
```

Optional string `aplVersion` is used by test cases to simulate different versions of APL.


## Initialise package

```
config←{configParms} InitialisePackage folder
```

Where `folder` is a path to a folder, and (optional) `configParms` is a parameter space, Tatin creates the folder if necessary and initialises it with a config file.

If the folder exists and already contains a config file, Tatin signals an error.

Optional left argument `configParms` is typically created with [`InitPackageConfig`](#initpackage-config)
but can be made from scratch:
```apl
  parms←⎕NS''
  parms.(group name version)←'aplteam' 'Foo' '1.0.0'
  cfg←parms ⎕SE.Tatin.InitialisePackage 'path/to/folder'
```


## InitPackage config

```
cfg←{sourcePath} InitPackageConfig parms
```

Where

`parms`
: is an empty vector or a parameter space

`sourcePath`
: (optional) is a path to the package source folder. When it's a parameter space, it is merged with defaults for the missing parameters. If it's an empty vector, a parameter space with just defaults is returned.

Tatin returns a parameter space for [`InitialisePackage`](#initialise-package).

The `source` parameter in the result is set by (in order of precedence)

1.  `sourcePath`
1.  `parms.source`
1.  global default in `MyUserSettings`


```apl
      showParms←{↑⍵.{⍵(': ',⍕⍎⍵)}¨↓⍵.⎕NL 2 3 4 9}
      showParms ⎕SE.Tatin.InitPackageConfig ⍬
api               :
assets            :
description       :
documentation     :
files             :
group             :
io                : 0
license           :
lx                :
maintainer        :
minimumAplVersion : 18.2
ml                : 0
name              :
os_lin            : 1
os_mac            : 1
os_win            : 1
project_url       :
source            :
tags              :
userCommandScript :
version           : 0.1.0
```


## Install packages

```
r←{noBetas} InstallPackages (identifiers targetFolder)
```

Where

---|---|---
identifiers | string | comma-separated list of package identifiers
noBetas | flag | whether to exclude beta versions; default 0
targetFolder | string | `'[MyUCMDs]'`, or `'[MyUCMDs]{pkgname}'`, or a path to a folder

Tatin creates the target folder if necessary, installs the packages in it and returns (as a list of strings) the full names of the principal packages installed. The list length will be the number of packages specified as `identifiers`.

A package identifier is case-insensitive and one of:

-  an HTTP request for a package
-  a ZIP file containing a package
-  a folder containing a package, e.g. `file://C:\Temp\group-name-version\`
-  a path to a package in a registry, e.g. `[RegistryAlias]{group}-{name}-{major.minor.patch}` or `C:\MyReg\{group}-{name}-{major.minor.patch}`
-  a package ID that Tatin will search for in the registries specified in your config file

If `targetFolder` is `'[MyUCMDs]'`, or `'[MyUCMDs]{pkgname}'` (case independent), it is replaced by the actual path to the `MyUCMDs/` folder followed by the name specified or, if none was specified, the name of the package.

To install the latest version, omit minor+patch or even major+minor+patch.



## List cache

```
list←{fullpath} ListCache registry
```

Where

---|---|---
fullpath      | flag   | optional: report full paths; default 0
registry      | string | empty, or a registry domain name or alias

returns the contents of the Tatin package cache as a nested list with an item for each domain represented in the cache.

Each result item is a pair:

1.  URL of the domain
1.  package names as a list of strings: if `fullpath` is set then the full paths instead

If the cache is empty the result is an empty list.


## List deprecated

```
list←{all} ListDeprecated source
```

Where

-------|--------|---
all    | flag   | optional: include all versions; default is 0
source | string | <p>is one of</p><ul markdown><li>an alias or URL for a Tatin registry</li><li markdown>path to an install folder (contains a file `apl-buildlist.json`)</li><li>alias, URL, or path to a Tatin registry and optionally a (possibly incomplete) package ID</li></ul>

returns (as a 1-column matrix of strings) a list of deprecated packages.

Only the last published version of a major version number is included.
Set the `all` flag to include all versions of any major version marked as deprecated.

```apl
      ⎕SE.Tatin.ListDeprecated '[tatin]'
┌────────────────┐
│aplteam-APLGit-0│
└────────────────┘
      ⍴⎕SE.Tatin.ListDeprecated 'https://tatin.dev'
1 1
```


## List licenses

```
licenses←{verbose} ListLicenses registry
```

Where `registry` is the URL or alias of a Tatin server and `verbose` is a flag (default 0), returns a list of licenses.

Without left argument (or it being a 0), the result is a list of strings. If `verbose` is set, it is a 2-column matrix of which the first column is license names and the second their URLs.


```
      ⎕SE.Tatin.ListLicenses '[tatin]'
 Unlicense  CC0  0BSD  EPL  MIT  BSL  ISC  Apache  BSD-2  BSD-3
      1 ⎕SE.Tatin.ListLicenses 'https://tatin.dev'
 Unlicense  https://en.wikipedia.org/wiki/Unlicense
 CC0        https://en.wikipedia.org/wiki/Creative_Commons_license#Zero_/_public_domain
 ...
```


## List packages

```
packages←{parms} ListPackages source
```

Where

---|---|---
parms  | namespace | optional: parameter space
source | string | <p>one of</p><ul markdown><li>alias or URL of a Tatin registry or folder</li><li markdown>path to an install folder containing a file `apl-buildlist.json`</li><li>path to a registry and optionally a (possibly incomplete) package ID</li></ul>

returns (as a matrix) a list of packages.

The result matrix lists all packages at the source except those where the last package of a major version has been deprecated.
(See [`ListDeprecated`](#list-deprecated)).

The result matrix has 2–4 columns:

-------|---
1      | package ID
2      | if `source` is a folder, a `'*'` flags principal packages<br><br>if `source` is a registry, the number of major versions
[3]    | if `parms.date` is set, publication date
[3\|4] | if `parms.projectUrl` is set, the project URL

Leaving aside any filters specified in `parms`, if `source`

specifies a: | result lists:
-------------|-----------------------------------------------
registry     | all packages, aggregated by major version
package ID without a full version number | matching packages
package name without a group name | matching packages

<!--
If `parms` is specified it must contain parameters `group`, `tags` and `aggregate`.
It may contain `date`, `since`, `project_url` and/or `userCommand`.
 -->

Argument `parms` is optional; if specified, it must contain at least the first three parameters below.

------------|--------|---------------------------
**aggregate** | flag   | aggregate results by minor and patch numbers (default 1)
**group**      | string | list only packages from this group
**tags**       | string | (comma separated, case-insensitive) list only packages with these tags
date        | flag   | append a result column with publication dates
packageID   | string | package identifier: see below
project_url | flag   | append a result column with the project URL
since       | int \| string | date as e.g. `20220601` or `'2022-06-01'` or `'20220601'`: packages published earlier are ignored
userCommand | flag   | whether to list only packages that are user commands

Parameter `aggregate` combines with any package ID in `source` to determine what packages get listed.

package ID | aggregate | column 1 | column 2
-----------|-----------|----------|----------
(empty)    | 1         | all packages | # of major versions
(empty)    | 0         | all packages | `⍬`
{name}     | 0         | packages that match name<br>(might belong to different groups) | # of major versions
{group}-{name} | 0    | all versions of the package | # of major versions
{group}-{name} | 1    | all major versions of that package | # of major versions
{group}-{name}-{major} | – | all versions (minor and patch) | # of major versions
{group}-{name}-{major}-{minor} | – | all patch versions of the package | (empty)

```apl
      ⍴r←⎕SE.Tatin.ListPackages '[tatin]'
58 2
      3↑[1] r
 abrudz-sort      1
 aplteam-ADOC     1
 aplteam-APLGit2  1
```

## List registries

```
registries←ListRegistries type
```

Where `type` is a flag or `⍬`, returns all registries specified in your config file as a matrix.

Result `registries` has columns:

     1 – Alias
     2 – URL
     3 – ID
     4 – Port
     5 – Priority
     6 – No-caching flag
     7 – Proxy
    [8 – API key]

Only if `type` is 1 has the result an eighth column containing the API key.

```apl
      ⎕SE.Tatin.ListRegistries ⍬
 tatin       https://tatin.dev/       29fbeb21-c6a0-4691-b6b6-8a ...
 tatin-test  https://test.tatin.dev/  2a282315-bfd6-4b15-8fe7-8c ...
```


If the registry does not respond, Tatin signals an error.


## List tags

```
list←{parms} ListTags registry
```

Where `registry` is the alias or URL of a registry, and `parms` is a parameter space, returns as a 2-column matrix all tags in use there:


    1 – tag name
    2 – number of occurrences

If optional argument `parms` contains a list of tags (comma-separated string) as parameter `tags`, then the result lists only tags shared by packages that carry **all** the specified tags.

```apl
      p←⎕NS ''
      p.tags←'markdown'
      p ⎕SE.Tatin.ListTags '[tatin]'
 converter  15
 help        8
 markdown   23
```


## List versions

```
mat←{dateFlag} ListVersions pkg
```

Where (optional) `dateFlag` is a flag and `pkg` identifies a package, returns a list of all versions of the package.

String `pkg` is case-insensitive and can be

-   a package name
-   a group name and a package name
-   a URL pointing to a registry together with a package name
-   a registry alias and a package name
-   a local path to a registry together with a package name

A package name can be just the name or the group and the name. Also, you can specify a major version number, or a major and a minor version number.

(Specifying a patch number makes no sense; if specified, it is ignored.)

Examples:

    'example-versions'
    'example-versions-1'
    'example-versions-1.0'
    '[tatin-test]versions'
    '[tatin-test]example-versions'
    '[tatin-test]example-versions-1'
    '[tatin-test]example-versions-1.0'
    '[tatin-test]example-versions-1.0.1' ⍝ same as previous

In the first three cases, known registries with a priority above zero are scanned.

Result `mat` has a column with full package names.

-   If `pkg` does not specify a registry, the first column is registry URLs.
-   If `dateFlag` is set, a last column has publication dates.

```
      1 ⎕SE.Tatin.ListVersions 'MarkAPL'
 https://tatin.dev/  aplteam-MarkAPL-11.0.0  20210427.09
 https://tatin.dev/  aplteam-MarkAPL-11.0.1  20210725.15
 https://tatin.dev/  aplteam-MarkAPL-11.0.2  20211012.07
 https://tatin.dev/  aplteam-MarkAPL-11.0.3  20220509.17
 ...

      ⍴ ⎕SE.Tatin.ListVersions '[tatin]MarkAPL'
15 1
```
If version precedence cannot be established from the version numbers alone (often a problem
with beta versions), then the publishing date is taken into account.


## Load dependencies

```
{refs}←{options} LoadDependencies folder [target] [rootPath]
```

The right argument must be a vector of length one to three where

---------|-----------|-----------------------------
options  | 2 flags   | optional: default 0
folder   | string    | path to package source folder, or `'[MyUCMDs]'`
target   | string    | optional: target namespace
rootPath | string    | optional: parent namespace of `_tatin`

Loads all packages into `target` according to a build list in `folder` and returns a list of references to the loaded packages. (Principal packages only, not dependencies.)

If unspecified, the `target` namespace defaults to `#`, unless `folder` is `'[MyUCMDs]'`, when it defaults to `⎕SE`.

??? details "Force `_tatin` elsewhere"

    Normally, Tatin loads either into `#._tatin` or `⎕SE._tatin`. Under rare circumstances you might need to force Tatin to put `_tatin` elsewhere. For example, if you want everything in an application of yours to sit in `#.MyApp`, including `_tatin`, then you can enforce that by specifying `#.MyApp` as `rootPath`.

The flags in `options`:

1.  Overwrite if the package is already loaded
1.  Make home relative. See details below.

??? detail "Accessing assets by packages that are user commands"

    Case-insensitive alias `'[MyUCMDs]'` denotes the special folder `MyUCMDs/`, whose location depends on the operating system.

    So where a Tatin package has been installed as a user command, you cannot use absolute paths for referring to assets.

    In that case the paths must be relative to `MyUCMDs/`.
    This is what the second `options` flag is for.

    The flag affects the result of `HOME` and `GetFullPath2AssetsFolder`: `HOME` would be empty, and `GetFullPath2AssetsFolder` would return the assets folder in the folder containing the given package rather than the full path, making it a relative path.

## Load packages

```
no←{noBetas} LoadPackages (identifiers targetSpace [rootPath])
```

Where

---|---|---
noBetas     | flag   | optional: ignore beta versions; default 0
identifiers | string | comma-separated list of packages
targetSpace | string | fully-qualified namespace: target
rootPath    | string | parent namespace of `_tatin`

Tatin loads packages dynamically into the target space and returns the number of principal packages loaded.

??? details "Where are the packages created?"

    Tatin actually loads the package into `[#|⎕SE]._tatin.{packageName}` and puts a reference to it in `targetSpace`.

    Tatin also loads any dependencies into `[#|⎕SE]._tatin`, but does _not_ create references for them in `targetSpace`.

??? details "Force `_tatin` elsewhere"

    Normally, Tatin loads either into `#._tatin` or `⎕SE._tatin`. Under rare circumstances you might need to force Tatin to put `_tatin` elsewhere. For example, if you want everything in an application of yours to sit in `#.MyApp`, including `_tatin`, then you can enforce that by specifying `#.MyApp` as `rootPath`.    

In `identifiers` specify a package as one of

-   an HTTP request
-   a ZIP file containing a package
-   a folder containing a package, e.g. `'file://C:/Temp/group-name-version'`
-   a path to a package in a registry, e.g. `'[RegistryAlias]{packageID}'` or `'C:\MyReg\{packageID}'`
-   a [package ID](glossary.md)

Where a package is specified as a package ID, Tatin searches the registries it knows with a priority above 0.
The first hit wins.

If the target space already exists but is not an ordinary namespace, Tatin signals an error.



## Ping

```
flag←Ping source
```

Where `source` is

-   a registry alias or URL, `flag` is whether the host is up and running
-   a folder, `flag` is whether it exists

```apl
      ⎕SE.Tatin.Ping '[tatin]'
1
      ⎕SE.Tatin.Ping 'https://tatin.dev'
1

      ⎕SE.Tatin.Ping '/Users/sjt/tmp/Foo'
1
```


## Publish package

```
{fn}←{dependencyFolder} PublishPackage (source registry)
```

Where

-----------------|------------|-----------------------------------------
dependencyFolder | parm space | optional: argument for `PackIfFolder` and eventually `BuildPackage`
source           | string     | folder from which to create the package
registry         | string     | registry to which to publish the package

The registry can be specified as a URL starting with https:// or an `[alias]`. An alias might point to a Tatin Registry...

* on the web (like https://tatin.dev)
* running locally (starting with something like https://localhost...)
* that is a local folder (without a running Tatin server, meaning un-managed)

  Note that you *cannot* pass a path as argument to `PublishPackage` directly.

Tatin

1. Confirms no package has already been published to the registry under this name (case insensitive).
1. If `source` is a folder, uses [`BuildPackage`](#build-package) to zip the package into a temp folder; `deps`, if specified, is passed as the argument.
1. Moves the ZIP into the registry
1. If the registry is local, updates its index

and returns

-----|---------------------------------------------------------
rc   | HTTP return code (whether the registry is remote or not)
msg  | error message: empty if `rc` is 200
zfn  | zip file name: empty if `source` is a ZIP file, otherwise name of the ZIP file created

!!! details "The optional left argument `dependencyFolder`"

    If you use Tatin in connection with Cider, you might have trouble to understand why there is an optional left argument `dependencyFolder`. The reason is that Cider *knows* about the dependencies, so it can fill Tatin in on this.

    If you don't use Cider, well, how should `PublishPackage` know what dependencies the package in question relies on?!

    But even without Cider it might work, if only because there is a convention: when there is a sub-folder `packages` in the root of a folder that hosts a package, then Tatin (and therefore `PublishPackages`) presumes that this sub-folder contains the dependency definition (a file `apl-dependencies.txt`).

    Only if you do not use Cider and for some reason keep the dependencies in a folder with a different name is there a need to tell `PublishPackage` about this other folder, because there is no other way for it to know.


!!! details "Delete policy"

    The package is published no matter what the server’s delete policy is.

    That differs from the [user command](user-commands.md#publish-package), which asks you to confirm publication of a package that cannot then be deleted.


## Reinstall dependencies

```
{refs}←{parms} ReInstallDependencies folder [reg]
```

Where

---------|------------|--------------
parms    | parm space | optional: typically created by calling [`CreateReInstallParms`](#create-reinstall-parms)
folder   | string     | folder that contains a file `apl-dependencies.txt`
reg      | string     | optional: registry alias or URL

Tatin, in the target folder,

1.  deletes file `apl-buildlist.json` and all directories
2.  re-installs all files listed in `apl-dependencies.txt` (ignoring lines that start with a lamp `⍝`)

and returns a list of references to the principal packages installed.

Packages originally installed from ZIP files are just re-installed from their ZIP files without further ado.

If `reg` is omitted, Tatin scans all known registries with a priority above `0`.
(Packages with different major version numbers are considered as different packages.)

Optional argument `parms` can specify the following flags, all of which default to 0.

|-------|-------------------------------------------------------------------|
|noBetas|Ignore beta versions                                               |
|update |Update to a later version if available                             |
|dry    |Report what the function would do but don’t do it                  |
|quiet  |Set this to 1 to suppress messages in the session                  |
|major  |Packages with ≠ major version nos are considered different packages|

??? detail "Registry scans"

    For each dependency Tatin scans known registries, even if `reg` was specified.

    Tatin queries every known registry with a priority above 0, highest priority number first. First hit wins.

    If you installed a package from a Tatin registry and later removed that registry from your user settings, or set its priority to 0, then `ReInstallDependencies` will **not** scan it, despite knowing perfectly well where the package came from.


## Read package config file

```
cfg←ReadPackageConfigFile <package-url>
```

Where

|------------|--------|--------------|
|package-url | string | `<remote-registry><package-ID>`|

The function does not work on a path. The right argument must point to a managed Tatin registry, either with `https://` or with an `[alias]`. In that respect it differs from the user command `]PackageConfig`.

`packageID` must come with a group and a package name and may come with a version number.

  You may omit the patch number, or the patch and minor number, or the version number altogether; `ReadPackageConfigFile` will always return the best version for the given argument.


```apl
      ReadPackageConfigFile'[tatin]\aplteam-WinRegSimple-3'
{
  api: "",
  assets: "",
  date: 20241201.063614,
  description: "Limited set of tools for dealing with the Windows Registry",
  documentation: "",
  files: "",
  group: "aplteam",
  io: 1,
  license: "MIT",
  lx: "",
  maintainer: "kai@aplteam.com",
  minimumAplVersion: "18.0",
  ml: 1,
  name: "WinRegSimple",
  os_lin: 1,
  os_mac: 1,
  os_win: 1,
  project_url: "https://github.com/aplteam/WinRegSimple",
  source: "APLSource/WinRegSimple",
  tags: "windows-registry",
  userCommandScript: "",
  version: "3.1.0+21",
}
```

## Uninstall packages

```
(list msg)←UnInstallPackage (packageID folder)
```

Where

---|---|---
packageID | string | a [full package ID](glossary.md) or a package alias
folder    | string | <p>either</p><ul markdown><li>path to a package folder with a Tatin dependency file<br>`apl-dependencies.txt`</li><li markdown>`[MyUCMDs]` (case-insensitive)</li></ul>

Tatin attempts to un-install the package `packageID`
and any of its dependencies
(that are neither principal packages nor required by other packages)
and returns:

-----|-----------------|--------------------------------
list | strings | Fully qualified names of all removed packages (including aliases, if any).
msg  | string  | Error message, ideally empty.

!!! detail "If the package was installed with an alias then `packageID` must be its alias."

If `packageID` matches more than one package, Tatin signals an error.

If `packageID` is empty, Tatin attempts to clean up: remove any packages that are neither principal packages nor required by other packages.

To keep things simple, Tatin performs the following steps:

1. Checks whether the packageID is mentioned in the dependency file. If not, an error is thrown.
1. Removes `packageID` from the dependency file.
1. Recompiles the build list based on the new dependency file.
1. Removes all packages that are not mentioned in the build list anymore.

!!! danger "Deleting package folders"

    Removing the folders hosting the packages might fail for all sorts of reasons Tatin has no control over,
    even after successfully removing the package and any dependencies
    from both the dependency file and the build list.

## Version

```
r←Version
```

Returns as strings Tatin’s name, version and date.

```
      ⎕SE.Tatin.Version
┌─────┬────────────┬──────────┐
│Tatin│0.112.1+1942│2024-08-16│
└─────┴────────────┴──────────┘
```







