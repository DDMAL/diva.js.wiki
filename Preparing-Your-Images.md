> **This documentation is outdated and in need of review.**

# Processing Utilities

## process.py

`process.py` is a Python image processing script written to streamline the image conversion and scaling process. You can use it to convert images into JPEG2000 or Pyramid TIFF formats. The script is located at `build/processing/process.py`.

### Dependencies
To run process.py, you need:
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
    python process.py [input_directory] [output_directory] [data_output_directory]
or chmod it to executable (chmod +x process.py) and run it with
    ./process.py [input_directory] [output_directory] [data_output_directory]

Where options can be:
    -t, --type=TYPE
     The type of images this script should produce. Options are 'jpeg' or 'tiff'.

    -k KDU_COMPRESS_LOCATION, --kdu-compress-location=KDU_COMPRESS_LOCATION
    The location of the 'kdu_compress' executable provided by the Kakadu JPEG2000 library.

    -i CONVERT_LOCATION, --imagemagick-convert-location=CONVERT_LOCATION
    The location of the 'convert' executable provided by ImageMagick.

    -h, --help
    Display this list of options

Uses the VIPS Python module exclusively for processing to Pyramid TIFF files.

## Converting to JPEG2000

    python process.py -t jpeg [ADDITIONAL OPTIONS] input_directory [output_directory]

Uses the `kdu_compress` utility to compress to JPEG2000. All images are first passed through the ImageMagick `convert` utility to convert them to lossless TIFF.

### Details of the JPEG2000 Processing Procedure

We have performed [[extensive testing|JPEG 2000 encoding with Kakadu]] on JPEG2000 images using the [Kakadu](http://www.kakadusoftware.com) tools, specifically `kdu_compress`. This software has hundreds of options for encoding JPEG2000 images, so you should check out the `kdu_compress -usage`. 

Our `process_jp2.py` script uses a set of options which we have determined are a good tradeoff between quality and filesize (Note the quotation marks around some options are required). 

     kdu_compress -i input_file -o output_file "Clevels=5" "Cblk={64,64}" "Cprecincts={256,256},{256,256},{128,128}" "Creversible=yes" "Cuse_sop=yes" "Corder=LRCP" "ORGgen_plt=yes" "ORGtparts=R" -rate -,1,0.5,0.25

## Pyramid TIFF

To create Pyramid TIFF files we recommend the [VIPS image processing suite](http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS). In our testing it has been the fastest and least memory intensive. The format of the command to convert to Pyramid TIFF
	
		vips im_vips2tiff test.jpg 0001.tif:jpeg:75,tile:256x256,pyramid
		
where `jpeg:75` is the level of compression (other options include `none` and `deflate`, but `jpeg` is recommended as `deflate` might not work with the Python Imaging Library and `none` results in uncompressed images. For more, see the VIPS manual (link?).


You can use the `convert` command provided by the [ImageMagick software suite](http://www.imagemagick.org). For example, to convert a `JPEG` image named test.jpg into the pyramid .tif format, you might use the following command:

		convert test.jpg -define tiff:tile-geometry=256x256 -compress jpeg 'ptif:0001.tif'
	
Note that while the output file (`0001.tif` in this case) must have a `.tif` or `.ptif` extension, the rest of the filename can be whatever you wish. For more, see the ImageMagick manual.