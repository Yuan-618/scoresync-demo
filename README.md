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

## Demo

[Live Demo](https://yuan-618.github.io/scoresync-demo)

*Demo mode loads a pre-configured score (Schumann, Märchenbilder Op. 113).*
