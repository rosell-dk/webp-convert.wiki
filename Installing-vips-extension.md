### Step 1: Install the vips library
Follow the instructions on the [vips library github page](https://github.com/libvips/libvips/)


### Step 2: Install the vips extension

```
sudo pecl install vips
```
&ndash; And add the following to the relevant php.ini: 
```
extension=vips
```

(or `extension=vips.so` if you are in older PHP)

The vips extension is btw [also on github](https://github.com/libvips/php-vips-ext):

