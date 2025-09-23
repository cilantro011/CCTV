# CCTV Project Architecture

## 1. Project Overview
A Raspberry Pi 4B with a USB webcam acts as a personal CCTV system. 
The system captures live video, streams it over a webapp, and performs simple cat recognition (Mimi vs Momo).

## 2. Goals & Constraints
 - **Goals:**
	-Stream live webcam feed to browser
	-Recognize which cat (Mimi or Momo) appears
	-Allow access from anywhere securely
 - **Constraints:**
	-Limited CPU/GPU power of Raspberry PI
	-Limited storage on sd card

## 3. Hardware Components
 - Raspberry Pi 4B (4 GB RAM)
 - Logitech C920 USB Webcam
 - MicroSD card for OS and storage
 - Home Wifi router

## 4. High-Level Data Flow
	Camera → Raspberry Pi capture (/dev/video0) → web server → browser 
