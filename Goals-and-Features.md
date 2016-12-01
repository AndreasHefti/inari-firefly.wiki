**Key features**

- Strong backing on Component and Component-Entity-System approach. Almost everything within Firefly is a Component or a Entity (composite of components) or a System

- Lightweight but power-full and easy extendable event system for communication between Systems.

- Component Attributes Every Component in Firefly has a Attribute interface where its attributes (and meta information) can be accessed within attribute maps. This makes it possible to serialize the state of a component into what-ever format you need (XML, json...) and also create a Component from. Or the attribute mapping allows to access the attributes within a UI tool inspector for example.

- Independent Lower Level interface definition There are a few interface definitions that must be implemented to implement Firefly within a lower level library like lwjgl or libgdx. All code that is written against the Firefly API is not affected by the change of the lower level library. Until now only a project with an implementation for libgdx is supported.

- Stringent Component builder API and Context driven Firefly is context driven, this means no static method calls like Firefly.files.createAsset(...) and since almost everything within Firefly is a Component, there is a component builder that is used to build every kind of Component within the same way and with good code completion suggestions possibilities and a fluent interface.

_Code example:_

    
    context.getComponentBuilder( TextureAsset.TYPE )
        .set( TextureAsset.NAME, "logoTexture" )  
        .set( TextureAsset.RESOURCE, "logo.png" )  
        .set( TextureAsset.WIDTH, 200 )  
        .set( TextureAsset.HEIGHT, 100 )  
        .build();
    

- Indexing for Component types and instances for fast access Firefly comes with an indexing system that allows to index Java types (Class types) within a defined root type on one hand and on the other to index instances (objects) of a specified type. All Components, Entities and Systems are indexed by type and mostly, if needed also by instance to guarantee fast access.
