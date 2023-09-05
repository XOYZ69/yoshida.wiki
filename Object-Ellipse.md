# Ellipse Object

The ellipse object is used to draw ellipses or circles. For circles just set x & y to the same amount.

The ellipse object looks as the following:

```json
{
    "type":             "ellipse",
    "desc":             "Some Ellipse",
    "x":                0,
    "y":                0,
    "height":           0,
    "width":            0,
    "color":            "#000000",
    "logic":            null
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
            "Some Ellipse"
        </td>
    </tr>
    <tr>
        <td>
            x
        </td>
        <td>
            Sets the center x coordinate of your object in pixel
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
            Sets the center y coordinate of your object in pixel
        </td>
        <td>
            0
        </td>
    </tr>
    <tr>
        <td>
            height
        </td>
        <td>
            Sets the height of the ellipse in pixel.
        </td>
        <td>
            0
        </td>
    </tr>
    <tr>
        <td>
            width
        </td>
        <td>
            Sets the width of the ellipse in pixel.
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
            Sets the fill color of the ellipse.
        </td>
        <td>
            #000000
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
