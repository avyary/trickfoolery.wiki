All enemies and attacks are implemented as children of abstract `Enemy` and `Attack` classes.
(Currently none of the `Attack` implementations implement/overwrite any of the attack methods - this will likely need to be done for more complex attacks/hitboxes)

All attacks (basic and angy) are child objects for their associated enemies, as shown below.

![](https://media.discordapp.net/attachments/1006731597707489381/1074043392587214848/Screenshot_2023-02-11_at_2.04.20_PM.png)

Enemy prefabs require the following script components:
- Custom Implementation of `Enemy` 
  - Drag the child Attack objects into the "Basic Attack" and "Angy Attack" fields
- Field Of View
  - Wireframes for the radius and viewing angle can be seen and modified in the editor

Attack objects require the following components:
- Custom Implementation of `Attack`
- (Hitbox) Collider
- (Hitbox) Renderer (this is only used for debugging/visualizing the hitbox - can probably be wireframed, will eventually be removed)

## `abstract class Enemy`
Properties:
* Manually set
  * `int maxHealth`: the enemy's maximum health
  * `int moveSpeed`: the enemy's move speed
  * `int maxAnger`: the number of taunts needed to cause the enemy to enter the angy state
  * `Attack basicAttack`: the child gameObject containing the basic attack hitbox and `Attack` script
  * `Attack angyAttack`: the child gameObject containing the angy attack hitbox and `Attack` script
* Internal counters
  * `int health`: the enemy's current health
  * `int anger`: the enemy's anger, increased by taunting
  * `EnemyState state`: the enemy's current state - see `enum` description belowimplementation script

Methods:
* `void GetEnemyStatus(string name)`: for debugging - logs the enemy status, including name, health, anger, and state
* `void TakeHit(int damage, float stunTime)`: invoked when colliding with an attack hitbox - process receiving a hit, then stun for `stunTime` seconds or die if `health <= 0`
  * could be changed to return damage received (`!= damage` if shielding)
* `IEnumerator GetStunned(float stunTime)`: puts enemy in Stunned state for `stunTime` seconds
* `IEnumerator Die()`: process death animation and any side effects
* `void GetTaunted(int tauntValue)`: invoked when player taunts and enemy is in taunt radius - increase `anger` by `tauntValue`, defaults to 1
* `void Attack(Attack attackObj)`: progresses the enemy's `state` through `Startup`, `Active`, and `Recovery` before returning to `Passive`
  * will need to be expanded to take in animations associated with each attack state
  * if the enemy moves while attacking, will need to be handled in `Update()` switch statement during `Startup`/`Active`/`Recovery` state(s)

Unity Event Functions
* `void Start()`: initializes properties, sets `state` to `Passive`

### Implementation notes
#### Update()
Update() is currently a switch statement with a different case for each state that has a different behavior (ideally this could be abstracted into `Enemy` but I can't think of how to extend a switch statement with inheritance).

Example pseudocode:
```
void Update() {
    switch(state) {
        case EnemyState.Passive:
            [code for enemy behavior when looking for player]
            break;
        case EnemyState.Tracking:
            [code for enemy behavior when following player]
            break;
    }
}
```

### `enum EnemyState`
All enemies are in one of the following states. Used in `Update()` to determine how the enemy behaves.
* `Passive`: enemy has not seen the player yet, is patrolling
* `Tracking`: enemy has seen player and is pathing towards them to get in attack range
* `Startup`: enemy is starting their attack - hitbox not yet active
* `Active`: enemy is attacking - hitbox is active
* `Recovery`: enemy has finished attacking - hitbox no longer active
* `Stunned`: enemy has been stunned by an attack or trap and cannot move or attack
* `Dead`: enemy is dead

## `abstract class Attack`
Properties:
- Manually set
  - `float startupTime`: the amount of time in the attack animation before the hitbox is activated ("winding up" the attack"
  - `float activeTime`: the amount of time in the attack animation where the hitbox is active
  - `float recoveryTime`: the amount of time in the attack animation where the enemy recovers from attacking
  - `int damage`: the amount of damage the attack does
  - `float stunTime`: the amount of time the attack stuns the receiver
  - `float range`: the enemy attacks once in `range` distance of the player - ideally, the attack hits once in this range

Methods:
- `void Activate()`: enables the hitbox collider and renderer
- `void Deactivate()`: disables the hitbox collider and renderer

Unity Event Functions
- `void Start()`: initializes properties
- `void OnTriggerEnter(Collider other)`: invokes `TakeHit()` on colliding enemies and the player