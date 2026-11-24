# Tatin: to do once HandleError and Morse are ready

What has to change in Tatin once HandleError has the crash storm guard (`C:\Users\kai\Projects\APLTree\HandleError\Misc\CrashStormGuard.md`) and Morse (`C:\Users\kai\Projects\Dyalog\Morse\docs\design.md`) is available. The two are independent, so either part can be done first. The items at the end can be done now.

## When HandleError has the storm guard

* Update the HandleError dependency in `packages/` with `]ReInstallDependencies`, then copy it into `APLSource/` with `Admin.CopyPackagesToAPLSource`.

* Add `StormGuard` to the `[TRAP]` section of `TestServer/Server/server.ini`, with a comment. It defaults to 0 when the key is missing, the same way `CONFIG:GroupHomePages` is handled in `TatinAmendments`.

* `TatinAmendments`: set `#.ErrorParms.stormGuard` from `TRAP:StormGuard`. Decide whether `stormCeiling` and `stormResetAfter` get INI keys too, or keep HandleError's defaults.

* Decide whether a changed `StormGuard` should take effect on a running server. `OnHouseKeeping` re-reads a changed INI file, but `#.ErrorParms` is set only once, in `TatinAmendments`, so the new value would be ignored until a restart.

* Documentation: the `[TRAP]` section of the server's INI file, wherever the docs describe it (`install-server.md`, `host.md` or `maintenance.md`).

* Release notes.

## When Morse is available

### Notifications

* Add the writer and an INI entry for the folder that holds the notification files.

* `SendCrashMail` needs to be replaced by an aptly named function that writes a `crash` record, still called through `#.ErrorParms.customFns`.

  With the storm guard on, it includes `stormSignature` and `stormCount` in the record. It can (and should) name this crash's own HTML report instead of "the newest HTML file in the folder". Since HandleError 5.1.0 the HTML report is written after the custom functions, so the record can only name the file the report will have: `parms.crashFilename` plus `.html`.

  It must also keep Plodder's `SaveCrashRequest` running; see "Can be done now".

* `NotifyGatekeeper` writes a `published` record. It no longer needs to be a thread, so `SavePackage` can call it directly instead of `NotifyGatekeeper&packageID`.

* `DeletePackages` writes a `deleted` record instead of sending the email synchronously inside the request. That also removes the `P.AppLog` calls that report a failed send, which should have used `LogError`.

### Removals

* The `Server.Emails` namespace: `SendMail` and the three `SendMail_*` functions.

* The SMTP package: `aplteam-SMTP` from `packages/` and `APLSource/SMTP/`, after checking that nothing else uses it.

* The SMTP settings in the `[EMAIL]` section of the INI file: `Domain`, `SMTP_Server`, `Port`, `From` and `Password`. Recipients (`To`, `CC`, `gatekeeper`) move to Morse's configuration. Decide what becomes of `EMAIL:Active`.

### Docker

* A volume for the notification files, mounted into the Tatin container.
* A Morse container of its own that mounts that volume read-only, as sketched in Morse's design document.

### Finally

* Documentation of the `[EMAIL]` section and anything else that describes the emails.

* Release notes.

## Can be done now

* Update HandleError from 5.0.3 to 5.1.0, the version Plodder already uses: `]ReInstallDependencies` and `Admin.CopyPackagesToAPLSource`. In 5.1.0 the HTML report comes last and shows what the custom functions added to `addToMsg`, a failing custom function is reported instead of being ignored, and threads are not killed in development.

* Plodder's crash request is never saved. Plodder's `SetErrorParms` sets `customFns` to `Plodder.SaveCrashRequest`, which writes the request the crashed thread was serving to `<crash>.request.json` and adds a summary to `addToMsg`. `TatinAmendments` then overwrites `customFns` with `SendCrashMail`, so on the Tatin server that file is never written. `customFns` holds a single name, so either `SendCrashMail` calls `SaveCrashRequest` first, or HandleError accepts a list of custom functions.

* Plodder: `SetErrorParms` should set `saveErrorWS←0`. Plodder is a threaded server, which is also why it sets `killThreads←0` there, so no workspace can be saved. Today neither Plodder nor Tatin sets it, it stays at its default of 1, and every crash attempts the `⎕SAVE` and records the failure in `crash.SaveFailed`. Once Plodder is fixed, Tatin needs the new `Plodder.dws` in `Assets/Runtime/Plodder/`.

* Remove the Gmail password from the `[EMAIL]` section of `TestServer/Server/server.ini`.

  It is committed and pushed to the public repository. Gmail has cancelled the account, so the password is dead, but it should not stay in the file.
