### FYI: Windows Security Popup

Because the driver isn't signed, Windows will probably pop up a warning box.
There is a "Run Anyway" button you can click, but it doesn't show up until you click the "Show Details" button in the warning dialog.

(Sorry I'm a bit vague on the labels for the buttons but Windows has only ever asked me once and I never thought to grab a screen-shot)

## Installer

The installer is currently stored in my Google Drive or Microsoft OneDrive:

|Version Number |32-bit apps|64-bit apps|Download Link|Change Log|Windows Version|Notes|
|---------------|:---------:|:---------:|-------------|----------|---------------|-----|
|1.0.0.24       |⚫|⚫|[MS OneDrive v1.0.0.24](https://1drv.ms/u/s!Aj9wscZtY65oojd7FryJKDbpuWz6?e=1TcE7z)|[1.0.0.24](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10024)|For 64-bit Windows only| |
|1.0.0.29       |⚫|⚫|[MS OneDrive v1.0.0.29](https://1drv.ms/u/s!Aj9wscZtY65ookE5Z7Oj608J1MCT?e=dYIwMu)|[1.0.0.29](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10029)|For both 32 and 64-bit Windows|See note about VS Redistributables|
|1.0.0.30       |⚫|⚫|[MS OneDrive v1.0.0.30](https://1drv.ms/u/s!Aj9wscZtY65oow1UoBABMYYl36lI?e=u2zO9T)|[1.0.0.30](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10030)|For both 32 and 64-bit Windows| |
|1.0.0.33       |⚫|⚫|[MS OneDrive v1.0.0.33](https://1drv.ms/u/s!Aj9wscZtY65ooyGFfYJ4rj1DF4Zt?e=tdgadE)|[1.0.0.33](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10033)|For Both 32 and 64-bit Windows|Released: April 2, 2022|
|1.0.0.36       |⚫|⚫|[MS OneDrive v1.0.0.36](https://1drv.ms/u/s!Aj9wscZtY65ooybhc4lR2JkKEAdh?e=ImqQNH)|[1.0.0.36](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10036)|For Both 32 and 64-bit Windows|Released: July 9, 2022|
|1.0.0.37       |⚫|⚫|[MS OneDrive v1.0.0.37](https://1drv.ms/u/s!Aj9wscZtY65ooyda8A3NxzKrtkQE?e=FMeoyN)|[1.0.0.37](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10037)|For Both 32 and 64-bit Windows|Released: Dec 24, 2022|
|1.0.0.38       |⚫|⚫|[MS OneDrive v1.0.0.38](https://1drv.ms/u/s!Aj9wscZtY65ooynOGvqecHKDvn3g?e=jL5Nfa)|[1.0.0.38](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10038)|For Both 32 and 64-bit Windows|Includes libraw 0.21.0, Released: Dec 26, 2022|
|1.0.0.40       |⚫|⚫|[MS OneDrive v1.0.0.40](https://1drv.ms/u/s!Aj9wscZtY65ooyrxPORdb4rY-2Cg?e=IjKKOg)|[1.0.0.40](https://github.com/dougforpres/SonyCamera/blob/master/ChangeLog.md#10040)|For Both 32 and 64-bit Windows|Released: Dec 29, 2022|

⚪ Not Supported ⚫ Supported

## Important Note about included libraw DLL
Prior to v1.0.0.38 I included an older pre-built version of libraw.  This version often required an additional installation of VS2013 runtime libraries.

With v1.0.0.38 I have built new 32 and 64-bit DLL's based on the libraw 0.21.0 source released on December 18, 2022.  _This version does not require the older VS2013 runtime to be installed, so should cause less problems with installation_.

It is also possible that it may support the newer uncompressed ARW files (if someone could let me know that would be great)
The newer libraw has been lightly tested with my a6400 camera.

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
If you have problems loading the driver (errors indicating it cannot be loaded, or that `MSVSP120.dll` is missing) it could be because some Visual C++ files need to be installed.  They are not currently included in the installer.  See the following section from the Troubleshooting page.

[Troubleshooting: If the driver won't load](https://github.com/dougforpres/ASCOMSonyCameraDriver/wiki/Troubleshooting#driver-wont-load).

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