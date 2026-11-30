[parm]:title             = 'MarkAPL Quick Intro'
[parm]:enforceEdge       = 1
[parm]:leanpubExtensions = 1
[parm]:linkToCSS         = 0
[parm]:saveHTML          = 1
[parm]:toc               = 2 3 4 5 6
[parm]:numberHeaders     = 2 3 4 5 6




Quick introduction to `MarkAPL`
=============================

By now you are likely aware that `MarkAPL` converts Markdown to HTML5.

All you need is the [Tatin package](https://tatin.dev "Link to the principal Tatin registry") `MarkAPL`.

I> Tatin comes with Dyalog 19.0, 20.0 and 21.0 but needs to be activated with the `]activate` user command. In 18.2 it must be installed.


Quick start
----------

### Making `MarkAPL` available

In order to give `MarkAPL` a try, load it and define some Markdown:

~~~
]Tatin.LoadPackages [tatin]markapl
MyMarkdown←'# MarkAPL' 'All about **_MarkAPL_**'
~~~

I> In order to use `MarkAPL` permanently you must install it into a particular folder, for example:
I>
I> ```
I> ]Tatin.InstallPackages [tatin]markapl /MyProjects/ThisProject/packages
I> ```

### Converting Markdown into HTML

To convert Markdown into HTML, call the `Markdown2HTML` method:

~~~
      (html ns)←MarkAPL.Markdown2HTML MyMarkdown
      ⍪html
 <div class="h_tag">                                        
 <a href="#markapl" id="markapl" class="autoheader_anchor"> 
 <h1 data-id="MarkAPL">MarkAPL</h1>                         
 </a>                                                       
 </div>                                                     
 <p>All about <strong><em>MarkAPL</em></strong></p>         
~~~

Note that `Markdown2HTML` returns HTML and a namespace `ns`. The namespace contains, among other stuff, a variable `report` that might carry warnings and error reports. Ideally `report` is empty.

This way of calling `Markdown2HTML` relies entirely on defaults. If you are not happy with those you must specify parameters in one of two ways:

* Create a parameter namespace (usually by calling `MarkAPL.CreateParms`), modify the parameters, and pass the namespace as the left argument to `Markdown2HTML`. The next topic explains this process.
* Embed the specific parameters you need into your Markdown. The subsequent topic elaborates on this approach.


### Creating a fully fledged HTML page with a parameter namespace

To instruct `MarkAPL` to generate a complete HTML page, you can either specify `outputFilename` or set the `createFullHtmlPage` flag to 1:

~~~
      parms←MarkAPL.CreateParms
      parms.createFullHtmlPage←1
      (html ns)←parms MarkAPL.Markdown2HTML MyMarkdown
      ⍪4↑html
 <!DOCTYPE html>                                       
 <html lang="en" style="scroll-behavior:smooth" >      
 <head>                                                
 <meta http-equiv="X-UA-Compatible" content="IE=edge"> 
~~~

Setting `outputFilename` also writes the HTML to that file. It creates a complete page only while `createFullHtmlPage` keeps its default ¯1, though: set to 0, just the body is written.

Note that `parms` is a namespace that holds all parameters. `parms.∆List` lists them with their current values.


### Creating a fully fledged HTML page with embedded parameters

To make `MarkAPL` generate a complete HTML page, you can _embed_ `outputFilename` or `createFullHtmlPage` into the Markdown:

~~~
      (html ns)←MarkAPL.Markdown2HTML (⊂'[parm]:createFullHtmlPage=1'),MyMarkdown
      ⍪4↑html
 <!DOCTYPE html>                                       
 <html lang="en" style="scroll-behavior:smooth" >      
 <head>                                                
 <meta http-equiv="X-UA-Compatible" content="IE=edge"> 
~~~


### Converting a Markdown file

To convert a Markdown file into an HTML page, call `ConvertMarkdownFile`:

~~~
      MarkAPL.ConvertMarkdownFile 'C:/MyDocs/Notes.md'
~~~

This writes a complete HTML page to `C:/MyDocs/Notes.html`. The shy result is `ns.report`. As with `Markdown2HTML`, you can pass a parameter namespace as the left argument; set `outputFilename` in it to write the HTML elsewhere.


Documentation
------------

* To view the cheat sheet or any of the other documents, call `MarkAPL.Help 0` and pick one
* For comprehensive documentation, call `MarkAPL.Reference 0`


Misc
----

Please send comments, suggestions and bug reports to <mailto:kai@aplteam.com>

Kai Jaeger ⋄ 2016-02-17

Last update: 2026-11-30




