Font Assets allow you to write dynamic text strings.  Font assets can be created by from `.ttf` or `.otf` fonts.  In order to save resources, a reduced number of glyphs may be created from a source string.  If no source string is provided, a standart set of glyphs will be used

When specifying font in the asset manifest the following properties are supported:
Property | Required | Description
-------|----------|------------
src | yes | specifies the path to the source font file
size | yes | the font size
name | yes | a name to use in the asset definition
sourceString | yes | a string containing the glyphs to encode in the font


An example of converting a font:
```json
{
    "src": "Consolas.ttf",
    "size": 12,
    "name": "Consolas12"
},
```