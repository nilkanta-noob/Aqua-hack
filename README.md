# Water Quality and Health Dashboard - India

An interactive web dashboard that explores the relationship between water quality parameters and common water-borne diseases in India. The application allows users to select a disease and view its associated risk factors, unsafe pH and TDS ranges, and general prevention measures.

The dashboard also includes a TDS-based disease predictor that estimates the most probable disease based on the entered TDS value.

---

## Features

* Interactive disease selection
* Dynamic risk factor visualization using charts
* Displays unsafe pH and TDS ranges for different diseases
* Disease descriptions and background information
* TDS-based probable disease prediction
* General prevention and safety guidelines
* Responsive interface for desktop and mobile devices

---

## Diseases Included

* Cholera
* Typhoid
* Dysentery
* Giardiasis
* Hepatitis A

---

## Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* Tailwind CSS
* Chart.js

---

## Project Structure

```text
Water-Quality-Dashboard/
│
├── index.html
├── README.md
└── assets/
    ├── screenshots/
    └── images/
```

---

## How It Works

### Disease Selection

Users can select a disease from the dashboard. The application then updates:

* Disease information
* Unsafe pH range
* Unsafe TDS range
* Relative risk factors

### Risk Visualization

The dashboard uses a horizontal bar chart to compare the impact of:

* Abnormal pH levels
* High TDS levels

### TDS Disease Predictor

A slider allows users to select a TDS value. Based on the selected value, the application displays the most probable water-borne disease associated with that contamination level.

---

## Prevention Measures

The dashboard also provides some general safety recommendations:

* Boil drinking water before use
* Use certified water filtration systems
* Maintain proper hand hygiene
* Wash fruits and vegetables with clean water

---

## Running the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/water-quality-dashboard.git
```

2. Open the project folder.

3. Open `index.html` in your browser.

No additional installation or server setup is required.

---

## Future Improvements

* Real-time sensor integration using ESP32
* Live pH and TDS monitoring
* Database support for storing readings
* Geographical visualization of water quality data
* Additional diseases and water parameters
* Machine learning-based disease prediction

---

## Learning Outcomes

This project demonstrates:

* DOM manipulation using JavaScript
* Interactive data visualization
* Event-driven programming
* Responsive web design
* Integration of Chart.js and Tailwind CSS
* Building user-focused dashboards

---

## Author

Nilkanta

B.Tech, Computer Science and Engineering (IoT and Cybersecurity)

Interested in Embedded Systems, IoT, Robotics, and Software Development.
