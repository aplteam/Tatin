---
title: "Publish a package"
description: "Publish your first package and understand where dependencies are installed"
keywords: 
---
# Publish a package

!!! abstract "Organise, configure, install dependencies, publish."


## Publishing steps

A Tatin package separates APL source files from files
such as CSS, EXE, DLL and so on.
Tatin calls the APL files _source_ and the others _assets_.

1.  **Arrange** your files accordingly, e.g.

        myproj/
        ├── assets/
        │   ├── config.ini
        │   ├── foo.json
        │   ├── style.css
        │   └── tests.csv
        └── source/
            ├── RunTests.aplf
            ├── asc.aplf
            ├── dot.aplo
            ├── mean.aplf
            └── valid8_.aplf

1.  Create a default **configuration** for your package:

        ]TATIN.PackageConfig path/to/myproj -edit

    The command prompts you for the essential [configuration parameters](package-configuration.md) and writes `myproj/apl-package.json`.


1.  If your project incorporates other Tatin packages, **install** them, e.g.

        ]TATIN.InstallPackages aplteam-MarkAPL path/to/myproj

    
    [`]InstallPackages`](user-commands.md#install-packages)

    This will install the dependencies in `myproj/packages`
    and write there[^pkgs] a file `apl-dependencies.txt`.

    [^pkgs]: By default Tatin assumes a subfolder `packages/` to contain dependencies.


1.  Finally, **publish**.

        ]TATIN.PublishPackage /path/to/myproj [tatin-test]

    
    [`]PublishPackage`](user-commands.md#publish-package)

    Tatin zips your package and uploads it to the registry. The registry unzips it, validates the configuration, and checks for a `LICENSE` file. If all is well, the package is stored permanently.

    The most common error is a version conflict: a published version cannot be republished. This is by design — it guarantees that any build depending on that version can always be reproduced.

    On success, Tatin reports `Package published on <URL>`.


## The README on the package page

The page for your package on a Tatin registry shows the README of your package, so that anybody finding it can see what the package does without leaving the registry. It is also what makes the page worth finding at all; see [Search engines](search-engines.md).

Nothing needs to be added to `apl-package.json` for this. The registry fetches the README from GitHub by itself, and three conditions have to hold:

*   `project_url` names a GitHub repository, `https://github.com/aplteam/HttpCommand` for example. Nothing else is supported, though that may change over time.

*   The release is tagged. Both `v1.2.3` (the suggested format) and `1.2.3` are looked for, in that order.

*   The file is called `README.md`, `README.MD`, `ReadMe.md` or `readme.md`. The GitHub website treats all spellings as the same file, but the server that hands out the raw file does not, so any other spelling is not found.

The README is taken from the tag of that very release rather than from the default branch, so what a visitor reads belongs to the release it describes.

A package page covers one major version line, and shows the README of the newest release in that line. Publishing a new release therefore replaces what that page shows, while a line that a newer major version has succeeded keeps the documentation that was current while it was maintained.

!!! detail "Tag before you publish"

    Fetching happens about ten minutes after the package has been accepted and stored, so publishing never waits for GitHub and never fails because of it. The attempt is repeated twice if it does not find the tag: 24 hours later, and a week after the first attempt.

    A tag pushed within a week of publishing is therefore picked up on its own. A tag pushed later than that is not, and the registry's owner has to ask for the README to be fetched again.


## Dependencies

### Location

Where should your package’s dependencies be installed?

By default, Tatin installs them in a project subfolder `packages/`.

If you manage your package as a Cider project, Tatin will check the Cider configuration properties `dependencies.tatin` and `dependencies_dev.tatin` and install where they say.

If you do not use Cider you can use [command options](user-commands-publish.md#publish-package) or [API function parameters](api.md#publish-package) to specify an alternative to `packages/`.


### Unpublished dependencies

If you specify a dependency not (yet) published, the server you publish to will not object.

This is because, when several packages are published, there might be mutual – or worse, circular – dependencies between them.
Requiring dependencies to be already published would not work in that case.


### URL protocols

URL protocols (`file://`, `http://`, `https://`) are not acceptable for specifying a dependency of a published package.
If you publish a package `foo` with a dependency `goo` specified with a URL protocol, the registry will remove the protocol and retain only `goo`.
When Tatin loads `foo`, it will scan the registries in its search path and use the first `goo` it finds.

Tatin does allow URL protocols for local development — use them with care.

??? detail "URL protocols override Tatin’s scan strategy"

    Normally, when a dependency is required, Tatin scans known registries in order of priority – unless a URL protocol is used.



## User-command packages

A user-command package has a script that makes it a user command.

The package might look like this:

    MyUserCommand/
        APLSource/
            MyUserCommand/        ⍝ Contains the code
            TestData/
            TestCases/
            MyUserCommand.dyalog  ⍝ The user command script
        packages/
            ...
        packages_dev/
            ...
        apl-package.json
        cider.config
        LICENSE
        README

The [package configuration](package-configuration.md) specifies

    source: "APLSource/MyUserCommand",

which excludes `TestData/` and `TestCases/` from the published package,
but also excludes script `MyUserCommand.dyalog`
– which we need in the package root!

So tell Tatin the package is a user command, and where to find its script.
In the [package configuration](package-configuration.md):

    userCommandScript: "APLSource/MyUserCommand.dyalog",

This marks the package as a user command.
Tatin first installs everything as usual, then moves the script to the root of the package.

The installed package will then consist of:

-   a folder for the `MyUserCommand` package
-   folders for all dependencies
-   a file `apl-buildlist.json`
-   a file `apl-dependencies.txt`
-   the user command script `MyUserCommand.dyalog`

!!! tip "A package must contain code."

    If you implement a user command as a single script file (quite possible for a simple command), that would not be true.
    So, separate the user-command script (with the required `Run`, `List` and `Help` functions) from the ‘real code’ that does the work.

    Keeping the real code in the package satisfies the requirement.


## Deleting packages

A registry’s [delete policy](user-commands-publish.md#get-delete-policy) controls whether you can delete a package published there:

-   `Any` – you may delete any package
-   `JustBetas` – you may delete only [beta versions](glossary.md)
-   `None` – you cannot delete any packages at all

Each server-hosted registry publishes its delete policy on its [home page](https://tatin.dev).


