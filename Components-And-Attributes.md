Components are the most used structures in the Firefly API. So lets have a look at the base interface definition of a Component:

    public interface Component {

        ComponentId componentId();
    
        Set<AttributeKey<?>> attributeKeys();
        void fromAttributes( AttributeMap attributes );
        void toAttributes( AttributeMap attributes );
    }

At the basics, a Component is like a simple Bean that consists of a ComponentId that defines the identity of the Component instance and attributes. The interface defines a simple access for managing the attributes of the Component within the Attributes interface.

The ComponentId consists of a type that defines the base type of the Component and a integer number. Normally one can access a Component within the ComponentId. However there are mostly methods that provides the two arguments of a ComponentId, the type and the integer, separately to not have to create a new ComponentId every time to get a Component. 

The attributeKeys method gives a Set of all AttributeKey's that a certain Component defines and with the methods fromAttributes and toAttributes this attributes can be set or get from a certain Component. This basic set of functionality allows it to get the information about what attributes a Component has and also to get or set the values of that attributes on the base level of the Component interface.
This is for example convenient for an UI-Inspector that just can get the information about attributes and attributes values form the Component and also set the attributes values back to the Component on user interaction. But it is also convenient for the Component Builder Factory as we'll see later on.

Fist let's have a closer look to the Attributes. An Attribute consists of a AttributeKey and a value. The AttributeKey is the identity of the Attribute and defines a name (String) the type of the value and the type of the Component where the Attribute belongs to.

An AttributeMap contains (all) attributes for a Component. The AttributeMap gives some easy attribute value access methods for primitive types like int, boolean and so on. There are some other attribute value access methods that can be used in other cases that we'll discuss in chapter: TODO

And finally Attributes is a collection of AttributeMap for many Components. Therefore the AttributeMap  also holds a ComponentId to specify to which Component instance the attributes in the AttributeMap belongs to. If the AttributeMap is not used within a Attributes collection the ComponentId is not needed.

The following code gets all attributes from a Component instance into the attribute map and sets this attribute values to another Component instance of the same type.

    SomeComponent componentA;
    SomeComponent componentB;

    AttributeMap attributeMap = new ComponentAttributeMap( context );
    componentA.toAttributes( attributeMap ); 
    componentB.fromAttributes( attributeMap );

Usually the AttributeMap is not used directly, the Component Builders are dealing with it behind the scene when a Component is built. 