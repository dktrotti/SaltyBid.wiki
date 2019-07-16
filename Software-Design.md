# Input Buffer
The input buffer will be responsible for reading input at a fixed rate, storing it in an internal fixed length FIFO, and allowing other components to check if a given input sequence has been entered. (See https://github.com/Unity-Technologies/InputSystem/blob/develop/Packages/com.unity.inputsystem/Documentation~/Installation.md for details on the input system)

### Functionality
* **Match(InputSequence, [TimeSpan]) -> boolean:** Checks whether the specified input sequence has been entered in the given time. If the sequence has been entered, this method will return true and remove the input sequence from the buffer. It will also remove any inputs that occurred before the specified sequence. Inputs that occurred after the sequence will remain in the buffer.
* **Peek(InputSequence, [TimeSpan]) -> boolean:** Provides the same functionality as **Match**, but does not remove the input sequence from the buffer.
* **AddInput(Input):** Adds an input (joystick direction + buttons pressed) to the input buffer. This method will probably be private.

### Synchronization
A separate thread (or task, job, or whatever high level threading construct you prefer) should be used to read inputs. From there, either explicit locking could be used, or something like ConcurrentQueue (https://docs.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentqueue-1?view=netframework-4.7.2). It may be necessary to create a copy of the buffer when inspecting with **Match** or **Peek**, but that should only be implemented if it is shown to be necessary.

# Moves
A move will be a simple data structure that describes a single move with the following attributes (tentative):
* Name
* Animation name
* Type (High, Mid, Low, Grapple?)
* Damage
* Guard damage
* Meter cost
* Hitstun duration
* Can be blocked
* Can be parried
* Frame data?
* Direct access to animation triggers?

Still need to deal with projectiles somehow.

# Modifiers
Modifiers represent a simple mathematical operation to be performed on a given value. (e.g. a 10% health boost would be represented by a 1.1 multiplication modifier)

The reasoning for making modifiers a distinct concept is to allow modifications to be done independently of order (e.g. always addition before multiplication). This should also make it easier to remove a specific modification without having to worry about removing the same value twice.

# Events
(Note: Event may not be the best choice of word given the existence of C# events)

When an event occurs, one of two things may happen. Either one of the watchers will cancel the event, or all of the watchers will allow the event to resolve.

An event is processed in two steps:
1. Registration: All event watchers will be able to inspect the original event, and add a handler to be executed for the case where the event is cancelled, or the event resolves.
2. Execution: Each handler for the appropriate case will be executed. If the event resolved, then the same event arguments will be passed to the handlers in sequence, with each modifying them as needed. An event may have some built-in handlers to represent normal gameplay interactions (e.g. if a "hit" event resolves, then a "damage" event will occur)

Event arguments will vary per event, but in general will at least contain two arguments:
* Source: What caused the event. This is represented as a linked list of game objects, allowing us to ensure that the same trinket may not trigger off of itself (either directly or indirectly). The root of this list is probably a character.
* Target: Target of the event (probably a character?)

Here is a list of some of the events that may be included:
* Hit: A character is hit by an attack
* Projectile Hit: A character is hit by a projectile
* Damage: A character takes damage
* Move Start: A character begins a new move
* Move End: A character finishes a move
* Jump: A character jumps
* Land: A character lands
* Force: A character has force applied to them
* Grappled?: A character is grappled
* Guard Spent: A character spends some amount of guard
* Meter Spent: A character spends some amount of meter
* Stunned: A character is stunned
* Death: A character dies
* Loss: A character loses
* State Change: A character changes state (as described in https://github.com/3EZ-Studios/SaltyBid/wiki/Fighter-Interactions). This event probably can't be cancelled.
* Update: (Tentative) This event will occur on every frame. The purpose is to allow more flexibility among event watchers.
* Input: Occurs on a button press. This will primarily be used for moves.
* Block?: A character blocks an attack (May or may not be necessary)
* Parry?: A character parries an attack (May or may not be necessary)

# Character
A character is the base for any fighter (player or AI) with the following attributes:
* Health/Max Health
* Guard/Max Guard
* Meter/Max Meter
* Speed
* Current Move
* Jump Height
* Weight?
* Collection of trinkets

A character will also have the following methods:
* Set Health (or maybe Modify Health)
* Set/Modify Guard
* Set/Modify Meter
* Apply Force
* Start Move
* Stun
* Kill
* Lose

These methods will also trigger the appropriate event

# Trinkets
Trinkets will be the primary mechanism for implementing game mechanics. A trinket is an event watcher that can subscribe to any of the events described above, and respond using its internal state or game context (e.g. character state, player input). In addition to methods for handling events, it will have two additional methods: onEquip and onUnequip. These methods allow a trinket to modify a characters attributes when the trinket is added, but do nothing else.

Given that trinkets implement many core game mechanics (including basic movesets), characters will have "base" trinkets that provide this basic functionality. It may be necessary to replace base trinkets with store trinkets in some cases. As an example, a character may one of their base moves upgraded, or their block mechanic changed entirely.

Either player's trinkets will respond to events from both players.

e.g. %20 extra meter
```
class ExtraMeter extends Trinket {
    private Modifier modifier = new MultModifier(1.2);

    override onEquip(player) {
        player.ModifyMaxMeter(modifier);
    }

    override onUnequip(player) {
        player.UnmodifyMaxMeter(modifier);
    }
}
```

e.g. Lower stun duration
```
class LessStun extends Trinket {
    override onStun(event) {
        event.addOnResolve(args -> args.ModifyDuration(new AddModifier(-0.1)));
    }
}
```

e.g. Blocking
```
class Blocking extends Trinket {
    override onHit(event) {
        if (event.eventArgs.move.isBlockable) {
            event.addOnCancel(args -> args.target.SubtractGuard(10));
            event.cancel();
        }
    }
}
```

e.g. New move
```
class NewMove extends Trinket {
    private Move fireKick = new HyperDragonFireKick();

    override onInput(event) {
        event.addOnResolve(args -> {
            if (args.inputBuffer.matches(fireKick)) {
                args.player.startMove(fireKick);
            }
        }
    }
}
```

e.g. Take double damage, but resurrect on death with bonus damage
```
class LazarusRags extends Trinket {
    private Player owner;

    override onEquip(player) {
        player.addTrinket(new TakeDoubleDamage())
        owner = player;
    }

    override onDeath(event) {
        if (event.eventArgs.target == owner) {
            event.addOnCancel(args -> {
                args.player.setHealth(args.player.maxHealth);
                args.player.addTrinket(new GiveBonusDamage());
            }
            event.cancel();
        }
    }
}
```

# Hitboxes/Hurtboxes

More investigation is required into the implementation of hitboxes and hurtboxes. It seems like extending 2D collider components is not encouraged. It may be enough for us to create custom components with the `RequireComponent` annotation requiring a 2D collider. Then we can delegate collision detection, while maintaining hurt/hit logic in our custom component.