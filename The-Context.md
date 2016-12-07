Some game framework API's have a static context where you can call global methods from everywhere in the code like this:

    Firefly.asset.loadImage( "image.jpg" );

This is convenient but not practical for testing and also not very dynamic.

Therefore Firefly defines the FFContext that is instantiated on startup time and that is a singleton for a running Firefly application. The FFContext automatically get injected into Systems or Components when they are build or is given within interface method declarations and developer can access the FFContext everywhere as it would be with a static context.