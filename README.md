BPM Library: Profile
====================

Find out how long each line of your shell script takes. Very useful for finding areas of improvement or testing what technique works the fastest. Uses [bpm](https://github.com/bpm-rocks/bpm) for packaging; it has no bpm dependencies.

    #!/usr/bin/env bash
    . bash-profile-start -o /tmp/the-profile.txt

    slowFunction
    fastFunction

    . bash-profile-stop

The profile lists each command with the time it started and how long it took:

    0.000023127 0.967990875 + slowFunction
    0.968014002 0.000031948 + fastFunction

From a bpm project, use the library functions instead: `profile::start FILE` and `profile::stop`.


Installation
============

As a library in a bpm project, add a development dependency to your `bpm.ini`.

    [devDependencies]
    profile=^2.0.0

Run `bpm install`, then use it in your scripts.

    #!/usr/bin/env bash
    . bpm
    bpm::include profile

    profile::start /tmp/the-profile.txt
    # Code to profile
    profile::stop

The package also installs two commands, `bash-profile-start` and `bash-profile-stop`, into `bpm-modules/.bin` (or `~/.bpm/.bin` with a global `bpm install profile` run outside a project). Put that folder in your `PATH` to source them by name.

The commands are built with `bpm bundle` and have `libprofile` built in, so each one works on its own. Without bpm, copy `bash-profile-start` and `bash-profile-stop` anywhere and source them from there, or source `libprofile` for the functions. With [bpkg](https://github.com/bpkg/bpkg), `bpkg install bpm-rocks/profile` puts them in `deps/profile/` (`. deps/profile/bash-profile-start`).


Requirements
============

* Bash 3.2 or newer. On Bash 4.1 and newer, the trace is sent to the profile through `BASH_XTRACEFD`, so anything your script writes to stderr still shows up as usual. Older versions of Bash trace to stderr, so while profiling there, your script's stderr also ends up in the profile. Bash 4.1 keeps the profiler's pipe open until the outermost command that called `profile::start` finishes, so when you start profiling inside a function, the profile is only complete after that function returns.
* Python: `python3` is used when it is available, otherwise `python` (Python 2 also works). Python timestamps each line in a single process to keep the times accurate. No Python is used to analyze the timestamps. `mktemp` makes the temporary profile file.
* bpm 2.x (`bpm=>=2.0.0 <3.0.0` in `bpm.ini`) when installed with bpm. bpm 1.x installs profile 1.x.
* No other libraries. Loading `libprofile` runs no commands.


Capturing A Profile
===================


With The Library
----------------

Call `profile::start` to start profiling and `profile::stop` to stop.

When you start profiling, a new temporary file is created. Its location will be written to `/dev/stderr` (file descriptor 2). You can instead force the filename when you call `profile::start` by placing the desired filename after the function.

    profile::start /tmp/the-profile.txt

`profile::stop` puts `set -x`, `PS4`, `BASH_XTRACEFD` and stderr back the way they were before `profile::start`. The profile file is complete once the timestamping process sees the end of the trace, which is just after `profile::stop` (or when your script exits).


With The Commands
-----------------

Source the commands to start and stop profiling. They must be sourced; running them as programs prints an error.

    #!/usr/bin/env bash
    # This is your script and you simply add the one following line
    . bash-profile-start

    # If you want to turn it off, you can source this file.
    . bash-profile-stop

When you start profiling, a new temporary file is created and `Profiling to <file>` is written to `/dev/stderr` (file descriptor 2). You can instead name the profile file with `-o` (or `--output`).

    . bash-profile-start -o /tmp/the-profile.txt
    . bash-profile-start --output /tmp/the-profile.txt
    . bash-profile-start --output=/tmp/the-profile.txt

`-o` can appear anywhere in the arguments. If it is given more than once, the last one wins. All other arguments are ignored and are never used as a file name. If `-o` has no file name after it (or an empty one), `bash-profile-start` writes an error to stderr and returns 1 without starting the profiler.

This matters because when a file is sourced without arguments, Bash gives it the arguments of your script. Running `./myscript input.txt` is safe: `input.txt` is ignored and the profile goes to a new temporary file. The one exception is when your script's own arguments contain `-o` or `--output`, since a sourced file cannot tell your script's arguments from its own. If your script takes `-o`, always pass an argument when sourcing so your script's arguments are not seen, such as `-o FILE` or an empty string.

    . bash-profile-start ""

`bash-profile-stop` takes no arguments and ignores any it gets.


Analyzing A Profile
===================

When a profile is written, it will contain lines like the following:

    0.000000000 0.000023127 Initialization and waiting for first command
    0.000023127 0.000022888 + echo 'This line is being profiled.'
    0.000046015 0.000003099 + echo 'These echo statements should take almost no time.'
    0.000049114 0.000002861 + echo 'Defining a function'
    0.000051975 0.000000954 + echo 'Sleeping 1 second'
    0.000052929 0.967961073 + sleep 1
    0.968014002 0.000031948 + echo 'Testing Ackermann 3 3'
    0.968045950 0.000022173 + ackermann 3 3
    0.968068123 0.000087976 + local a

The first number is the time elapsed (in seconds) since profiling started until the start of the command shown. The second number is the amount of time a single call consumed. To be very specific, it's the amount of time that elapsed since the command was reported to the profiling script and when the next command is reported to the profiling script. After that you can have a series of plus symbols (`+`) that indicate the call depth in Bash. There will be more as you dive deeper into subshells. Finally, there is the command that was executed.

The first line is created by the profiling script when it starts and it waits for the first command to be sent to it from Bash. What happens in this script is that it leaves the `profile::start` function and is immediately followed by an `echo`. From this, one could guess that calling `echo` takes 0.00002 seconds, but that also includes leaving the profiling function and any teardown of internal structures in Bash, which don't print out in the profile.

You can also see that the `sleep` command doesn't actually sleep for 1 full second. Are you interested by that result?

Near the end of this snippet is `local a`. This is the first line in the `ackermann` function. The setup of anything internal to Bash took nearly 0.00009 seconds, which isn't really too bad.


API
===


[//]: # (AUTOGENERATED FROM libprofile - START)

`profile::start()`
------------------

Start profiling.

Turns on command tracing (`set -x`) and sends the trace to a small Python program that timestamps each line and writes the profile file. Python 3 is used when available, otherwise `python` (Python 2).

On Bash 4.1 and newer, the trace goes through `BASH_XTRACEFD`, so your script's own stderr is left alone. Older versions of Bash trace to stderr, so stderr is sent to the profile until `profile::stop` is called.

Calling this while profiling is already running stops the current profile and starts a new one.

* $1 - Profile filename to use. Optional. If not specified, generates a random filename.

Returns 0 (true) on success, 1 if it could not generate a random file or could not find Python.


`profile::stop()`
-----------------

Turn off profiling.

Restores stderr, `PS4`, `BASH_XTRACEFD` and the `set -x` setting to what they were before `profile::start` was called. Does nothing if profiling is not running.

The profile file is finished when the Python program sees the end of the trace, which happens just after this function returns (or later, if background jobs started while profiling still hold the trace open).

Returns nothing.

[//]: # (AUTOGENERATED FROM libprofile - END)


Upgrading from 1.x
==================

The functions, the commands and the profiles are the same as in 1.1.0, including `-o` for `bash-profile-start`. Version 2.0.0 is packaged for bpm 2:

* It needs bpm 2.0.0 or newer (`bpm=>=2.0.0 <3.0.0`). Install bpm 2 and depend on `profile=^2.0.0`.
* Sourcing `libprofile`, `bash-profile-start` or `bash-profile-stop` directly works as before.
* Since 2.0.1 the commands have `libprofile` built in (made with `bpm bundle`), so they no longer need `libprofile` next to them. They work the same way.

### From 1.0.x to 1.1.0

Version 1.1.0 changed how `bash-profile-start` gets the profile file name. In 1.0.x the first argument was the file name, which meant a script run as `./myscript input.txt` that sourced `bash-profile-start` without arguments would write its profile over `input.txt`. Now the file is only ever set with `-o`, and a plain file argument is ignored (profiling goes to a new temporary file instead).

Before (1.0.x):

    . bash-profile-start /tmp/the-profile.txt

After (1.1.0 and newer):

    . bash-profile-start -o /tmp/the-profile.txt

The library functions are not affected: `profile::start /tmp/the-profile.txt` still takes the file name as its first argument, because a function only ever gets the arguments it is called with. The message written to stderr when profiling starts changed from `Starting profile: <file>` to `Profiling to <file>` for both the command and the function.


License
=======

This project is placed under an [MIT License](LICENSE.md).
