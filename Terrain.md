Terrain is important part of Bellum et Tributum    
Terrain is a type of tile:  
- Empty tile has no resourses and costs 1 movement to move into.
- Forests
![woods](https://github.com/user-attachments/assets/4170e5e4-07d1-4df6-8a27-c3466320cc3c)
 allow to generate wood by settling a village on them. Costs 1.5 movement to move into them.
- Fertile lands
![fertile_land](https://github.com/user-attachments/assets/0e89bf3e-084a-4e6c-8d77-3e505ee13345)
![fertile_land2](https://github.com/user-attachments/assets/92befe29-b2bf-48b9-ba41-48d4535ca79b)
 are area to farm. Same movement cost as empty tile.
- Gold deposits 
![gold_deposit](https://github.com/user-attachments/assets/3fd1b60b-b5ae-44f6-9f11-8664bee5ce46)
 are place for mining activity. Same movement cost as empty tile. Quite rare
- Salt deposits 
![salt_deposit](https://github.com/user-attachments/assets/73e18fcb-c607-482a-9ef1-1771129af018)
can be mined with lower efficiency and cost than gold deposit. More common than gold deposits.
- Mountains
![mountain2](https://github.com/user-attachments/assets/87c678d4-e848-47a3-b2b6-25b2ffbc2c28)
![mountain1](https://github.com/user-attachments/assets/523676c9-3169-47e5-839e-282317fa615d)
 blocks movement of armies, but they movement cost is as low as 2.0.
- Water 
![water1](https://github.com/user-attachments/assets/e66a3148-12d4-4129-ae0a-ef6c2e968330)
![water2](https://github.com/user-attachments/assets/c6e99dae-ade0-4eea-b10b-d975439cec22)
(work in progress) required boat for travel. Villages cannot be found on it.
- Track 
![track_SN](https://github.com/user-attachments/assets/9d4a25eb-d465-4765-9289-0546ce355787)
 Cost only 0.5 movement (or marches as it is called in the game files) to move into.
### Terrain generation type (also known as "maps"):
- Flats are the oldest map, features the only mountain in the middle and no more,
- Track map features tracks that allows for faster movement and a great deal of mountains,
- Rich center map has (almost) all resourses between players. Players are forced to fight for resourses,
- Start terrain generation type makes 6x6 small map in corner of the main menu.
- Deserted (unused) map has more empty tiles than orther map types.
- Yorktown and Bastion maps are pre-made! They are always the same.
### How does the terrain generator work?  
NOTICE! This applies to new MK2 generation mechanic, "rich center" map uses old MK1 generator!  
- First Bellum et Tributum tries to generate terrain on all tiles,
- Then it attemps to create new mountains, forests and fertile lands next to existing ones,
- For new terrain it tries again make new ones but with diminishing result.
- Terrain generator stops when no more terrain was created.
- Next cities are generated,
- Finally tiles where cities are founded are cleared.
### For more information ask in the disscussions tab!
