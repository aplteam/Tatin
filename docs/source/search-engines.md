---
title: "Search engines"
description: "How a Tatin registry presents itself to search engines, and what to configure"
keywords: 
---
# Search engines

This page is about a registry that is meant to be found on the web. It explains what Tatin does about that, and why each measure is there. No prior knowledge is assumed: the vocabulary is introduced as it comes up.

If your registry is private, read [Keeping a registry out](#keeping-a-registry-out) and skip the rest.


## Why a package registry is a hard case

A search engine looks for pages that answer a question. A registry is close to the opposite: a great many pages that resemble one another, each carrying a table of version numbers and dates and very little prose. Left to itself it gives a search engine almost nothing to tell one page from the next, and almost nothing to match against what somebody typed.

Everything below follows from that. Give the pages content, say which page of a near-identical set is the one that counts and keep crawlers away from the pages that are pure machinery.


## Crawling, indexing and ranking

These three are easily confused, and the confusion leads to measures that achieve the opposite of what was intended. They happen in that order:

Crawling
: Fetching the page. A crawler follows links and asks the server for URLs.

Indexing
: Deciding to keep the page as a possible answer, and storing what it says.

Ranking
: Choosing, among the pages already indexed, which to show for a particular search.

The consequence that matters: **`robots.txt` controls crawling, not indexing.** A URL disallowed there can still appear in results if other pages link to it, because being listed and being read are different things.

Hence the trap. If a page carries `<meta name="robots" content="noindex">` *and* is disallowed in `robots.txt`, the crawler never fetches it, so it never sees the `noindex`, so the page is never dropped. To get a page out of an index you have to let the crawler in. The two mechanisms do not add up, they interfere.


## The page model

Tatin treats each major version as a distinct package, so one package name produces four kinds of page. They are treated quite differently:

| URL | What it is | How it is treated |
|---|---|---|
| `/v1/packages/versions/<name>-<major>` | **The package page**: description, install command, README, list of releases | For the latest major version: listed in the sitemap. This is the page meant to be found. For older major versions: `noindex` |
| `/v1/packages/details/<package-id>` | One release and its configuration | `noindex` |
| `/v1/packages/dependencies/<package-id>` | The dependencies of one release | `noindex` |
| `/v1/packages/major_versions/<name>` | A list of the major version lines | `noindex` |

The rest of this page explains how each of those is arranged.


## robots.txt

`robots.txt` sits at the root of a site and tells crawlers which paths not to fetch. Tatin serves it automatically, and it disallows nothing at all.

That is deliberate, and it is the trap of the previous section seen from the other side. Disallowing a page you do not want indexed is self-defeating, because the crawler then never fetches it and never reads its `noindex`. Worse, a disallowed page that something links to can be indexed by its URL alone: the address appears in the results with no title and no description, which Google Search Console reports as "Indexed, though blocked by robots.txt". Every page that should stay out of an index therefore carries `noindex` and stays fetchable.

It carries `Crawl-delay: 10`, a request to wait ten seconds between fetches. Google ignores it; Bing and Yandex honour it.

With a sitemap switched on, `robots.txt` points at it.


## sitemap.xml

A sitemap lists the pages you would like a crawler to know about, with the date each was last changed. It makes nothing rank. It makes pages easier to discover, which matters for pages that little else links to.

Set `CONFIG:Sitemap = 1` to serve one. Without it `/sitemap.xml` returns a 404.

Tatin lists the home page, the package list, the deprecated list, the group list, the licences page when there is one and **one package page per package**, the one of its latest major version line. It leaves out the pages of older major version lines, and the `details`, `dependencies` and `major_versions` pages, deliberately: there is no sense inviting a crawler to spend its time on pages you have just asked it not to index.

!!! danger "Behind a reverse proxy, set `CONFIG:BaseURL`"

    A sitemap must give absolute URLs, and a server behind a proxy cannot work out what the outside world sees: the proxy normally speaks plain HTTP to Tatin even while serving HTTPS itself, so Tatin would write `http://` into every entry and the whole sitemap would be wrong.

    Either set `CONFIG:BaseURL` to the public URL, `https://tatin.dev` for example, or configure the proxy to send `X-Forwarded-Proto`. See [Reverse proxy](secure-server.md#reverse-proxy).


## One title per page

The `<title>` is the strongest single statement a page makes about itself. It is the heading of the entry in a list of search results, and the text in a browser tab.

Every Tatin page has its own, made of what the page is about followed by `CONFIG:Title`. On tatin.dev, where that is `'Tatin APL package registry'`, a package page is titled:

```
aplteam-HttpCommand-5 - Tatin APL package registry
```

The home page has no subject of its own, so its title is `CONFIG:Title` alone. Keep that entry descriptive: Bing Webmaster Tools reports a title as short as `'Tatin'` as an error.


## A description per package

A package page carries the `description` from the package's own configuration as a `<meta name="description">`. The home page and the pages "Packages", "Groups", "Deprecated" and "Licenses" carry a fixed description of their own.

Be clear about what this achieves. **It has no effect on ranking.** It is the paragraph shown underneath the heading of a result, so it bears on whether somebody clicks, not on whether they are offered the page at all. Search engines often write their own snippet instead, particularly when the description is short. That is not a failure: a snippet drawn from the page text is frequently a better answer to the question that was actually asked.


## The README on the package page

This is the substantial one. It carries the package's README, fetched from GitHub. That gives the page prose written by the person who knows the package, describing what it does in the words a searcher would use. It also gives the page something no other page has, which is what makes it worth indexing at all.

A package page covers one major version line, and shows the README of the newest release in that line. It is fetched from that release's own tag rather than from the default branch, so the documentation belongs to the release it describes. [Maintenance](maintenance.md) covers the files this creates and how to force a re-fetch.

When the repository has no tag for that release, the README is fetched from the default branch instead, and the page says so. The tag is looked for again a day and a week later, and its README replaces that of the default branch once it is found. That happens only when the repository is named after the package: otherwise the README might belong to a different project. The default branch shows the project as it is today, which on the page of an older major version line is a newer major version. Such a page therefore shows no README from the default branch at all. Tagging every release avoids the gap.


## noindex on older major versions

A package with several major version lines has a package page for each of them. Their READMEs are often almost the same, so to a search engine those pages look like near-duplicates of one another, and it may keep none of them.

Only the page of the latest major version line is offered for indexing. The pages of the older ones carry `noindex`, and the sitemap lists only the latest one of each package. The older pages are still there for anybody who needs them:

* Every package page of a package with more than one major version line lists all of them in its side column, so people and crawlers alike can get from one to another.
* The page of an older major version line starts with a band naming the latest one, with a link to it.

A canonical link from the older pages to the latest one would not do. The pages are not copies of one another: they differ in their releases, their install command and often their README. A search engine honours a canonical link only between pages it considers duplicates, so it would most likely ignore the link, as explained for the `details` pages below.


## noindex on the details and dependencies pages

Every release has a `details` page and a `dependencies` page of its own. A package with forty releases therefore has eighty pages differing in a version number and a date, and a search engine reasonably treats each of those sets as copies of one another. Faced with copies it picks one to keep, or keeps none of them, which is what Google Search Console reports as "Crawled - currently not indexed".

Neither page is offered for indexing:

```html
<meta name="robots" content="noindex">
```

A canonical link naming the package page looks like the natural answer and is not one. Such a link says which page of a set of duplicates is the one to keep, but the search engine decides for itself which pages make up that set. The `details` pages of one major version line are near-identical to each other, so they form a set; the package page carries the README and the list of releases, so it is not in that set and cannot be elected from inside it. The hint is discarded, the engine keeps one of the `details` pages instead, and an arbitrary release ends up representing the package.

`noindex` asks for no judgement about duplicates, so nothing in that mechanism can defeat it.

It hides nothing. Both kinds of page stay reachable, stay linked and are served exactly as before, to people and crawlers alike. `noindex` on its own permits the links to be followed, `follow` being the default, so a crawler passes through them to whatever they reference.


## The canonical link on the package list

Every tag on every row of the package list links to `/v1/packages?tag=<tag>`, and the page filters itself by that tag in the browser: `tag` never reaches the server, which returns the same document whatever it says. A registry with a hundred tags therefore offers a crawler a hundred URLs holding one page. That is the case a canonical link is made for:

```html
<link rel="canonical" href="/v1/packages">
```

It is worth seeing why the same mechanism works here and fails on the `details` pages above. Those pages are near-duplicates of one another, and the page the link named was not one of them, so the set the search engine formed never held the candidate it was being asked to elect. These URLs are not near-duplicates but the identical document, and the URL the link names is one of them. The hint names a member of the set, which is all a canonical link can ever do.

`group` stays in the link. `/v1/packages?group=aplteam` really does list that group's packages and nothing else, so that page names itself and is indexed in its own right. The other parameters this page honours, `userCommand` and the three operating-system filters, leave it without a canonical link altogether: nothing links such a URL, so there is nothing to consolidate, and naming `/v1/packages` there would claim two different pages are one.


## noindex on the major-versions pages

`/v1/packages/major_versions/<name>` lists the major version lines of a package. It is a list of links with no content of its own and no prospect of any, so it carries:

```html
<meta name="robots" content="noindex">
```

`noindex` on its own still permits the links to be followed, `follow` being the default, so a crawler passes through it to the package pages and merely stops trying to index an index.

The tags page, the credential report and the version information carry `noindex` for the same reason: a filter, a summary of which groups need an API key and a list of version numbers are of no use to a searcher. None of them is disallowed in `robots.txt`, which is what lets the tag be read in the first place.


## Telling search engines at once: IndexNow

Everything above is passive. A sitemap says "here are my pages, come when you like", and then you wait. Publish a package at noon and its page may not be looked at for days.

IndexNow turns that round: the site announces a URL that has changed. Bing and Yandex run it, and Seznam, Naver and Yep take part. **Google does not**, so this makes discovery quicker on some search engines rather than on all of them. It is worth rather more than that sounds, because Bing's index is what DuckDuckGo and Ecosia serve from and what several AI assistants search.

Two INI entries switch it on:

`CONFIG:IndexNowKey`
: Between 8 and 128 characters, made up of letters, digits and dashes. A UUID is a good choice, with or without its dashes. Empty means off.

`CONFIG:BaseURL`
: Required as well. IndexNow wants absolute URLs, and the announcement is made in the background where there is no request to work the public host out from.

IndexNow needs nothing else. The protocol proves that whoever announces a URL controls the site by asking for a file named after the key, holding the key; Tatin serves that from the INI entry, so there is no file to create and the two can never disagree. With a key of `a1b2c3`, `https://your.registry/a1b2c3.txt` returns `a1b2c3`.

What is announced, and when: after something has been published, the package page of every major version line published since the last announcement, plus the home page and the package list, which both show what is new. The first run after switching this on announces nothing - it notes the time and stops - so that turning it on does not fire off one URL per package in the Registry.

A successful announcement is not logged. A refusal is, and so is an error that stops the announcement. An announcement that does not reach IndexNow at all is not logged either; it is repeated at the next housekeeping. `apl-indexnow.json` in the Registry folder records when the last announcement went out and how many URLs it carried.


## Site verification

Google Search Console and Bing Webmaster Tools show how a search engine sees your site: which pages it has crawled and indexed, and why it left others out. Both first ask you to prove that you control the site. That is unrelated to the IndexNow key: having IndexNow set up does not verify a site with Bing.

Google
: Search Console offers several methods. For the meta tag, put the token it gives you into `CONFIG:GoogleSiteVerification`: every page then carries `<meta name="google-site-verification" content="…">` in its `<head>`. Alternatively put the HTML file Google offers into [`StaticFiles/`](install-server.md#static-files), or verify by DNS, which Search Console calls a "Domain property".

Bing
: Bing Webmaster Tools offers to import a site from Google Search Console, but asks for verification anyway. Of the methods it offers, two need no change to Tatin: the XML file and a DNS record. For the file, download `BingSiteAuth.xml` from Bing Webmaster Tools and put it into the folder [`StaticFiles/`](install-server.md#static-files) of the server. It is served from there as `/BingSiteAuth.xml` within a few seconds, without a restart.


## Keeping a registry out

A registry on the internet that is not meant to be found, a test or staging server or one serving a single company, should say so rather than trust that nobody links to it.

`CONFIG:NoIndexing = 1`
: Puts `<meta name="robots" content="noindex">` on every HTML page.

`CONFIG:X_Robots_Tag = 'noindex'`
: Does the same for what is not HTML. A `<meta>` tag can only live in an HTML page, so ZIPs and other files need the instruction in the HTTP header instead; this sends `X-Robots-Tag: noindex` with them.

A server that should disappear entirely needs both. Neither prevents access: they ask search engines not to list what they find.



## Settings

| INI entry | Default | What it does |
|---|---|---|
| `CONFIG:Sitemap` | `0` | 1 serves `/sitemap.xml` and points `robots.txt` at it |
| `CONFIG:BaseURL` | `''` | The URL the outside world uses. Needed for a correct sitemap behind a proxy |
| `CONFIG:NoIndexing` | `0` | 1 puts `noindex` on every HTML page |
| `CONFIG:X_Robots_Tag` | `''` | Set to `noindex` to keep non-HTML resources out as well |
| `CONFIG:IndexNowKey` | `''` | A key switches IndexNow on; needs `CONFIG:BaseURL` as well |
| `CONFIG:GoogleSiteVerification` | `''` | A token puts Google's verification meta tag on every page |

