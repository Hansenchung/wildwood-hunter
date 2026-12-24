Wildwood — Creature Trail

A browser-based, monster hunting inspired creature-collecting RPG built as a single-file HTML/CSS/JavaScript game, accompanied by a custom pixel-art sprite asset pack.

Game Features

Three Playable Areas

Fernwood Meadow (Route 01): Tall grass encounters with wild creatures (Mossbit, Pebblit, Breezlet).

Bramblebrook Town: Safe haven featuring Keeper Rowan (hints & tips), Scout Mara (badge quest), the Apothecary Shop, and the Rest Center.

Whispering Cave: Higher-level zone with glowing crystal patches and cave creatures (Gloomwing, Crystol, and stronger Pebblit variants).

Turn-Based Battles & Catching: Battle wild creatures, use Potions to heal, and throw Trail Orbs with dynamic HP-based catch rates to add wild companions to your roster.

XP, Level-Up & Team Management: Winning battles grants XP to level up HP, Attack, and Defense. Switch between any healthy companion in Your Team during exploration or mid-battle.

Zero Dependencies: Runs directly in any modern web browser from a single .html file.

How to Play

Open index.html (or wildwood.html) in your web browser.

Move with Arrow keys, W A S D, or the on-screen directional buttons.

Walk onto area gates to travel:

⇑ North from Fernwood Meadow → Whispering Cave

⇒ South from Fernwood Meadow → Bramblebrook Town

⇐ / ⇓ Return to Fernwood Meadow

Weaken wild creatures in battle before clicking Throw Trail Orb to catch them.

Pixel-Art Asset Pack

This repository also includes custom pixel-art sprites designed with clean dark outlines and vibrant shading:

Creatures & 3-Stage Evolutions: Embercub, Mossbit, Pebblit, Breezlet, Gloomwing, and Crystol evolution lines.

Town & City Buildings: Rest Center, Apothecary Shop, City Café, Healing Center, and Multi-Story Apartment Building.

Environment & Tiles: Grass, dirt paths, water, forest trees, cave walls, crystal patches, crosswalk roads, streetlamp/bench, and plaza fountain.

Characters & NPCs: Player Trainer, Keeper Rowan, Scout Mara, Barista, Nurse, Student, Shopkeeper, Police Officer, and Commuter.

Items: 4 tiers of Monster-Catching Orbs and 4 tiers of Health Potions.

Recommended Folder Structure

wildwood/
├── index.html                  # Playable single-file browser game
├── README.md
├── .gitignore
└── assets/
    ├── monsters/
    │   ├── embercub/
    │   ├── mossbit/
    │   ├── pebblit/
    │   ├── breezlet/
    │   ├── gloomwing/
    │   └── crystol/
    ├── environment/
    │   ├── buildings/
    │   └── tiles/
    ├── npcs/
    └── items/
        ├── orbs/
        └── potions/


Technical Notes

Engine Import Tip: If importing the PNG sprites into Godot, Unity, or RPG Maker, set texture filtering to Nearest / Point (no filter) and disable compression to keep pixel edges sharp.

License

Add your preferred license here (e.g., MIT, CC-BY-4.0, or All Rights Reserved).
