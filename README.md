# ShadowEscape
SHADOW ESCAPE - JAVA SWING GUI

Files:
- ShadowEscape.java : main game, Swing GUI window, menus, online co-op logic
- Theme.java        : game theme graphics (stone, forest and ice styles)
- PixelArt.java     : pixel-art image helper
- Mover.java        : movement helper
- Item.java         : collectible item model
- Chat.java         : chat message model
- Net.java          : NEW - TCP link for online multiplayer (host / join)
- Remote.java       : NEW - the other human player in an online game

IMPORTANT:
Do not add ShadowEscape(1).java to this project. It is a duplicate of
ShadowEscape.java and both declare the same public class.

HOW TO RUN:
1. Put all eight .java files in the same folder.
2. Open the folder in an IDE such as NetBeans, IntelliJ IDEA, or Eclipse.
3. Set ShadowEscape.java as the main class.
4. Run the project.

OR use a terminal in this folder:
    javac *.java
    java ShadowEscape

MENUS:
- Title: SINGLE PLAYER / MULTIPLAYER / HOW TO PLAY
  (arrow keys + Enter, or just click with the mouse)
- Choose from 3 starter heroes (Justin, Adrian, Ron) or 2 unlockable heroes:
    * MAYA (Stalker): Unlocked by winning 1 round
    * KAI (Chrono): Unlocked by collecting 10 coins total
- Each round gives you 4 MINUTES (04:00) to escape (04:15 with Kai).
- After choosing your hero and customizing your look, select the GAME DIFFICULTY:
    * EASY   : 0.88x Shadow chase speed, 2.5s sprint burst, 7.0s cooldown
    * MEDIUM : 1.12x Shadow chase speed, 3.5s sprint burst, 5.5s cooldown
    * HARD   : 1.38x Shadow chase speed, 4.5s sprint burst, 4.0s cooldown
- Then pick a MAP:
    HAUNTED HALL (unlocked at start), TOXIC CRYPT, EMBER CELLAR,
    DARK FOREST (very dark), FROZEN CAVERN (brighter), or MIXED MAPS
    (unlocks once all 5 maps are unlocked). Winning a round lets you
    choose ONE locked map to permanently unlock for future games.

MULTIPLAYER (2 players, co-op):
- One player picks MULTIPLAYER > HOST A GAME. The lobby shows the IP address(es)
  to share and listens on port 5555.
- The other player picks MULTIPLAYER > JOIN A GAME and types that IP address
  (add :port if needed).
- Both pick a hero (if you pick the same one, the host keeps it). The host picks
  the map. The third hero joins as an AI squadmate.
- Both players see the same maze, items and Shadow. Keys, puzzles, coins and the
  timer are shared. Terminals and keys can be used by either player.
- The gate opens when the team has enough keys and solved puzzles. The team wins
  when BOTH players are through the portal. If either player is caught, the round
  is lost.
- The host presses Enter for the next round / retry. The game keeps running while
  the pause menu is open online.
- Same WiFi/LAN works out of the box. Over the internet the host must forward
  TCP port 5555 (or use a VPN / tunnel tool).

CONTROLS:
- WASD or Arrow Keys: Move
- E: Interact with terminals / lockers (bushes in the forest)
- Q: Character skill
- 1-4: Emotes (shown to your teammate too)
- P or ESC: Pause
