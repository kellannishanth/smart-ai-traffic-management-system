# Smart AI-Based Traffic Management System

BE Computer Science and Engineering final-year project, Vel Tech Multi Tech Dr. Rangarajan Dr. Sakunthala Engineering College (Anna University), 2025. Team project.

**My part:** *add what you built here, for example the model training, the web dashboard or the signal logic.*

> 📄 **Project status:** this repository holds the project documentation and output screenshots. The full source code is not included.

## The problem
Normal traffic lights run on fixed timers. They cannot react to real traffic, and ambulances get stuck in queues.

## What the system does
- Reads traffic video and detects cars, trucks, buses and pedestrians with **YOLOv11**
- Tracks each vehicle across frames (Kalman Filter and DeepSORT) so nothing is counted twice
- Counts vehicles in set lane areas and works out traffic density
- Finds **ambulances** with a model trained on ambulance images (80% train / 20% test)
- Gives the ambulance a **priority green signal**
- Sets signal time from vehicle density
- Shows results on a **web dashboard** with login and admin / standard user roles
- Saves vehicle counts, types and times in a database for later analysis

## Architecture
![System architecture](images/architecture.jpg)

## Output screenshots

**Home page**
![Home page](images/home-page.jpg)

**Video upload**
![Upload page](images/upload-page.jpg)

**Signal timing from vehicle density**
![Vehicle density and signal](images/vehicle-density-signal.jpg)

**Ambulance detection and signal control**
![Ambulance signal control](images/ambulance-signal-control.jpg)

**Vehicle count over time and signal time**
![Vehicle count graph](images/vehicle-count-graph.jpg)

## Results (from the project report)
- Vehicle detection accuracy of **over 95%**
- Ambulance model: accuracy rose from about 89% to **94.28%** over 5 training epochs while the loss went down!
- [Ambulance model accuracy and loss] (smart-ai-traffic-management-system/ambulance-model-accuracy-loss.jpg)

- Priority green signal triggered **within two seconds** of finding an ambulance

## Limits
- Accuracy depends on camera quality and light
- Very heavy traffic can slow real-time processing
- An ambulance that is blocked or hard to see may be missed
- The results come from test videos, not from a real junction

## Future work
Predicting congestion, adapting signal times from live data, and working with autonomous vehicles.

## Tech
Python · YOLOv11 (Ultralytics) · OpenCV · DeepSORT / Kalman Filter · Django · SQLite · HTML / CSS / JavaScript

## Project structure
![Project structure](images/project-structure.jpg)
