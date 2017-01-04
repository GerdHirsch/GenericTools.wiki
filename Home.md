#Conversions
##Parameterpack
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

    //Specialization for Parameterpack<...>
    template<class ...pack>
    class Widget<Parameterpack<pack...> : Widget<pack...>{};
A template must support the Parameterpack<...> parameter via a specialization. 
The standard Implementation for this specialization is delegation by inheritance.

##Loki::Typelist to Parameterpack

