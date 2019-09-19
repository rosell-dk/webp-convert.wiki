Dear [Host],

I’m eager to use the webp format and tried the webp-convert library for converting images with PHP (https://github.com/rosell-dk/webp-convert/). The library can convert images using multiple methods (imagick extension, gd extension, vips extension, executing cwebp, exectuting imagemagick etc). To be able to convert I need just a single one of these to be properly installed on the server. However, the library tells me that none of them are available.

Can you please provide support for webp conversion with PHP by supporting one of these methods?

Note that it is not enough to have Imagick installed. It must be installed with webp support. The same goes for Gd. Regarding cwebp, the library tries to execute the “cwebp” command, using exec(). cwebp needs to be installed and www-data needs to have permission to execute it.

The developer provided some installation guides on the wiki here: https://github.com/rosell-dk/webp-convert/wiki/Meeting-the-requirements-of-the-converters

PS: The developer tells me that Vips is light on resources, easy to install and does not require special setup to get webp working.