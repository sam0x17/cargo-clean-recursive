Version 1.2.0
------------------------------------

New Features:

* Add `--jobs / -j` to limit how many `cargo clean` processes run at once (default: number of CPUs).

Fixes:

* No longer fails with "Too many open files" on large directory trees. Projects are now found first and
  cleaned by a bounded pool, instead of keeping one `cargo clean` process and pipe open per project.
* The space total no longer drops projects whose `cargo clean` output starts with a warning.



Version 1.1.0
------------------------------------

New Features:

* Add verbose mode (`-v` or `--verbose`)

Version 1.0.0
------------------------------------

New Features:

* Add dry-run mode.
* The "Permission Denied" error is no longer displayed by default.

Fixes:

* Added missing `-r` flag. (shorter version of `--release`)


Version 0.9.7
------------------------------------

New Features:

* Add Printing for the Total Amount of Space Saved
    - Contributed by Ben Przybyszewski <przybyszewski.benjamin@gmail.com>


Verson 0.9.6
------------------------------------

Fixes:

* Correct typo in main.rs that shown as command-line help.
    - Fixed by Benjamin Loison <12752145+Benjamin-Loison@users.noreply.github.com>
