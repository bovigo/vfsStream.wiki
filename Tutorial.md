This page provides an overview of vfsStream functionality.

The full machine generated documentation is available at http://api.stubbles.net/docs/vfsStream/.

# Initializing

You start using vfsStream by creating a (virtual) root directory:

```PHP
$root = vfsStream::setup('home');
```

All files created in vfsStream will be below the specified directory, i.e. `home/sample.txt` or `home/dir1` and `home/dir1/input.csv`.

# Creating a file

You can now manipulate files using all the standard PHP functions. To do this, you'll need a filename. That is where `vfsStream::url()` is used. Thus to create a file you can:

```php
    $file = vfsStream::url('root/test.xt');
    file_put_contents($file, "The new contents of the file");
```

