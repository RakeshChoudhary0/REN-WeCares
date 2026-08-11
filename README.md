# PROJECT STOPED


# REN

REN is a real-time, open-source platform that instantly connects stranded drivers with nearby, verified mechanics. By eliminating traditional roadside assistance delays and uncertainty, REN provides drivers with immediate help when they need it most.

We are building a community-driven solution to make roadside assistance safer, faster, and more transparent for everyone.

## Features

- **Instant Matching:** Connects drivers to the closest available mechanic based on location and vehicle issue.
- **Verified Mechanics:** Framework for service provider background and certification checks.
- **Real-Time Tracking:** Live ETA and location tracking on an interactive map.
- **Transparent Pricing:** Upfront cost estimates before a mechanic is dispatched.
- **In-App Communication:** Secure messaging and calling between drivers and mechanics.

## Tech Stack

- **Frontend:** React Native (Admin/Mechanic Dashboard)
- **Backend:** Node.js (Express) 
- **Database:** PostgreSQL & MongoDB
- **Geolocation:** Google Maps API / Mapbox / React Native Maps
- **Real-time Communication:** WebSockets / Socket.io

## Project Structure

```text
├── ren/                 # Mobile application for drivers
│   
│── mechanic-app/        # Mobile application for mechanics
│   
├── backend/             # API Gateway, microservices, and WebSocket server
├── docs/                # Architecture diagrams and API documentation
└── README.md
