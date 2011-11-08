# Known issues

Issues that exist because no one implemented them:

* support for `stream_set_blocking()`, `stream_set_timeout()` and `stream_set_write_buffer()`

Issues that can not be fixed:

* `realpath()` and `SplFileInfo::getRealPath()` do not work with any other URLs than pure filenames
* `chmod()`, `chown()` and `chgrp()` can not be used in conjunction with vfsStream URLs due to limitations of stream wrappers, which do not support changing file modes, owners or owner groups. **Update:** Probably this can be fixed with PHP 5.4, which adds support for this to stream wrappers.
* `touch()` does not work with any other URLs than pure filenames. Workaround: `fclose(fopen($file, 'a'));`
* `ext/zip` seems not to support userland stream wrappers, so it can not be used in conjunction with vfsStream
* `is_executable()` on a vfsStream directory always returns false - this is a problem with PHP itself, see comments on the [is_executable() manual page](http://php.net/is_executable)
