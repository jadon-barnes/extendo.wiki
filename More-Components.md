# Health Component

You can damage, heal, defeat, and revive the component, and have other scripts react based on the events it provides.

<img width="400" alt="Screenshot 2022-11-25 at 21 46 09" src="https://user-images.githubusercontent.com/48486387/204071282-87d8a6b7-a888-446d-8df8-526943a992db.png">

|Property|Description|
|:-|:-|
|`CurrentHealth`|Provides the current health of the component.|
|`IsFullHealth`|Returns true if health is full.|
|`maxHealth`|The maximum health the component has.|

|Event|Description|
|:-|:-|
|`onDamage`|When damaged, this event is invoked.|
|`onHeal`|When healed, this event is invoked.|
|`onDefeat`|When health is depleted, this event is invoked.|
|`onRevive`|When revived, this event is invoked.|

|Method|Description|
|:-|:-|
|`SetHealth(value)`|Sets health to a specific value set with no event calls.|
|`Damage(amount)`|Damages the health by an amount provided.|
|`Defeat()`|Defeat immediately.|
|`Heal(amount)`|Heal by the amount set.|
|`Revive(health value)`|Revive to the value set. Won't revive if amount is set below minimum health.|
|`Revive()`|Revive to full health.|

# Note Component

Ever needed to jot down a note about a specifc game object? This component allows you to directly place that note as a component. This serves no functionality to your game.

A rudimentary task manager is also available to you.

<img width="400" alt="Screenshot 2022-11-25 at 22 53 44" src="https://user-images.githubusercontent.com/48486387/204072822-abde0e39-30b4-460d-9a53-ebf71fc4e2b3.png">

|Property|Description|
|:-|:-|
|`text`|The text of the note.|
|Task Name|name of the task that needs to be done.|
|Task Done|Marks task as complete.|
|`url`|Link to any website.|

The context menu also provides extra functionallity.

<img width="200" alt="Screenshot 2022-11-25 at 23 04 08" src="https://user-images.githubusercontent.com/48486387/204073137-578b127e-6610-4086-9cd8-3ffc48fc95ed.png">

|Context Menu Action|Description|
|:-|:-|
|Go to URL|Opens your chosen web browser to the URL from the note.|
|Remove Completed Tasks|Removes all completed tasks from the task list.|

# Persist Component

Often, you'll want a game object to persist between scenes by calling Unity's built in function, `DontDestroyOnLoad()`. Rather than creating a completely seperate script just for this simple purpose, use this instead!

<img width="400" alt="Screenshot 2022-11-25 at 23 12 12" src="https://user-images.githubusercontent.com/48486387/204073306-c8aafeac-791f-47a0-a272-505d549eea66.png">