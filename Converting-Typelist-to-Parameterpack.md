With Loki::Typelist there are many tools available to manipulate lists of types i.e. Revert<..>.
To be able to use these tools for parameter packs, the packs should be convertible from and to
Loki::Typelist. This is done by 
[`LT2PP<typelist>`](https://github.com/GerdHirsch/GenericTools/blob/master/include/GenericTools/Typelist2Parameterpack.h)
:= Typelist to Parameterpack.

    using typelistABC = MakeTypelist<A, B, C>;
    using packABC = TL2PP<typelistABC>; // Typelist to Parameterpack
With this in place, all type-functions of Loki for Typelist can be used:

    using packCBA = Reverse<packABC>;

Implementation of `Reverse<..>` is:

    template<class ...Pack>
    struct Reverse_{
        using typelist = MakeTypelist<Pack...>;
        using reverseList = typename Loki::TL::Reverse<typelist>::Result;
        using type = TL2PP<reverseList>;
    };
    template<class ...Pack>
    struct Reverse_<Parameterpack<Pack...>> : Reverse_<Pack...>{};

    template<class ...pack>
    using Reverse = typename Reverse_<pack...>::type;`