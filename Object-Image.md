# Image Object

The image object is used to display images on to your card. This is not limited to locally stored images and allows users to implement images from the web to create dynamic objects.

The image object looks as the following:

```json
{
    "type":             "image",
    "desc":             "Some Image",
    "x":                0,
    "y":                "0%",
    "height":           50,
    "width":            50,
    "anchor":           "lt",
    "image_path":       "data/example/gamecard_simple/icons8-google-scholar-512.png",
    "logic":            null,
    "blend_mode":       "basic",
    "opacity":          1.0,
    "use_alpha":        false,
    "use_alpha_v2":     false,
    "filter":           null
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
            "Some Image"
        </td>
    </tr>
    <tr>
        <td>
            x
        </td>
        <td>
            Sets the x coordinate of your object in pixel. Depending on your anchor setting.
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
            Sets the y coordinate of your object in pixel. Depending on your anchor setting.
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
            50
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
            50
        </td>
    </tr>
    <tr>
        <td>
            anchor
        </td>
        <td>
            Sets the anchor on how the image is being placed. Possible anchors are:
            <br>
            - lt: Left top
            <br>
            - mm: Middle middle
            <br>
            - rb: Right bottom
            <br>
            - rt: Right top
            <br>
            The missing anchor types will be added in the future
        </td>
        <td>
            lt
        </td>
    </tr>
    <tr>
        <td>
            image_path
        </td>
        <td>
            Sets the path to the image which should be displayed. This can also be an url if it is available through a public link.
        </td>
        <td style="width: 50px">
            see json
        </td>
    </tr>
    <tr>
        <td>
            blend_mode
        </td>
        <td>
            Applies a blend mode to the image on how to overlay the image on top of the card.
            <br>
            The current available blend modes are:
            <br>
            - basic: The standard way which will just put the image on the card.
            <br>
            - substract: The image is being substracted from the underlying image with a negative number resulting in the r/g/b value 0.
        </td>
        <td>
            "basic"
        </td>
    </tr>
    <tr style="color: #FF3000">
        <td>
            opacity
        </td>
        <td>
            !! Currently usupported
            <br>
            Sets the opactity of the image.
        </td>
        <td>
            1.0
        </td>
    </tr>
    <tr style="color: #FFF00F">
        <td>
            use_alpha
        </td>
        <td>
            !! Experimental Feature
            <br>
            This parameter implements the alpha feature to ignore the transparent pixels from image formats like png.
        </td>
        <td>
            false
        </td>
    </tr>
    <tr style="color: #FFF00F">
        <td>
            use_alpha_v2
        </td>
        <td>
            !! Experimental Feature
            <br>
            This parameter implements the alpha v2 feature to ignore the transparent pixels from image formats like png. Can only be active while the the "use_alpha" feature is not enabled.
        </td>
        <td>
            false
        </td>
    </tr>
    <tr style="color: #FFF00F">
        <td>
            filter
        </td>
        <td>
            Experimental Feature
            <br>
            Apply a filter to your image. To use multiple filter just insert a comma between them like this: "cut,gradient"
            <br>
            <table>
                <tr>
                    <td>
                        sharpen
                    </td>
                    <td>
                        Apply the sharpen filter
                    </td>
                </tr>
                <tr>
                    <td>
                        detail
                    </td>
                    <td>
                        Apply the detail filter
                    </td>
                </tr>
                <tr>
                    <td>
                        edge
                    </td>
                    <td>
                        Apply the edge filter
                    </td>
                </tr>
                <tr>
                    <td>
                        find_edges
                    </td>
                    <td>
                        Apply the find_edges filter
                    </td>
                </tr>
                <tr>
                    <td>
                        gradient
                    </td>
                    <td>
                        Apply the gradient filter to fade out the image.
                        <br>
                        This fade can be side configured.
                        <br>
                        (Currently only bottom side works)
                    </td>
                </tr>
                <tr>
                    <td>
                        cut
                    </td>
                    <td>
                        Cut off image from one side by x pixels.
                    </td>
                </tr>
            </table>
        </td>
        <td>
            null
        </td>
    </tr>
    <tr style="color: #FFF00F">
        <td>
            filter_config
        </td>
        <td>
            Experimental Feature
            <br>
            Set filter parameters for your selected filters. It is important to set the filter config in the same oder and index as the filters.
            <br>
            For example the filters "cut,gradient" need the filter config like so:
            <br>
            "filter_config": [
                {
                    "side":         "top",
                    "length":       100
                },
                {
                    "direction":    "bottom",
                    "length":       700
                }
            ]
            <br>
            For filters with no config there needs to be an empty index holder if there is any config required filter later in the array. For the filter "sharpen,gradient" the filter config needs to look like this:
            <br>
            "filter_config": [
                {},
                {
                    "direction":    "bottom",
                    "length":       700
                }
            ]
        </td>
        <td>
            null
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
