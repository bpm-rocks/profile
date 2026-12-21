BPM Library: Profile
====================

Analyzes how long each line of your shell script takes. Very useful for finding areas of improvement or testing what technique works the fastest.


Installation and Capturing A Profile
====================================

This library is intended to be used both within BPM projects and as a standalone command.

It requires Python to be installed on the system. `python3` is used when it is available, otherwise `python` (Python 2 also works). The Python is used for the profile timestamping to keep the time stamps accurate and to have a single process that handles adding time. Improvements are welcome. No Python is used to analyze the timestamps.

Bash 3.2 and newer are supported. On Bash 4.1 and newer, the trace is sent to the profile through `BASH_XTRACEFD`, so anything your script writes to stderr still shows up as usual. Older versions of Bash trace to stderr, so while profiling there, your script's stderr also ends up in the profile. Bash 4.1 keeps the profiler's pipe open until the outermost command that called `profile::start` finishes, so when you start profiling inside a function, the profile is only complete after that function returns.


For a BPM-Based Script
----------------------

If you are working on a BPM-enabled project, you can add this package to your `bpm.ini`.

    [devDependencies]
    profile=*

Run `bpm install` to add the library. Finally, use it in your scripts.

    #!/usr/bin/env bash
    . bpm
    bpm::include profile

    profile::start

    # Optionally, you can turn off profiling
    profile::stop

When you start profiling, a new temporary file is created. Its location will be written to `/dev/stderr` (file descriptor 2). You can instead force the filename when you call `profile::start` by placing the desired filename after the function.

    profile::start /tmp/the-profile.txt

`profile::stop` puts `set -x`, `PS4`, `BASH_XTRACEFD` and stderr back the way they were before `profile::start`. The profile file is complete once the timestamping process sees the end of the trace, which is just after `profile::stop` (or when your script exits).


As A Standalone Command
-----------------------

Installation requires [BPM] to be installed and with your `$PATH` environment variable set correctly. Install this with BPM by running this command.

    bpm install profile

Next, you can enable profiling during your script by sourcing the command.

    #!/usr/bin/env bash
    # This is your script and you simply add the one following line
    . bash-profile-start

    # If you want to turn it off, you can source this file.
    . bash-profile-stop

When you start profiling, a new temporary file is created. Its location will be written to `/dev/stderr` (file descriptor 2). You can instead force the filename when you call `bash-profile-start` by placing the desired filename after the command.

    . bash-profile-start /tmp/the-profile.txt

When a file is sourced without arguments, Bash gives it the arguments of your script. If your script takes arguments, pass an empty string to get a random filename, otherwise your script's first argument is used as the profile filename.

    . bash-profile-start ""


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


[BPM]: https://github.com/bpm-rocks/bpm
