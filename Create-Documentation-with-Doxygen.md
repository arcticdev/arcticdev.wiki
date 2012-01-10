### What is doxygen?
Doxygen is a tool for writing software reference documentation. The documentation is written within code, and is thus relatively easy to keep up to date. Doxygen can cross reference documentation and code, so that the reader of a document can easily refer to the actual code.
### Creating the documentation
You just have to edit the doxy-config-file and run doxygen, but at first download the [arctic](https://github.com/arcticdev/arcticdev) sourcecode and doxygen and install [doxygen](http://www.stack.nl/~dimitri/doxygen/download.html#latestsrc).
### Edit the config-file
Open the Doxygen.in in arcticdev\doc and use the editor´s find/replace-function for these changes:

<code>@top_srcdir@/ -> ../ for example C:\Users\Users\arcticdev </code>

<code>@rev_hash@ -> "rev_hash" for example "arcticdev hash 82a84cd3f7edbeff6245ba3c8a399a8f5b0fe404"</code>

### Run doxygen
* Open cmd and go to the folder ../contrib/doc and run the command: doxygen Doxyfile.in
* That s it. Open index.html in ../contrib/doc/html with your browser and enjoy.
