[parm]:width             = 1000
[parm]:lang              = en
[parm]:leanpubExtensions = 1
[parm]:title             = 'Styles'
[parm]:toc               = 2 3 4 5 6
[parm]:numberHeaders     = 6
[parm]:saveHTML          = 1





# MarkAPL Styles

## Overview

`MarkAPL` comes with several sets of style sheets:

* Classic_screen.css and Classic_print.css (default since 16.0)
* Dark_screen.css and Dark_print.css
* Modern_screen.css and Modern_print.css

All sets include style definitions required by the LeanPub extensions.

The screen style sheets have roughly 1000 lines, while the print style sheets contain roughly 500 lines. The difference arises mainly from the inclusion of the "Normalize" project[^normalyze] in the screen definition, ensuring a consistent appearance across browsers.

When embedding style definitions into the HTML, comments and white spaces are removed, resulting in one line for each style sheet. Combined, both style definitions occupy roughly 16KB.


## Replace the MarkAPL style sheets

You have two options for using your own style sheets:

* Copy one of the provided style sheet sets and make necessary changes.
* Create a new style sheet, add your changes and additions, then add it to either `screenCSS` or `printCSS`: these parameters might point to a single file, but they can also point to multiple, comma-separated files. Ensure your style sheet is the last one so that it wins in case of a conflict.

For a completely different layout, choose the first option. For amendments or additions, use the second option.


## Suggestions for developing a new style sheet

### General suggestions

While you can use a media query for all media types in one CSS file, separate files for "print" and "screen" are recommended for easier debugging.

To test changes, open your HTML document with the required parameters:

I> MarkAPL's own reference (MarkAPL.html) is a good choice for this because it takes advantage of all features of MarkAPL, therefore missing or ill-defined styles will quickly become apparent.
I>
I> Just ensure that you save it with linked CSS files rather than embedding the CSS.
I>
I> However, linking style sheets means that some embedded parameters would be ignored. An example is `width`.

Set the following parameters in the first lines of the HTML document you want to use for the development:

~~~
[parm]:linkToCSS    = 1
[parm]:cssURL       = ''
[parm]:screenCSS    = '/pathToMyStyleSheetFolder/MyStyles_screen.css'
[parm]:printCSS     = '/pathToMyStyleSheetFolder/MyStyles_print.css'
~~~

Note that `cssURL` is set to an empty vector because both `screenCSS` as well as `printCSS` carry a full path: by default `cssURL` points to the `Files/` folder in `homeFolder`.

You can achieve the same _with_ `cssURL`:
~~~
[parm]:linkToCSS    = 1
[parm]:cssURL       = 'file:///pathToMyStyleSheetFolder'
[parm]:screenCSS    = 'MyStyles_screen.css'
[parm]:printCSS     = 'MyStyles_print.css'
~~~

Don't forget that all `[parm]` lines must be defined at the top of the document in order to be recognized as a parameter definition. Lines starting with an APL lamp symbol (`⍝`) do not count.

When you now change the CSS file, pressing Ctrl+F5 in Meddy's "Preview" area shows the changes. The preview uses Microsoft's WebBrowser control, which comes with a number of limitations; most importantly, it does not give access to the developer tools all modern browsers offer. So:

1. Select "View HTML in default browser" from Meddy's "View" menu (or press F10).
1. Fire up your favourite CSS editor and start changing the CSS file.
1. Force the browser to reflect your changes by pressing F5 (Refresh) when appropriate.

All modern browsers will give you access to their development tools, usually invoked via F12 or with a right-click on a particular area on the screen and then selecting "Inspect" or something similar. That gives you invaluable support when something does not work as you expect it to.

W> Note that this will only work when the HTML is saved on disk.

### "Print" style sheets

In case something is not going to your liking, the developer tools of modern browsers are of great help. They show the screen version, but they can emulate print media: in Chrome and Edge open the "Rendering" panel and set "Emulate CSS media type" to "print"; in Firefox use the button for print media simulation in the Inspector.

Alternatively, having two different files for the CSS allows you to use the print style sheet temporarily for display purposes (screen):

~~~
[parm]:linkToCSS=1
[parm]:cssURL=''
leanpub-start-insert
[parm]:screenCSS='/pathToMyStyleSheetFolder/print.css'
leanpub-end-insert
[parm]:printCSS='/pathToMyStyleSheetFolder/print.css'
~~~

Now you can check the impact of your print style sheet, and you can also take advantage of the browser's development tools.


## Styling

There are a few `<div>`s injected into the HTML and CSS classes assigned to HTML tags which are not really necessary but make styling their contents much easier.

Some HTML tags get class names or IDs assigned. Others can be addressed via the CSS child selector.

There are also some CSS classes available that can be used for common tasks by simply assigning them as special attributes in your Markdown.

### `<div>`s injected into the HTML by MarkAPL

Most `<div>`s that are injected into the HTML by `MarkAPL` get either a class name or an ID name assigned.

#### Link report and footnotes

| ID names                |
|-------------------------|
|div#external_link_report |
|div#footnotes_div        |

* If `reportLinks` is 1, all external (=non-bookmark) links are listed with their URLs and link text at the end of the document --- but above any footnotes --- under the header "Link report". They are embraced by a `<div>` with the ID "external_link_report" and the class "print_only", so the report shows only when the document is printed.
* Footnotes go to the very end of a document. They are embraced by a `<div>` with the ID "footnotes_div".

`MarkAPL`'s own style sheets define styles for the footnotes but not for the link report; you might have different ideas.

### Class names and IDs assigned by `MarkAPL`

There are a few HTML elements that get a class name assigned by `MarkAPL` in order to make styling them easy:

* All footnote links in the document get the class "footnote_link" assigned. These are the links pointing to the list of footnotes at the very end of the document.
* All footnote anchors get the class "footnote_anchor" assigned. These anchors are positioned at the very end of the document.
* All anchors automatically injected around headers get the class name "autoheader_anchor" assigned.
* All bookmark links created by the user via the `[header](#)` syntax get the class name "bookmark_link" assigned.
* All external links get the class name "external_link" assigned.
* All "mailto" links get the class name "mailto_link" assigned.
* If `toc` is not 0 then `MarkAPL` injects a table-of-contents into the HTML. The toc is embraced by a `<nav>` tag with the ID "main_nav" and the class "toc" in order to make it styleable.

Naturally you must not use these class names for different purposes when defining your own CSS.


### Collapsibles and accordions

A collapsible is a `<details>` tag that starts with a `<summary>` tag. It is embraced by a `<div class="collapsible">`. The `<summary>` tag is followed by a `<div class="collapsible-content">`, which starts with an `<hr>` inserted by `MarkAPL`, followed by whatever the user specified as details:

```
<div class="collapsible">
    <details>
        <summary>
            ...
        </summary>
        <div class="collapsible-content">
            <hr>
            <p>...</p>
        </div>
    </details>
</div>
```

An accordion is two or more collapsibles in succession. They are embraced by a `<div class="accordion">`, and every collapsible inside it by a `<div>` without a class. The `<div>` after the `<summary>` tag gets the class "accordion-content" rather than "collapsible-content":

```
<div class="accordion">
    <div>
        <details>
            <summary>
                ...
            </summary>
            <div class="accordion-content">
                <hr>
                <p>...</p>
            </div>
        </details>
    </div>
    <div>
        <details>
            <summary>
                ...
            </summary>
            <div class="accordion-content">
                <hr>
                <p>...</p>
            </div>
        </details>
    </div>
</div>
```


### CSS styles available for assigning as special attributes

|Class name          |Domain|Meaning                                 |
|--------------------|------|----------------------------------------|
|`.center`           |both  |Centers text                            |
|`.left`             |both  |Aligns text to the left                 |
|`.right`            |both  |Aligns text to the right                |
|`.hide`             |both  |Prevents the element from showing       |
|`.print_only`       |screen|Shows the element only when printing    |
|`.no_print`         |print |Prevents the element from printing      |
|`.avoid_page_break` |print |Avoids page breaks if possible          |
|`.page_break_before`|print |Enforces a page break before the element|
|`.red`              |both  |Sets the colour to (dark) red           |

The "Domain" column explains in which style sheet a class is defined.

I> Why do tables not avoid page breaks by default? Because it could well be that as a result very little would go onto the page where the table would start without avoiding page breaks, something that would be particularly ridiculous in case the table needs to break anyway because of its size.
I>
I> It's therefore better to assign the class `avoid_page_break` when appropriate. That's far from perfect but then CSS is not for print.


### Examples

Let's assume that there is a table in your Markdown that should not show on screen but rather be printed without a page break, and the table should be centered; this can be easily achieved:

~~~
| Language | Comment          |{.print_only .avoid_page_break .center}
|----------|------------------|
| APL      | Excellent choice |
| COBOL    | Oh dear          |
~~~

This would do the trick:

| Language | Comment          |{.print_only .avoid_page_break .center}
|----------|------------------|
| APL      | Excellent choice |
| COBOL    | Oh dear          |

You cannot see the table on screen, but when you select "View HTML in default browser" from Meddy's "View" menu (or just press F10) and then open the browser's print preview, the table makes an appearance.

Note that assigning `.center` to the table is inherited by the table cells, so cell content is centered as well. If you do not want this you need to specify the alignment per column. Watch out for the `:` in the row after the column headers:

~~~
| Language  | Comment           |{.print_only .avoid_page_break .center}
|:----------|:------------------|
| APL       | Excellent choice  |
| COBOL     | Oh dear           |
~~~


## Assigned classes

Some tags get a class assigned automatically, to make styling them easier.

### `<p>` in the first `<dd>` of a `<dl>`

When a term in a definition list (`<dl>`) has more than one definition, the `<p>` in the first `<dd>` gets the class "first_dd". The selector `dt + dd > p` would select it as well; the class is just more convenient.

Example:

~~~
<dl>
    <dt>Foo</dt>
    <dd><p class="first_dd">This</p></dd>
    <dd><p>This</p></dd>
</dl>
~~~


[^normalyze]: The "Normalize" project<br><https://necolas.github.io/normalize.css/>









