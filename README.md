# Smart Dual-Axis Solar Tracker

> Project documentation. This repository contains README documentation only; no source code is included.

## Overview

An ESP32-based dual-axis solar tracker that positions a solar panel using sensorless, astronomy-based calculations of the sun's azimuth and elevation, rather than relying on light sensors to find the sun.

## Tech Stack

- ESP32 microcontroller
- Arduino C/C++
- Wi-Fi connectivity
- IP geolocation API (for location)
- NTP (Network Time Protocol, for accurate time)
- PWM-controlled servo motors
- ADC-based voltage monitoring

## Features

- Sensorless dual-axis tracking using calculated solar azimuth and elevation
- Automatic location detection via an IP geolocation API
- Accurate time synchronisation via NTP
- PWM servo control for azimuth and elevation movement
- ADC voltage monitoring of the panel output
- Wi-Fi connectivity on the ESP32

## Results

- Approximately **45.8%** improvement compared with a fixed panel
- Approximately **10.5%** improvement compared with an LDR-based prototype
