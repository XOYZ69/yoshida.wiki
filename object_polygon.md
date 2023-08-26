# Polygon Object

The polygon object is used to draw all kinds of polygons that contain at least 2 points.

The polygon object looks as the following:

```json
{
    "type":             "polygon",
    "desc":             "Some Polygon",
    "xy_sequence":      [
        0,0,
        100,100,
        0,100,
        0,0
    ],
    "outline_color":    "#00FF00",
    "outline_width":    5,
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
            "Some Polygon"
        </td>
    </tr>
    <tr>
        <td>
            xy_sequence
        </td>
        <td>
            Contains an array of the point locations to where the polygon is drawn. The sequence is in the following format: [x1, y1, x2, y2, x3, y3, ...]
            <br>
            To make the polygon a closed object set the last point the same as the first point. Otherwise it might result in weird looking shapes.
        </td>
        <td>
            [
                0,0,
                100,100,
                0,100,
                0,0
            ]
        </td>
    </tr>
    <tr>
        <td>
            outline_color
        </td>
        <td>
            Sets the outline color of the polygon.
        </td>
        <td>
            #00FF00
        </td>
    </tr>
    <tr>
        <td>
            outline_width
        </td>
        <td>
            Sets the width of the outline. Apply 0 to disable the outline
        </td>
        <td>
            5
        </td>
    </tr>
    <tr>
        <td>
            color
        </td>
        <td>
            Sets the fill color of the polygon.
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
