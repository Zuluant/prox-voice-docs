# Prox Voice

Proximity voice chat for co-op games in Unreal Engine. Players hear each other in 3D: quieter with distance, muffled behind walls, with an echo in closed rooms. There is also a radio, and separate channels for the dead and for spectators.

It runs on the network connection your game already has. No accounts, no voice servers, no external services.

**Voice is never recorded or saved.** It is captured, compressed, sent and played, and nothing is written to disk.

![Street](images/01_street.png)

## Contents

- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Demo map](#demo-map)
- [Whisper, normal, shout](#whisper-normal-shout)
- [Push-to-talk and voice activation](#push-to-talk-and-voice-activation)
- [Radio](#radio)
- [The dead and spectators](#the-dead-and-spectators)
- [Voice event](#voice-event)
- [Walls and rooms](#walls-and-rooms)
- [Voice settings menu](#voice-settings-menu)
- [Mute and volume of single players](#mute-and-volume-of-single-players)
- [Bots and echo mode for testing](#bots-and-echo-mode-for-testing)
- [Debug view](#debug-view)
- [Component reference](#component-reference)
- [Project settings reference](#project-settings-reference)
- [Troubleshooting](#troubleshooting)
- [Limits](#limits)

## Requirements

- Unreal Engine 5.8 or 5.9, Windows (Win64).
- A multiplayer game that uses the replication of the engine, as a listen server or a dedicated server.
- The plugin enables the engine plugin **Audio Capture** by itself.

You do not need C++. Everything below is available in Blueprints.

## Quick start

1. Install the plugin, open **Edit > Plugins**, enable **Prox Voice** and restart the editor.
2. Open the Blueprint of your player character.
3. **Add > Prox Voice**. Move the component to the height of the mouth.
4. Start the game with two players. They hear each other within 25 m.

That is all for a basic voice chat. The microphone opens when the player speaks.

Playing with two windows on one computer means one microphone for both. Use the [test sound](#bots-and-echo-mode-for-testing) there, or play on two computers.

## Demo map

Open `/ProxVoice/Demo/L_ProxVoiceDemo`. If you do not see it, turn on **Show Plugin Content** (and **Show Engine Content** when the plugin is installed into the engine) in the settings of the Content Browser.

The map is a dark space outpost under a ringed planet: a street with distance marks, a small room, a big hall, a tunnel and a radio tower with a bot. Players and bots are crew members in protective suits. They walk, gesture while they talk and hold a handset on the radio.

| Key | Action |
|---|---|
| W A S D, Shift, Space | Move, run, jump |
| C | First or third person |
| Q / E | Quieter / louder: whisper, normal, shout |
| V | Hold to talk (when push-to-talk is selected) |
| R | Hold to speak on the radio |
| G | Radio on / off |
| M | Voice settings |
| Tab | Debug view |
| N | Simulate a bad network |
| H | Hear yourself from the spot where you stand |
| B | Bots on / off |
| T | Next place |
| K | Die, watch, live again |
| P | Host a game or join by IP address |

The demo uses its own small C++ module, `ProxVoiceDemo`. Your game does not need it.

## Whisper, normal, shout

Each mode has its own radius on the component: **Whisper Radius** (5 m), **Hearing Radius** (25 m) and **Shout Radius** (60 m).

To switch, call **Set Voice Mode** on the component of the local player, for example from a key. The mode of the *speaker* decides how far the voice carries. The server does not send a voice to players outside the radius.

![Big hall](images/03_hall.png)

## Push-to-talk and voice activation

Voice activation is the default. The player can choose push-to-talk in the voice settings menu.

For push-to-talk, connect your key:

- **Pressed** → Set Push To Talk Pressed (true)
- **Released** → Set Push To Talk Pressed (false)

You can call it on the component, or on **Get Voice Player** (input: the player controller). The second one keeps working when the character dies.

## Radio

Every player starts with a radio. All players share one channel, so the radio is only turned on or off.

1. Get **Get Voice Player** from the player controller.
2. Your radio key: **Pressed** → Set Radio Pressed (true), **Released** → Set Radio Pressed (false).
3. Your on/off key: **Set Radio On**, with **Is Radio On** to read the state.

A radio that is off neither sends nor receives. You do not hear your own voice over the radio.

To make the radio an item, turn off **Players Start With Radio** in the project settings and call **Set Has Radio** on the server when a player picks one up.

**Radio Range** in the project settings adds interference that grows with the distance. With 0 the radio works everywhere with a clean signal.

Games with teams can raise **Num Radio Channels** and call **Set Radio Channel**.

![Radio](images/05_radio.png)

## The dead and spectators

By default the plugin chooses the group itself: players without a character join the dead, players who only watch join the spectators.

- The dead talk to all other dead players at any distance. Spectators do the same among themselves.
- The living never hear the dead or the spectators.
- The dead and spectators hear living players near their camera. Both can be turned off in the project settings.

To decide yourself, call **Set Voice Group** on the voice player, on the server. **Set Automatic Voice Group** returns to the automatic choice.

## Voice event

The game can react to voices. This works on the server.

Get the **Prox Voice Subsystem** (a game instance subsystem) and bind **On Voice Noise**. It fires several times per second for every living character who speaks and gives you:

| Pin | Meaning |
|---|---|
| Voice | Voice component of the speaker |
| Location | Where the voice comes from |
| Loudness | 0 = barely audible, 1 = loud and clear |
| Audible Radius | Hearing radius of the current voice mode |

Voices are also reported as noise to the AI Perception system of the engine. Turn it off with **Report To AI Perception** in the project settings.

## Walls and rooms

Whatever blocks the **Visibility** trace channel counts as a wall. A voice behind it becomes quieter and duller. Pawns never count as walls. Choose another channel with **Wall Channel** in the project settings.

The echo of rooms is measured automatically from the size of the room and how open it is. You do not place volumes.

![Small room](images/02_room.png)

![Tunnel](images/04_tunnel.png)

## Voice settings menu

Call **Toggle Settings Menu** on the Prox Voice Subsystem. The menu contains the microphone, its volume and level, voice activation or push-to-talk, noise suppression, the volume of voices, and a list of players. The settings are saved when the menu closes.

For your own menu, find **Prox Voice Settings** in the palette of the widget editor under **Voice**, or build everything from **Get Settings**, **Apply Settings** and **Save Settings**.

![Voice settings](images/06_settings.png)

## Mute and volume of single players

On the Prox Voice Subsystem:

- **Set Player Muted** silences one player for you. The other player does not notice it.
- **Set Player Volume** sets your personal volume for one player, from 0 to 2.

Both take the Player State and last until the game is closed.

For a "who is speaking" indicator use **Is Talking**, **Get Voice Level** or the event **On Talking Changed** of the voice component.

## Bots and echo mode for testing

- Place a **Prox Voice Bot** in the level. It speaks with a generated sound that takes the same way as the voice of a player. **Suit Color** changes its look, **Walk Radius** makes it walk.
- The figure of the bot is the component **Prox Voice Crew**. You can add it to your own actors: it walks by itself, and **Set Talking** moves its hands and lights up the visor. It is a simple figure without a skeleton, meant for tests and prototypes.
- **Set Input > Test Sound** on the component replaces the microphone with the same generated sound.
- **Set Echo Mode** sends your own voice through the server and back, and you hear it from the place you choose. Useful for testing alone.
- **Set Network Simulation** on the subsystem adds delay, jitter and packet loss to all voices you receive.

## Debug view

Type `ProxVoice.Debug` in the console, or call **Set Debug Enabled**. You see the radii of all modes, the delay, lost packets, the traffic, and how walls and rooms change each voice.

## Component reference

| Property | Default | Meaning |
|---|---|---|
| Input | Microphone | Microphone, test sound, or none |
| Whisper / Hearing / Shout Radius | 500 / 2500 / 6000 | Distance in cm where each mode becomes silent |
| Full Volume Radius | 250 | Within this distance normal speech has full volume |
| Falloff | 2 | 1 = even fade, higher values fade faster near the speaker |
| Listen Point | Character | Hear other voices from the character (third person) or from the camera |
| Volume | 1 | Volume of this voice for everybody |
| Release Time | 0.35 | How long the microphone stays open after the last word |
| Bitrate Kbps | 28 | Traffic of one voice before network headers |
| Expected Loss Percent | 10 | Packet loss the encoder prepares for |
| Min / Max Buffer Ms | 60 / 300 | Limits of the buffer that hides uneven packet arrival |
| Bot Radio Channel | 0 | Radio channel for bots and props, 0 = no radio |

## Project settings reference

**Edit > Project Settings > Plugins > Prox Voice**

| Setting | Default | Meaning |
|---|---|---|
| Muffle Behind Walls | on | Walls make voices quieter and duller |
| Wall Volume | 0.4 | Volume behind one wall |
| Wall Cutoff | 700 Hz | Higher sounds hardly get through one wall |
| Wall Channel | Visibility | Trace channel that counts as a wall |
| Room Echo / Room Echo Amount | on / 1 | Echo in closed rooms |
| Players Start With Radio | on | Off: hand radios out with Set Has Radio |
| Num Radio Channels | 1 | More than one is for games with teams |
| Radio Range | 0 | Range in cm, 0 = everywhere |
| Radio Volume | 0.8 | |
| Automatic Groups | on | Chooses the dead and spectators automatically |
| Dead Hear Living / Spectators Hear Living | on | |
| Dead And Spectators Share Channel | off | |
| Report To AI Perception | on | |
| Noise Interval | 0.25 s | Time between two noise events of one voice |

## Troubleshooting

**Nobody hears me.** Open the voice settings menu and watch the microphone level. If it does not move, choose another microphone and check that Windows allows apps to use it (*Settings > Privacy & security > Microphone*).

**Players hear me only when I speak loudly.** Move "Opens at" to the left, raise the microphone volume, or use push-to-talk.

**I hear somebody only from close by.** The speaker is probably whispering. The mode of the speaker decides the radius.

**I do not hear myself on the radio.** That is intended. Test with a second player or with echo mode.

**A voice sounds muffled in the open.** Something invisible blocks the Visibility channel, for example a large collision box. Change its response or the Wall Channel.

**An echo of my own voice comes back.** Another player uses loudspeakers, and their microphone picks you up. Headphones or push-to-talk solve it.

## Limits

- Windows only.
- Voice goes through the server of your game. Each speaker costs the server about 28 kbps plus network headers for every listener in range.
- There is no acoustic echo cancellation.
- Voice traffic uses the connection of the engine and has no encryption of its own.

## Support

Questions and bug reports: use the Issues tab of this repository.
