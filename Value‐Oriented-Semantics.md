LSTS is a strange language that is an ML-like big-step semantic language that is built on top of LM's C-like naturally small-step semantics. This simply means that we are attempting to close the gap between the two major traditional methods of formally defining semantic behavior. Hopefully the end user won't need to know the difference.

### Optimizations

In practice big-step semantics lend themselves to certain optimizations that would be illegal by definition in small-step semantics.

For example, imagine a value that is traditionally allocated on the heap, such as a Vector.
If the entire lifetime of the value is known to the optimizer, then it would be perfectly legal to move this value entirely onto the stack.

This concept is defined in more detail on our [Memory Model](https://github.com/Lambda-Mountain-Compiler-Backend/LSTS/wiki/Memory-Model) page.