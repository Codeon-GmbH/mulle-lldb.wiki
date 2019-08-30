You need to [port the compiler](/Codeon-GmbH/mulle-clang/wiki/Port-mulle-clang-to-new-llvm-version) first, because the compiler is actually used by the debugger for JIT.

Then the instructions for porting the compiler are fairly identical. We use a separate `mulle-lldb-80` build tree, since the way the debugger is built is using the conventional llvm style, whereas the compiler is preferably build as `--separate` (when developing on it)


```
mkdir -p mulle-lldb-80/src
cd mulle-lldb-80
ln -s ../../mulle-clang-80/src/mulle-clang src/
git clone -b mulle_lldb_80 \
          https://github.com/Codeon-GmbH/mulle-lldb \
          src/mulle-lldb
```

There is another `migrate-to-new-version` script in `src/mulle-lldb/bin`.

## Adapt version numbers in source files

Search for `@mulle-objc@ MUST CHANGE VALUES FOR EACH CLANG/LLDB RELEASE!!` and change the number
to the proper load version number.

Also update the file `MULLE_LLDB_VERSION`.

## Build 

Build the debugger with the compiler install script:

```
./src/mulle-clang/bin/install-mulle-clang --with-lldb
```
