# Visitors

Especially with larger directory structures one can get confused of how the directory tree looks like. Since version 0.10.0 vfsStream provides some simple utility methods to inspect the directory structure: `vfsStream::inspect()`. As first parameter it expects a `vfsStreamVisitor` - for simplicity and most use cases the `vfsStreamPrintVisitor` should be sufficient. It prints out the directory structure, defaulting to `STDOUT`, but can be changed to write to another stream (yes, even to a vfs:// stream ;-)).

The second parameter of `vfsStream::inspect()` is the directory you want to inspect. If not given it will try to inspect the current root. If no root exist it throws an `InvalidArgumentException`.

vfsStream also provides the `vfsStreamStructureVisitor` which creates a similar structure which can be used for `vfsStream::create()`.

If none of the delivered visitor implementations fit one can create another implementation of the `vfsStreamVisitor` interface, best by extending from `vfsStreamAbstractVisitor` which delivers a default implementation for the `vfsStreamVisitor::visit()` method.