# Neverland Adventure

**A text-based survival game in the console, written in C#.**

You have been forced out of your village. With your family and a couple of dozen followers you stop in a forest clearing by a river, and there you have to build a new settlement, or go under. Each day you take on missions, gather resources and strengthen your defences. Each night something can go wrong.

The game text is in Swedish.

## How it plays

1. **Start of the day.** Pick a mission, such as gathering food and firewood.
2. **Gather.** Collect resources, each with its own daily limit. What you gather counts towards the active mission.
3. **Convert.** Turn resources into something better, for example 2 wood + 2 stone into +1 defence.
4. **Evening.** The day ends and a random night event can hit the settlement: bandits, a bear, a wolf attack or damaged supplies.

The story, the characters' lines and the events are written in text files, so new content can be added without touching the code.

## Features

- **Day and night cycle** with missions, resources and defence.
- **Random night events** built on a shared base class, with the event text parsed from files.
- **Characters** such as a hunter, an animal keeper and a healer, each with dialogue for different crises.
- **Start menu** where you can log in, register or play without an account. Accounts are kept in memory for now.
- **Intro story** that plays the first time you start the game.

## Tech

| Part | Technology |
|:---|:---|
| **Language** | C#, .NET 9 |
| **App** | Console application |
| **CI** | GitHub Actions, with Dependabot updates merged automatically when CI is green |

## Run locally

You need the .NET 9 SDK.

```bash
git clone https://github.com/Jocke-1994/NeverlandAdventure.git
cd NeverlandAdventure
dotnet run
```

## Structure

```
NeverlandAdventure/
├── Program.cs, MainGame.cs   start and the main game loop
├── Menus/                    start menu, in-game menu, gather, convert, missions
├── Events/                   night events, event manager and text parser
├── Missions/                 missions and mission manager
├── Resources/                resources with daily limits
├── Player/, Game/            player data and game state
├── Characters/               dialogue per character, as text files
└── BackgroundStory/          intro story and character descriptions
```

## What I practised

Object-oriented design with inheritance for events, separating game rules from the console UI, keeping game content in data files instead of code, and validating user input so the game doesn't crash.
