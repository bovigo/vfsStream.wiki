# Known issues

Currently there are some known issues in the implementation:

* No support for `fileatime()` and `filectime()`.

These issues exist because the necessary code has not been implemented until now. Feel free to submit patches if you need one of these features.

Issues that can not be fixed:

* `realpath()` does not work with any other URLs than pure filenames
* `chmod()`, `chown()` and `chgrp()` can not be used in conjunction with vfsStream URLs due to limitations of stream wrappers, which do not support changing file modes, owners or owner groups.
* `touch()` does not work with any other URLs than pure filenames. Workaround: `fclose(fopen($file, 'a'));`
* `ext/zip` seems not support userland stream wrappers, so it can not be used in conjunction with vfsStream
* `is_executable()` on a vfsStream directory always returns false - this is a problem with PHP itself, see comments on the [is_executable() manual page](http://php.net/is_executable)
