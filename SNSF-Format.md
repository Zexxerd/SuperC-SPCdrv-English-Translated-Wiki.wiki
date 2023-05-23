# SNSF File Format

The SNSF file is a format for the built-in soundchip of the Super Famicom, proposed by Mr. Caitsith2.
While **SPC files**, which have been the mainstream from the past, are files for purely emulating the SPC700 chip and DSP registers, SNSF files also emulate the 65186 and more.
Therefore, it is possible to play songs from games that:
* Stream sound data to the SPC700 (e.g. Tales of Phantasia).
* Have music controlled by the CPU (65186) instead of the SPC700 (e.g. Mario Paint).
\(However, some games have already been controlled by *Script700* in the extended version of SNESAPU.DLL.\)

## File Format

This format is based on the [PSF\(Portable Sound Format\)](https://en.wikipedia.org/wiki/Portable_Sound_Format).

|bytes|Data|Explanation|
|:--|:--|:--|
|3 bytes|'P' 'S' 'F'|PSF file identifier|
|1 byte |Version|PSF File type. Here SNSF uses 0x23.|
|4 bytes|SRAM size (in bytes)|The size of the SRAM section.|
|4 bytes|Compressed data size (in bytes)|Compressed data area size|
|4 bytes|CRC32|CRC32 of compressed data|
|n bytes|SRAM/SaveState Data|Stores SRAM data or SaveState data|
|n bytes|Compressed SNES file data
|
Something like the Super Nintendo ROM. <br>However,only the music-related parts are extracted in most cases, so strictly speaking it is not the ROM data itself.|
|n bytes|'[' 'T' 'A' 'G' ']'|PSF tag data identifier. Note that the SPF tag data is optional data, so it does not matter.|
|n bytes|Tag data|PSF tag data|

### SRAM data details

This data has nothing to do with SuperC, so it will not be described.
For more information, please see the SNSF data specification.

### Compressed SNES file data details

The compressed data area stores the zlib-compressed data in the following format.

|bytes|Data|Explanation|
|:--|:--|:--|
|4 bytes|SNES offset|Offset value to write data to. Useful when creating data in minisnsf+snsflib format. <br>In the case of snsf single data, there is no problem if 0 is set.|
|4 bytes|Data size|Size of ROM data|
|n bytes|ROM data|ROM data is stored here.|

## Playing SNSF files

Caitsith2's HP distributes SNSF Player, which is a modified version of SNES9X, but the operation is unstable.
For playback, it is recommended to use the snsf9x plugin.

The plug-in is distributed under the name of **snsf9x**, so you should use the [foobar2000 Wiki Uploader](http://foobar2000.xrea.jp/up/).

The distribution location is related to foobar2000, but this plug-in supports Winamp and KbMediaPlayer in addition to foobar2000.

## References

- PSF (Playstation Sound Format) specification v1.4 : http://src.gnu-darwin.org/ports/audio/xmms-sexypsf/work/sexypsf-0.4.8/Docs/psf_format.txt
- SNSF Specifications version 0.03 : http://snsf.caitsith2.net/snsf%20spec.txt

