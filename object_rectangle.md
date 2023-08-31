# Rectangle Object

The rectangle object is used to draw rectangles or squares.

The rectangle object looks as the following:

```json
{
    "type":             "rectangle",
    "desc":             "Some Rectangle",
    "x":                0,
    "y":                "0%",
    "height":           0,
    "width":            "0%",
    "border_radius":    0,
    "color":            "#FFFFFF",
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
            "Some Rectangle"
        </td>
    </tr>
    <tr>
        <td>
            x
        </td>
        <td>
            Sets the top left x coordinate of your object in pixel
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
            Sets the top left y coordinate of your object in pixel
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
            Sets the height of the rectangle in pixel.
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
            Sets the width of the rectangle in pixel.
        </td>
        <td>
            0
        </td>
    </tr>
    <tr>
        <td>
            border_radius
        </td>
        <td>
            Apllies a rounding effect to the edges of the rectangle. Increase it to achieve more round corners.
            <br>
            A too high value can result the rectangle to become a circle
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
            Sets the fill color of the rectangle.
        </td>
        <td>
            #FFFFFF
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
