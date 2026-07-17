# JPEG XL & ISO BMFF test fixtures

A small set of **synthetic** JPEG XL, MP4 and QuickTime files with known ground
truth (dimensions, bit depth, channels, colour encoding, animation, box layout).
Built for the JPEG XL / ISO BMFF parsers in
[getID3](https://github.com/JamesHeinrich/getID3) (issue
[#492](https://github.com/JamesHeinrich/getID3/issues/492)); published here
because verified JXL test files are scarce.

Everything is generated from noise rasters, a test video pattern, and made-up
Exif/XMP — no third-party or copyrighted content. Values below were confirmed
with `jxlinfo -v`. The `+noise` content stops the images compressing below 128
bytes, which trips some metadata scanners' end-of-file seek.

## License

Released into the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). No attribution
required.

## Tooling

`cjxl` / `jxlinfo` 0.12.0 (libjxl) · ImageMagick 7 (`magick`) · exiftool 13 ·
ffmpeg 8.

## JPEG XL

| File | Dimensions | Bits | Alpha | Form | Notable boxes |
|------|-----------|------|-------|------|---------------|
| [`jxl-640x480-rgb.jxl`](jxl-640x480-rgb.jxl)               | 640×480 | 16 | no  | bare codestream (`FF 0A`) | — |
| [`jxl-200x100-rgba.jxl`](jxl-200x100-rgba.jxl)             | 200×100 | 8  | yes | bare codestream (`FF 0A`) | — |
| [`jxl-container-320x240.jxl`](jxl-container-320x240.jxl)   | 320×240 | 16 | no  | ISO BMFF container | `JXL `,`ftyp`,`jxlc` |
| [`jxl-progressive-320x240.jxl`](jxl-progressive-320x240.jxl)| 320×240 | 16 | no  | ISO BMFF container | `JXL `,`ftyp`,`jxlc` |
| [`jxl-exif-xmp-160x90.jxl`](jxl-exif-xmp-160x90.jxl)       | 160×90  | 8  | no  | ISO BMFF container | `jxlp`, `Exif`, `xml ` (XMP) |
| [`jxl-animated.jxl`](jxl-animated.jxl)                     | 200×150 | 8  | no  | bare codestream (`FF 0A`) | animation (tps 100/1, infinite loop) |
| [`jxl-p3.jxl`](jxl-p3.jxl)                                 | 200×150 | 16 | no  | bare codestream (`FF 0A`) | colour: Display P3 primaries |
| [`jxl-customcolor.jxl`](jxl-customcolor.jxl)              | 200×150 | 16 | no  | bare codestream (`FF 0A`) | colour: custom primaries + gamma transfer |

```sh
# bare codestreams
magick -size 640x480 xc: +noise Random src.png
cjxl src.png jxl-640x480-rgb.jxl -q 90
magick -size 200x100 xc:none -fill 'rgba(255,0,0,0.5)' -draw 'rectangle 10,10 150,80' src.png
cjxl src.png jxl-200x100-rgba.jxl -q 90

# ISO BMFF containers (single jxlc codestream box; -p = progressive)
magick -size 320x240 xc: +noise Random src.png
cjxl src.png jxl-container-320x240.jxl -q 85 --container=1
cjxl src.png jxl-progressive-320x240.jxl -q 85 -p --container=1

# container with Exif + XMP: lossless JPEG transcode yields a jxlp codestream;
# --compress_boxes=0 keeps Exif/xml readable instead of Brotli-compressed brob
magick -size 160x90 xc: +noise Random src.jpg
exiftool -overwrite_original -Artist='getID3 Test' -XMP:Title='JXL Test Title' src.jpg
cjxl src.jpg jxl-exif-xmp-160x90.jxl --container=1 --compress_boxes=0

# animation: three noisy frames -> lossless animation (GIF input defaults to lossless)
magick -delay 20 \( -size 200x150 xc: +noise Random \) \( -size 200x150 xc: +noise Random \) \
                 \( -size 200x150 xc: +noise Random \) -loop 3 anim.gif
cjxl anim.gif jxl-animated.jxl

# colour: an embedded ICC profile maps to codestream colour fields. Display P3
# -> enum primaries P3; Generic RGB (no enum) -> custom primaries + gamma transfer
magick -size 200x150 xc: +noise Random -profile 'Display P3.icc' p3.png
cjxl p3.png jxl-p3.jxl -q 90
magick -size 200x150 xc: +noise Random -profile 'Generic RGB Profile.icc' wide.png
cjxl wide.png jxl-customcolor.jxl -q 90
```

## QuickTime / MP4

| File | Container | Notes |
|------|-----------|-------|
| [`mp4-h264-aac.mp4`](mp4-h264-aac.mp4) | MP4 (`ftyp` brand `isom`) | 320×240 H.264 + AAC, title/artist metadata, `+faststart` |
| [`mov-h264.mov`](mov-h264.mov)         | QuickTime (`ftyp` brand `qt  `) | 160×120 H.264, video only |

```sh
ffmpeg -f lavfi -i testsrc=size=320x240:rate=15:duration=1 \
       -f lavfi -i sine=frequency=440:duration=1 \
       -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart \
       -metadata title='getID3 QT Test' -metadata artist='Tester' mp4-h264-aac.mp4

ffmpeg -f lavfi -i testsrc=size=160x120:rate=15:duration=1 \
       -c:v libx264 -pix_fmt yuv420p mov-h264.mov
```
