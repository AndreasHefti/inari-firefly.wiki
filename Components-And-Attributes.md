Components are the most used structures in the Firefly API.   
There are two base kind of Components defines in the Firefly API. One is the EntityComponent that defines a Component for an Entity. And the other is a SystemComponent that is defined and managed within a System. An Entity is just an id that refers to a composite of (Entity)Component's as it is described in [Entity–component–system](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system).    
SystemComponent are just stand alone Components that are driven by other Systems than the EntitySystem but has the same Component interface and therefore the same Attributes and Builder API as the other Components. Basically think of Entities and their EntityComponents are game-objects and all other Components like Asset, View, Layer, Controller... are SystemComponents.    
EntityComponents are always just a bucket for Attributes (data) and so an Entity is also just a bucket of data that belongs to different EntityComponents.    
SystemComponents are also a bucket for Attributes (data) but some SystemComponents like Asset or Controller also defines functions that are defined and driven by its Systems.

So lets have a look at the base interface definition of a Component:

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

Now let's have a closer look to the Attributes. An Attribute consists of a AttributeKey and a value. The AttributeKey is the identity of the Attribute and defines a name (String) the type of the value and the type of the Component where the Attribute belongs to.

An AttributeMap contains (all) attributes for a Component. The AttributeMap gives some easy attribute value access methods for primitive types like int, boolean and so on. There are some other attribute value access methods that can be used in other cases that we'll discuss in chapter: TODO

And finally Attributes is a collection of AttributeMap for many Components. But this is mostly needed for serializing the whole state of all Components. How to use Attributes is described in chapter [[XYZ]] 

So the attributes interface is mainly to get attribute information and to set and get attribute values form Components.
The following code for example gets all attributes from a Component instance into the attribute map and sets this attribute values to another Component instance of the same type. It copies the attributes from one Component instance to another:

    SomeComponent componentA;
    SomeComponent componentB;

    AttributeMap attributeMap = new ComponentAttributeMap( context );
    componentA.toAttributes( attributeMap ); 
    componentB.fromAttributes( attributeMap );

Another big advantage of the Attribute interface is on building Component with the Component Builder API which I go to explain after a quick look at how a simple Component is implementing the Attributes interface:

    public class SomeComponent extends SystemComponent {

        // Defines the Component type key for Components of type SomeComponent 
        public static final SystemComponentKey<SomeComponent> TYPE_KEY = SystemComponentKey.create( SomeComponent.class );

        // Defines an AttributeKey for the someName attribute of the Component
        public static final AttributeKey<String> SOME_NAME = new AttributeKey<String>( "someName", String.class, SomeComponent .class );
        
        private String someName;

        ...

        // Gets a Set of all AttributeKey's supported by this Component (includes also the once defined in the super classes
        @Override
        public final Set<AttributeKey<?>> attributeKeys() {
            Set<AttributeKey<?>> attributeKeys = super.attributeKeys();
            attributeKeys.add( SOME_NAME );
            return attributeKeys;
        }

        @Override
        public final void fromAttributes( AttributeMap attributes ) {
            super.fromAttributes( attributes );
            someName = attributes.getValue( SOME_NAME, someName );
        }

        @Override
        public final void toAttributes( AttributeMap attributes ) {
            super.toAttributes( attributes );
            attributes.put( SOME_NAME, someName );
        }
    }

...

    int componentId = context.getComponentBuilder( SomeComponent.TYPE_KEY )
        .set( SomeComponent.SOME_NAME, "A Name" )
    .build();