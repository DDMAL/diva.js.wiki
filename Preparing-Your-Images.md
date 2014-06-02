> **This documentation is outdated and in need of review.**

# Processing Utilities

## process.py

`process.py` is a custom image processing script written to streamline the image conversion and scaling process. It is located in `build/processing/process.py`.

Usage:

    python process.py [OPTIONS] input_directory [output_directory]

Where options can be:

    -t --type         The type of images this script should produce. Options are 'jpeg' or 'tiff'.
    -r --resize       Resizes all images so that they have the same number of zoom levels (Default: False)
    -q --quality      JPEG Image Quality level for vips (0-100, Default: 75)
    -s --tilesize     Pyramid TIFF tile size (Default: 256 pixels)
    -m --compression  The type of compression to use. Choose jpeg, none, or deflate (Default: jpeg)

Uses the VIPS Python module exclusively for processing to Pyramid TIFF files.

## JPEG2000 (process_jp2.py)

Usage:

```
    python process_jp2.py input_directory output_directory
```

Uses the `kdu_compress` utility to compress to JPEG2000. All images are first passed through the ImageMagick `convert` utility to convert them to lossless TIFF.

# Image Processing
> ** Old section, refactoring **

## Pyramid TIFF

To create Pyramid TIFF files we recommend the [VIPS image processing suite](http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS). In our testing it has been the fastest and least memory intensive. The format of the command to convert to Pyramid TIFF
	
		vips im_vips2tiff test.jpg 0001.tif:jpeg:75,tile:256x256,pyramid
		
where `jpeg:75` is the level of compression (other options include `none` and `deflate`, but `jpeg` is recommended as `deflate` might not work with the Python Imaging Library and `none` results in uncompressed images. For more, see the VIPS manual (link?).


You can use the `convert` command provided by the [ImageMagick software suite](http://www.imagemagick.org). For example, to convert a `JPEG` image named test.jpg into the pyramid .tif format, you might use the following command:

		convert test.jpg -define tiff:tile-geometry=256x256 -compress jpeg 'ptif:0001.tif'
	
Note that while the output file (`0001.tif` in this case) must have a `.tif` or `.ptif` extension, the rest of the filename can be whatever you wish. For more, see the ImageMagick manual.

## JPEG2000

We have performed [[extensive testing|JPEG 2000 encoding with Kakadu]] on JPEG2000 images using the [Kakadu](http://www.kakadusoftware.com) tools, specifically `kdu_compress`. This software has hundreds of options for encoding JPEG2000 images, so you should check out the `kdu_compress -usage`. 

Our `process_jp2.py` script uses a set of options which we have determined are a good tradeoff between quality and filesize (Note the quotation marks around some options are required). 

     kdu_compress -i input_file -o output_file "Clevels=5" "Cblk={64,64}" "Cprecincts={256,256},{256,256},{128,128}" "Creversible=yes" "Cuse_sop=yes" "Corder=LRCP" "ORGgen_plt=yes" "ORGtparts=R" -rate -,1,0.5,0.25
