Q/A
---

What is SocketNukes?
> SocketNukes is a *spiritual port* of ICBM (Classic) for 1.16.4

What is the core tenant of SocketNukes?
> "our core tenant is ***nukes***" - sciwhiz12

What are the *core* features?
> - Explosives
>   - Tiered 1-4
> - Grenades
>   - Throwable Versions of Explosives
>   - Available for all Tier 1 Explosives
> - Minecarts
>   - Explosives in a cart
>   - Available for all Tier 1 and 2 Explosives
> - Missiles
>   - Launch-able Versions of Explosives
>   - Available for all Tier 1 to 3 Explosives
>   - TODO: Consider handling of Tier 4
> - *Containment* (Reinforced Concrete / Reinforced Glass)
>   - Obsidian Alternatives / Blast-Resistant 

What are the *expanded core* features?
> - Explosives
>   - Hand-held Defuser
>     - Turns placed explosives back into item form
>     - TODO: Consider if this is necessary, Do we make explosives safe to break? (1.7 made TNT safe to break by hand)
>   - Remote Detonator
> - Missiles
>   - Rocket Launcher
>     - Handheld launching of Missiles (Upto Tier 2)
>   - Launcher Platform / Support Frame / Control Panel
>     - Multi-block
>     - Allows Launching of a Missile to a set of coordinates
>     - Allows Launching of a Missile remotely over a certain frequency
>     - Tier of Platform effects effective range, Tier of Support Frame effects accurracy
>     - Tiered (1 - 3) (Corresponding to the maximum )
>   - EMP Tower
>     - Disables Missiles / Electronic Devices in a certain range on a redstone signal
>   - Cruise Launcher
>     - A simplified assembly of T3 Launcher Platform / Launcher Frame meant to be used in the 'field'
>   - Radar Gun
>     - A handheld tool that when right click copies the coords of the block your looking at into memory
>     - When right clicked on a *Launcher Control Panel* copies the coords from memory into the panel

// TODO: v Redesign this - ICBM was based on a set of 255 Frequencies for *Security Gameplay* (find correct terminology), this might be straying to far from our core tenant

>   - Laser Designator
>     - A handheld tool that when right click sends a set of coordinates to a frequency
>     - Can trigger multiple launchers on the same frequency. The missiles should not collide
>     - Requires a Control Panel T3
>     - (Improved version of the Radar Gun)
>   - Radar Station
>     - Displays all Players/Missiles/EMP Towers/Radar Stations nearby
>     - Can emit a redstone signal when a missile is within a certain range.  
>   - Signal Disruptor
>     - Prevents a Player from showing on a Radar Station when inside their inventory

// TODO: ^ Redesign this

>   - Tracker
>     - Acts as a compass to an entity. Set via left click

What are the *non-core* features?
> - *Security*
>   - Camouflage Blocks
>   - Glass Button
>   - Glass Pressure-plate
>   - Spikes
>     - Normal / Poison / Flammable
>   - S-Mine

What are the actual explosives?
> - Tier 1
>   - Anvil 
>     - Explodes into anvils and deal mass damage to anyone they hit
>     - The explosion deals no damage or breaks any blocks
>   - Shrapnel
>     - Explodes into arrows and deal mass damage to anyone they hit
>     - The explosion deals no damage or breaks any blocks
>   - Chemical
>     - Slowly spawns a large cloud of green smoke
>     - Smoke applies the Poison, Nausea, Hunger, Weakness and Mining Fatigue effects to all entities inside it
>     - The explosion deals no damage or breaks any blocks
>   - Condensed
>     - Instantly Explodes
>     - Roughly 2~3x as powerful as regular tnt
>   - Debilitation
>     - Slowly spawns a large cloud of gray smoke
>     - Smoke applies the Poison, Mining Fatigue and Slowness III effects to all entities inside it
>     - The explosion deals no damage or breaks any blocks
>   - Incendiary
>     - Spawns fire in a large radius
>     - The explosion deals no damage or breaks any blocks
>   - Attractive
>     - Pulls Players/Mobs in during the explosion at high speeds
>   - Repulsive
>     - Pushes Players/Mobs away during the explosion at high speeds
> - Tier 2
>   - Breaching
>   - Contagious
>   - Fragmentation
>   - Rejuvenation
>   - Sonic
>   - Thermobaric
> - Tier 3
>   - Anti-Gravitation
>   - EMP
>   - Ender
>   - Endothermic
>   - Exothermic
>   - Hypersonic
>   - Nuclear
> - Tier 4
>   - Antimatter
>   - Red Matter

TODO:
- Special Missile Types
    - Anti-Ballistic Missile
    - Cluster Missile
    - Homing Missile
    - Nuclear Cluster Missile