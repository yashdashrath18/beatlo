# Beatlo

![Beatlo banner](banner.svg)

> Name locked 13 Dec 2026. IP India trademark search still required before store release.

Beatlo is a native, offline-only music player that plays audio files already on the
phone. No streaming, no account, no uploads. Inspired by Apple Music's
Now Playing screen: a large rounded artwork card, a dark control sheet,
orange progress, and artwork that springs smaller when paused.

![Logo](logo.svg)

## Version 1

- Scans the device audio library with audio-only permission
  (MP3, M4A, AAC, FLAC, WAV, OGG, OPUS and other indexed formats)
- Library with search, sorting, favourites, Play and Shuffle
- Add files manually when permission is declined or a file is not indexed
- Now Playing sheet: drag-to-seek progress, shuffle, previous, pill
  play/pause, next, repeat off/all/one, Lyrics sheet peek
- Mini player with playing-row equalizer bars
- A small tap sound and haptic feedback on every tap, both switchable
- Spring animations on the UI thread, reduced-motion support,
  accessibility labels throughout
- Background playback and lock-screen metadata

## Stack

TypeScript, React Native (Expo SDK 58), Reanimated, expo-audio,
expo-media-library. Target SDK 36, min SDK 24.

## Honest status

- Built and verified locally: typecheck clean, core logic tests pass,
  Android bundle exports.
- **Phone testing is pending.** No device result is claimed yet, including
  frame rate on 120 Hz displays.
- Embedded album art, tags and lyrics are not read in V1. Title and artist
  come from the file name, artwork is a generated abstract cover, and the
  Lyrics sheet says so instead of inventing lyrics.
- This repository is a showcase: README, banner and logo only. Source code
  is not published here.

Built by [Yash Dashrath](https://github.com/yashdashrath18).
