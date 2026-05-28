# 🗺️ Mapty

**Map your workouts with precision. Track running and cycling activities on an interactive map.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Now-blue?style=for-the-badge&logo=netlify)](https://mapty-client.netlify.app/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Project Structure](#project-structure)

---

## 🎯 Overview

Mapty is a sleek, interactive web application for tracking your fitness activities on a map. Whether you're running through your neighborhood or cycling on mountain trails, Mapty captures your workouts with precise location data and detailed metrics. All your workout history is saved locally on your device, providing a seamless, privacy-first experience.

**Key Highlights:**
- 📍 Real-time GPS location capture using the Geolocation API
- 🗺️ Interactive map visualization with Leaflet.js
- 💾 Persistent data storage using Browser LocalStorage
- 🏃 Support for Running and Cycling workouts
- 📊 Automatic calculation of performance metrics
- 🎨 Clean, responsive user interface

---

## ✨ Features

- **Workout Logging** - Record running or cycling activities with distance, duration, and intensity metrics
- **Interactive Map** - Click on the map to create a new workout entry
- **Auto-Calculated Metrics** - Automatically computes pace (running) and speed (cycling)
- **Type-Specific Fields** - Dynamically shows cadence for running or elevation gain for cycling
- **Workout History** - View all logged workouts in a sidebar with detailed information
- **Persistent Storage** - All workouts are saved locally using Browser LocalStorage and persist across sessions
- **Map Markers** - Each workout is displayed as a marker on the map with popup details
- **Center on Workout** - Click on any workout to center the map on that location
- **Responsive Design** - Works seamlessly on desktop and tablet devices

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic markup and structure |
| **CSS3** | Modern styling, Flexbox layout, and responsive design |
| **Vanilla JavaScript (ES6+)** | Object-oriented application logic |
| **Leaflet.js v1.6.0** | Interactive map functionality and markers |
| **Geolocation API** | GPS location capture |
| **LocalStorage API** | Client-side data persistence |
| **Netlify** | Production deployment and hosting |

---

## 📦 Installation

### Prerequisites
- Modern web browser with support for:
  - Geolocation API
  - LocalStorage
  - ES6+ JavaScript

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/mapty.git
   cd mapty
   ```

2. **No build step required!** Mapty is a vanilla JavaScript application with no dependencies to install.

3. **Open the application**
   - **Local Development**: Open `index.html` in your web browser
   - **Or use a live server** for better development experience:
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js http-server
     npx http-server
     
     # Using VS Code Live Server extension
     # Right-click index.html and select "Open with Live Server"
     ```

4. **Grant location permission** when the browser prompts you

---

## 🚀 Usage

### Getting Started

1. **Allow Location Access**: When you open the app, grant permission for the browser to access your location
2. **View Your Location**: Your current location will be centered on the map
3. **Log a Workout**: Click anywhere on the map to start logging a new workout
4. **Fill the Form**:
   - Select workout type: **Running** or **Cycling**
   - Enter **Distance** (in km)
   - Enter **Duration** (in minutes)
   - Enter **Cadence** (running) or **Elevation Gain** (cycling)
   - Click **OK** to save

### Features in Action

- **View Workouts**: All logged workouts appear in the sidebar
- **Map Interaction**: Workout markers appear on the map with descriptive popups
- **Click to Center**: Click on any workout in the sidebar to center the map on that location
- **Performance Metrics**:
  - **Running**: Pace (min/km) is automatically calculated
  - **Cycling**: Speed (km/h) is automatically calculated
- **Data Persistence**: Close and reopen the app—your workouts are still there!

### Example Workout Input

**Running Workout:**
- Distance: 5.2 km
- Duration: 24 minutes
- Cadence: 178 steps/min
- **Result**: Pace = 4.6 min/km

**Cycling Workout:**
- Distance: 27 km
- Duration: 95 minutes
- Elevation Gain: 523 meters
- **Result**: Speed = 17.05 km/h

---

## 🔍 How It Works

### Workflow

```
1. User grants geolocation permission
   ↓
2. App fetches user's current GPS coordinates
   ↓
3. Map displays centered on user location
   ↓
4. User clicks on map to log a workout
   ↓
5. Form appears with workout type selection
   ↓
6. User fills in workout details
   ↓
7. App validates input and creates Workout object
   ↓
8. Calculates metrics (pace/speed)
   ↓
9. Saves to LocalStorage and displays on map
```

### Data Storage

- **LocalStorage Key**: Workouts are stored with a unique ID based on timestamp
- **Persistence**: Data survives browser restarts and page refreshes
- **Privacy**: All data remains on your device—nothing is sent to external servers

---

## 🏗️ Architecture

### Object-Oriented Design

The application uses ES6 class-based architecture for maintainability and scalability:

```javascript
Workout (Parent Class)
├── Running (Child Class)
└── Cycling (Child Class)

App (Main Controller Class)
├── Manages user interaction
├── Handles map display
├── Controls form submission
└── Manages LocalStorage operations
```

### Core Classes

- **Workout**: Base class containing shared properties (coordinates, distance, duration, date, ID)
- **Running**: Extends Workout, adds cadence and pace calculation
- **Cycling**: Extends Workout, adds elevation gain and speed calculation
- **App**: Main application controller handling all user interactions and data management

### API Integration

- **Geolocation API**: `navigator.geolocation.getCurrentPosition()`
- **Leaflet API**: Map initialization, markers, popups, and event listeners
- **LocalStorage API**: `localStorage.setItem()`, `localStorage.getItem()`, `localStorage.removeItem()`

---

## 📂 Project Structure

```
mapty/
├── index.html          # Main HTML file (semantic structure)
├── style.css           # All styling (responsive design)
├── script.js           # Application logic (ES6+ classes)
├── other.js            # Additional utility functions (optional)
├── logo.png            # Application logo
├── icon.png            # Favicon
├── .prettierrc          # Code formatting configuration
├── .git/               # Git repository
└── README.md           # This file
```

### File Descriptions

| File | Purpose |
|------|---------|
| `index.html` | Semantic HTML5 markup with form, sidebar, and map container |
| `style.css` | Complete styling using Flexbox, modern CSS features, and responsive breakpoints |
| `script.js` | 400+ lines of OOP JavaScript containing Workout classes and App controller |
| `other.js` | Optional file for additional utilities or functions |
| `logo.png` | Brand logo displayed in the sidebar |
| `icon.png` | Favicon for browser tab |

---

## 🔧 Configuration

### Modifiable Settings (in `script.js`)

```javascript
// Map zoom level
#mapZoomLevel = 13;

// Form input selectors and handlers
// can be customized for different layout structures
```

### Browser Permissions Required

- **Geolocation**: Required for GPS location tracking
- **LocalStorage**: Required for data persistence

---

## 🌐 Live Demo

🎮 **Try it now**: [https://mapty-client.netlify.app/](https://mapty-client.netlify.app/)

---

## 📝 License

This project is open source and available under the MIT License.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/your-username/mapty/issues).

---

## ⭐ Support

If you find this project helpful, please consider giving it a star! ⭐

---

**Built with ❤️ using Vanilla JavaScript**
