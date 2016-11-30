Firefly is a top level 2D game engine framework for Java focusing on intuitive API build on stringent architecture and design. What makes it different to other java gaming frameworks is its focus on build and manage components and game objects within a component- entity-system approach and being independent from low level implementation(s).

"There are many good and exciting game frameworks for Java out there but what I always was missing was a good and stringent API that helps you to manager masses of game objects and their states and life-cycles."

The main idea of Firefly is to have a top-level 2D game API that comes with a in-build Component-Entity-System architecture that helps organizing all the game-objects, data and assets in a well defined form and also helps a lot on keeping the game codebase as flexible as possible for changes, modify/adding new behavior during the development cycle. What is one of the most impressive benefits of a Component-Entity-System based architecture and design approach. Firefly is implemented on-top of other existing java gaming frameworks like lwjgl or libgdx with the flexibility to change the lower level implementation while reusing as much of the game code as possible.

**NOTE:**

This is the repository for the Firefly core API that has no low-level interface implementation and also no additional libraries as they are implemented in [firefly-lib](https://github.com/Inari-Soft/inari-firefly-lib). 
At this time there is only one low level implementation available for the awesome [libGDX](https://github.com/libgdx/libgdx/wiki) framework. If you just want to get a complete and running Firefly API to start coding a new game you should start here: [firefly-libGDX](https://github.com/Inari-Soft/inari-firefly-libGDX)