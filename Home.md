#Parameterpack
##Storing parameter packs
Parameterpacks cannot easily stored via a typedef or a using declaration like any other type.
To enable storing parameterpacks a template without definition is used just to specialize another
template for that:

    template<class ...pack>
    Parameterpack;

    class A; class B; class C;
    // storing the pack
    using pack = Parameterpack<A, B, C>;

    // primary template with parameter ...pack
    template<class ...pack>
    class Widget{ /* definition*/ };

    // Specialization for Parameterpack<...>
    template<class ...pack>
    class Widget<Parameterpack<pack...> 
    : Widget<pack...>{}; // delegation by inheritance

    //usage:
    Widget<A, B, C> w1;
    Widget<pack> w2(w1); // Copy Ctor

    w1 = w2; // compatible for assignment

A template must support the Parameterpack<...> parameter via a specialization. 
The standard implementation for this specialization is "delegation by inheritance".

In [Demo](https://github.com/GerdHirsch/GenericTools/tree/master/DemoTypelist2ParameterPackConversion)
is an complete example.

[next](https://github.com/GerdHirsch/GenericTools/wiki/Converting-Typelist-to-Parameterpack)
