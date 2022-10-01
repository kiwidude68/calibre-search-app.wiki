## Introduction

These web extensions allow you to perform a search against your local [calibre][calibre-url] library for the selected text or links on a web page. 

The search option is available via:
- a right-click context menu for your selected text or a hyperlink.
- a keyboard shortcut `Ctrl + Q`
- a toolbar button in the extensions area of your browser (if visible).

There are currently two versions for the following browsers:
- [calibre-search-chrome][calibre-search-chrome-url] supporting Chrome, Chromium, Edge (v88 or later)
- [calibre-search-firefox][calibre-search-firefox-url] supporting Firefox, Waterfox, Thunderbird

## Prerequisites

This extension also requires you to download/install:
- [Python v3.5 or later][python-url] installed on your `PATH` for the host application below.
- [calibre-search-app host application][calibre-search-app-url] for passing the search text from your browser to calibre.
- [calibre v5.5 or later][calibre-url] installed and running to display your search results!

## Configuration Options

### Library Name

This is the same name you see in the calibre application library menu, which is also the same as the folder name your library resides in.

e.g. `Calibre Library` or `MyBooks`

### Replace Expressions

These are optional words or regular expressions that you would like to apply to the selected text or hyperlinks to filter out characters before passing the search text to calibre. Add as many expressions as you like, one per line. All replacements are made with a space, and all doubled up spaces are reduced before the search. 

An expression starting with `/` will be interpreted as a regular expression, anything else will be treated as a "word". Such "words" will be converted to regular expressions when applying by surrounding them with case insensitive `/gi` word boundaries `\b` that will match anywhere in your selected text. So `the` will become `/\bthe\b/gi`.

If the simple word replacement is not what you want you can of course write a more specific regular expression. For testing, I suggest a website such as [regex101.com](https://regex101.com/)

### Replace Expression Examples

If we have the following text selected on a website: `My Super, Amazing Title by Some Author (2022)`

A search against calibre with no replace expressions is unlikely to find a match in your library. There is noise in that selection we do not want of the `by` word between title and author, and the stuff in parenthesis at the end of `(2022)`. We also may want to strip that comma `,` out of there too. This is what replace expressions are for.

To remove the word `by` from all searches we do, we can add either a simple word to the list:
> `by`

Or we can express it as a case insensitive regular expression like this:
> `/\bthe\b/gi`

Either of those would result in `My Super, Amazing Title Some Author (2022)` being passed to calibre.

To strip all the parenthesis and what they enclose, you could use this:
> `/\([^\)]*\)/g`

To remove any occurrences of `:`, `,` or `&` you could use this:
> `/\:|,|\&/g`

With all of the above, the calibre search now becomes: `My Super Amazing Title Some Author`
    
An example list of replace expressions you may find useful:
```
the
series
by
/\([^\)]*\)/g
/\:|,|\&/g
```

## Credits

- Icon by <a href="https://freeicons.io/profile/75801">Hilmy Abiyyu Asad</a> on <a href="https://freeicons.io">freeicons.io</a>

## Donations

If you enjoy my calibre plugins or extensions, please feel free to show your appreciation!

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)][donate-url]

[paypal.me/kiwicalibre][donate-url]

[donate-url]: https://www.paypalme/kiwicalibre

[calibre-url]: https://calibre-ebook.com/
[calibre-search-chrome-url]: https://github.com/kiwidude68/calibre-search-chrome
[calibre-search-firefox-url]: https://github.com/kiwidude68/calibre-search-firefox
[calibre-search-app-url]: https://github.com/kiwidude68/calibre-search-app
[python-url]: https://www.python.org/downloads/

[reg-expressions-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions


