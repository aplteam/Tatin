[parm]:lang              = en
[parm]:leanpubExtensions = 1
[parm]:title             = 'LeanPub Extensions'
[parm]:width             = 1000
[parm]:toc               = 2 3
[parm]:saveHTML          = 1



LeanPub Extensions
==================


Overview
--------

LeanPub[^leanPub] serves as a publishing platform primarily designed for technical books.

The input format for LeanPub is Markdown. However, Markdown lacks certain features required for publishing books. As a solution, LeanPub introduced extensions to Markdown:

Code Highlighting

: You can emphasize lines within code blocks.

Asides or Text Boxes

: Used to discuss tangential topics or provide advanced information.

Specialties
  
: Distinct message types combined with icons for various purposes.

`MarkAPL` supports these extensions when the parameter `leanpubExtensions` is 1, and all `MarkAPL` style sheets define styles for them.

Asides and specialties must have an empty line before and after them in the Markdown. For that reason an extension on the very first line of a document is not recognised.

Let's explore these extensions in detail.


1. Highlighting Code
-----------------

Code highlighting involves using `leanpub-start-insert` and `leanpub-end-insert` as illustrated here:

~~~
life←{↑1 ⍵∨.∧3 4=+/,¯1 0 1∘.⊖¯1 0 1∘.⌽⊂⍵}
\leanpub-start-insert
primeNumbers←{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}100
\leanpub-end-insert
dropLeadingBlanks←{(∨\' '≠⍵)/⍵}
~~~

Note that the `leanpub-*-insert` strings in the code block above are visible but have no effect due to an escape character (`\`) before them in the document itself.

Without the escape character, the result would be:

~~~
life←{↑1 ⍵∨.∧3 4=+/,¯1 0 1∘.⊖¯1 0 1∘.⌽⊂⍵}
leanpub-start-insert
primeNumbers←{{⍵/⍨2=+⌿0=⍵∘.|⍵}⍳⍵}100
leanpub-end-insert
dropLeadingBlanks←{(∨\' '≠⍵)/⍵}
~~~

On the screen the line in question is highlighted by colour; when printed it is bold, except with the "Dark" theme, where it gets a border instead.


2. Asides or Text Boxes
-----------------------

Every line of an aside starts with `A> `. A simple example:

~~~

A> Asides offer additional information.


~~~

This appears as:

A> Asides offer additional information.

Inside an aside, Markdown features like headers, code blocks, lists etc. are available:

~~~
A> ### This offers information about asides
A>
A> Asides can hold everything that's available in Markdown.
A>
A> #### Examples:
A>
A> ~~~
A> {(+⌿⍵)÷≢⍵}
A> ~~~
A>
A> * List item 1
A> * List item 2
A>
A> > Asides are great.
A>
A> Inline markup is available, too: **bold**, _italic_, `code`, whatever.
~~~

This shows as:

A> ### This offers information about asides
A>
A> Asides can hold everything that's available in Markdown.
A>
A> #### Examples:
A>
A> ~~~
A> {(+⌿⍵)÷≢⍵}
A> ~~~
A>
A> * List item 1
A> * List item 2
A>
A> > Asides are great.
A>
A> Inline markup is available, too: **bold**, _italic_, `code`, whatever.

Notes:

* Any level-1 (`<h1>`) or level-2 (`<h2>`) header in an Aside will be converted to a level-3 header (`<h3>`), wherever it appears in the Aside. The reason is that many screen readers read out all `<h1>` and all `<h2>` tags. Therefore the W3C recommends not using headers of the levels 1 and 2 unless they really are such headers.

  Headers of the levels 3 to 6 are not changed, so it is up to you to give them the correct level.

* Headers defined in an Aside do not make it into the table-of-contents, and therefore they don't show in Meddy's tree view --- representing the TOC --- either.


3. Specialties
--------------

LeanPub offers special markup for various purposes:

* Information
* Discussions
* Exercises
* Errors
* Warnings
* Questions
* Tips

Examples of each specialty follow below.

The icons are SVGs that are injected into the document as required, so the document stays stand-alone even when LeanPub icons are used.


### Information

This:

```
I> A piece of information.
```

leads to this:

I> A piece of information.

Here is a more complex example:

```
I> ### About Specialties
I> All specialties share a number of properties:
I>
I> * They all have an icon to make it easier to identify them.
I> * They all have plenty of white space around them in order to tell them apart from ordinary text.
I>
I> They can have headers and multiple paragraphs, and everything else Markdown offers, although you should use that with care.
```

This is the result:

I> ### About Specialties
I> All specialties share a number of properties:
I>
I> * They all have an icon to make it easier to identify them.
I> * They all have plenty of white space around them in order to tell them apart from ordinary text.
I>
I> They can have headers and multiple paragraphs, and everything else Markdown offers, although you should use that with care.


### Discussions

This:

```
D> Reserve time for discussions
```

results in:

D> Reserve time for discussions

A more complex example:

```
D> # Regarding Discussions
D> * Reserve time for discussions
D> * Start early
```

results in:

D> # Regarding Discussions
D> * Reserve time for discussions
D> * Start early

### Exercises

This:

```
X> Today's exercise
```

results in:

X> Today's exercise

A more complex example:

```
X> ### Exercises
X> #### First
X> Do this!
X> #### Second
X> Do that! Random text with a couple of words. Random text with a couple of words. Random text with a couple of words.
X> ~~~
X> {(+⌿⍵)÷≢⍵}
X> ~~~
```

results in:

X> ### Exercises
X> #### First
X> Do this!
X> #### Second
X> Do that! Random text with a couple of words. Random text with a couple of words. Random text with a couple of words.
X> ~~~
X> {(+⌿⍵)÷≢⍵}
X> ~~~

### Errors

This:

```
E> Errors exist only to be made. Off we go!
```

results in:

E> Errors exist only to be made. Off we go!

A more complex example:

```
E> # About Errors
E>
E> There is so much more to say regarding errors...
```

results in:

E> # About Errors
E>
E> There is so much more to say regarding errors...

### Warnings

This:

```
W> Warnings: don't use the LeanPub extension too often.
```

results in:

W> Warnings: don't use the LeanPub extension too often.

A more complex example:

```
W> # A word of warning
W> Using the LeanPub extensions heavily is unlikely to be a good idea.
```

results in:

W> # A word of warning
W> Using the LeanPub extensions heavily is unlikely to be a good idea.

### Questions

This:

```
Q> Any questions?!
```

results in:

Q> Any questions?!

A more complex example:

```
Q> # Questions can be asked
Q> However, time is a scarce resource, so check whether the documentation already has the answer before you ask.
```

results in:

Q> # Questions can be asked
Q> However, time is a scarce resource, so check whether the documentation already has the answer before you ask.


### Tips

This:

```
T> Use the debugger for this.
```

results in:

T> Use the debugger for this.

A more complex example:

```
T> # Finding bugs
T> Using the debugger is an invaluable resource for identifying the cause of bugs.
```

results in:

T> # Finding bugs
T> Using the debugger is an invaluable resource for identifying the cause of bugs.


Behind the scenes
-----------------

All LeanPub extensions are converted into HTML independently from processing the main document. The HTML then replaces the Markdown as an HTML block. The original line numbers are kept, so reports still refer to the right lines of the Markdown.

Because HTML blocks are left alone when the actual Markdown is processed that works pretty well. There is one downside however: since empty lines define the end of an HTML block, any empty lines within a LeanPub extension are converted into `&nbsp;` which in HTML speak is a non-breakable space.

That includes empty lines in a code block within a LeanPub extension; all its other lines stay as they are.

This document refers to version 16.0 of `MarkAPL`.

Kai Jaeger ⋄ 2020-10-31

Last update: 2026-11-30


[^leanPub]: <https://leanpub.com>


















