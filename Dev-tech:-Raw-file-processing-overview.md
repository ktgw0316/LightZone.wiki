For those delving into the processing of Raw files by LightZone, here's a top-level overview.
### dcraw
LightZone uses `dcraw` in the following ways:

1. Browser filmstrip: extract thumbnails from Raw files.
1. Browser preview image: convert Raw file to sRGB.
1. Editor: analyze type of Raw file and provide processing coefficients.
1. Editor: extract Raw data (for cameras with standard RGBG, BGRG, GRGB, or GBGR color filter arrays).
1. Editor: convert Raw data into RGB Raw format (for cameras with nonstandard color filter arrays).

Previews and converting require `dcraw` to do a Raw-to-RGB conversion. The other operations merely extract data from the Raw file.

This processing can be found in com.lightcrafts.utils.DCRaw. Parameter lists for `dcraw` currently are:
* extract thumbnail: `dcraw -F <outputfile> -v -e <filename>`
* preview image (if thumbnail smaller than 1024x768): `dcraw -F <outputfile> -v -t 0 -o 1 -w -h <filename>`
* analyze Raw file: `dcraw -v -i -t 0 <filename>`
* analyze secondary images on Fuji SuperCCD Raw file: `dcraw -v -i -s 1 -t 0 <filename>`
* extract Raw data (normal): `dcraw -F <outputfile> -v -j -H 1 -t 0 -d -4 <filename>`
* extract Raw data (SuperCCD second image): `dcraw -F <outputfile> -v -j -H 1 -t 0 -s 1 -d -4 <filename>`
* convert Raw data from 4-color sensor such as GMCY: `dcraw -F <outputfile> -v -f -H 1 -t 0 -o 0 -4 <filename>`
* convert Raw data from non-standard sensor (Fuji, Sigma, etc.): `dcraw -F <outputfile> -v -H 1 -t 0 -o 0 -4 <filename>`

The [[options | http://www.cybercom.net/~dcoffin/dcraw/dcraw.1.html]] that are used:
* **-F <filename>** — LightZone-added option to specify the destination and name of the PPM file. Used by all `dcraw` calls except analyze.
* **-v** — verbose. Used by all `dcraw` calls.
* **-e** — extract thumbnail image. Used by filmstrip thumbnails.
* **-i** — identify Raw files and display salient characteristics. Used by analyze calls.
* **-j** — rotate 45-degree images from Fuji sensors to normal horizontal/vertical. Used by extract calls.
* **-f** — convert non-RGB sensor data to RGB. Used by convert calls from 4-color sensor data.
* **-H 1** — do not clip highlights. Used by extract and convert.
* **-t 0** — do not flip or rotate the image. Used by all calls except filmstrip thumbnails.
* **-s 1** — select second image. Used by analyze and extract for Fuji SuperCCD sensor.
* **-o 1** — convert to sRGB. Used by preview calls.
* **-o 0** — no color space transformation. Used by convert calls.
* **-w** — use camera-specified white balance. Used by preview calls.
* **-d** — output uninterpolated data (not demosaiced). Used by extract calls.
* **-4** — linear 16-bit with no image brightening. Used by extract and convert calls.

### Recognizing Raw files

LightZone generally recognizes Raw files by their file extensions. In some cases, Raw files have extensions shared with other file types, especially TIFFs. In those cases, LightZone will examine the contents of the file to see if it's a known Raw file type.

See the package `com.lightcrafts.image.types`. The class `ImageType` contains the control coding for the recognition, based on a list of classes at the bottom of the file (variable `imageTypesToLoad` in the static block). As each image type class in that list is loaded, it adds its extensions to the list of known processors.

For extensions which aren't always one specific Raw-file type, the image type class for that extension must do "probing". Right now, the only probes are for TIFF files, so the `TIFFImageType` class contains a list of probe classes to call (at the end of the file). There are currently two "probe" classes, one for old Canon Raw files (such as from the original 1D and 1Ds) and one for PhaseOne backs.

### Metadata

Metadata in Raw files is located by the image type class, then processed by classes in the `com.lightcrafts.image.metadata` package.

[Need details.]

### Caching

LightZone caches the results of its Raw-file processing to reduce overhead on future accesses. The extracted or converted Raw data is stored in the `2E` folder in the cache. Thumbnail and preview images are cached in other folders.

**Important:** if bad thumbnails or previews have previously been generated due to (typically) lack of support in the earlier version of `dcraw`, it's necessary to delete them from the cache in order to get new versions once the problem has been corrected. The same is true of the Raw image for editing, when the camera uses a sensor that's not a standard RGB-square structure.