# Overview

The camera server plugin provides sources and widgets for viewing camera streams from the `CameraServer` WPILib class.

This plugin depends on the [NetworkTables plugin](NetworkTables-plugin.md) in order to discover the available camera
streams.

# Stream discovery

CameraServer sources are automatically discovered by looking at the `/CameraPublisher` NetworkTable.

```
/CameraPublisher
  /<camera name>
    streams=["url1", "url2", ...]
```

For example, a camera named "Camera" with a server at `roborio-0000-frc.local` would have this table layout:

```
/CameraPublisher
  /Camera
    streams=["mjpeg:http://roborio-0000-frc.local:1181/?action=stream"]
```

This setup will automatically discover all camera streams hosted on a roboRIO by the CameraServer class in WPILib. Any non-WPILib projects that want to have camera streams appear in shuffleboard will have to, at the bare minimum, set the streams entry for the camera server.