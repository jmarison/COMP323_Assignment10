# Week 10 Assignment Starter — A6 Audio Pass

This starter is meant to be a clean base for A6, not a finished submission.

It already includes:

- a small scenes-based `pygame` app
- a centralized audio helper with safe mixer setup
- generated placeholder tones for `start`, `scan`, and background loops
- a mute toggle and separate music/SFX volume constants
- an explicit cooldown on the scan action so they have one anti-spam example to build from

## Run

From this folder:

- `python3 -m venv .venv`
- `source .venv/bin/activate`
- `python -m pip install -r requirements.txt`
- `python main.py`

## Controls

- `WASD` or arrow keys: move
- `Space`: scan pulse
- `M`: mute / unmute
- `R` : to increase master volume
- `F` : to decrease master volume
- `Esc`: quit

## Starter design

- `title` scene: looping title ambience and start transition
- `play` scene: collect blue nodes, avoid red hazards, use scan pulse on cooldown
- `end` scene: restart flow and space for students to add success/fail cues

## Audio Map
- **Background Music**
  - `background_music`: loops during gameplay
  - Volume dynamically lowered during end screens and increased during gameplay

- **Player Actions**
  - `scan`: plays when the player presses Space (with cooldown)

- **Game Events**
  - `pickup`: plays when collecting a node
  - `hit`: plays when the player collides with a hazard
  - `low_health`: plays once when HP reaches 1 (with cooldown)
  - `win`: plays when the player reaches the target score

- **UI / System**
  - `start`: plays when transitioning from title to gameplay

All SFX include cooldown handling where necessary to prevent audio spam.

## Playtest Tuning
Audio levels were adjusted to maintain clarity between background music and sound effects.

- Background music is set to a lower base volume so it does not overpower gameplay feedback
- Sound effects (pickup, hit, scan) are slightly quieter to prevent the background music from being completely drowned out
- A global master volume control (controlled with R and F) allows changing volume in 10% increments while playing
- Low health audio includes a cooldown to avoid repetition / so it does not constantly play while player is below threshold


## Scene Behavior, Cue Priorty, other Mix-Control Design
- **Title Scene**
  - Unchanged

- **Play Scene**
  - Background music plays (and loops) while playing
  - Priority is given to gameplay SFX's:
    - hit and low health cues 
    - pickup and scan 
  - Cooldowns are used to prevent repeated triggering of sounds

- **End Scene**
  - Background music volume is reduced to emphasize the game outcome
  - A win sound is played for successful completion
  - Reduced audio intensity helps distinguish this state from the playing state

### Mix-Control Design

- Separate volume levels for music and SFX allow better balance
- A master volume system controls all audio globally
- Muting overrides all audio output instantly
- Volume changes are applied dynamically without restarting audio
