# Overview

The base plugin defines all the data types, widgets, and layouts necessary for FRC use. It does _not_ define any of the
source types, or any special data types or widgets for those source types. Those are handled by the
[NetworkTables](NetworkTables-plugin.md) and [CameraServer ](CameraServer-plugin.md) plugins. This separation of concerns
makes it easier for teams to create plugins for custom source types or protocols (eg HTTP, ZeroMQ) for the FRC data types
without needing a NetworkTables client.

<!-- TODO data types, widgets -->
