The driver behaves slightly differently depending on the Astrophotography software you have selected.  This is mainly because ASCOM is a (let's call it) _flexible_ standard that allows different software to make assumptions.  For example, when returning an RGB image, the ASCOM Specification doesn't actually dictate the order of the R, G, and B channels.  So each software vendor can do what they feel is right.  APT assumes the image pixel order is RGB.  SmartCap assumes the order is BGR.  Because of this the driver allows you to specify the "Personality" of the software you're working with.

Below are some things that might help:

# General
## Image Quality
Best image quality is RAW - this is called "RGGB" in the driver setup.

## Saving the raw files received from camera
If your workflow doesn't yet include processing FIT files, you can have the driver save the raw received files to a folder on your computer.

## Camera Settings
Unless you really need them, set your camera to only download RAW files to your computer (most will still allow RAW + JPEG to be saved to memory card if you have that option enabled).  Downloading both ARW and JPEG will take a little extra time.

***

# Astro Photography Tool (APT)
## LiveView
The ability to support Sony LiveView was added in APT 3.82.  You need to enable "LiveView Automation" checkbox in APT for it to work properly.  From 3.84, the "LiveView Automation" checkbox is optional.

## RAW Previews too Green
By default, APT debayers the RAW files using it's default Gamma of 1.000.  To have the images correctly colored you need to go to APT settings screen for CCD camera and set the Red and Blue Gamma values to 1.500.  (Thanks to Yoddha of APT for pointing this setting out!)

***

# N.I.N.A (32-bit)
## LiveView
Although you can set readout mode to "Fast Readout" (which enables camera LiveView) the NINA software is expecting a RAW file and errors when it gets an RGB image.  In the future it may be possible to create a fake RAW image from the RGB data.