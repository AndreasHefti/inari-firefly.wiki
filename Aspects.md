Aspects in Firefly are binary aspects that can be defined within a group (AspectGroup) and used with Components or Entities. Internally Aspects are implemented within a BitSet for fast access and low memory footprint.

For a simple Example think about a game object like a space-ship that can have several different weapon-systems. They may be activated for a ship. In this use-case you can define the weapon-systems as an AspectGroup and each weapon-system as an Aspect of the ship that is either activated or not. 

    public final static AspectGroup WEAPON_SYSTEM_ASPECTS = new AspectGroup( "WEAPON_SYSTEM_ASPECTS" );

First we create the AspectGroup that defined the group for all Aspects of the different weapon-systems. This can be defines as a constant like showed above. Then we create the Aspects for that group. We can define the Aspects also within constants or Enum to have easy access to it.

    public final static Aspect WEAPON_A = WEAPON_SYSTEM_ASPECTS.createAspect( "WEAPON_A" );  
    public final static Aspect WEAPON_B = WEAPON_SYSTEM_ASPECTS.createAspect( "WEAPON_B" );  
    public final static Aspect WEAPON_C = WEAPON_SYSTEM_ASPECTS.createAspect( "WEAPON_C" );

Or implemented within an Enumeration:

    public enum WeaponSystemAspect implements Aspect {
        WEAPON_A,
        WEAPON_B,
        WEAPON_C;

        private Aspect aspect;
        private WaponSystemAspect() {
            aspect = WEAPON_SYSTEM_ASPECTS.createAspect( name() );
        }
    
        @Override
        public AspectGroup aspectGroup() {
            return aspect.aspectGroup();
        }

        @Override
        public int index() {
            return aspect.index();
        }
    }

Now a ship entity can make use of a specified ESpaceShip entity component where all the ships attributes are defined and also our weapon system aspects

    public class ESpaceShip extends EntityComponent {

        ...

        private final Aspects weaponSystems = WEAPON_SYSTEM_ASPECTS.createAspects();

        ...

        public final void activateWeaponSystem( Aspect aspect ) {
            weaponSystems.set( aspect );
        }

        public final void deactivateWeaponSystem( Aspect aspect ) {
            weaponSystems.reset( aspect );
        }

        public final boolean isWeaponSystemActive( Aspect aspect ) {
            weaponSystems.contains( aspect );
        }

        public final boolean allWeaponSystemsActive( Aspects aspects ) {
            weaponSystems.include( aspect );
        }

        public final boolean anyWeaponSystemsActive( Aspects aspects ) {
            weaponSystems.intersects( aspect );
        }

        ...
    }
 
Now we have all to create different space-ship Entities each composed with a ESpaceShip Component that defines the attributes for the space-ship and one is our activated weapon-system aspect.
Note that the AspectGroup created on the fist step is easily extendable by just defining a new Aspect for this group. So if we have a new weapon WEAPON_D. We can just add the declaration as it is described above with a additional constant or an additional enumeration constant. It is even possible to mix up the kind of declaration, using more then one enumeration within the same AspectGroup or doing the new declaration somewhere else in the code until the class that contains the declaration is loaded and initialized before the aspects of the group are used. But for a proper API one enumeration declaration or an constant declaration within one class is recommended.