Here you can find a few pieces of information about how Bellum works.  
## Movement system  
A very important aspect of Bellum et Tributum is movement as armies need to move first before fighting. Let me tell you how it works:  
Each army has a movement (also called march) value which determines how far the army can move:
- Spearman , an archer, guard and a settler all have march value of 3,
- Horseman has value of 4,
- Catapult has only 2.5.  
- Ships have value of 4.
- Alpinist unit has value of 3.5.
### Movement cost
Also each tile has its own cost that army has to 'pay' in order to move into it and a 'movement type':
- Empty tile, fertile lands and gold deposits all have movement cost of 1, and movement type of 1,
- Forest has cost of 1.5 and type of 1,
- Track has cost of 0.5 (the smallest in the game) and type of 1,
- Water tiles have cost of 1 and type of 2.
- Searocks are like water tiles but with cost of 1.5.
- Mountains have cost of 3.5 and type of <ins>5</ins>. 
- High mountains are impassable. 
Movement type is type of surface; 1 is land, 2 is water and 5 is mountains.  
Unit cannot move into tile that has other than its movement type. To move an army into a water tile, you need a ship there!
Mountains are only passable to alpinist units!
## Combat system
In Bellum your armies can fight, kill other armies and conquer villages. Here it is explained how it works:  
Each army has a few statistics that have influence on combat:
- Base attack (BS) is base strength of your (or enemy's) army when attacking,
- Base defence (BD) is base strength of army when defending,
- Anti-infantry bonus (AI) is bonus to strength when fighting against infantry formations,
- Anti-cavalry bonus (AC) is the same as anti-infantry but agaist cavalry formations,
- Siege bonus (SB) is added when army is attacking a village or a town,
- Village bonus (VB) is added when army is defending in town or a village,
- Health is ... well, health. If it is negative or zero, unit dies. Health below 50% of max health gives negative 1 to strength.  
On top of that in combat matters:  
- Food, if you do not have some, you get -3 to strength,
- Defence strength of village if army is defending in it. 0.5 of village's strength is added to army's strength.
### Damage  
Damage is calculated using this formula:  

Damage taken by army 2 = (1.5*((Strength of army1 * 1.1 +1)- 0.6 * strength of army2))+4  
Damage taken by army 1 = (1.5*((Strength of army2 * 1.1 +1) - 0.6 * strength of army1))+4  
  
### Important information about combat!  
- Damage cannot be lower than 4.  
- Villages are able to defend on their own but they are so weak that single army can conquer them.
- Cities have large health (225) and high defence strength (30). You will need a large army to conquer it.
- Catapults have terrible negative anti-infantry and even worse anti-cavalry bonus as well as low health.  
They are only good when attacking cities or villages.
- Archers have low health and base attack since they are made for defence.
- After conqering a village it will not work for a few turns.