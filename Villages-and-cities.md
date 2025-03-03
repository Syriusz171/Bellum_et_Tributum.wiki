### Villages and cities  
Villages and cities are very important in Bellum et Tributum as they create resourses and armies.  
## Village types:  
There are a few types of villages in this game:
- City
![city](https://github.com/user-attachments/assets/4f1ba69f-b0ee-423d-b427-656f36e8a8cb)
 is your starting point. It has very high health (225) and defence strength (30) so it is very hard to capture it.
  - It produces 5 gold per turn and 10 spears using 2 wood. Also it consumes 3 food per turn,
  - Unlike villages, it can recruit multiple armies in the same turn.
  - Cannot be founded!
- Villages have similar costs to each other and also the same defence and health.
  - Lumber-producing village (ID:1)
![village_lumber](https://github.com/user-attachments/assets/76bc48a7-d541-4492-bf6e-40475bb68dc1)
 makes 5 lumber per turn and pays taxes of 0.1 gold per turn.
  - Farming village (ID:2)
![village_food](https://github.com/user-attachments/assets/db0be119-ca82-415b-a66b-e43d2999737b)
 makes 6 food per turn and pays taxes of 0.1 gold per turn.
  - Spear-producing village (ID:3)
![village_spear](https://github.com/user-attachments/assets/bfa39c84-900b-444e-b7ff-6cefb3a048dc)
 makes 5 spears per turn using 1 lumber and pays taxes of 0.15 gold per turn.
  - Bow-producing village (ID:4) 
![village_bow](https://github.com/user-attachments/assets/1dd5533c-863b-4596-8b19-57182259d46b)
makes 1 bow per turn using 1.05 lumber and pays taxes of 0.15 gold per turn.
  - Gold-mining village (ID:5)
![village_gold](https://github.com/user-attachments/assets/cb2aaaab-7dbf-45a6-bea6-63295ca6dbf1)
 mines 10 gold per turn using 1 lumber. Pays taxes of 0.2 gold per turn.
  - Salt-mining village (ID:6) produces 6 gold per turn using 0.75 lumber. Pays taxes of 0.15 gold.
  - Port town (ID:8) produces 2 spears and 0.5 bows per turn. Pays taxes of 3 gold per turn.
## Food consumption
- City eats 3 food per turn.
- 'Lumber', 'spear' and 'bow' villages all eat 1 food per turn.
- Gold-mining village eats 2 food per turn.
- Salt-mining village eats 1.15 food per turn.
- Farming villages used to not eat but now they do eat 1 food per turn.
### Warming  
Villages eat food even when they are ruined (even the farming one)!  
## Production of goods:
Production of goods <ins>does not stop when player is out of food </ins>, however **it does** when village is ruined.  
If player's lumber stocks are too low, bows and spears are not produced, until there is enough lumber.  
## Founding villages:
In order to found a village you will need a settler. Settler can found villages at a cost of:
- Gold-mining villages cost 10 gold, 8 lumber and 1 food,
- Other villages cost 5 lumber and 2 gold,
- Cities cannot be founded yet.  
Village must be placed on right tile:
- 'Lumber' village requires woods (also known as forests),
- Farming village needs fertile lands,
- Gold-mining village requires a gold deposit.  
## Combat  
All villages (not a city) have defence of 6 and health of 33. It means single army can easily conquer one.  
If village is defended by an army, village helps army using half of it's defense strength.  
When army is attacking a village or a city, it gets siege bonus, defending unit gets village bonus.  
If town health is below 0 the town becomes ruined and has negative health up to -10. Ruined villages are white in 'o' mode.  
It will stay as ruinded until health <= 0.  
Even if town is ruined, armies can still defend it.  
When village health is <=0 and no army is defending it, it can be conquered.  
Villages, like armies, health 2 health per turn.
## Creating armies in villages
- You can recruit armies in villages every 5 turns (if it is not a city).
## Tips
- **More villages means more wealth.** The Sheriff of Nottingham would be proud!  
- Keep on expanding to collect more resourses to expand more for more resourses. The factory must grow.
- Prevent enemy from conquering your villages as they are yours.
## Some pseudo-random pieces of information:
- Villages have morale.
