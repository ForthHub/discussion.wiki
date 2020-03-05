Some requirements for a desktop Forth system for better usability.



## Command line interface

1. Support batch processing
    1. batch mode, non interactive mode

1. Don't output anything (except the error messages) in batch mode.
    1. It is better to output the error messages into STDERR in this case.

1. Be quiet when any command line options are specified.
    1. Don't print a name, version, [motd](https://en.wikipedia.org/wiki/Motd_(Unix)) or something alike.

1. Proper working when STDIN is a pipe (not a keyboard).
    1. Example: `echo 2 3 + . | forth`  should print 5 and return control to the host system.

1. The default exception handler should terminate the process if an exception occurs on processing the command line options.

1. Conventional command line options
    1. the file names in the command line should be included one after another in the given order
    1. `-e "source code"` evaluate the given code and proceed
    1. `--help` print short manual and return
    1. `--version` print version and return
