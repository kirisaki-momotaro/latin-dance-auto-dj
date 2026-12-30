# Latin Dance Auto DJ

**Personal project · September 2023**<br>
Unity and C# · Artwork updated in January 2024

I built this player for dance parties where the music rotates between salsa, bachata and kizomba. You choose how many songs of each style to play in a round. The player picks tracks at random from your own folders and repeats the round.

<p align="center">
  <img src="screenshot.png" width="820" alt="The player with S, B and K folder buttons, three song counts and controls for starting, skipping, stopping and pausing.">
</p>

## A five-song round

Set **Salsa to 2**, **Bachata to 2** and **Kizomba to 1**. The first five songs follow this pattern.

| 1 | 2 | 3 | 4 | 5 |
| :---: | :---: | :---: | :---: | :---: |
| Salsa | Salsa | Bachata | Bachata | Kizomba |

Song six starts the next round with salsa. The order of the styles stays the same, while the individual songs can change each time.

## Playing a set

1. Open the project in **Unity 2021.3.30f1**. Open [SampleScene](Assets/Scenes/SampleScene.unity) and press Play, or build the desktop app.
2. Use **S**, **B** and **K** to select three separate folders for salsa, bachata and kizomba. Choose all three, even if you plan to skip a style.
3. Enter a whole number for each style. Use zero to skip one and a positive number for at least one other style.
4. Press **Start**. Use **Next** to advance one slot in the round, **Un-Pause** to pause or resume, and **Stop** to end playback.

**Put at least five audio files in the salsa folder**, even if you set its count to zero. The [folder picker](Assets/controller.cs#L83-L89) reads the fifth entry as soon as you select the folder. Keep only playable tracks directly inside each folder because the player can pick any file it finds there.

## How the rotation works

The [C# controller](Assets/controller.cs) builds the round when you press Start. When a song ends, it moves to the next slot and chooses a track from that style’s folder. Each style has its own list of recent picks to reduce repeats.

The player handles song selection and playback. It plays one track at a time without beat matching or crossfades.
