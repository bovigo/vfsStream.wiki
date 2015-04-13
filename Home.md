![vfsStream logo](http://vfs.bovigo.org/img/vfs_logo150.gif)

Welcome to vfsStream

vfsStream is a stream wrapper for a virtual file system that may be helpful in unit tests to mock the real file system. It can be used with any unit test framework, like [PHPUnit](http://phpunit.de/) or [SimpleTest](http://simpletest.org/).

## Get started

Please note: Starting with version 1.0.0 the namespace of classes in vfsStream is `org\bovigo\vfs`. For the sake of simplicity this namespace part is omitted in any of the following documentation pages throughout the text. Versions before 1.0.0 don't have a namespace.

 * [Requirements](wiki/Requirements)
 * [Download and install vfsStream](wiki/Install)
 * [Learn from an example](wiki/Example)
 * [Support for file modes, users and groups](wiki/Filemode)
 * [Example for using file mode support](wiki/FilemodeExample)
 * [Create complex directory structures](wiki/CreateComplexStructures)
 * [Copy directory structure from file system](wiki/CopyFromFileSystem)
 * [Inspecting the directory structure](wiki/Visitors)
 * [Using quota limit](wiki/Quota)
 * [Mocking large files](wiki/MockingLargeFiles)
 * [Block devices](wiki/BlockDevices)
 * [Known issues](wiki/Known-Issues)

## vfsStream examples

The repository [vfsStream-examples](https://github.com/mikey179/vfsStream-examples) features some more code examples for the topics documented above.

## Latest news

Latest news about vfsStream can be found at the [Stubblog](http://www.stubbles.org/categories/5-vfsStream).

## API Documentation

[Available here.](http://vfs.bovigo.org/apidoc/)

## Developers 

vfsStream is currently developed by:

 * Frank Kleine (mikey179, http://frankkleine.de/)

It also contains [contributions from various developers](/mikey179/vfsStream/graphs/contributors).

## License

vfsStream is published under the [BSD license](https://github.com/mikey179/vfsStream/blob/master/LICENSE).