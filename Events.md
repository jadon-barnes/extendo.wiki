# Event Visibility Component

This component will invoke a Unity Event when the renderer component on the object it's attached with goes in or out of range of the game's render view. For this component to work, a component type of `Renderer` must be attached to the same game object.

<img width="562" alt="Screenshot 2022-11-28 at 19 23 33" src="https://user-images.githubusercontent.com/48486387/204415373-71429e17-655c-46c2-a561-2fed312a1703.png">

# Event Timer Component

This is useful whenever you need a timed event or repeating timed event. The Event Timer counts to a specified duration while the component is enabled. To stop or pause the timer, disable the component.

<img width="400" alt="Screenshot 2022-11-25 at 21 42 43" src="https://user-images.githubusercontent.com/48486387/204071241-e074b77f-47b2-4b6e-8c38-d87075782ed9.png">

|Property|Description|
|:-|:-|
|`resetOnEnable`|When the component is enabled, the timer will reset back to 0.|

|Event|Description|
|:-|:-|
|`onDurationReached`|Called when the duration is reached. Will also be called if the timer is set to repeat.|

This component makes use of the [Timer](Utilities#timer) class.