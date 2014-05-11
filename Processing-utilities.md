> **This documentation is outdated and in need of review.**

Pyramid TIFF (process.py)
-------------------------

Usage:

```
     python process.py [OPTIONS] input_directory [output_directory]
```

Where options can be:

```
    -r --resize   Resizes all images so that they have the same number of zoom levels (Default: False)
    -q --quality  JPEG Image Quality level for vips (0-100, Default: 75)
    -s --tilesize Pyramid TIFF tile size (Default: 256)
    -m --compression  The type of compression to use. Choose jpeg, none, or deflate (Default: jpeg)
```

Uses the VIPS Python module exclusively for processing to Pyramid TIFF files.

JPEG2000 (process_jp2.py)
-------------------------

Usage:

```
    python process_jp2.py input_directory output_directory
```

Uses the `kdu_compress` utility to compress to JPEG2000. All images are first passed through the ImageMagick `convert` utility to convert them to lossless TIFF.