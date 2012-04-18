# Download and install vfsStream

## For versions >= 1.0.0

In your application or dependent library root directory, create a _composer.json_ file. In case you are not familiar with [Composer](http://getcomposer.org/), see [composer.json Schema](http://getcomposer.org/doc/04-schema.md).

In the _require_ or alternatively in the _require-dev_ section, add the following dependency:

    "mikey179/vfsStream": "$VERSION"

with _$VERSION_ being one of the versions available at [Packagist](http://packagist.org/packages/mikey179/vfsStream).

## For versions < 1.0.0

vfsStream can be installed using the [PEAR Installer](http://pear.php.net/) from http://pear.bovigo.org/.

If the PEAR installer is available on your system, you only need to execute the following commands:

    $ pear channel-discover pear.bovigo.org
    $ pear install bovigo/vfsStream-beta

If you already registered the pear.bovigo.org channel before you can skip the first command.
