# RpgMaker-MZ-Demo

PHASE 1: Database First
Start with Actors. Create all your playable characters with their base stats, starting levels, and class assignments. Don't worry about perfect balance yet — just get them in there.
Then do Classes and Skills. Define what each class can do and what skills they learn at which levels. Keep it simple at first — you can always add more skills later.
Next set up Items, Weapons, and Armor. Create the basic gear and consumables your game needs. Think about progression — what does early game gear look like versus late game. Again, don't overthink the numbers yet.

Then Enemies and Troops. Build your enemy roster and group them into troop formations. Assign basic stats and attack patterns. You need these before you can test combat on any map.
Finally Common Events. If you know you'll need systems that run across multiple maps (like your cursor system, a day/night cycle, or a hunger mechanic), sketch them out as common events now.
The reason you do the database first is that everything else references it. Maps need enemies for encounters, shops need items to sell, chests need loot to give. If the database is empty, you can't properly graybox anything.

PHASE 2: Map the World Structure
Don't build detailed maps yet. Instead, create every map your game needs as a simple graybox — plain tiles, correct dimensions, correct connections between maps.
Start with a world map or hub if your game has one. Then build each area as a simple rectangle with the right number of rooms or zones. Use basic tilesets, no decoration. The goal is to walk through the entire game from start to finish and confirm the flow makes sense. Set up all your Transfer Player events between maps so you can walk from the starting area to the final dungeon. This is your game's skeleton.

PHASE 3: Main Story Events
Now walk through your grayboxed world and add the story beats. Place NPCs with their dialogue, add cutscenes, set up the key moments where the player receives quests, learns information, or triggers boss fights.
Use switches and variables to track story progression. Name them clearly — something like "Ch1_DefeatedBoss" or "HasKeyItem_CrystalOrb" — because you'll have dozens of them by the end and vague names become impossible to manage. Don't worry about making cutscenes look good yet. Just get the text and logic in place so you can play through the entire story from beginning to end.

PHASE 4: Combat Balancing
Now that you can play through the whole game, start testing the combat. Fight every encounter, check if the difficulty curve feels right. Adjust enemy stats, player skill progression, and gear availability.
This is where you tweak all those numbers you set up loosely in Phase 1. It's much easier to balance when you can actually play the game end to end rather than trying to guess numbers in a vacuum.

PHASE 5: Detail the Maps
Go back through every map and replace the graybox tiles with proper art. Add decorations, lighting effects, parallax backgrounds if you're using them, and environmental storytelling details.
This is also when you add treasure chests, hidden paths, optional NPCs, and environmental puzzles. The reason this comes late is that map layouts often change during Phases 3 and 4 — you might realize a dungeon needs an extra room or a town needs a second exit. Decorating a map you're going to restructure is wasted time.
