## Build mulle-lldb standalone debug

Assuming you build **llvm** with **mulle-clang** using `install-mulle-clang`.

```
PATH="${PWD}/bin:$PATH" ( mkdir build/lldb.d ; cd build/lldb.d ; cmake -G ninja -DCMAKE_BUILD_TYPE=Debug ../../src/mulle-lldb ; ninja )
```

## Run mulle-lldb in gdb

```
lldb <executable>
ps -a
sudo gdb -p <pid>
```

## Tracing

In lldb this will enable mulle-objc specific traces

```
log enable lldb language
```
