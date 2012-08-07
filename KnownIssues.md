# Known issues

Issues that exist because no one implemented them:

* missing support for `stream_set_blocking()`, `stream_set_timeout()` and `stream_set_write_buffer()`

Issues that can not be fixed:

* `realpath()`, `symlink()` and `SplFileInfo::getRealPath()` do not work with any other URLs than pure filenames
* `touch()`, `chmod()`, `chown()` and `chgrp()` can not be used in conjunction with vfsStream URLs due to limitations of stream wrappers, which do not support changing file modes, owners or owner groups. **Update: will be fixed with release 1.1.0.**
* `ext/zip` seems not to support userland stream wrappers, so it can not be used in conjunction with vfsStream
* `is_executable()` on a vfsStream directory always returns false - this is a problem with PHP itself, see comments on the [is_executable() manual page](http://php.net/is_executable)
