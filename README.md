# Internet-of-Things-Project-Smart-Pill-Organaiser
Overview

This project is an IoT-based smart pill reminder built using Arduino. It helps users take medication on time by providing clear notifications through sound, light, and an LCD display. The system is connected to a mobile application, allowing users to receive alerts directly on their phone.

How It Works

The device connects to the internet and synchronizes the current time. Medication schedules are set through the mobile app. When the scheduled time is reached, the system activates a buzzer and LED while displaying the required section (A–H) on the LCD screen. A notification is also sent to the user’s phone. The alert continues until the user presses the button to confirm that the medication has been taken.

Hardware

The system is built using an Arduino UNO R4 WiFi along with an LCD display (I2C), a buzzer, an LED indicator, and a push button. These components work together to provide both visual and audio feedback.

Technology

The project is developed using Arduino (C/C++) and uses WiFi connectivity with NTP for real-time synchronization. Mobile integration is implemented through the Blynk platform, which allows remote interaction and notifications.

Structure

The repository contains the Arduino source code, design materials such as sketches and diagrams, and documentation including reports and testing results.

Team

This was a collaborative project where all team members contributed to coding, hardware setup, and documentation.

Goal

The main goal of this project is to provide a simple and affordable solution that improves medication adherence and supports better health management.
