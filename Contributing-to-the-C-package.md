Most of the time a utility function will go into the same package as it "sibling" function.

For example: `mkdirp()` is heavily dependant on `mkdir()`, so it make sense to also add it to the same package `C.sys.stat`

You also have special case like `which`, this function is part of some commands for the shell, technically as it rely on `getenv()` it should go into `C.stdlib`, but usually we will let this package alone because **stdlib** stands for "standard library" so let avoid to put non-standard library there.

And so, for this special case, `which` will end up in the `C.unistd` package.
