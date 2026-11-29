# IoT-ENABLED-REAL-TIME-ATTENDANCE-MONITORING-SYSTEM-USING-FACIAL-RECOGNITION
An IoT-based real-time attendance monitoring system using facial recognition and Raspberry Pi for automated attendance tracking.
# IoT-Based Real-Time Attendance Monitoring System Using Facial Recognition

## Project Overview

This project implements an IoT-based real-time attendance monitoring system using facial recognition. The system uses a Raspberry Pi 4B and a USB webcam to capture and recognize students' faces.

Facial recognition is performed using OpenCV with Haar Cascade for face detection and Local Binary Patterns Histograms (LBPH) for face recognition. Once a student is recognized, the attendance information is recorded in a local CSV file and updated in Firebase Realtime Database.

A 16x2 I2C LCD displays system messages, and a buzzer provides audio feedback during the attendance process.

## Technologies Used
- Raspberry Pi 4B
- Python
- OpenCV
- Haar Cascade Face Detection
- LBPH Face Recognition
- Firebase Realtime Database
- CSV File Handling
- USB Webcam
- 16x2 I2C LCD Display
- Buzzer

## Key Features
- Real-time face detection and recognition
- Automated attendance recording
- Firebase-based attendance data storage
- Local CSV attendance records
- LCD-based status display
- Buzzer-based audio feedback

## Objective

To automate the traditional attendance process using facial recognition and IoT technology, reducing manual effort and providing efficient attendance monitoring.
