## Methods 

The compiler is emitting DWARF information. The debugger parses this. Here **mulle-lldb** sports some modifications to recreate method declarations of Objective-C methods from MetaABI parameters. 

## po

For `po self`, there is a function called `_NSPrintForDebugger` that is called, which is defined in **MulleObjC**. The code is compiled JIT by mulle-clang code.

## Step Through

The `MulleObjCRuntime` Plugin of **mulle-lldb** does the following:

* detects if a module (shared library image) contains Objective-C runtime code 
* enables step through, so that the `s` command skips over the boring trampoline code of `mulle_objc_object_call`

To be able to handle step through somewhat more efficiently, the debugger keeps an internal hash table for **isa** and **_cmd** pairs. This code reads the internal runtime class table of the default universe.

## p *self

Classes are reversed engineered from DWARF info. The debugger needs the class info to handle expressions like `p *expr`. What happens, is that the debugger builds a little expression like so:

```
@implementation Foo( x)

- (void) method
{
   *self;
}
```

Compiles it and extract the compiled code for `*self` and runs this in the debugger process. Then the result is fetched from the process and displayed as well. To compile `Foo` a complete **clang** is part of **lldb**.

Though this doesn't work completely with `_param`, due to limitations of DWARF itself.
