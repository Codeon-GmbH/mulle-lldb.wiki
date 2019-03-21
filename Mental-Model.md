The compiler is emitting DWARF information. The debugger parses this. Here we already have some modifications
to support the MetaABI. Though this doesn't work completely with `_param`, due to limitations of DWARF itself.
The fix would be to improve DWARF output in **mulle-clang**. For most debugging this is all **mulle-lldb* needs. For example `p *self` should be handled by the debugger without additional code.

For `po self`, there is a function called `_NSPrintForDebugger` that is called, which is defined in **MulleObjC**, this should be easy as well. The code is compiled JIT by mulle-clang code, so there
shouldn't be any problems there.

The `MulleObjCRuntime` Plugin of **mulle-lldb** as as far as I could discern (it's a modified copy of `AppleObjCRuntime`) does the following:

* detects if a module (shared library image) contains Objective-C runtime code 
* enables step through, so that the `s` command skips over the boring trampoline code of `mulle_objc_object_call`

To be able to handle step through somewhat more efficiently, the debugger keeps an internal hash table for **isa** and **_cmd** pairs. This code reads the internal runtime class table of the default universe.

