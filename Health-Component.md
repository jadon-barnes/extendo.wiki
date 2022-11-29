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