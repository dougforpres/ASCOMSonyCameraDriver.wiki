### FYI: Windows Security Popup

Because the driver isn't signed, Windows will probably pop up a warning box.
There is a "Run Anyway" button you can click, but it doesn't show up until you click the "Show Details" button in the warning dialog.

(Sorry I'm a bit vague on the labels for the buttons but Windows has only ever asked me once and I never thought to grab a screen-shot)

## Installer

The installer is currently stored in my Google Drive or Microsoft OneDrive:

|Version Number|32-bit apps|64-bit apps|Download Link|Change Log|Windows Version|Notes|
|--------------|:---------:|:---------:|-------------|----------|---------------|-----|
|1.0.0.24      |⚫|⚫|[MS OneDrive v1.0.0.24](https://1drv.ms/u/s!Aj9wscZtY65oojd7FryJKDbpuWz6?e=1TcE7z)|[1.0.0.24](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10024)|For 64-bit Windows only| |
|1.0.0.26      |⚫|⚫|[MS OneDrive v1.0.0.26](https://1drv.ms/u/s!Aj9wscZtY65oojxx1yjBuoe23vWr?e=pbAlWX)|[1.0.0.26](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10026)|For both 32 and 64-bit Windows|1. Re-run SonyCameraInfo.exe, 2. See note about vs redistributables|

⚪ Not Supported ⚫ Supported

### Upgrading from the older (1.0.0.16 and prior) 32-bit only driver to the new 32/64-bit version.
If this is the first time installing the 32/64-bit version after you have previously installed the 32-bit driver, there are a couple of manual steps you need to perform in order to avoid "weirdness".


* The 32/64-bit driver is usually installed to `C:\Program Files\Common Files\ASCOM\Camera`
* The support DLL's are NO LONGER installed there, they're installed in the Windows 32/64 bit system directories
* After running the new installer, please go to `C:\Program Files (x86)\Common Files\ASCOM\Camera` (note the "(x86)" part) and remove any of the following files that you see there:
   - `SonyMTPCamera.dll`
   - `turbojpeg.dll`
   - `libraw.dll`

(if those files are not removed, there is a good chance the 64-bit version won't work and you'll get N.I.N.A's pretty red error boxes)

### Note 1: Re-run SonyCameraInfo.exe
If the Notes next to a version say to re-run SonyCameraInfo.exe, please do so.  This is because the driver needs to get more detail from the camera in order to work best.  See the instructions under "If you don't have a supported camera model".

*Please send the reported info to me.  This will allow me to incorporate the data into the driver for future versions/users*

#### Needed for 1.0.0.24
- Supports cropping the full sensor image to the advertised image size.  In order to do this it needs to take another test shot.

#### Needed for 1.0.0.26
- Supports scanning the available exposure times so that the driver _can_ use the built-in exposure settings for very fast shots (like Bias/Flats) which allows much more accurate timing.
- Supports scanning the available ISO values so that the driver _can_ allow an application to change the ISO/Gain value.

### Note 2: Visual Studio (VS) Redistributables
The latest versions (1.0.0.24 and on) include a new (actually quite old) USB driver that Sony use for their camera SDK.  Although I do not use it at present, the support files are installed in preparation.

If you get an error reporting that `MSVCP120.dll` is missing when running `SonyCameraInfo.exe` or your Astro app suddenly says it cannot load the driver after upgrading, you may be missing a couple of Microsoft-provided updates.

These updates can be downloaded from Microsoft at the link below.

https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0

Be sure to download and install _BOTH_ the `x86` and `x64` versions of the "2015, 2017 and 2019 redistributable files" (vc_redist.x86.exe, and vc_redist.x64.exe).  After they're installed, the driver and `SonyCameraInfo.exe` should work properly.

Once the installer has been updated to include these automatically I'll update these instructions.

## Issues?
If you have any issues, please report them to me, I can't fix what I don't know about.

## If you have a supported Camera Model
1. Ensure your camera is "ready" to be connected to (connect USB, etc).  Basically go thru the steps you normally would to have it work with Imaging Edge Remote (but don't run Remote)
2. Run your favorite ASCOM enabled software and go to the camera setup screen.
3. Choose "Sony Mirrorless Camera" from the "ASCOM Camera Chooser" dialog and hit the "Properties..." button.
4. If your camera is found, it'll appear in the "Camera" list.  Select it.
5. Choose the "Personality" of the app you're running.  Currently, this is one of "APT", "N.I.N.A", or "SharpCap".  The personality changes the way the driver responds to the application slightly and may limit some of your choices (for example, APT supports both RGB and RAW images, SharpCap supports BGR and RAW, and NINA only supports RAW).
6. Choose whether you want to use the camera's LiveView mode for preview images (if you leave the box unchecked the camera will take real photos)
7. Choose whether you want to save the files downloaded by the camera "untouched" on your hard-drive.  (you'll need to select a directory/location to save them)

The content on the right-hand-side is for diagnostics and only shows up when the driver is connected to the camera.
The "Diagnostics" checkbox enables ASCOM logging for the ASCOM part of the driver.  It is normal to leave this OFF.  If I need this information I'll ask you to enable it.

## If you don't have a supported Camera Model
Download and install the driver as per above.

1. Ensure your camera is "ready" to be connected to (connect USB, etc). Basically go thru the steps you normally would to have it work with Imaging Edge Remote (but don't run Remote)
1. In the "Search" box next to the Windows "Start" button, type "cmd" and press enter.
2. Navigate to the folder that contains this driver - for a default install this should be "c:\Program Files\Common Files\ASCOM\Camera\"
3. Run the "SonyCameraInfo" utility

If the camera is found, the utility will try to take two photos:
* First it will try to use the "LiveView" feature to take a quick preview - depending on the camera that may or may not work
* Second it will try to take a normal photo - it may ask you to adjust settings on the camera

The purpose of these tests is to determine how big your camera sensor is (this info is needed by the ASCOM driver)

When I get the information I'll update the driver to add support for the camera and publish a new version.

### Examples:
Example 1 - Running the utility with no camera connected (or at least detected)

    C:\Users\YourNameHere>cd "\Program Files\Common Files\ASCOM\Camera"
    C:\Program Files\Common Files\ASCOM\Camera>SonyCameraInfo.exe
    Sony Camera Info
    ~~~~~~~~~~~~~~~~

    Enumerating connected devices...0 portable devices found
    C:\Program Files\Common Files\ASCOM\Camera>

Example 2 - Running the utility with a _known_ camera model connected

    C:\Users\YourNameHere>cd "\Program Files\Common Files\ASCOM\Camera"
    C:\Program Files\Common Files\ASCOM\Camera>SonyCameraInfo.exe
    Sony Camera Info
    ~~~~~~~~~~~~~~~~

    Enumerating connected devices...1 portable devices found

    --------------------------------------
    Device #1
      Manufacturer: Sony Corp.
      Model:        ILCE-6400
      Connection:   Connected
      Get Info:
       Manufacturer:                     Sony Corp.
       Model:                            ILCE-6400
       Device Path:                      Sony Corporation\ILCE-6400
       Preview image width:              1024px
       Preview image height:             680px
       Full-size image width:            6024px
       Full-size image height:           4024px
       Full-size image width (Cropped):  6000px
       Full-size image height (Cropped): 4000px

    C:\Program Files\Common Files\ASCOM\Camera>

Example 3 - Running the utility with a _new_ (unknown) camera model connected

    C:\Users\YourNameHere>cd "\Program Files\Common Files\ASCOM\Camera"
    C:\Program Files\Common Files\ASCOM\Camera>SonyCameraInfo.exe
    Sony Camera Info
    ~~~~~~~~~~~~~~~~

    Enumerating connected devices...1 portable devices found

    --------------------------------------
    Device #1
      Manufacturer: Sony Corporation
      Model:        ILCE-7RM4
      Connection:   Connected
      Get Info:     Currently unknown device:  - attempt to determine image resolution...
        Shutter speed set to: 1/60"
        Storage mode set to:  RAW
        Asking camera to take test shots (1 x preview, 1 x full-resolution)...

      Please email the following info to: retrodotkiwi@gmail.com

       Manufacturer:                     Sony Corp.
       Model:                            ILCE-6400
       Device Path:                      Sony Corporation\ILCE-6400
       Preview image width:              1024px
       Preview image height:             680px
       Full-size image width:            6024px
       Full-size image height:           4024px
       Full-size image width (Cropped):  6000px
       Full-size image height (Cropped): 4000px

    C:\Program Files\Common Files\ASCOM\Camera>