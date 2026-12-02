[parm]:toc             = 2 3 4 5 6
[parm]:numberHeaders   = 2 3 4 5 6
[parm]:bookmarkLink    = 6
[parm]:title           = 'MarkAPL CheatSheet'
[parm]:width           = 1000
[parm]:saveHTML        = 1
[parm]:smoothScrolling = 1


MarkAPL Cheatsheet
==================

This document comes with examples for the features of `MarkAPL` you will use most often. It is **not** comprehensive: it provides just enough information to get you going.

For a comprehensive documentation refer to <https://download.aplteam.com/MarkAPL.html> or, if you use `MarkAPL` within an APL workspace, call the function `MarkAPL.Reference 0`.

Note that all the features related to the so-called LeanPub extensions are discussed in a separate document.

## Headers

These are the standard ways to markup headers:

~~~
# Level 1
## Level 2
### Level 3
#### Level 4
##### Level 5
###### Level 6
~~~

Note that headers may contain text, code and images, but not links.

Headers of level 1 and 2 can also be produced with `=` and `-`:

~~~
This is a level 1 header
========================

This is a level 2 header
------------------------
~~~

Note that a **blank line is required** before such a header: any text directly above the underline becomes part of the header.

Every header gets an ID automatically, so you can link to it; see [Internal links](#). You can also give a header an ID of your own:

~~~
## Introduction {#intro}
~~~

## Tables

~~~
|Name     |Remark     |No. of users|
|:--------|:---------:|-----------:|
| APL     | Brilliant |        800 |
| Cobol   |       Old |      14000 |
| F#      |      Newer|       3400 |
| Haskell |       New |       3400 |
| Java    |       Just|         74 |
|=========|===========|============|
|Total    |           |      21674 |
~~~

Result:

|Name|Remark|No. of users|
|:---| :-: |---:|
|APL|Brilliant|800|
|Cobol|Old|14000|
|F#|Newer|3400|
|Haskell|New|3400|
|Java|Just|74|
|=|=|=|
|Total|| 21674 |

Simplest possible table: one column, no header, no alignment specified, no footer (cells holding just a number are right-aligned anyway):

~~~
--|
10|
20|
30|
~~~

Result:

--|
10|
20|
30|

Notes:

* Leading and closing `|` are optional except for a one-column table.
* A table without a header is possible.
* The (optional) `:` in the line after the header defines the column alignment.

## Lists

Lists may start right after a paragraph. They break at two empty lines, and when the list marker changes.

### Ordered lists

~~~
2. Second
2. Third
~~~

Result:

2. Second
2. Third

### Unordered lists

~~~
* This
* That
~~~

Result:

* This
* That

### Nested lists

Note that indentation defines what belongs to what.

~~~
* This
* That

  A para belonging to `<That>`

  10. Ten
  1.  Eleven

      A para belonging to `<Eleven>`

  Another para belonging to `<That>`

* More
~~~

Result:

* This
* That

  A para belonging to `<That>`

  10. Ten
  1.  Eleven

      A para belonging to `<Eleven>`

  Another para belonging to `<That>`

* More

Lists may contain paragraphs, code blocks, sub lists, tables, blockquotes and images.

### Code blocks in lists

A code block that belongs to a list item needs an empty line before it, and its fences must be indented to where the content of the item starts:

```
* An item

  ~~~
  {(+⌿⍵)÷≢⍵}
  ~~~
```

Result:

* An item

  ~~~
  {(+⌿⍵)÷≢⍵}
  ~~~

## Blockquotes

~~~
> This is a blockquote. Note that a blockquote may contain anything: paragraphs, lists, code blocks, tables, headers, definition lists and even blockquotes.
~~~

Result:

> This is a blockquote. Note that a blockquote may contain anything: paragraphs, lists, code blocks, tables, headers, definition lists and even blockquotes.

~~~
> > Nested Blockquote.
~~~

Result:

> > Nested Blockquote.


## Code blocks

Code blocks are fenced by at least three tildes or at least three backticks.

### Fencing with tildes

```
~~~
{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}
~~~
```

Result:
```
{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}
```

You can mention the programming language after the opening fence as shown here:

```
~~~language-apl
{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}
~~~
```

This might be used for syntax highlighting. A code block may also carry [Special attributes](#); see the full `MarkAPL` reference for details.

### Fencing with backticks

This is the GitHub style:

~~~
```
{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}
```
~~~

The result is the same as before.


## Check boxes

A list item that starts with `[ ] ` becomes an un-ticked check box (the space between the two brackets is required); `[x] ` or `[X] ` make it a ticked one. The list marker may be `-`, `*`, `+` or a number, and check boxes can be nested like any other list item.

```
- [X] APL
- [ ] Cobol
- [ ] Rust
- [ ] Go
```

leads to this:

- [X] APL
- [ ] Cobol
- [ ] Rust
- [ ] Go


## Collapsibles and accordions

A collapsible must start with a single line marked up with `!> ` and at least one line marked up with `=> `, but may have more such lines:

```
!> What is the most productive programming language?
=> APL!
```

This leads to:

!> What is the most productive programming language?
=> APL!


### Accordions

Accordions are just two or more collapsibles in succession, without empty lines in between. Those are styled differently, making them appear as a single object.

For example, this:

```
!> What can go into a Collapsible?
=> For a start, ordinary paragraphs like this one.
!> What else can go into a Collapsible?
=> Pretty much everything: lists, blockquotes, headers, code blocks...
```

leads to this:

!> What can go into a Collapsible?
=> For a start, ordinary paragraphs like this one.
!> What else can go into a Collapsible?
=> Pretty much everything: lists, blockquotes, headers, code blocks...


## Definition list

~~~
APL
: Best programming language ever

COBOL
: Oh dear
~~~

Result:

APL
: Best programming language ever

COBOL
: Oh dear

## Footnotes

Footnotes can be defined anywhere in the document. They cannot contain anything but paragraphs.

Refer to a footnote like this:

~~~
APL was invented by Ken Iverson[^ken].
~~~

Result:

APL was invented by Ken Iverson[^ken].

The format of the definition:

~~~
[^ken]: Kenneth E. Iverson, 1920–2004.
  As long as the following paras are indented by two spaces they are considered part of the footnote.

  Even an empty line doesn't interrupt the definition, although two do. In-line formatting **is** of course supported.
~~~

The footnotes themselves are listed at the end of the document.

[^ken]: Kenneth E. Iverson, 1920–2004.
  As long as the following paras are indented by two spaces they are considered part of the footnote.

  Even an empty line doesn't interrupt the definition, although two do. In-line formatting **is** of course supported.


Notes:

* A footnote identifier consists of letters, digits and the underscore (`_`).
* You can refer to the same footnote more than once.

## Horizontal lines

~~~
---
~~~

Result:

---

`***` and `___` work as well.

## Paragraphs

Everything that is not identified as something else is considered a paragraph. The lines of a paragraph are joined, so you may break a long paragraph into several lines.

### Line breaks

To force a line break, end the line with a backslash, or insert `<br>`:

~~~
First line\
Second line<br>Third line
~~~

Result:

First line\
Second line<br>Third line

Note that two spaces at the end of a line, the convention of other Markdown flavours, do **not** create a line break in `MarkAPL`.

## Comments

A line that starts with the APL lamp character (`⍝`) is a comment: it does not make it into the HTML.

~~~
⍝ Note to myself: check the figures again
~~~

## In-line markup

### Bold and italic

Strictly speaking this is about getting `<strong>` and `<em>` into the HTML; browsers show them as **bold** and *italic* by default.

Examples

This:

~~~
A para can contain **bold**, *italic* and **_bold and italic_**.
~~~

results in this:

A para can contain **bold**, *italic* and **_bold and italic_**.

`**` and `__` are interchangeable, and so are `*` and `_` with the exception that `*` and `**` can be used to highlight letters within a word while `_` and `__` cannot:

* `In*si*de ma**rku**p` results in "In*si*de ma**rku**p"
* `In_si_de ma__rku__p` results in "In_si_de ma__rku__p"

### In-line code{#inlinecode2}

In-line code can be marked up by enclosing the code with backticks:

~~~
This `{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}` is an example.
~~~

Result:

This `{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}` is an example.

However, there is much more to this than that once you need to include one or more backticks _inside_ the code: you have to enclose the code with more backticks than the longest sequence of backticks inside it. For example, if you want to show two backticks:

```
```These are two (``) backticks```
```

This results in ```These are two (``) backticks```

Refer to the full documentation for details and other possible complications.

### Strike-through

~~~
This feature ~~is not available~~ was introduced in version x.y
~~~

This feature ~~is not available~~ was introduced in version x.y

### Mark

~~~
You should ==mark== this word.
~~~

You should ==mark== this word.

### Escaping

A backslash in front of a character that would otherwise mean markup makes it an ordinary character:

~~~
This is \*not\* italic, and this \`is not\` code.
~~~

Result:

This is \*not\* italic, and this \`is not\` code.

Escaping is a more complex issue than you might expect; see [Escaping](https://download.aplteam.com/MarkAPL.html#escaping) in the reference for details.

### Syntactical sugar

Available options:

| Input  | Outcome | Comment
|--------|---------|--------
| `---`  | ---     | em dash
| `--`   | --      | en dash
| `(c)`  | (c)     | copyright
| `(tm)` | (tm)    | trade mark
| `...`  | ...     | ellipsis
| `<<`   | <<      | guillemets
| `>>`   | >>      | guillemets
| `==>`  | ==>     | Right arrow
| `<==`  | <==     | Left arrow
| `<==>` | <==>    | Left-and-right arrow

To keep one of these as it is, make it code: `` `--` ``. To switch all of them off, set the parameter `syntaxSugar` to 0.

### Double quotes

~~~
Pairs of double-quotes (\") are replaced by their typographically correct equivalents "like here".
~~~

Result:

Pairs of double-quotes (\") are replaced by their typographically correct equivalents "like here".

Note that Germany, Austria and Switzerland use different characters. `MarkAPL` looks at the parameter `lang` in order to decide which to choose. See the `MarkAPL` reference for details.

### Special HTML characters: <&>

~~~
Since Markdown is a writing format it is easy to write about `<html>` & use tags.
~~~

Result:

Since Markdown is a writing format it is easy to write about `<html>` & use tags.

### Links

#### External links

~~~
External links with
[The APLTree library on GitHub](https://github.com/aplteam/apltree)
and without link text:
[](https://github.com/aplteam/apltree)
~~~

Result:

External links with
[The APLTree library on GitHub](https://github.com/aplteam/apltree)
and without link text:
[](https://github.com/aplteam/apltree)

Note that you must specify a protocol ("http://", "https://", "ftp://" etc): without one the address is taken as a link relative to the document. However, if the address contains a `@` character it is assumed to be an email address and converted to a "mailto:" link, so you need to specify nothing but the email address.

You can add a title as well as [Special attributes](#) to an external link:

~~~
[The APLTree project on GitHub](https://github.com/aplteam/apltree "This link brings you to GitHub"{target="_blank"})
~~~

This is the result:

[The APLTree project on GitHub](https://github.com/aplteam/apltree "This link brings you to GitHub"{target="_blank"})

The title is shown when you hover with your mouse over the link.

#### Automated links

A special version of an external link is the so-called automated link. Such a link is suitable only in case the URL as such is going to be the link text:

~~~
<https://github.com/aplteam/apltree> and <kai@example.com>
~~~

Result:

<https://github.com/aplteam/apltree> and <kai@example.com>

Note that such a link must specify a protocol like "http://", "https://", "ftp://" etc. The exception is when there is a `@` part of the link: in that case it is converted to a "mailto:" link in any case.

#### Internal links

Since `MarkAPL` automatically assigns an ID to every header you can link to any header with

~~~
[Link text](#bookmark-id)
~~~

You can link to such a header in the current document with a simplified syntax in case the link text **is** the caption (upper and lower case do not matter):

~~~
Link to the [headers](#) section.
~~~

Result:

Link to the [Headers](#) section.

Do not use this `MarkAPL`-specific feature if your document will be rendered by other means than `MarkAPL`, most notably GitHub and the likes (ReadMe.md!) because that would not work.

Naturally it is important that every single header has a unique ID in order to make this work. Therefore `MarkAPL` converts any header to an ID. `MarkAPL` has quite a complex set of rules for how to do this. See [`MarkAPL`'s full documentation](https://download.aplteam.com/MarkAPL.html) for details.

If `MarkAPL` encounters the same header again then it will add a number to it in order to tell them apart, and report it.

In such cases --- which should be rare, really --- it is a better idea to assign a unique ID of your own to the header, as shown under [Headers](#), and link to that ID; the simplified syntax is not an option then:

~~~
See [the introduction](#intro).
~~~

Sometimes the header text does not really fit as link text. Overcome this by specifying:

~~~
Link to the [headers](# "Link text") section.
~~~

#### Link references

Link references consist of two parts:

1. The definition of a link ID together with its URL.
1. References to the link ID.

The definition of such a reference can go anywhere in the document but usually they go to the bottom.

Examples for definitions:

~~~
[1]:      https://aplwiki.com
[git]:    https://github.com "Linus' brain child"{target="_blank"}
[vector]: https://vector.org.uk "The once well-respected Journal of the British APL Association"
~~~

You can use the IDs to inject the links into, say, a paragraph:

~~~
This paragraph links to [][1], [][git] and [the APL Journal][vector].
~~~

This paragraph links to [][1], [][git] and [the APL Journal][vector].

Note that [Special attributes](#) can be defined in the definition part but not the link part.

## Images

~~~
![Dots](https://download.aplteam.com/APL_Team_Dots.png "APL Team's dots")
~~~

![Dots](https://download.aplteam.com/APL_Team_Dots.png "APL Team's dots")

## Special attributes

Sometimes one wants to assign special attributes to a certain element. Typical candidates are images, links and tables, although special attributes can be assigned to most tags.

This can be achieved by specifying those attributes by putting them to the right of the object in question, enclosed by curly brackets.

For example, in order to specify width and height for an image, add a description and center both the image and the description:

~~~
![](https://download.aplteam.com/APL_Team_Dots.png {height="70" width="70" style="display:block;margin:auto;"})

_The logo_ {style="text-align:center;font-size:60%;padding-top:0;margin-top:-5px;"}
~~~

![](https://download.aplteam.com/APL_Team_Dots.png {height="70" width="70" style="display:block;margin:auto;"})

_The logo_ {style="text-align:center;font-size:60%;padding-top:0;margin-top:-5px;"}

Note that the first set of special attributes is assigned to the image as such, while the second set is assigned to the paragraph that comprises "The logo".

You can also assign class and ID to an object via this syntax:

~~~
The logo
{#logo .center .red}
~~~

This is how the resulting HTML code would look:

~~~
<p id="logo" class="center red">The logo</p>
~~~

Note that with links any special attributes must be part of the link definition. That means they must be specified to the left of the closing glyph, be it a `>` or a `)`.

## Inject parameters

With this syntax you can inject key/value pairs into a Markdown document representing parameters:

~~~
[parm]:toc=2 3
[parm]:title='My own title'
~~~

Such lines must be the first ones in any document.

`MarkAPL` will use these parameters to overwrite any defaults or settings via a parameter namespace.

The most common one is `toc`: `[parm]:toc=2 3` adds a table of contents built from the headers of level 2 and 3. In addition, a line `<<SubTOC>>` anywhere in the document inserts a table of contents for the section it belongs to.

For details refer to the [`MarkAPL` reference document](https://download.aplteam.com/MarkAPL.html#embedding-parameters-with).

## For APL programmers

`MarkAPL` comes with helpers that convert APL matrices into Markdown lists and tables, and a document can carry `[data]:` definitions that a program can read. Both are explained in the document "MarkAPL for Programmers" and in the [`MarkAPL` reference document](https://download.aplteam.com/MarkAPL.html#data).

## Version

This document refers to version 16.0 of `MarkAPL`.

Kai Jaeger ⋄ Last update 2026-10-31

⍝ The link references:
[1]:      https://aplwiki.com
[git]:    https://github.com "Linus' brain child"{target="_blank"}
[vector]: https://vector.org.uk "The once well-respected Journal of the British APL Association"
