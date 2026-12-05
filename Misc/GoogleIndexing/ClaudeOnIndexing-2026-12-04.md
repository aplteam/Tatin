[parm]:title = 'Indexing'
[parm]:toc   = 1 2 3


# tatin.dev at Google: page indexing on 2026-12-04

This evaluates the Search Console *Page indexing* report for https://tatin.dev, exported on 2026-12-03 (data up to 2026-11-30), together with the per-reason URL lists exported on 2026-12-04 (`Google-Report-2026-12-03/`: `Crawled.zip`, `Excluded.zip`, `Blocked.zip` (404) and `Robots.zip`). Every URL pattern below was checked against what tatin.dev served on 2026-12-04.

## Trend

| Date | Indexed | Not indexed |
|---|---|---|
| 2026-09-04 | 50 | 228 |
| 2026-09-22 | 220 | 301 |
| 2026-10-05 | 359 (peak) | 280 |
| 2026-11-10 | 269 | 438 |
| 2026-11-30 | 258 | 470 |

Up to 5 October, the number of indexed pages went from 50 to 359. On 10 November Google dropped 76 of them in one step, and a few more since. Impressions are still small, mostly 2 to 10 a day, with a short spike on 26 and 27 November (33 and 25).

## Summary

About 400 of the 470 pages that are not indexed are either meant to stay out or show the state of an old crawl that will clear up without any work. Two things need attention: 68 package pages that Google crawled and chose not to index, and the two hub pages `/v1/packages` and `/v1/groups`, which Google hasn't crawled since they stopped carrying `noindex`.

## Excluded by 'noindex' tag (163)

These are `details/…` (configuration) pages, `dependencies/…` pages, `major_versions/…` pages, `/v1/tags` and `/v1/version-information`. They all send `<meta name="robots" content="noindex">` today, which is intended. The failed validation for this reason means nothing and can be ignored.

There are two exceptions. Google last crawled `/v1/packages` in May 2023 and `/v1/groups` in November 2024, when both still had `noindex`. Both are now indexable and in the sitemap. They link to every package, so they matter most. Put each URL into URL Inspection and click *Request indexing*.

## Crawled, currently not indexed (254)

| Pages | What they are | Status |
|---|---|---|
| 92 details, 52 dependencies, 33 major_versions | Last crawled between June and October, before these pages got `noindex` | Will move to the noindex group on the next crawl. Nothing to do |
| 8 | Group home pages (`/v1/group-homepage?name=…`) | Thin pages, not important |
| 2 | Old `/Assets/docs/…` URLs | Now redirect with 301 to aplteam.github.io. Fine |
| 68 | `/v1/packages/versions/<pkg>-<major>`, the package pages | Need work, see below |

The sitemap lists 135 package pages (one per major version of 78 packages), and Google rejected 68 of them. Of those 68, 41 are the latest major version of their package and 27 are older majors.

The latest major versions that are not indexed: BrianED-raylibAPL-1, abrudz-ColSchemes-0, abrudz-sort-0, aplteam-APLGUI-0, aplteam-APLGit-0, aplteam-APLProcess-0, aplteam-APLTreeUtils2-1, aplteam-CodeBrowser-3, aplteam-Compare-8, aplteam-CompareFiles-5, aplteam-DateAndTime-3, aplteam-DotNetZip-3, aplteam-Execute-4, aplteam-FilesAndDirs-7, aplteam-GitHubAPIv3-2, aplteam-HashPasswords-2, aplteam-IniFiles-6, aplteam-ListObjects-2, aplteam-Logger-6, aplteam-MakeHelpers-0, aplteam-OS-4, aplteam-ServiceState-4, aplteam-Snippets-0, aplteam-WinReg-6, aplteam-WinRegSimple-4, aplteam-WindowsEventLog-4, aplteam-ZipArchive-2, bkaw-APLPage-0, bkaw-DotEnvAPL-0, bkaw-JWTAPL-2, bpbecker-XMLUtils-1, davin-DateTime-1, davin-SQLFns-1, davin-Tester-1, dyalog-Jarvis-1, dyalog-OpenAI-0, rikedyp-HTMLTables-0, rikedyp-TinyTest-1, sjt-text-0, sjt-tinytest-0, sjt-translate-0.

### Probable cause

Apart from the header (latest version, licence, platforms, install command) and the release list at the bottom, a package page is the package's README fetched from GitHub. Google already has that text on github.com, which is the stronger site, so it keeps that copy and skips this one. Older major versions repeat the README of the latest one almost word for word, which makes it worse.

### What could help, roughly in order of effect

1. Links into the tatin.dev package pages. For a site of this size this probably helps most. Most aplteam repositories are under our own control, so a line in each README such as "Install with Tatin: https://tatin.dev/v1/packages/versions/aplteam-OS-4" gives Google a reason to treat tatin.dev as the package's home. The same goes for the APL Wiki and Dyalog pages that mention packages.
2. Content GitHub doesn't have, at the top of each page. The data is already in the registry: the dependency list, which other packages use this one ("used by"), the history of major versions, and the install command. Right now the copied README makes up most of each page.
3. Older major versions: give them `noindex` and leave them out of the sitemap, so that Google judges one page per package instead of several near-duplicates. They make up 27 of the 68. The next section has the details.

## Older major versions

### What the site does now

Of the 78 packages in the sitemap, 39 have more than one major version, which adds 57 pages for older majors. ADOC is a typical case, checked on 2026-12-04:

- `/v1/packages` links to the latest major (`versions/aplteam-ADOC-8`) and to `major_versions/aplteam-ADOC`.
- `major_versions/aplteam-ADOC` carries `noindex`. It lists the two majors with their number of releases and links to both pages, and has nothing else.
- `versions/aplteam-ADOC-7` and `versions/aplteam-ADOC-8` are both in the sitemap and both indexable. Neither links to the other one or to `major_versions/aplteam-ADOC`. ADOC-7 doesn't say that a newer major exists. Both have the same `<meta name="description">`.
- The README on ADOC-8 comes from `blob/v8.0.1/README.md`, but the README on ADOC-7 comes from `blob/HEAD/README.md`, so ADOC-7 shows the README of major 8. The two pages are therefore exact duplicates for Google, and the text is wrong for a reader of ADOC-7.

The server works as designed here. `GetReadmeUrls` tries the release's tag first (`v7.1.4`, then `7.1.4`) and falls back to the default branch only when neither exists. `GetReadmeSection` then says so on the page: "ReadMe fetched from the project's default branch, not from this release". The cause is in the repository: aplteam/ADOC has no tag for 7.1.4. Its tags jump from `v7.1.2` to `v8.0.0`.

On 2026-12-04, 33 of the 135 package pages in the sitemap showed the default-branch README:

- 22 are the latest major of their package. There the README may describe changes made since the last release, but it describes the right major: abrudz-ColSchemes-0, aplteam-APLGUI-0, aplteam-APLGit2-1, aplteam-Cider-0, aplteam-CommTools-3, aplteam-EventCodes-4, aplteam-GitHub-1, aplteam-HandleError-5, aplteam-Inno-2, aplteam-MarkAPL-16, aplteam-SMTP-4, aplteam-WindowsEventLog-4, bkaw-APLPage-0, davin-FilePlus-1, dyalog-NuGet-0, dyalog_labs-Output-0, dyalog_labs-textdraw-0, rikedyp-HTMLTables-0, rikedyp-TinyTest-1, sjt-text-0, sjt-tinytest-0, sjt-translate-0.
- 11 are older majors, which therefore show the README of a newer major: aplteam-ADOC-7, aplteam-CodeCoverage-0, aplteam-DotNetZip-2, aplteam-Execute-3, aplteam-MarkAPL-11, aplteam-MarkAPL-12, aplteam-SMTP-1, aplteam-SMTP-3, aplteam-Tester2-3, aplteam-ZipArchive-1, bkaw-JWTAPL-0.

### Decision

Give older majors `noindex` and take them out of the sitemap. Don't use a canonical link: OS-3 isn't a copy of OS-4 (different version, different README, different install command), and when the content differs Google tends to ignore a canonical link anyway. `noindex` says what is meant (the page is for people, not for search results) and matches how the site already handles `details/`, `dependencies/` and `major_versions/`. A package with only one major version has no older majors, so nothing changes for it.

### Suggested changes

1. On the page of an older major, add `<meta name="robots" content="noindex">` and leave it out of `sitemap.xml`. The latest major keeps both.
2. Near the top of an older major's page, add a line such as "ADOC 8 is the latest major version." with a link to it. Search engines won't send visitors to this page any more, but other sites and old bookmarks still do.
3. On every major page of a package with more than one major, link to the other majors, or to `major_versions/<pkg>` as "All major versions". At the moment a visitor who lands on ADOC-8 can find ADOC-7 only through the package list.
4. Don't show the default-branch README on an older major, because it describes a different major version. There are two ways to get there, and they don't exclude each other:
   - Add the missing tags in the repositories under our control (ADOC `v7.1.4` and the other aplteam packages listed above). After that, the tag is found and the code needs no change. This works only where the commit of that release can still be identified.
   - In `GetReadmeUrls`, offer the branch rows only for the latest major of a package. For an older major without a tag, the section is then left out, as it already is for a package without a README. `GetReadmeUrls` doesn't know the major versions of the package at the moment, so the caller would have to tell it.
5. Optional: start the `<meta name="description">` with the package and major version ("ADOC 8: Automated generation of documentation"), so that search results tell the majors apart. Once the older majors carry `noindex`, only the latest major needs this, but it does no harm on the others.

## Not found (404): 7

Five are old URLs of the form `/v1/Assets//docs/*.html` (with a double slash, last crawled in June), and they now redirect with 301. The other two are `/aplteam/APLProcess` and `/OS`, probably from an external link. They are harmless; if the source of those links is known, a redirect could be added.

## Blocked by robots.txt: 1

This is `/v1/credential-report`. Today's `robots.txt` no longer has a `Disallow` line at all, and the page carries `noindex` instead, which is the better way to keep it out of the index. The entry will go away without any work.

## Smaller items in the overview

| Reason | Pages | Comment |
|---|---|---|
| Alternative page with proper canonical tag | 17 | Working as intended |
| Discovered, currently not indexed | 23 | Not yet crawled; no URL list exported |
| Page with redirect | 1 | Working as intended |
| Blocked due to other 4xx issue | 1 | No URL list exported |
| Duplicate without user-selected canonical | 1 | Validation already running |

## Next steps

1. Request indexing for `/v1/packages` and `/v1/groups`.
2. Add a link to the tatin.dev package page to the README of each package under our control.
3. Give older major versions `noindex`, take them out of the sitemap, link the major versions of a package to each other, and stop showing the default-branch README on older majors (see "Older major versions").
4. Consider adding registry data ("used by", dependencies) near the top of the package page.
5. Export the report again in about four weeks to see whether the 177 old crawls have moved into the noindex group, and how many of the 68 package pages have been indexed.

## Since then (state on 2026-12-05)

### Google

Indexing of `/v1/packages` and `/v1/groups` was requested in Search Console (next step 1).

### Bing

tatin.dev was added to Bing Webmaster Tools. The import from Search Console did nothing visible, so the site was added by URL instead. Bing's Site Scan reported two errors that Google hadn't mentioned, and Tatin 0.130.0 fixes both:

- "Meta Description tag missing": only package pages had a `<meta name="description">`. The home page and the pages "Packages", "Groups", "Deprecated" and "Licenses" now have one too. The function that builds the tag is now called `CompileMetaDescription`.
- "Title too short": the title was just "Tatin". The INI template now has `Title = 'Tatin APL package registry'`. An update doesn't touch an existing `server.ini`, so the entry on tatin.dev was changed by hand; its pages now carry titles like "Packages - Tatin APL package registry".

Site Scan also reported "Alt attribute missing". That's the logo, which has `alt=""` on purpose: it is decorative, and the text next to it already says "Tatin".

### Older major versions (next step 3)

Tatin 0.130.0 implements suggested changes 1 to 4 from "Older major versions" (commit d47ed12a):

- The page of an older major version carries `noindex` and is no longer in `sitemap.xml`.
- It starts with a band that links to the latest major version.
- When a package has more than one major version, every one of its package pages lists all of them in the side column ("Major version 14 — 1 release (latest)"), with links to the others.
- An older major no longer shows a README fetched from the default branch. Whether a page is about an older major is decided when the page is built, so the README fetch itself is unchanged.

Suggested change 5 (the major version in the description) was left out, since only the latest major is indexed now.

All of it has been live on tatin.dev since 0.130.0-beta-10. Checked on 2026-12-05: ADOC-7 carries `noindex` and the band, ADOC-8 doesn't, both list the major versions, and the sitemap lists 78 package pages (one per package) instead of 135.

### Missing tags

The commits of eight of the releases in the list of 11 were found by comparing the files of the published package with every commit of the repository. They now have tags on GitHub: ADOC `v7.1.4`, CodeCoverage `v0.12.0`, DotNetZip `v2.3.1`, Execute `v3.0.2`, MarkAPL `v12.1.2`, SMTP `v1.0.0`, Tester2 `v3.11.1` and ZipArchive `v1.2.1`. SMTP 3 already had its tag (`v3.1.3`) and only needed its README fetched again. The READMEs of these nine were fetched again on tatin.dev.

Two remain without a tag. No commit of MarkAPL matches release 11.1.0, and bkaw-JWTAPL isn't ours. Their pages now show no README at all instead of the wrong one.

### Links into tatin.dev (next step 2)

The README line was dropped. The package page already has an Install section, which is better than a line at the bottom of the README. And GitHub marks links in a README `nofollow`, which Google treats as a hint, so such a line counts for less than the report assumed.

Instead, the Website field in the About box of 46 aplteam repositories now points to the package page of the latest major version, for example `https://tatin.dev/v1/packages/versions/aplteam-ADOC-8`. All of them were empty before. Deprecated `aplteam-APLGit-0` got none, because it lives in `aplteam/APLGit2`, which points to `aplteam-APLGit2-1`.

That link goes out of date with every new major version. For now the `tatin-release` skill reminds of it; something that doesn't depend on remembering it would be better.

### Still open

- Registry data GitHub doesn't have ("used by", dependencies) near the top of the package page (next step 4).
- Export the report again in early January 2027 (next step 5).

## TL;DR

- Indexed pages went up from 50 to 359 by early October, then down to 258 by the end of November.
- About 400 of the 470 pages that aren't indexed are either meant to stay out (`noindex`) or are old crawls that will move to the noindex group without any work.
- What needs work is 68 of the 135 package pages in the sitemap: Google crawled them and chose not to index them, 41 of them the latest major of their package. Most of each page is the README from GitHub, so Google decided to keep the GitHub copy.
- Ask Google to index `/v1/packages` and `/v1/groups`, which it last saw while they still had `noindex`.
- Link to the tatin.dev package page from each package's README, and put registry data GitHub doesn't have ("used by", dependencies) near the top of the page.
- Give older major versions `noindex`, take them out of the sitemap and link the majors of a package to each other.
- 11 older majors show the README of a newer major because their repository has no tag for the release (ADOC 7.1.4, for example). Add the tags, or let the server fall back to the default branch only for the latest major.
- Since then (2026-12-05): Bing's two errors are fixed; noindex for older majors, the band and the list of majors are live since 0.130.0-beta-10; 8 of the 11 missing tags were added; the Website field of 46 aplteam repositories now points to tatin.dev instead of a line in each README.



