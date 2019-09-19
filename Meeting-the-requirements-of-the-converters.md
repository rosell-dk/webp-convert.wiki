The converters have different server requirements.

- *gd* requires the Gd extension, compiled with webp support
- *imagick* requires the Imagick extension, compiled with webp support
- *gmagick* requires the Gmagick extension, compiled with webp support
- *cwebp* requires that the webserver is allowed to execute either the precompiled cwebp binary or a cwebp binary located in a typical system location

## If you are on a shared host, 
On shared hosts, there might be a control panel, where you can turn extensions on. Otherwise, try contacting the host. Some are actually helpful. Please share any relevant knowledge on this wiki :)

Here is a template letter for shared hosts:

Dear [Host],

I’m eager to use the webp format and tried the webp-convert library for converting images with PHP (https://github.com/rosell-dk/webp-convert/). The library can convert images using multiple methods (imagick extension, gd extension, vips extension, executing cwebp, exectuting imagemagick etc). To be able to convert I need just a single one of these to be properly installed on the server. However, the library tells me that none of them are available.

Can you please provide support for webp conversion with PHP by supporting one of these methods?

Note that it is not enough to have Imagick installed. It must be installed with webp support. The same goes for Gd. Regarding cwebp, the library tries to execute the “cwebp” command. cwebp needs to be installed and www-data needs to have permission to execute it.

The developer provided some installation guides on the wiki here: https://github.com/rosell-dk/webp-convert/wiki/Meeting-the-requirements-of-the-converters

PS: The developer tells me that Vips is light on resources, easy to install and does not require special setup to get webp working.



### If you are on a reluctant host
Some hosts have been reluctant to acknowledge that imagick has been compiled without webp support.
To prove that to them, you can can add a file to your root, named "phpinfo.php", containing this
```php
<?php
phpinfo();
```
Visiting phpinfo.php will show you a report of the server setup.

There is a section called "imagick". In that section, there is a row called "ImageMagick supported formats". If "webp" is not on that list, well, then imagick has been compiled without webp support!

## If you can install stuff on your server
There are install guides here on this wiki (look in the sidebar at your right)

