# Overview

Source: https://www.kaggle.com/competitions/generalist-gaming-agent (fetched via `kaggle competitions pages`, 2026-12-21)

## Abstract

Most AI agents only succeed in the single environment they were trained for, or in turn-based tasks that pause while the model thinks. You'll build one offline agent that plays real-time browser games and help solve a core industry bottleneck for live software agents that must act while the world keeps moving.

## Description

Open an unfamiliar web game, glance at the controls, and you can start playing in seconds. You watch the screen and adjust your moves as you go. The game doesn't pause while you think.

For AI agents, that everyday skill is still surprisingly hard. Today's foundation models score well on text and vision benchmarks, yet most of those tasks wait patiently for a reply. Live games force an agent to plan ahead and react under partial information (seeing only the current screen rather than the full game state). When the clock keeps running, current models often act too late or get stuck repeating the same move.

In this competition, you'll build one offline agent to play 32 browser games across 10 genres, from platformers and shooters to puzzles and racing. Each game gives your agent a short brief of its goal and controls. Beyond that, the agent plays entirely offline using raw screen frames and mouse-and-keyboard input while the game runs. Four of the 32 games are available for practice, while the other 28 stay hidden until evaluation with their own rules and physics.

Your work will help advance agent architectures that balance fast action with deeper planning and train agents that don't pause the game to think. A strong agent learns the game as it plays and can adapt to ongoing changes.

## Getting Started

Read the <a href="https://kaggle.com/competitions/generalist-gaming-agent/data" target="_self">Data tab</a> first. It explains how the games run, what your agent observes, which actions it can take, and how to submit.

Then build on one of the two starter notebooks in the <a href="https://kaggle.com/competitions/generalist-gaming-agent/code" target="_self">Code tab</a>. One uses an LLM-based agent and the other uses a decision model. Either one gives you a working baseline to improve.

## Timeline

* **November 23, 2026** - Start Date.

* **${competition.ProhibitNewEntrantsExplicitDeadline}** - Entry Deadline. You must accept the competition rules before this date in order to compete.

* **${competition.TeamMergerExplicitDeadline}** - Team Merger Deadline. This is the last day participants may join or merge teams.

* **March 1, 2027** - Final Submission Deadline.

All deadlines are at 11:59 PM UTC on the corresponding day unless otherwise noted. *The competition organizers reserve the right to update the contest timeline if they deem it necessary.*

## Prizes

- 1st Place - $16,000
- 2nd Place - $12,000
- 3rd Place - $9,000
- 4th Place - $7,000
- 5th Place - $6,000

## Code Requirements

<img src="https://storage.googleapis.com/kaggle-media/competitions/general/Kerneler-white-desc2_transparent.png" style="float: right; width: 70px; padding: 10px">

Submissions to this competition must be made through Notebooks. In order for the "Submit" button to be active after a commit, the following conditions must be met:
- CPU Notebook <= 9 hours run-time
- GPU Notebook <= 9 hours run-time
- Internet access disabled
- NVIDIA RTX Pro 6000 (96 GB) GPU is available for this competition
- Freely & publicly available external data is allowed, including pre-trained models

Please see the [Code Competition FAQ](https://www.kaggle.com/docs/competitions#notebooks-only-FAQ) for more information on how to submit. And review the [code debugging doc](https://www.kaggle.com/code-competition-debugging) if you are encountering submission errors.
