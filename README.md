# ☄️ Cosmic Watch – Near-Earth Asteroid Monitoring System

**Cosmic Watch** is a web-based asteroid monitoring platform designed to track Near-Earth Objects (NEOs) using astronomical data from NASA. It helps users explore approaching asteroids, monitor potentially hazardous objects, and understand their potential risk based on size, distance, and hazard classification.

Developed as part of the **PRAVAAH'26 Web Hackathon at IIT Bhubaneswar**.

## 🌌 Features

- **Real-Time Asteroid Tracking:** Fetches Near-Earth Object data using NASA's NEO API.
- **Asteroid Information:** Displays estimated diameter, velocity, and distance from Earth.
- **Hazard Classification:** Identifies potentially hazardous asteroids.
- **Risk Assessment:** Evaluates asteroid risk using size, proximity, and hazard status.
- **User Authentication:** Provides login functionality.
- **Saved Asteroids:** Allows users to save and revisit interesting asteroids.
- **3D Visualization:** Interactive visualization using React Three Fiber and Drei.

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Frontend | React.js / Next.js |
| API Integration | NASA NEO API |
| Backend | Backend API |
| Database | User and asteroid data storage |
| 3D Visualization | React Three Fiber, Drei |
| Containerization | Docker |

## 🛰️ Data Source

This project uses NASA's Near-Earth Object Web Service (NeoWs).

- [NASA Open APIs](https://api.nasa.gov/)
- [NASA NeoWs Documentation](https://api.nasa.gov/)

## ⚙️ How It Works

1. Fetches asteroid information from NASA's NeoWs API.
2. Processes and displays the retrieved data.
3. Evaluates asteroid risk based on size, distance, and hazard classification.
4. Allows users to explore and save asteroid information.
5. Provides interactive visualizations to explore astronomical data.

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Docker (if applicable)
- NASA API Key

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Dragonartorsneha/asteroid-alert.git
