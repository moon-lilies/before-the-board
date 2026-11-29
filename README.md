# Before the Board

A 2D roguelike wave-survival game for one to four players, built in Unity. You play as a chess piece, either the ranged **Bishop** or the melee **Rook**, defending your kingdom against waves of monsters in a hand-drawn, sketchbook-style world. The game is based on the idea that chess was inspired by ancient warriors, and the goal is to survive as many waves as possible.

![Gameplay screenshot](screenshot-gameplay.png)

*[Context line, e.g. "Built for [course name] in [semester]."]* Developed by a four-person team: Ben, Will, Harry, and me (see [My role](#my-role)). The original team repository is at *[link to Will's repository]*.

<table>
  <tr>
    <td align="center"><img src="Assets/Sprites/Players/rook_transparent.png" width="130"><br>Rook (melee)</td>
    <td align="center"><img src="Assets/Sprites/Players/bishop_transparent.png" width="130"><br>Bishop (ranged)</td>
    <td align="center"><img src="Assets/Sprites/Enemies/slime.png" width="130"><br>Slime</td>
    <td align="center"><img src="Assets/Sprites/Enemies/bat.png" width="130"><br>Bat</td>
    <td align="center"><img src="Assets/Sprites/Enemies/bee.png" width="130"><br>Bee</td>
  </tr>
</table>

## Gameplay

- **Single player or co-op.** Play solo, or have one player host and share a join code so up to four players can connect online through Unity Relay, with no port forwarding needed.
- **Lobby.** Players enter a display name and see everyone who has joined. The host starts the game.
- **Two classes.** The Bishop attacks from range by aiming with the mouse, and the Rook fights up close. Move with WASD and hold the left mouse button to attack. Players bump into each other but phase through enemies.
- **Waves of enemies.** Slimes attack in melee, while bats and bees shoot from range. Each enemy is randomly aggressive or timid, which changes how it approaches and keeps its distance from players.
- **Leveling up.** Defeated enemies give XP that levels up the whole team between waves, boosting health and damage, with class-specific upgrade menus.
- **Teamwork.** Health packs appear each wave, and fallen players are revived every fourth wave. The run ends at a game-over screen when every player is down.
- **World.** The hand-drawn backgrounds change as the waves progress, following the Rook and Bishop on a journey toward the castle of the beasts.

## Technical highlights

- **Networking.** Built on Unity Netcode for GameObjects with a server-authoritative design: health, XP, level, wave number, and enemy state live in `NetworkVariable`s owned by the server, and player actions such as attacks and class selection are requested through RPCs.
- **Online connection.** Connections go through Unity Relay with anonymous Unity Authentication and encrypted (DTLS) transport, so a host can start a session and friends can join with a short code. This logic is in `ConnectionManager.cs`.
- **Lobby system.** A synchronized `NetworkList` tracks the connected players and their names, and the lobby UI updates as people join or leave.
- **Game flow.** A `GameManager` runs the wave loop: it spawns scaled waves, switches backgrounds, levels players up, spawns health packs, revives fallen players, and detects game over.
- **Enemy behavior.** Enemies randomly pick a combat style (melee or ranged) and temperament (aggressive or timid), with separate movement logic for each, including keeping distance from other enemies.

## Tech stack

Unity 6.3 (6000.3.9f1), C#, Netcode for GameObjects, Unity Relay and Authentication, 2D Universal Render Pipeline, TextMeshPro

## Getting started

1. Install Unity **6000.3.9f1** through Unity Hub.
2. Clone this repository and add the folder as a project in Unity Hub.
3. Open the project, then open the `MainMenu` scene in `Assets/!Scenes/` and press Play.

Online play uses Unity Gaming Services. The project settings are linked to the original team's Unity project, so to host a session of your own, link the project to your own Unity project (Project Settings, then Services) and enable Relay there. To test multiplayer on one computer, make a build and run it alongside the editor, with one instance hosting and the other joining by code.

## Project structure

| Path | Contents |
| --- | --- |
| `Assets/!Scenes/` | `MainMenu`, `Lobby`, `Bootstrap` (the game level), and `GameOver` scenes |
| `Assets/ConnectionManager.cs` | Relay hosting and joining, player name handling |
| `Assets/Lobby*.cs`, `Assets/MainMenuUI.cs` | Lobby roster and menu interface |
| `Assets/BootstrapPlayerSpawner.cs` | Spawns each connected player at the start of a run |
| `Assets/Ben Testing/` | Core gameplay: player, enemies, projectiles, wave and progression logic, class selection |
| `Assets/Sprites/` | Hand-drawn player and enemy art |

## My role

I brainstormed the concept and overall design of the game, led the creative direction, and designed the sprites for the players and enemies. On the code side, I built the enemy movement patterns, the bullet tracking, collision handling, and death logic, and I helped fix bugs across the project. Two other students handled the server-side networking and the level and wave systems, and also contributed to design decisions. The final student contributed artwork and offered input on visual direction.

## Design documents

The [game design document](docs/game-design-document.pdf) and [final presentation](docs/final-presentation.pdf) cover the concept, aesthetics, mechanics, and planned features.

## What we didn't get to

These features were planned in our design document but not finished in the time we had:

- Boss fights every fourth wave, with several boss types based on chess pieces
- Music and sound effects
- A third class, the agile, damage-focused Knight
- A more complex skill tree with abilities
- Enemy difficulty scaling

Some gameplay code also still carries development-era names (for example the `Ben Testing` folder and `BenPlayerTest`), and a cleanup pass would improve organization. Online play requires linking to a Unity Gaming Services project, so a downloadable build would also make the game easier for others to try.
