# ScoreSync

A score-synchronized accompaniment system for string performers.

## Overview

ScoreSync allows performers to upload a musical score (MXL format) and a 
corresponding audio file, then play back the accompaniment with real-time 
measure-level score highlighting — so the score follows the music automatically.

## Motivation

As a viola performer, I found it difficult to practice with piano accompaniment. 
Hiring an accompanist is expensive and scheduling is inflexible. ScoreSync was 
built to solve this problem: upload your part, set the timing, and practice with 
a synchronized score at any time.

In building this system, I discovered that the core bottleneck is upstream: 
converting PDF scores to MXL format accurately enough to be musically useful. 
This limitation motivates my research interest in automated music transcription 
and score recognition for string instruments.

## Features

- MXL score rendering via OpenSheetMusicDisplay
- Measure-level synchronized highlighting
- Variable playback speed and volume control
- Dynamic control mapping per measure range
- Firebase-backed storage

## My Role

I designed the system architecture and all product decisions. The implementation 
was built with AI coding assistance (GitHub Copilot / Claude). I have a working 
understanding of all components: score rendering pipeline, Firebase data structure, 
audio-score timing synchronisation logic, and SVG-based measure highlighting.

## Current Limitations

- Score input requires MXL format; PDF-to-MXL conversion relies on third-party 
  tools (e.g. Audiveris) whose accuracy is insufficient for professional use — 
  particularly for string parts with complex bowing, articulation, and dynamic markings
- Timing mapping is currently manual (a JSON file specifying measure timestamps)
- Tested on a limited set of scores; edge cases may cause rendering errors
- No mobile support

These limitations directly motivate my research interest: developing more accurate 
automated music transcription tools that are evaluated from a performer's perspective.
## Demo

[Live Demo](https://yuan-618.github.io/scoresync-demo)

*Demo mode loads a pre-configured score (Schumann, Märchenbilder Op. 113).*
