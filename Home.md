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
A template must support the Parameterpack<...> parameter via a specialization. 
The standard implementation for this specialization is "delegation by inheritance".

##Conversions from Loki::Typelist to Parameterpack
With Loki::Typelist there are many tools available to manipulate lists of types. 
To be able to use these tools for parameter packs, the packs should be convertible from and to
Loki::Typelist.

