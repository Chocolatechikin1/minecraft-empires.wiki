Upon meeting the requirements for a battle, a battle sequence begins. There can be 2 “views” of battle, a UI “Battle Map” and a “Normal View.” Additionally, depending on the type of battle (normal ground battle, siege, naval battle, ambush), the UI would be different (though not necessarily, most should just follow the base battle map).
## Battle sequence
To start a battle, enemy units must be close enough (likely within 100 blocks), which will then start the battle sequence. 
1. The user will be prompted with the battle map, which will ask them to deploy their units in either pre-set formations or player can place the boxes representing the units to move them in custom spots. The user can then choose a battle strategy, or just drag the unit boxes as the battle takes place. The user gets 30 seconds to pick and deploy.
2. Upon this, the enemy army will generate and begin moving to the player army, executing its own deployment and battle strategy. At this point, player has the option to go into Normal View. 
3. Real-Time Interaction: The battle progresses continuously in real-time. Players issue commands by clicking a friendly unit box and right-clicking a destination or enemy target on the map.  
- Waypoint Queue System: To execute complex strategic maneuvers (like flanking), holding Shift while right-clicking allows players to chain multiple movement coordinates together into a path queue. Units will follow this exact line of waypoints sequentially.
- Auto-Engagement: While following a waypoint path, if a friendly unit box physically collides with an enemy unit box, its remaining movement queue is automatically canceled, and it locks into a real-time engagement with that enemy.
* Withdrawal: Units actively locked in combat cannot be given normal movement waypoints. They must be issued a explicit "Withdraw" command, which triggers a deliberate delay before the unit breaks contact and backs away.
4. Resolution: Combat continues seamlessly until one army is completely destroyed or its morale breaks entirely, triggering a mass rout. 
### Battle Map
The default view of the battle. the battle takes place in a birds-eye view map (though considering an option for first-person combat), units would be split into the typical boxes used to represent units, and player would be able to drag and move the units accordingly, or select multiple using a right click select all feature. When enemy units engage, which occurs when the boxes representing the units comes into contact, damage will begin to be dealt to both sides, and depending on the stats of the units involved, the damage received will vary. This would go on until one unit is depleted and is wiped out, or a change in orders occur
### Normal View
Default POV of the player. Exception is that the players offhead is a banner. Player can choose one unit to attach to them (a cohort, squadron, etc) and the battle would commence normally. However, player loses tactical awareness of the battle and cannot control other units. However, a minimap (probably on the top right of the screen) would still show the battle map. Player can switch between normal view and battle map with a button from the inventory screen. Note: If a player is killed during the fight
-	IF PLAYER NOT PRESENT: Auto-resolve battles, if the armies are 2 AI controlled armies, the battle sequence will simply follow a set doctrine/strategy and that combined with unit stats and fortification/enemy army stats will determine the outcome of the battle in a set amount of time

<img width="633" height="618" alt="image" src="https://github.com/user-attachments/assets/e9fbbab9-90e5-41e3-8d97-b201ae6c9423" />

Sample UI of what a siege could look like.

<img width="633" height="400" alt="image" src="https://github.com/user-attachments/assets/c36c9222-8b0b-415a-8a1e-59be6df30ecf" />

Sample UI of what a standard battle could look like.