## system.config.json

_This is the main configuration file. All settings you can find here will affect every aspect of Yoshida.Be careful with what you change and revert to the latest release if you ever encounter problems._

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
        <td>
            Available since/in
        </td>
    </tr>
    <tr>
        <td style="font-weight: bold">
            object_move_pixel_to_range
        </td>
        <td>
            Every object, which will trigger an OutOfBounds error by having pixels outside of the card frame...
            <br>
            <br>
            true: ...will be moved to the center by...
            <br>
            <br>
            false: ...will be cut off by...
            <br>
            <br>
            ...the exact amount needed to supress the exception.
        </td>
        <td>
            false
        </td>
        <td>
            Issue 13: 29.09.2023
        </td>
    </tr>
    <tr>
        <td style="font-weight: bold">
            yoshida_folder_structure
        </td>
        <td>
            Contains the system specific folder structure. If you want to store anything off side (like on a cloud storage) you can change the paths to your folders here.
            <br>
            <br>
            Please do keep in mind any changes to this are available but do not automatically tranfer the base data from Yoshida over. Any card design which can't find a font will throw an error.
        </td>
        <td>
            templates: "data/object_templates/",
            <br>
            <br>
            card_designs: "data/card_designs/",
            <br>
            <br>
            fonts: "data/fonts/"
        </td>
        <td>
            Issue 13: 29.09.2023
        </td>
    </tr>
</table>