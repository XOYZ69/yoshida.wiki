# Text Object

The text object is used to draw text.

The text object looks as the following:

```json
{
    "type":             "text",
    "desc":             "Text",
    "x":                0,
    "y":                "0%",
    "color":            "#000000",
    "text":             "Some Text",
    "align":            "center",
    "font":             "secrcode",
    "font_style":       null,
    "font_size":        50,
    "anchor":           null,
    "spacing":          15,
    "padding":          50,
    "logic":            null,
    "max_width":        null,
    "stretch_line":     false
}
```

## Parameters

<table>
    <tr style="font-weight: bold">
        <td>
            Parameter
        </td>
        <td>
            Description
        </td>
        <td>
            Default Value
        </td>
    </tr>
    <tr>
        <td>
            type
        </td>
        <td>
            Defines the type of the object you are using and is mandatory for the interpreter to work.
        </td>
        <td>
            -
        </td>
    </tr>
    <tr>
        <td>
            desc
        </td>
        <td>
            Sets a description for your object that can help your differentiate between different objects or can explain what this specific object does. This parameter has no further impact on your design.
        </td>
        <td>
            "Some Text"
        </td>
    </tr>
    <tr>
        <td>
            x
        </td>
        <td>
            Sets the starting x coordinate of your object in pixel. Depending on your anchor and align setting.
        </td>
        <td>
            0
        </td>
    </tr>
    <tr>
        <td>
            y
        </td>
        <td>
            Sets the starting y coordinate of your object in pixel. Depending on your anchor and align setting.
        </td>
        <td>
            0
        </td>
    </tr>
    <tr>
        <td>
            color
        </td>
        <td>
            Sets the text color.
        </td>
        <td>
            #000000
        </td>
    </tr>
    <tr>
        <td>
            text
        </td>
        <td>
            Sets the text to be displayed
        </td>
        <td>
            "Some Text"
        </td>
    </tr>
    <tr>
        <td>
            align
        </td>
        <td>
            This setting defines how the text should be aligned. The available alignments are: left, center, right
        </td>
        <td>
            "center"
        </td>
    </tr>
    <tr>
        <td>
            font
        </td>
        <td>
            Sets the font which is used to display the text
        </td>
        <td>
            "secrcode"
        </td>
    </tr>
    <tr style="color: #FF3000">
        <td>
            font_style
        </td>
        <td>
            Currently usupported
            <br>
            Set the font style if there are multiple style of the fonts available. the font style "bold" or the font "secrcode" will look for the font file "secrcode-bold".
        </td>
        <td>
            null
        </td>
    </tr>
    <tr>
        <td>
            font_size
        </td>
        <td>
            Set a font size
        </td>
        <td>
            50
        </td>
    </tr>
    <tr>
        <td>
            anchor
        </td>
        <td>
            Set the anchor of the text object: lt, rb, mm, ...
        </td>
        <td>
            null
        </td>
    </tr>
    <tr>
        <td>
            spacing
        </td>
        <td>
            Set the space that is used to space lines when there are multiple lines to be displayed
        </td>
        <td>
            15
        </td>
    </tr>
    <tr>
        <td>
            padding
        </td>
        <td>
            -
        </td>
        <td>
            50
        </td>
    </tr>
    <tr>
        <td>
            max_width
        </td>
        <td>
            Set the maximum width for the text. If the line would be too long the programm will do a line break. Set to null to disbale this feature.
        </td>
        <td>
            null
        </td>
    </tr>
    <tr>
        <td>
            stretch_line
        </td>
        <td>
            If enabled the text will be stretched out using spaces between the words to fill out the entire width.
        </td>
        <td>
            false
        </td>
    </tr>
    <tr>
        <td>
            logic
        </td>
        <td>
            Apply logic for to an object. For more information on how logic works look into the logic section.
        </td>
        <td>
            null
        </td>
    </tr>
</table>
