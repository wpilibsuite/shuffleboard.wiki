# Application preferences

### Theme

Sets the UI theme of the dashboard. The two themes bundled with the dashboard -- `Material Light` and `Material Dark` --
will appear, as well as all themes provided by loaded plugins.

### Default tile size

The default tile size that new tabs should use. Existing tabs are unaffected when this value is changed. The default value is 128 pixels.

# NetworkTables

### Server

This sets the NetworkTable server to connect to. This will accept team numbers (if connecting to an FRC robot, use this)
or an explicit server; for example, if a server is running locally (eg OutlineViewer), this can be set to `localhost` to
connect. Any valid IPv4 address can be used.


# Tab preferences

### Title

The title of the tab. This can also be changed by double-clicking on the tab itself.

### Auto populate

This lets the tab be auto-populated by the application with widgets and layouts for discovered sources.

### Source prefix

Sources whose names or IDs starting with this string will be auto-populated into this tab, if [enabled](#auto-populate).
IDs are typically the name of the source, prefixed by the protocol for that type of source, following URI-like formatting.

For example, if a tab should be auto-populated with all sources under "SmartDashboard" the source prefix should be set
to `SmartDashboard/`. If it should only be populated with NetworkTable sources, that should being with
`network_table://`, the protocol for that type of source. Put together, that would look like
`network_table://SmartDashboard/`

### Tile size

The size of the tiles in this tab. The initial value is the application-wide [default tile size](#default-tile-size).

### Show grid

Shows or hides a backing grid pattern to help determining tile sizes and locations. The default setting is to be visible.

### Horizontal spacing

The horizontal spacing between tiles. The default value is 16 pixels, but can be adjusted as desired.

### Vertical spacing

The vertical spacing between tiles. The default value is 16 pixels.
