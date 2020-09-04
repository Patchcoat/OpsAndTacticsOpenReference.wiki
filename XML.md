The core of the app is the XML parser. XML is read in, formatted, and displayed on the screen. This is accomplished with a number of tags.

\<body>    
This is the topmost tag, in which all other tags must be contained.

\<item>    
The body can be separated into "item" blocks, or everything can be put into a single item

\<header>    
Header text is placed between header tags. The header tag may also be changed in size by the addition of the 'level' attribute, for example,    
\<header level="0">    

\<text>    
This contains a regular block of text

\<b>    
This can be placed within a text tag and makes anything between it bold.

<i>    
As the bold tag but for italics.

\<bi>    
The bold italics tag.

\<box>    
This tag is used to creation informational boxes. The box tag can contain a text tag for the block of text, or a header tag at the top to give the box a header.

\<table>    
\<tr>    
This is for creating tables. The entire table is within the <table> tag, while a table row is within the table row, <tr>, tag. Columns are placed within the row and can be either header or text tags. For example, the following xml    
\<table>    
\<tr>\<header>Header 1\</header>\<header>Header 2\</header>\</tr>    
\<tr>\<text>Text 1\</text>\<text>Text 2\</text>\</tr>    
\</table>    
would create the following table,
| Header 1 | Header 2 |
|----------|----------|
| Text 1   | Text 2   |

Text within tables can be aligned using the textAlign attribute. "center", "right", and "left" are valid options.

\<list>    
A list can be either ordered or unordered, which can be set using type. For example \<list type="unordered">.    
Items in a list are wrapped in text tags. You can indent list items with the "level" attribute. For example \<text level="0">. If you leave the level attribute blank it will assume a level of 0.