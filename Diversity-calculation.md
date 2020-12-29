Notation: names that are formatted `**like this**` refer to config values.

### Food Queue

This mod tracks the past `**queueSize**` foods that a player has eaten in a queue. Whenever a new food is eaten, a food is added to the queue. If the queue is overfilled, then the oldest food tracked is removed.

### Diversity Contribution

Only the **most recent** of each type of food can count towards food diversity. That means only unique foods in the food queue can contribute to diversity. This is not configurable.

For example, if I ate steak 1, potato, apple 1, steak 2, apple 2, in that order, the only foods that contribute to diversity are potato, steak 2, and apple 2.


For each of the unique foods in the food queue, they each contribute to the total food diversity score according to the formula `diversity contribution = base diversity * time penalty`.

The base diversity is equal to the complexity defined in `**complexityUnparsed**` if defined, or equal to `**defaultContribution**` if not.

The time penalty is a multiplier that penalizes the diversity contribution based on how far in the past you last consumed that type of food. By default, this is just a linear function that starts at 1 for the most recent eaten food and goes to 0 for the last food in the queue. It looks like the following graph, where the x-axis represents the position in the queue, where 0 is the most recently eaten food.

<img src="https://github.com/Kevun1/Spice-of-Life-Potato-Edition/blob/1.16/GitHub/default.png" width="400" height="400" />

However, the config file offers config options for `**minContribution**`, `**startDecay**`, and `**endDecay**`, which make the penalty function look like this:

<img src="https://github.com/Kevun1/Spice-of-Life-Potato-Edition/blob/1.16/GitHub/configured.png" width="500" height="400" />

So you might ask, why does any of this matter? Why would I configure this at all? Well, normally you wouldn't need to tweak any of the values, and the only thing you might want to change is `**queueSize**` according 

