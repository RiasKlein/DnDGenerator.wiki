## About Exp-Pool

In short, the exp_pool utility assists in creating encounters of a certain difficulty.  

D&D 5e classifies the difficulty of an encounter by categorizing it as easy, medium, hard, or deadly. To evaluate the difficulty of a certain encounter, the DM must calculate the exp threshold for the party and compare it to the modified total exp of the monsters in the encounter.

If exp_pool is given the party size and the level of the party, it will calculate the modified exp thresholds for each of the encounter difficulties. For example, a level 2 party with 4 members will find a single monster worth 600 exp to be 'hard'. 

Exp_pool can also be given the number of enemies in the encounter for a modified calculation. For example, a level 2 party with 4 members will find 2 monsters with a total of 300 exp to be 'hard'. The modification isn't surprising since the difficulty of a certain challenge increases drastically when facing more monsters in D&D 5e.

## Exp-Pool Usage

In the DnDGenerator Launcher (DnDGenerator.py), the command to use the exp_pool utility is simply exp_pool.  

The required parameters are party_size (p is also acceptable) and level (l is also acceptable). The following commands return the exp thresholds for a level 3 party with 4 members:
* exp_pool l=3 p=4
* exp_pool level=3 party_size=4

The optional parameter, enemy_count (e is also acceptable), is the number of enemies in the encounter. The following commands return the exp thresholds for a level 2 party with 3 members who are fighting 5 monsters.
* exp_pool l=2 p=3 e=5
* exp_pool level=2 party_size=3 enemy_count=5