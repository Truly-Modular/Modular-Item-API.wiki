Application events are specific events(an entity taking damage, and item dropping, etc.) that some module properties use to define dynamic behavior.
Not every property supports every event, so make sure you use events supported by the property in question.
Every period(.), underscore(_), and hyphon(-) in event keys are interchangeable. For example, where a period is shown, you can also use an underscore.

## Hurt
**Key**: `hurt`
The hurt event fires when an entity takes damage. This is typically used for attack detection, as is the case for the [Potion Effect Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List#potion-effect-property).

## After Hurt
**Key**: `hurt.after` -
In most cases, this isn't different to the Hurt event. Most of the time you can get away with using Hurt, but in cases where that doesn't work use this instead.

## Item Drop
**Key**: `item_drop` -
Fires when an item is dropped.

## Item Pickup
**Key**: `item_pickup` -
Fires when an item is picked up.

## After Item Pickup
**Key**: `item_pickup.after` -
As with the relationship between Hurt and After Hurt, this is nearly no different to Item Pickup. The only difference is in technical functionality, which the average addon creator should not be concerned about.

## (_Unused_) Enter Chunk
**Key**: `enter_chunk` -
Fires when an entity enters a new chunk.

## Ability Start
**Key**: `ability.start` -
Fires when you start using(start holding down right-click, in most cases) a modular item's [Ability](<page that doesn't exist yet>).

## Ability Tick
**Key**: `ability.tick` -
Fires every tick you're using(holding down right-click) a modular item's [Ability](<page that doesn't exist yet>).

## Ability Stop
**Key**: `ability.stop` -
Fires when you stop using(stop holding down right-click or you change slots/drop the item) a modular item's [Ability](<page that doesn't exist yet>).

## Ability Stop Using
**Key**: `ability.stop.using` -
Fires when you stop using(stop holding down right-click) a modular item's [Ability](<page that doesn't exist yet>).

## Ability Stop Holding
**Key**: `ability.stop.holding` -
Fires when you stop holding(change slots or drop the item) a modular item's [Ability](<page that doesn't exist yet>).

## Ability Finish
**Key**: `ability.finish` -
Fires when the use time for a modular item's [Ability](<page that doesn't exist yet>) reaches its maximum value.

## Ability End
**Key**: `ability.end` -
Fires during both the `ability.finish` and `ability.stop` triggers.