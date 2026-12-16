---
title: "BeyondFall"
summary: "Wearable IoT system for BPPV-aware fall detection, pre-fall warning, and real-time caregiver alerts."
date: 2026-08-20
featured: true
image:
  filename: "uploads/beyondfall.png"
  alt_text: "BeyondFall project thumbnail"
tags:
  - IoT
  - ESP32
  - Firebase
  - Android
---

## Overview

Team project for the final-year IoT course at Jahangirnagar University. Built a low-cost wearable that detects falls in people with BPPV, a common inner-ear condition that causes sudden vertigo. Most fall detectors only report a fall after it happens. BeyondFall adds a pre-fall warning state, classifies the likely cause of a fall, and alerts a caregiver.

The system has three layers. An ESP32 with a 9-axis IMU reads motion at 100 Hz and runs the detection on the device, so safety decisions do not need the internet. A Firebase cloud layer stores live data and episode logs. An Android app (Kotlin, Jetpack Compose) shows live status, fall history, and an Epley maneuver guide, and lets the caregiver call with one tap.

In controlled scripted tests (20 episodes), the system classified free falls and generic falls correctly 5 out of 5 times, BPPV-type falls 4 out of 5, and orthostatic falls 3 out of 5. On-device detection took under 50 ms, and a full caregiver alert took about 1.5 seconds. The prototype costs about USD 11.

## Tools

ESP32, MPU-9250 IMU, Madgwick sensor fusion, Firebase, Kotlin, Jetpack Compose

## Project Link

[Presentation Slides](/uploads/BeyondFall.pdf)