Some game framework API's have a static context where you can call global methods from everywhere in the code like this:

    Firefly.asset.loadImage( "image.jpg" );

This is convenient but not practical for testing and also not very dynamic.

Therefore Firefly defines the FFContext that is initialized on startup time and a singleton for a running Firefly application. The FFContext automatically gets injected into Systems or Components when they are created or is given within interface method declarations and a developer can access the FFContext everywhere as it would be with a static context.

The FFContext is the single point of access to do the most needed operations for accessing or managing the life-cycle of Systems, Components and Entites. Within the FFContext you can:

- Access the lower-level interfaces like FFGraphics, FFAudio, FFTimer or FFInput
- Access the Event-System by registering or dispose Event-Listener, fire events or managing event-pooling
- Load or dispose Systems
- Create new Components by getting a ComponentBuilder for specified Component types
- Access existing Systems, Components and Entities within id or name
- Control Components and Entities life-cycle by activate/deactivate, dispose or delete Components and Entities by their id or name
- And some other convenient functions that will be explained within its context later on

The variable name of FFContext should always be "context" so you can use it like:

    ETransform transform = context.getEntityComponent( ETransform.TYPE_KEY, [entityId] );
    context.notify( new MyEvent( someEventData ) );

For now just keep in mind that FFContext is your point of access to get or do things within the Firefly API.
Next chapter is about [[Components And Attributes]]