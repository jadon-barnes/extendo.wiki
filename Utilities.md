To get started, import the `Extendo.Utilities` namespace at the top of your script.

# Math
The Math class is extremely useful. It contains methods for common calculations needed for game development.

|Method|Result|
|:-|:-|
|`Remap()`|Remaps an input value from A to B.|
|`Distance()`|Calculates the distance between two values.|
|`Direction()`|Gets the direction from A to B.|
|`SnapToGrid()`|Snaps the input value to a grid.|
|`Shortest()`|Returns the shortest vector length from an array of vectors.|
|`Longest()`|Returns the longest vector length value from an array of vectors.|
|`Damp()`|Lerp-based smooth interpolation that is NOT affected by frame rate.|
|`DampAngle()`|Lerp-based smooth interpolation for angle values that is NOT affected by frame rate.|
|`Spring()`|Creates a spring effect from the input value.|
|`SpringRotation()`|Creates a spring effect for rotation values.|
|`SpringForce()`|Calculates the force needed to create a spring effect.|
|`RotateAround()`|Rotates a vector point around a pivot point.|

# Timer

This class is used to quickly add timers to your scripts. Simply create a new instance of the class and call `Update()` to automatically process the timer.

|Property|Description|
|:-|:-|
|`duration`|The duration of the timer.|
|`repeat`|When enabled, the timer will start from 0 after reaching the duration value.|
|`Time`|The current time of the timer. This value counts upward from 0.|
|`TimeReversed`|The reverse of the current time of the timer. This value counts downard from `duration`.|
|`TimeValue`|Returns the progress of the timer. 0 = start, 1 = end.|
|`TimeValueReversed`|Returns the reverse of the timer's progress. 1 = start, 0 = end.|
|`DurationReached`|Returns `true` if the duration has been reached by the timer.|
|`Hours`|Returns the hours passed by the timer, counting up from 0.|
|`Minutes`|Returns the minutes passed by the timer, counting up from 0.|
|`Seconds`|Returns the seconds passed by the timer, counting up from 0.|
|`HoursReversed`|Returns the hours passed by the timer, counting down from `duration`.|
|`MinutesReversed`|Returns the minutes passed by the timer, counting down from `duration`.|
|`SecondsReversed`|Returns the seconds passed by the timer, counting down from `duration`.|
|`HoursExact`|Returns the hours (as a `float`) passed by the timer, counting up from 0.|
|`MinutesExact`|Returns the minutes (as a `float`) passed by the timer, counting up from 0.|
|`SecondsExact`|Returns the seconds (as a `float`) passed by the timer, counting up from 0.|
|`HoursExactReversed`|Returns the hours (as a `float`) passed by the timer, counting down from `duration`.|
|`MinutesExactReversed`|Returns the minutes (as a `float`) passed by the timer, counting down from `duration`.|
|`SecondsExactReversed`|Returns the seconds (as a `float`) passed by the timer, counting down from `duration`.|
|`onDurationReached`|`UnityAction` that is called once the timer has reached the `duration`.|

|Method|Description|
|:-|:-|
|`Update(time)`|Updates the timer by injecting the time manually.|
|`Update()`|Updates the timer automatically with `Time.deltaTime`.|
|`Reset()`|Resets the timer back to 0.|

# State Machine
This section is currently under construction.
## State
This section is currently under construction.