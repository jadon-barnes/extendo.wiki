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