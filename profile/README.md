<p align="center">
  <img src="../assets/vision-engine.gif" alt="Vision Engine">
</p>

<p align="center">
  Game engine and server for bash terminal games.
</p>

## About

Vision Engine is a work-in-progress bash terminal game engine.

The "vision" for the project is to run a server that serves bash game code to clients.

The games clients play are fully written in bash, and only require minimal common external utilities.

The project currently consists of a core repository and other engine projects providing:

 - Engine-compatible games

 - Bash loadable builtins

 - Bash functions/scripts

 - General testing utilities

The gif above is captured straight from the engine intro animation!

## Milestones

The current development goal is to complete a demo game in the engine. Once the game demo is complete, future games should be able to rely on the engine infrastructure to begin development, only needing to rewrite default scene implementations once they get there.

When the engine is done, making a playable game should be as simple as `mkdir static/games/GAME`.

Keyboard and mouse controls and basic terminal rendering are all currently working.

Currently, development is focused on rendering and display elements. Future goals include:

 - Sound

 - Optimization through optional loadable builtins (used if compatible)

 - 2-player turn based local, asynchronous online, and live online games

 - Simple single player games

Once the demo game is done, tictactoe development will move to a submodule repo that will represent a more typical Vision Engine game than `boom`.

`boom` is a good example of a game that doesn't use the common engine functionality and instead uses the engine server as more of a host for its own api, database, and source.

This project is being actively developed, but some times are busier than others. It will be complete (or at least released) eventually.

## Projects

### Engine

 - [gameserver](https://github.com/Vision940/gameserver) -- The core engine.

### Games

 - [boom](https://github.com/Vision940/boom) -- Randomly rank shell commands on the boom meter!

### Loadable Builtins

 - [compline](https://github.com/Vision940/compline) -- Provide inline command-line completion.

 - [cparr](https://github.com/Vision940/cparr) -- Quickly copy indexed arrays.

 - [printa](https://github.com/Vision940/printa) -- Quickly de-duplicate ANSI and print indexed array frames.

### Bash Functions

 - [cmdenv](https://github.com/Vision940/cmdenv) -- Enter sub-environment for a command in the current shell.

### Development Tools

 - [bash-compat](https://github.com/Vision940/bash-compat) -- Cross-version bash compatibility testing.

 - [zig-loadables-ci](https://github.com/Vision940/zig-loadables-ci) -- GitHub/Forgejo CI workflows to build/test/release the bash loadable builtins above.

---

Developed and maintained by [Daniel Tucker](https://github.com/Vision940).

