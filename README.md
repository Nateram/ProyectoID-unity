# 2D Action Platformer (Unity)

[English](#english) | [Español](#español)

## English

A 2D action platformer made with **Unity 2022.3 (URP 2D)** and **C#**. You control a sword-wielding knight through two hand-built levels, fighting enemies and a two-phase boss.

**What is implemented** (`2d primero/Assets/scripts/`):

- `PlayerController.cs` — movement, jumping, attacks in several directions and a player state machine (`PlayerStateList.cs`).
- `Enemy.cs` — base enemy class; `Bat.cs` (shoots projectiles), `Mantis.cs`, `zombie.cs` and `estatua.cs` (breakable statue that restores mana) inherit from it.
- `xero.cs` — boss with a second phase that changes its attacks and summons extra swords.
- `Fireball.cs` — player spell; `GestionVida.cs` — heart-based health UI.
- `bench.cs` — benches where the player rests; `SceneTransition.cs` and `GameManager.cs` — moving between levels; `Menugameover.cs` — game over screen.
- Tilemap levels (`Scenes/Mapa 1`, `Scenes/Mapa 2`) and sprite-sheet animations.

### Open the project

Open the `2d primero` folder with Unity Hub using **Unity 2022.3.48f1**, then load `Assets/Scenes/Mapa 1.unity` and press Play.

## Español

Juego de plataformas y acción en 2D hecho con **Unity 2022.3 (URP 2D)** y **C#**. Controlas a un caballero con espada a lo largo de dos niveles, luchando contra enemigos y contra un jefe con dos fases.

Incluye controlador del jugador con máquina de estados, clase base de enemigos con herencia (murciélago con proyectiles, mantis, zombi, estatua), jefe final con segunda fase, bola de fuego, vida con corazones, bancos para descansar, transiciones entre escenas y menú de game over.

Para abrirlo: carpeta `2d primero` en Unity Hub con **Unity 2022.3.48f1** y escena `Assets/Scenes/Mapa 1.unity`.
