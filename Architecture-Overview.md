The main goal of Firefly is to have a top-level 2D game API that comes with a in-build Entity-Component-System architecture that helps organizing all the game-objects, data and assets in a well defined form and also helps a lot on keeping the game code-base as flexible as possible for changes, modify/adding new behavior during the development cycle.

For a brief introduction to Entity-Component-System please have a look at: [Wiki Entity-Component-System](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system)

But Firefly is more than just the Entity-Component-System for game objects. Because not everything in your app or game is a game object right? There are also assets like textures, sounds, sprites and more to handle. There may also be multiple views to manage in one window with different numbers of layers. A game may need a simple state-engine to organize its states and state-changes. And more.

Therefor in Firefly almost everything is a Component or a System accessible within the Context and connected within a simple but powerful and extendable Event-System. An Entity is a composite of specified Components that defines a game-object. Components and Entities and even Systems are identified within an simple id that for the most cases is a combination of the type and a simple integer number.

To guarantee a god performance and because the id's of Components and Entities are integer numbers the API uses an indexing system and makes a strong use of arrays or dynamic arrays (DynArray) that holds Components or Entities. This also guarantee fast access to Components and Enties

The core implementation of the API is independent from lower level API. This means there are some interfaces defined in the package com.inari.firefly.system.external that delegates the work that must be done by a lower-level API. This interfaces can be implemented within a particular API like lwjgl or libGDX and also for a specific platform like desktop or Android. However currently there is only a reference implementation with libGDX for desktop in the firefly-libGDX project.

But let's have a closer look to the core API starting with [[The Context]].

