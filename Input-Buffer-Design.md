# Input Buffer
When finished, the input buffer should have the following properties:
1. Thread safe
2. Framerate independent
3. Support for multiple input devices
4. Allow input device to be selected at runtime
5. Allow controls to be remapped on the fly
6. Support fuzzy matching of input sequences (8-*-6 matches 8-8-8-9-9-6, 8-8-5-6, etc.)
7. Public interface uses a control scheme abstraction to hide details of key bindings

As there are many requirements for this component, it should be developed iteratively. (Note that the iterations here do not necessarily need to be completed in order)

## Iteration 1
_(Addresses requirement 7)_

The first iteration of the input buffer should be fairly simple, and only implement the bare minimum required to be used by other parts of the game. For development purposes, a keyboard should be the default device. The purpose of this iteration is to establish a rough version of interface that other components will use. This will allow other development to continue independently from the input buffer.

Here is some incomplete code outlining the general structure:
```csharp
public class InputBuffer : MonoBehaviour
{
    // Appropriate collection type TBD
    private readonly Collection<InputState> buffer;
    private Keyboard keyboard;

    void Start()
    {
        keyboard = Keyboard.current;
    }

    void Update()
    {
        bool button1State = keyboard[Key.J].ReadValue() == 1;
        JoystickPosition joystickPosition = JoystickPosition.TOP_LEFT;
        buffer.push(new InputState(
            button1State,
            joystickPosition));
    }

    public bool Match(InputSequence sequence)
    {
        return false;
    }

    public bool Peek(InputSequence sequence)
    {
        return false;
    }
}

public class InputSequence
{
    // Defines an arbitrary sequence of joystick positions and button presses
    // Not necessarily terminated by a button press
}

class InputState
{
    private readonly bool button1State;
    // Repeat for other buttons
    private readonly JoystickPosition joystickPosition;

    public InputState(bool button1State, JoystickPosition joystickPosition)
    {
        this.button1State = button1State;
        this.joystickPosition = joystickPosition;
    }
}

enum JoystickPosition
{
    TOP_LEFT
    // Other positions
}
```

## Iteration 2
_(Addresses requirements 1 and 2)_

The next iteration should make the input framerate independent. Instead of adding to the buffer in `Update()`, it should be updated periodically using some threading abstraction (possibly async/await?). To test that the input is independent of the framerate, the framerate of the game should be turned down while logging all inputs.

As part of this iteration, the input buffer should be made thread safe. Either a thread safe collection or an explicit lock could be used for this purpose. An explicit lock or a new collection type may be necessary to get the desired behaviour (fixed length deque).

## Iteration 3
_(Addresses requirement 6)_

Input sequences should be reworked to support fuzzy matching. The intention of this change is to allow some leniency in inputs. Another aspect of this change could include allowing input sequences to have limited timeframes associated with them (e.g. 8 for at most 100ms, 9 for at most 200ms, 6 for at most 200ms, Button1)

## Iteration 4 (tentative)
_(Addresses requirements 3, 4, and 5)_

At this point, further abstraction may be necessary to allow flexibility in our interactions with the input system. A new class could be added that maintains the current controller state (regardless of actual input device). This would allow the input buffer to continue using the polling architecture, even if input is actually being read through events. Taking this approach could also simplify switching input devices and remapping keys as `InputAction` could be used.