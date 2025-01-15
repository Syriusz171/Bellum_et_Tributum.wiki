Terrains are important part of Bellum    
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
 are place for mining activity. Same movement cost as empty tile.
- Mountains
![mountain2](https://github.com/user-attachments/assets/87c678d4-e848-47a3-b2b6-25b2ffbc2c28)
![mountain1](https://github.com/user-attachments/assets/523676c9-3169-47e5-839e-282317fa615d)
 blocks movement of armies, but they movement cost is as low as 2.0.
- Track 
![track_SN](https://github.com/user-attachments/assets/9d4a25eb-d465-4765-9289-0546ce355787)
 Cost only 0.5 movement (or marches as it is called in the game files) to move into.
### Terrain generation type:
- Flats are the oldest map, features the only mountain in the middle and no more,
- Track map features tracks that allows for faster movement and a great deal of mountains,
- Start terrain generation type makes 6x6 small map in corner of the main menu.
- Deserted (unused) map has more empty tiles than orther map types.
### How does the terrain generator work?
- First Bellum tries to generate terrain on all tiles,
- Then it attemps to create new mountains, forests and fertile lands next to existing ones,
- For new terrain it tries again make new ones but with diminishing result.
- Terrain generator stops when no more terrain was created.
- Next cities are generated,
- Finally tiles where cities are founded are cleared.
### For more information ask in the disscussions tab!
