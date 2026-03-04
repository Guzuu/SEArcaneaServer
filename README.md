# ARCANEA — Edition 3

A mod collection and server configuration for **Space Engineers**, Arcanea server — Edition 3.

🔗 **Steam Workshop collection:** [Arcanea Edition 3](https://steamcommunity.com/workshop/filedetails/?id=2429490168)

> **Tip:** It's best to keep the mods separate — if one breaks, the others will still work. They are built independently of each other.

---

## 📦 Included Mods

### 1. ARCANEA 2187 — Server Mod

Features a unique **Skybox** designed to support RP storytelling. The system's location is based on our real position in the universe and reconstructs the view from the **Triangulum Galaxy**.

**Changes:**
- New ship speeds based on ship size
- Changes to asteroid generation
- Standardized prices for certain items sold at NPC stations

> ⚠️ **Note:** The `VoxelMaterials_asteroids` file should be removed from this mod, as it may conflict with the *Arcanea Resources Mod* in the future. For now it is being overwritten by the mod load order.

---

### 2. Arcanea Resources Mod

Reworks the resource generator and makes minor economy changes.

**Resource distribution:**

| Location | Resources |
|---|---|
| Earth | Everything except platinum, uranium, and gold |
| Moon | Platinum, cobalt, small amounts of gold, ice at the poles |
| Alien Planet | Everything except silver and platinum; uranium fairly deep and not in large amounts |
| Europa | Ice only |
| Asteroids | Iron, nickel, silicon |

**Economy:**
- You cannot buy platinum, silver, gold, or uranium ingots or ore from NPCs
- You cannot buy items or components containing platinum, uranium, or gold from NPCs
- These restrictions do **not** apply to vehicles and ships
- You can still sell everything and buy ships and vehicles freely

---

### 3. Arcanea Respawn Mod

Respawn Pods are available on Earth only. The modified pod includes:
- An LCD screen with important server information
- 6 extra magazines
- 10 medkits
- 10 powerkits

---

### 4. Arcanea Stations

Adds **3 player-built stations** to the prefab pool and introduces a new NPC faction — **TAU Traders**.

**Station GPS coordinates:**
```
GPS:Station Terra:717528.23:-449446.39:-478228.46:#FF75C9F1:
GPS:Station Belt:-248505.37:26263.92:-12873.72:#FF75C9F1:
GPS:Station Center:0:0:0:#FF75C9F1:
```

---

### 5. Arcanea Limits Fix

Merges block limits as follows:
- Assemblers / Industrial Assemblers → one shared limit
- Refineries / Industrial Refineries → one shared limit
- Sorters / Industrial Sorters → one separate group

---

## 🌌 Solar System

The asteroid cluster near the center of the system is actually a hand-placed asteroid belt made up of manually pasted uranium, gold, and magnesium asteroids. These asteroids are subject to voxel cleanup and therefore regenerate over time.

---

## ⚙️ Server Settings

| Setting | Value | Description |
|---|---|---|
| World boundary | 5,000 km diameter | Going past the limit triggers a warning, then the ship disappears and the character dies. Jump drives cannot jump past this boundary (same behavior as jumping into a planet). |
| Asteroid density | 0.05 (down from 0.35) | Asteroids are now spaced roughly 40 km apart |
| Rotor heads, advanced rotor heads, and piston heads | Removed from block limits | These blocks are used decoratively (including by NPC ships). Removing the limit on heads does not affect the limit on the functional parts. |

Every Respawn Pod contains information about the world boundary and a GPS coordinate for the world center.

All other settings remain unchanged from the previous Arcanea edition config.

---

## 💾 World Saves

Two world save files are included:

| File | Description |
|---|---|
| `[PL] Galaktyka TriangulumAE` | World with economy already generated and Arcanea Stations placed |
| `[PL] Galaktyka TriangulumBE` | World with economy **disabled** and no Arcanea Stations — a backup in case of economy issues or if a restart is needed |

> **Note:** Both saves share the same mod list and the same solar system layout. The only difference is the economy. NPC factions and stations can only be generated **once per save**, so having a clean backup is essential.

---

## 🚀 Installation Guide

1. Clear your `Torch/Instance/Saves` folder
   > Move your current saves somewhere safe for archiving first.
2. Paste in the appropriate save folder.
3. Launch Torch.
4. Go to **Configuration**, select the world from the list, and click **Import World Config**.
5. Check the **Mods** tab and make sure all 4 mods are present.
6. Start the world.

### Alternative Safe Respawn

Because all blocks belonging to NPCs are set to *Share with my faction* — which gets overwritten whenever a station resets, which happens fairly often — a safe respawn point on one of the Arcanea Stations could not be implemented natively. A separate grid was created to be pasted in after the server starts.

🔗 [Grid on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2433380137)

---

## ⚠️ Known Issues

- **Unique trade offers** — creating unique offers for TAU Traders would require an additional economy mod and more prefabs. For now, TAU Traders remains a standard NPC Trader faction.

---

## 👥 Credits

**Created by:** Dizzy  
**Help and contributions:** aktg.pl, Tyberiasz, and others
