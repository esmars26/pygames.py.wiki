## How to Play
The game will ask you to name your pet, make sure it's easy to remember.<sup>1</sup> <br>
Your pet has a food and outside timer<sup>2</sup> that will cause your pet to bark. Feed your pet or take it outside to reset the timers, respectively. <br>
### Inside Actions
When in your house, the available commands are:
* feed `{dog_name}`
* go outside
* play with `{dog_name}`
* put `{dog_name}` in their crate
  * let `{dog_name}` out of their crate
  * sleep
### Outside Actions
When outside your house, the available commands are:
* walk `{dog_name}`
* go inside
* play with `{dog_name}`
* let `{dog_name}` off the leash <br><br>

**Important: Commands must be entered as listed.** <br>

***
<sup>1</sup> Your pet's name should replace `{dog_name}` when entering commands. <br>
<sup>2</sup> Every action decreases the `food_time` and `outside_time` variables. Both variables have an initial value of 10.