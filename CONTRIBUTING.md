Contributing
============

Here's a quick list of tips for contributing to this project:

1. We follow the Tests Always Included [Style Guide].
2. Tests should support any additional functionality.
3. You should make sure your editor uses [EditorConfig] so you can follow our whitespace rules easily. This is optional, but a convenient way to configure your editor to match our style.
4. Since this is Bash, please lint with [ShellCheck].
5. `bash-profile-start` and `bash-profile-stop` are generated. Change `libprofile` or the commands in `src/`, then run `bpm run build` (bpm 2.1.0 or newer) and commit the results. CI fails when they are out of date.

Thanks for helping out!

[EditorConfig]: http://editorconfig.org/
[ShellCheck]: http://shellcheck.net/
[Style Guide]: https://tests-always-included.github.io/style-guide/
