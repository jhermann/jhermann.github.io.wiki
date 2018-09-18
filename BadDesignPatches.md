# Better CSS
Fixes for the various #a11y atrocities on sites that I chose to not abandon for being ugly / unreadable.

## katacoda
```css
@-moz-document domain("katacoda.com") {
.color-bar-layout .color-bar-heading {
    background: #059;
}
.x .panel {
    background: #259;
}
nav {
    background: #07c;
}
nav ul a {
    font-size: 1.3rem;
}
html {
    font-size: 14pt;
    color: black;
}
}
```

## GitHub
```css
@-moz-document domain("github.com") {
body {
    color: #000;
}
}
```

## Pocket
```css
@-moz-document domain("getpocket.com") {
.reader_content {
	color: #000;
}
body.dark {
	color: #fff !important;
	background-color: black !important;
}
.page-readerdark .reader_content, .page-readerdark .reader_content h1, .page-readerdark .reader_content h2, .page-readerdark .reader_content h3, .page-readerdark .reader_content h4, .page-readerdark .reader_content h5, .page-readerdark .reader_content h6 {
	color: #eee !important;
}
}
```

## RTD
```css
@-moz-document domain("readthedocs.org") {
code, .rst-content tt, .rst-content code {
    font-size: 95% !important;
}
.note p code {
    background-color: #E7F2FC !important;
}
}
```

## ThoughtWorks
```css
@-moz-document domain("www.thoughtworks.com") {
body {
    font-family: Verdana, Arial, sans-serif !important;
    color: #111 !important;
    font-weight: 500 !important;
}
}
```

## pycon
```css
@-moz-document domain("pycon.org") {
a {
	color: #009;
}
a:visited {
	color: #22b;
}
a:hover {
	color: #00c;
}
.tags  {
    color: #333;
}
}
```