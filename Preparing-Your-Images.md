### Support for the older JSON format for Diva is being deprecated in the next release. We recommend migrating to [IIIF](https://iiif.io).
---

To prepare images for use with Diva, we have written `process.py`, a Python image processing script that streamlines the image conversion and scaling process. You can use it to convert images into JPEG2000 or Pyramid TIFF formats for use with IIP Image Server. The script is located at `build/processing/process.py`.

### Dependencies
To use process.py, you need:
* **Python** (version < 3.0)
* **Kakadu command-line utilities** (to create JPEG2000 images)

You can download this library for free at:
http://www.kakadusoftware.com/index.php?option=com_content&task=view&id=26&Itemid=22 

To convert files to JPEG2000, specify the "-t jpeg" option when running this script or set the image_type parameter to "jpeg" when creating a DivaConverter object. This requires the "kdu_compress" executable included with the Kakadu JPEG2000 library; we assume the location of this executable to be "/usr/local/bin/kdu_compress" unless otherwise specified with the "-k" option.

* **[VIPS](http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS) with the ImageMagick convert utility** (to create TIFF images)

The `vipsCC` Python module is included with an installation of the VIPS image processing suite.

This library can be installed as part of VIPS on Mac OS X with [Homebrew](http://brew.sh/): `brew install vips --with-imagemagick`

### Usage:
Either run it with

    python process.py [options] [input_directory] [output_directory] [data_output_directory]

or chmod it to executable (chmod +x process.py) and run it with

    ./process.py [options] [input_directory] [output_directory] [data_output_directory]

Where `[input_directory]` is your directory of existing images, `[output_directory]` is an existing directory where the script will place the converted images, and `[data_output_directory]` is a directory where the script will place a generated JSON file (named `output_directory.json`) which Diva will use to display the processed images.

Available options are:

    -t, --type=TYPE
    The type of images this script should produce. Options are 'jpeg' or 'tiff'.

    -k KDU_COMPRESS_LOCATION, --kdu-compress-location=KDU_COMPRESS_LOCATION
    The location of the 'kdu_compress' executable provided by the Kakadu JPEG2000 library.

    -i CONVERT_LOCATION, --imagemagick-convert-location=CONVERT_LOCATION
    The location of the 'convert' executable provided by ImageMagick.

    -h, --help
    Display this list of options

You can also use this as a Python module:
```
import process
c = DivaConverter(input_directory, output_directory, data_output_directory)
c.convert()
```

### Converting directly using the utilities

For those interested, it is possible to fine-tune the image processing parameters by manually using image processing utilities. For further details, read on.

#### Pyramid TIFF

To create Pyramid TIFF files we recommend the [VIPS image processing suite](http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS). In our testing it has been the fastest and least memory intensive. The format of the command to convert to Pyramid TIFF
	
    vips im_vips2tiff test.jpg 0001.tif:jpeg:75,tile:256x256,pyramid
		
where `jpeg:75` is the level of compression (other options include `none` and `deflate`, but `jpeg` is recommended as `deflate` might not work with the Python Imaging Library and `none` results in uncompressed images. For more, see the [VIPS manual](http://www.vips.ecs.soton.ac.uk/supported/7.24/doc/html/libvips/index.html).


You can use the `convert` command provided by the [ImageMagick software suite](http://www.imagemagick.org). For example, to convert a `JPEG` image named test.jpg into the pyramid .tif format, you might use the following command:

    convert test.jpg -define tiff:tile-geometry=256x256 -compress jpeg 'ptif:0001.tif'
	
Note that while the output file (`0001.tif` in this case) must have a `.tif` or `.ptif` extension, the rest of the filename can be whatever you wish. For more, see the ImageMagick manual.

#### JPEG2000

We have performed [[extensive testing|JPEG 2000 encoding with Kakadu]] on JPEG2000 images using the [Kakadu](http://www.kakadusoftware.com) tools, specifically `kdu_compress`. This software has hundreds of options for encoding JPEG2000 images, so you should check out `kdu_compress -usage`. 

`process.py` uses a set of options which we have determined are a good tradeoff between quality and filesize (Note the quotation marks around some options are required). 

    kdu_compress -i input_file -o output_file "Clevels=5" "Cblk={64,64}" "Cprecincts={256,256},{256,256},{128,128}" "Creversible=yes" "Cuse_sop=yes" "Corder=LRCP" "ORGgen_plt=yes" "ORGtparts=R" -rate -,1,0.5,0.25