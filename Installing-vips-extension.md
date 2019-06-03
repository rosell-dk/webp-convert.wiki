First install the vips library. Instructions [here](https://github.com/libvips/libvips/)

Next, install the [vips extension](https://github.com/libvips/php-vips-ext):

```
pecl install vips
```
&ndash; And add `extension=vips` to your php.ini (or "extension=vips.so" if you are in older PHP)
