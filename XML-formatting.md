XML is used to store the lion's share of information within the app. Here are some things to keep in mind when editing existing pages and adding new ones.

# Bare Necessities

Every page must have this at the very least. Content goes between the "item" tags.

```
<?xml version="1.0" encoding="utf-8"?>
<body>
    <item>
        Place content here.
    </item>
</body>
```

# Headers

The structure of a header is as follows.

```
<header level="0">text<header>
```

Replace the 'text" with the desired text for the header and replace the '0' with the desired level of the header. A larger level is a smaller header.

The header's alignment can be set to "center", "left", or "right" using the following. Replace "x" with the desired alignment method.

```
<header textAlign="x"></header>
```

# Text

The structure of a block of text is as follows.

```
<text>put text here</text>
```

Keep in mind that *all* whitespace is read by the app. This includes, tabs, spaces, and newlines.

The text's alignment can be set to "center", "left", or "right" using the following. Replace "x" with the desired alignment method.

```
<text textAlign="x"></text>
```

The font of a section of text can be changed using the following method. The B will be changed to the secondary font.

```
<text>A <font fontName="secondary">B</font> C</text>
```

The text can be formatted in other ways as well

```
<text><b>bold</b> <i>italic</i> <bi>bold italic</bi></text>
```

# Box

The structure of a box is as follows. The header can be left out and the text can be formatted as normal. Lists can also be placed within boxes. Boxes can be put within other boxes.

```
<box>
    <header>This is the box header</header>
    <text>This is the box text</text>
</box>
```

# List

A list is formatted as follows. The type can be "ordered" (numbered) or "unordered" (bulleted). Level is used for indentation but can be left out entirely and everything will default to level 0.

```
<list type="unordered">
    <text level="0">List Item</text>
    <text level="1">List Item</text>
</list>
```

# Table

A table is formatted as follows. The header is not optional like it is with the box. A Span attribute can be added to a table row (<tr>) tag if a single row spans more than one column. The span should be the number of column the row spans. The header and text can be formatted as usual, with the exception of the text size of the header.

```
<table>
    <tr><header>table header A</header><header>table header B</header></tr>
    <tr>
        <text>Column A</text>
        <text>Column B</text>
    <tr>
</table>
```