This defines a specification for the `problemFormat` column in the `problem` table of the MathSpring database.

The overall format consists of a string of key-value pairs, in this form:

`{"key1":"value1", "key2":"value2", "key3":"value3"}`

The main key is `"order"`. By default, `"order":"[67% statement figure answers, hints]"`
As for other values, this is the most complicated parameter. It consists of arranging the various "blocks" of the problem. A block can be one of the following: `"statement figure hints hintfigure answers"`. Each block should appear only once, and in most cases you would leave out `hintfigure`-- that one is mainly for defining where the hints' figures should go in, for example, a side-by-side figure layout. Additionally, you can specify a two-column layout for some of the blocks by using brackets: `"[left_column_width% left_1 left_2, right_1 right_2]"`. It's possible to have multiple pairs of columns (for example: `"[60% statement, hints] [50% figure, hintfigure] answers"`), and also to have nested columns (for example: `"[67% statement [50% figure, hintfigure] answers, hints]"`).

Each other key should be exactly the name of one of the blocks, and specifies CSS attributes for that block. Here are the default values:

`"statement":"width:100%; font-family:Georgia, Times New Roman, Times, serif; font-size: 16px; color: black;"`

Note that each of these operates individually as defaults, so if you want different settings for all of them, you must specify all of them.

Here's a full format, based on template 1:

```
{
	"order":"[67% statement figure answers, hints]",
	"statement":"font-family:Helvetica;font-weight:bold;color:white",
	"figure":"text-align:center;",
	"answers":"font-size:20px;",
	"hints":"color:blue;"
}
```