To ensure battles aren’t the same repeat slog match, some stats would be tracked to ensure some diversity in engagements
## Stats tracking
Each cohort will have a score from 1-100 for endurance, strength, health, speed, and morale. These stats increase with each engagement they participate in and survive. Individual centuries won’t get buffs if separated. Routs decrease morale
* Endurance: this stat tracks a units ability to fight effectively
* Strength: tracks the damage a unit's soldiers can inflict
* Health: the health of the cohort, defaults to 100 for all new units and will typically follow a downward trend, unit cannot heal once damage is taken
* Speed: movement and flanking capability
* Morale: controls unit cohesion, a low morale can result in routs, desertions, or mutiny
Current stat progression, subject to change:
## Progression
For every battle a unit takes part in and survives, they gain XP. Stats are applied in the following:
- Round-robin: every 50 xp gained, the unit earns 1 stat point. Instead of randomly choosing a stat or letting the player choose, the mod cycles through each stat
- Veteran bonus: Every battle a unit survives, an xp multiplier is applied, incrementing by .1 for each battle. for example, a cohort which survived 5 battles gets a 1.5x xp multiplier
- Gear upgrades: when cohorts hit certain total xp milestones, their gear that they have is automatically upgraded
## Unit composition
Units can lose individual soldiers during battle, in which the unit numbering and ordering will remain the same, until all soldiers In the unit are wiped out, in which the unit then disappears from the management menu

## Disbandment
If a unit becomes too weak, or if the player wishes to disband a unit (which they would need to do when going from republic to empire), the player can choose the disband option in the management menu, which the unit then disbands. The unit loses its experience and soldiers, and if the player wishes to raise the unit with the same number it will be treated as a fresh army and receive no starting buffs
## Campaign
we have a "Campaign" class that tracks this army (or multiple armies if the player wants). this class is called when a player creates an army and moves it to non friendly territory or if the army is directed near an invading army. the class allows armies to execute multiple battles, sieges, and territory grabs without disbanding. the campaign class would allow the player to use cohorts (instead of raising city garrison troops, these would be locked from the initial low morale) to garrison settlements as they wish. the garrisoned settlements would gain a "Martial Law" buff to loyalty, preventing the settlement from rebeling while the loyalty levels rise (dont think this is defined yet?). this would continue until the player is satisfied AND there are no more enemy armies threatening the newly conquered territories OR settlements (and later we could add a negotiation system but for now that should work), then the player can go to their army management screen (ComposeArmyScreen.java) and disband, the server checks if those 2 conditions are met and if so the army is disbanded, cohorts who werent stationed in the new territories would return to their previous positions pre-campaign.
## Logistics and supply lines
Armies in enemy territory must maintain connection to a friendly settlement or marching camp via roads or adjacent controlled regions. Loss of logistics results in morale and endurance debuffs every day connection is lost, exception of scouting units
## Army
Formed during a campaign (attack or defense). At minimum can consist of one cohort or calvary wing (or equivalent auxillary size), but can at max be 6 legions (not too sure yet). Legions maintain unit separation, but just “bundled” into one army 
## Rout
If a unit’s morale is too low, during an engagement they will begin to flee, during which the player cannot control the unit’s actions. A routing unit will be unable to be controlled until the unit falls all the way back to friendly territory, 500 blocks back, or into a marching camp or settlement. During a rout, any nearby unit will lose morale points, and can trigger their own routs if their morale is low enough

