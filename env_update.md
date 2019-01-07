Steps to-do:

* Clone the Repo <https://github.com/Ragnaroek/dandelion/> (we only need the Environment/ sub-folder from there)
* Install Quicklisp <https://www.quicklisp.org/beta/>
* Go into the Environment/ folder of the dandelion repository
* Edit the `build.lisp` file with a path to put the binary to, change`(defparameter *binary-path* "/Users/mb/tmp/env")`
* execute sbcl --load ./build.lisp
* evaluate `(build)` in the REPL, this will terminate the SBCL Repl and write a binary to the specified path