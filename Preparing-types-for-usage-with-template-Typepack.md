Note: `Reverse<..>` is not specialized for `Typepack<..>` but can be used with!
The outcome of the call `Reverse<packABC>` above is a parameter pack with one argument: `packABC`
of type `Typepack<A, B, C>`
and this is delegated to `ReverseImpl<..>` which is specialized for that kind of type.
Because `ReverseImpl<..>` is a type-function, the created type is always a `Typepack<..>`
nevertheless the argument was a parameter `...pack` or a `Typepack<..>`.