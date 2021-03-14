| Model     | Name                | Supported | Supports LiveView | Driver | Notes |
|-----------|---------------------|:---------:|:-----------------:|--------|-------|
|DSC-RX10M4 | Sony DSC RX10 Mk IV | ⚫ | ⚪ | MTP | (coming soon) |
|ILCE-5000  | Sony α5000          | ⚫ | ⚪ | MTP | |
|ILCE-5100  | Sony α5100          | ⚫ | ⚪ | MTP | |
|ILCE-6000  | Sony α6000          | ⚫ | ⚪ | MTP | |
|ILCE-6100  | Sony α6100          | ⚫ | ⚫ | MTP | (coming soon) |
|ILCE-6300  | Sony α6300          | ⚫ | ⚫ | MTP | |
|ILCE-6400  | Sony α6400          | ⚫ | ⚫ | MTP | |
|ILCE-6500  | Sony α6500          | ⚫ | ⚫ | MTP | |
|ILCE-6600  | Sony α6600          | ⚫ | ⚫ | MTP | |
|ILCE-7     | Sony α7             | ⚫ | ⚪ | MTP | |
|ILCE-7M2   | Sony α7 Mk II       | ⚫ | ⚫ | MTP | |
|ILCE-7M3   | Sony α7 Mk III      | ⚫ | ⚫ | MTP | |
|ILCE-7R    | Sony α7R            | ⚫ | ⚫ | MTP | |
|ILCE-7RM2  | Sony α7R Mk II      | ⚫ | ⚫ | MTP | |
|ILCE-7RM3  | Sony α7R Mk III     | ⚫ | ⚫ | MTP | |
|ILCE-7RM4  | Sony α7R Mk IV      | ⚫ | ⚫ | MTP/libusbK | |
|ILCE-7S    | Sony α7S            | ⚫ | ⚫ | MTP | |
|ILCE-7SM2  | Sony α7S Mk II      | ⚫ | ⚫ | MTP | |
|ILCE-7SM3  | Sony α7S Mk III     | ⚫ | ⚫ | MTP/libusbK | (coming soon) |
|ILCA-77M2  | Sony α77 Mk II      | ⚫ | ⚫ | MTP | |
|ILCA-99M2  | Sony α99 Mk II      | ⚫ | ⚫ | MTP | |
|SLT-A58    | Sony SLT-A58        | ⚫ | ⚪ | MTP | |
|           | Your Camera Here    | ? | ? | |

⚪ Not Supported
⚫ Supported

Prior to the September 7, 2020 version of the driver, LiveView would not work on a6300/a6500.

LiveView on all currently supported cameras returns a 1024x680 preview image that mirrors what is shown on the camera LCD/Viewfinder (without overlays), so is useful especially when using focus-assist.  The preview is small enough that applications like APT can update the image multiple times a second.

If your camera is not listed but works with the Sony Imaging Edge Remote software over a USB connection, we should be able to add it here.  See the [[Installation|Installation]] page for how to get the info needed.

Newer Sony models seem to have switched to using libusbK as the native driver in Windows.  The Mirrorless driver will soon have support for these libusbK mode connections.