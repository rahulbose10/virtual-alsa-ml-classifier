# Virtual ALSA Sound Driver + ML Audio Classifier

Kernel-space virtual ALSA sound card (snd-aloop-style loopback) with a
userspace capture pipeline and a real MFCC-based ML classifier
(SPEECH / MUSIC / NOISE / SILENCE).

**Status:** Work in progress — Week 0.

## Overview
This project implements an ALSA PCM driver from scratch, modeled on
snd-dummy and snd-aloop, that registers as a real sound card, loops
playback into capture internally, and feeds captured audio into an
MFCC + classifier pipeline running in real time. Phase 1 targets an
Ubuntu VM; Phase 2 runs live on a BeagleBone Black with a USB mic.

More details as the project develops.
