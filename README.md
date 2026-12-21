BPM Library: Sourced
====================

Tell whether a Bash file was sourced or run as a program. Uses [bpm](https://github.com/bpm-rocks/bpm) for packaging, and also works on its own: the library is one small function with no dependencies.

This lets a file be both a program and a library. Run it and it does its work; source it (for tests, or to reuse its functions) and it only defines things.

    #!/usr/bin/env bash
    . bpm
    bpm::include sourced

    main() {
        echo "Hello, ${1-world}"
    }

    sourced::isSourced || main "$@"

`bash hello` and `./hello` print the greeting. `. ./hello` defines `main` and prints nothing.


Installation
============

Add to your `bpm.ini` file the following dependency.

    [dependencies]
    sourced=*

Run `bpm install` to add the library. Finally, use it in your scripts.

    #!/usr/bin/env bash
    . bpm
    bpm::include sourced

Without bpm, copy `libsourced` next to your script and source it, or paste the function into the script. With [bpkg](https://github.com/bpkg/bpkg), `bpkg install bpm-rocks/sourced`.


API
===

`sourced::isSourced()`
----------------------

Succeeds (returns 0) when the code calling it belongs to a file that was sourced, and fails (returns 1) when that file is the program being run. It takes no arguments and prints nothing.

    if sourced::isSourced; then
        echo "Loaded as a library"
    else
        echo "Running as a program"
    fi


How it works
============

Bash keeps a stack of the functions being run in the `FUNCNAME` array, newest first. Sourcing a file (`source` or `.`) adds a frame named `source`, and the program that Bash runs sits on a bottom frame named `main`. `sourced::isSourced` walks the stack from its caller outwards and answers with the first of the two it finds:

* `source`: the calling code is in a sourced file.
* `main` at the bottom of the stack: the calling code is in the program being run. A function of yours named `main` higher up the stack is skipped, so `main() { sourced::isSourced ...; }` works.
* Neither: there is no file frame, as with `bash < script`, `bash -c '...'` or code typed at a prompt, which counts as being run.

This works the same in Bash 3.2 to 5.3, for `bash file`, `./file`, `exec -a name bash file`, files sourced from other files or from functions, and files sourced from a heredoc (`. /dev/stdin <<'EOF'`).


Caveats
=======

* The answer is for the nearest file on the call stack. A function defined in a sourced file but called later by the program, after the file finished loading, sees no `source` frame and gets "run". Call `sourced::isSourced` from the file's top-level code (or from functions it calls while loading), as in the example above.
* A function of your own named `source` adds a frame named `source` and makes `sourced::isSourced` answer "sourced" when called from inside it. Do not name a function `source`.
* Bash only. Other shells do not have `FUNCNAME`.


License
=======

This project is placed under an [MIT License](LICENSE.md).
