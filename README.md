# MulleScionHTMLPreprocessor

#### 🥣 A Preprocessor for HTML that converts `<objc>` and other tags to MulleScion `{%` `%}`

Write your [MulleScion](//github.com/MulleWeb/MulleScion) template code in HTML
lookalike tags. Now reformat the HTML document and it doesn't destroy your
template code (as much).

> Check the [Wiki](//github.com/MulleWeb/MulleScionHTMLPreprocessor/wiki) for editor setup help.


| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/MulleWeb/MulleScionHTMLPreprocessor.svg) [![Build Status](https://github.com/MulleWeb/MulleScionHTMLPreprocessor/workflows/CI/badge.svg)](//github.com/MulleWeb/MulleScionHTMLPreprocessor/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for MulleScionHTMLPreprocessor](https://deepwiki.com/MulleWeb/MulleScionHTMLPreprocessor)



## Usage

> Preprocessor support is available starting with MulleScion version 1859.

```
MulleScionParser *parser;

...
[parser setPreprocessor:[MulleScionHTMLPreprocessor object]];
```



## Example

``` html
 <html>
  <head>
    <objc>
       x = @"Hello World";
    </objc>
  </head>
  <body>
    <if x>
       <h1></h1>
    <else/>
       <h1>I have nothing to say</h1>
    </if>
  </body>
</html>
```




## Documentation & Guides

* [API Summary](asset/dox/api/toc)

## Info

### Hide the uglies in HTML preview

Unknown tags shouldn't get rendered by the browser. Therefore there is nothing to do for
most tags. The text between `<objc>` and `</objc>` can be hidden with CSS:

``` html
<style type="text/css">
 objc { display: none; white-space: pre; }
</style>
```

### Tags

Tag pairs enclose template content. The tag-pairs are translated to MulleScion
handlebars. There is no syntax check done on the text following the tag
identifier.

| Tag Opener          | Closer     | Translates to
|---------------------|------------|-------------------------
| `<block>`           | `</block>` | `{% block %}` `{% endblock %}`
| `<else/>`           |            | `{% else %}`
| `<if expr>`         | `</if>`    | `{% if expr %}` `{% endif %}`
| `<for var in expr>` | `</for>`   | `{% for var in expr %}` `{% endfor %}`
| `<objc>`            | `<objc>`   | `{% `  ` %}`
| `<while expr>`      | `</while>` | `{% while expr %}` `{% endwhile %}`

`objc` is useful to add Objective-C code in the `<head>` section of the HTML
document, but it can be placed anywhere.
The other tags are more useful in the `<body>` section.

> #### Notes
>
> * `<block>` is experimental, it might get removed
> * `<else/>` has no closer.

### You are here

![Overview](overview.dot.svg)


## Add

Use [mulle-sde](https://mulle-sde.github.io/) to add MulleScionHTMLPreprocessor to your project:

``` sh
mulle-sde add github:MulleWeb/MulleScionHTMLPreprocessor
```

## Install

### Install with mulle-sde

Use [mulle-sde](https://mulle-sde.github.io/) to build and install MulleScionHTMLPreprocessor and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com//MulleScionHTMLPreprocessor/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [MulleFoundationBase](https://github.com/MulleFoundation/MulleFoundationBase)             | 🧱 MulleFoundationBase amalgamates Foundations projects
| [mulle-objc-tools](https://github.com/mulle-objc/mulle-objc-tools)             | 📒 Lists mulle-objc runtime information contained in executables.

Download the latest [tar](https://github.com/MulleWeb/MulleScionHTMLPreprocessor/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/MulleWeb/MulleScionHTMLPreprocessor/archive/refs/tags/latest.zip) archive and unpack it.

Install **MulleScionHTMLPreprocessor** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
       -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```

### Platforms and Compilers

All platforms and compilers supported by
[mulle-c11](//github.com/mulle-c/mulle-c11).


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  

