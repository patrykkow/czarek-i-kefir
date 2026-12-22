# Czarek i Kefir

A small 3D browser game about two real dogs. Pick one and take him for a walk.

**[Play](https://patrykkow.github.io/czarek-i-kefir/)** (desktop or phone, in Polish)

![Start screen with the dog picker](docs/screenshot.png)

![Kefir in front of the village bakery](docs/kefir.png)

- **Czarek** runs around a park by a green block of flats. He collects treats, baby capybaras and squirrels, and avoids running children and cyclists.
- **Kefir**, a one-eyed cream spitz, runs around a village with an orange bakery. He collects treats, bread and rolling cookies, and avoids cars, geese and villagers who are out for bread and want to stroke him.
- When a cat shows up, the dog gets MEGA SPEED for a few seconds. Catch the cat before it escapes.
- You have three hearts. Every 30 seconds the level goes up and the day moves on, from morning to evening.

## Controls

Arrow keys or WASD, hold the mouse button to run to the cursor, or drag a finger on a phone. `P` pauses, `M` mutes.

## How it works

Everything is in one `index.html`, with no build step. It uses [Three.js](https://threejs.org/) 0.170 from a CDN. All models, textures, sounds and music are generated in code, so there are no asset files. The dogs' coats are thousands of individual strands over a layer of shell fur, and the grass is an instanced field that follows the player.

To run it locally, open `index.html` in a browser (an internet connection is needed for Three.js and the fonts).

Built with Claude Code.
