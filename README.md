<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:4776E6&height=220&section=header&text=SmartLib&fontSize=65&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI-Powered%20Library%20Management%20System&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/Rahi022/SmartLib-AI-Powered-Library-Management-System">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=900&color=4776E6&center=true&vCenter=true&width=650&lines=Intelligent+Book+Detection+%26+Recognition;YOLOv8+%7C+OCR+%7C+OpenCV+%7C+RFID;Computer+Vision+Meets+Embedded+Systems" />
</a>

<br/>

<img src="https://img.shields.io/badge/AI-Computer%20Vision-7B61FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/YOLOv8-Object%20Detection-FF6B35?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ESP32-RFID-00A86B?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?style=for-the-badge"/>

<br/><br/>

**An integrated intelligent library system that combines AI-based book detection, OCR identification, RFID hardware, and automated shelf verification.**

<br/>

[Overview](#-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Implementation](#-what-i-built) •
[Technology](#-technology-stack) •
[Setup](#-installation--setup)

</div>

---

## 📖 Overview

SmartLib is an AI-powered library management system developed to simplify book identification, inventory monitoring, and misplaced-book detection.

Traditional library inventory management often requires manual inspection and individual book identification. SmartLib addresses this challenge through a combination of **Computer Vision, Object Detection, Optical Character Recognition (OCR), and RFID-based identification**.

The system processes bookshelf images to detect individual books, extracts their identification codes, retrieves corresponding information from a centralized MySQL database, and checks whether books are associated with their expected shelf locations.

It also integrates an ESP32 microcontroller with an MFRC522 RFID reader to provide an additional hardware-based identification and shelf-verification workflow.

### 🎯 Project Objective

To develop an integrated library management solution that connects AI-based visual recognition, embedded hardware, and backend database systems for more efficient book identification and shelf monitoring.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🤖 AI & Computer Vision

- YOLOv8-based book detection
- Book-region extraction
- OpenCV image preprocessing
- OCR-based label recognition
- Claude Vision API integration
- Annotated detection results

</td>
<td width="50%">

### 📚 Smart Library Management

- Book identification and lookup
- Centralized book registry
- Expected shelf validation
- Misplaced-book identification
- Book search and filtering
- RFID-based inventory lookup

</td>
</tr>
<tr>
<td width="50%">

### 📡 Embedded Hardware

- ESP32 microcontroller
- MFRC522 RFID reader
- Wi-Fi communication
- RFID UID identification
- Backend-connected verification
- LED and buzzer feedback

</td>
<td width="50%">

### 📱 Application Interface

- React Native and Expo
- Camera and gallery scanning
- RFID lookup interface
- Shelf map interface
- Detection result visualization
- Book information display

</td>
</tr>
</table>

---

## 🏗️ System Architecture

<div align="center">

<img src="SmarLIB_FINAL/docs/architecture.png" width="95%" alt="SmartLib System Architecture"/>

**End-to-end integration of AI, backend, database, and embedded hardware.**

</div>

### 🔄 AI-Based Book Identification Workflow

```mermaid
flowchart TD
    A["📷 Bookshelf Image"] --> B["YOLOv8 Book Detection"]
    B --> C["Book Region Extraction"]
    C --> D["OpenCV Preprocessing"]
    D --> E["OCR / Claude Vision"]
    E --> F["Book Identification Codes"]
    F --> G["Flask AI Service"]
    G --> H["Spring Boot REST API"]
    H --> I[("MySQL Database")]
    I --> J["Shelf Validation"]
    J --> K["Correct / Misplaced Status"]

    style A fill:#243B55,color:#fff
    style B fill:#4776E6,color:#fff
    style E fill:#7B61FF,color:#fff
    style I fill:#00796B,color:#fff
    style K fill:#00A86B,color:#fff
```

### 📡 RFID Hardware Workflow

```mermaid
flowchart TD
    A["RFID Book Tag"] --> B["MFRC522 Reader"]
    B --> C["ESP32 Microcontroller"]
    C --> D["Wi-Fi Communication"]
    D --> E["Spring Boot API"]
    E --> F[("MySQL Book Database")]
    F --> G{"Shelf Verification"}
    G -->|Correct| H["OK - Green LED / Beep"]
    G -->|Wrong| I["WRONG - Alarm"]
    G -->|Unknown| J["UNKNOWN - Warning"]

    style C fill:#4776E6,color:#fff
    style E fill:#243B55,color:#fff
    style H fill:#00A86B,color:#fff
    style I fill:#D9534F,color:#fff
    style J fill:#D69E2E,color:#fff
```

---

## 💻 What I Built

### 01. AI-Based Book Detection and OCR Pipeline

Implemented a multi-stage computer vision pipeline that processes bookshelf images to detect book regions and identify printed book codes.

The YOLOv8 model performs book-region detection, while OpenCV handles preprocessing operations such as grayscale conversion, thresholding, noise reduction, and deskewing. Tesseract OCR extracts identification codes from the processed regions, and a Claude Vision API integration provides an additional recognition path.

The recognized codes are matched against book records to retrieve information such as book title, author, rack, and expected shelf.

### 02. Intelligent Shelf Validation

Implemented a shelf-verification mechanism that compares identified books with their expected shelf locations.

The application assigns a status based on the shelf comparison, helping distinguish correctly placed books from misplaced books. The camera workflow also returns annotated image results showing detected book regions and their identification codes.

### 03. ESP32 and RFID Hardware Integration

Integrated an ESP32 microcontroller with an MFRC522 RFID reader to identify books through their RFID tag UIDs.

The firmware reads tag information, connects to Wi-Fi, and sends the UID and shelf identifier to the Spring Boot backend using HTTP requests.

The backend validates the scanned UID against the centralized book database and returns `OK`, `WRONG`, or `UNKNOWN` responses. These responses control the ESP32's LED and buzzer feedback.

### 04. Spring Boot Backend and MySQL Integration

Developed the Java backend using Spring Boot, REST controllers, and Spring Data JPA.

Implemented a shared book entity and lookup service that supports both book-number-based identification from camera scanning and RFID-UID-based identification from hardware scanning.

The MySQL database stores bibliographic and inventory information, including book number, title, author, programme, subject, rack, expected shelf, and RFID UID.

### 05. Mobile Application

Developed a React Native and Expo mobile application with three primary sections:

- **Camera Scan:** Select or capture a bookshelf image, submit it to the Python service, and view book identification results and annotated images.
- **RFID Lookup:** Enter an RFID UID and shelf identifier to retrieve book details and verification status.
- **Shelf Map:** View the configured shelf categories and their displayed book-count information.

---

## 📸 Application Screenshots

<div align="center">

### Dashboard

<img src="SmarLIB_FINAL/screenshots/dashboard.png" width="90%" alt="SmartLib Dashboard"/>

### Camera Scanning

<img src="SmarLIB_FINAL/screenshots/camera_scan.png" width="90%" alt="Camera Scanning"/>

### AI Detection Results

<img src="SmarLIB_FINAL/screenshots/detection_result.png" width="90%" alt="Detection Results"/>

### RFID Scanning

<img src="SmarLIB_FINAL/screenshots/rfid_scan.png" width="90%" alt="RFID Scanning"/>

### Book Registry

<img src="SmarLIB_FINAL/screenshots/registry.png" width="90%" alt="Book Registry"/>

### Misplaced Book Detection

<img src="SmarLIB_FINAL/screenshots/misplaced_books.png" width="90%" alt="Misplaced Books"/>

### Scan History

<img src="SmarLIB_FINAL/screenshots/history.png" width="90%" alt="Scan History"/>

</div>

---

## 🛠️ Technology Stack

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=python,java,cpp,js,mysql" />

### AI & Computer Vision

<img src="https://img.shields.io/badge/YOLOv8-Object%20Detection-FF6B35?style=flat-square"/>
<img src="https://img.shields.io/badge/OpenCV-Image%20Processing-5C9E31?style=flat-square"/>
<img src="https://img.shields.io/badge/Tesseract-OCR-4169E1?style=flat-square"/>
<img src="https://img.shields.io/badge/Claude-Vision%20API-D97757?style=flat-square"/>

### Backend & Database

<img src="https://skillicons.dev/icons?i=spring,flask,maven,mysql" />

### Frontend & Mobile

<img src="https://skillicons.dev/icons?i=react" />
<img src="https://img.shields.io/badge/React%20Native-Mobile%20Development-61DAFB?style=flat-square"/>
<img src="https://img.shields.io/badge/Expo-Mobile%20Framework-000020?style=flat-square"/>

### Embedded Systems

<img src="https://img.shields.io/badge/ESP32-Microcontroller-E7352C?style=flat-square"/>
<img src="https://img.shields.io/badge/MFRC522-RFID%20Reader-008080?style=flat-square"/>
<img src="https://img.shields.io/badge/PlatformIO-Embedded%20Development-F5822A?style=flat-square"/>

</div>

---

## 📊 Project Outcomes & Engineering Contributions

SmartLib brings together three implemented book-identification paths: YOLOv8 and OCR-based recognition, Vision API-assisted recognition, and RFID-based identification.

The most important engineering contribution is the unified book lookup architecture. Both camera-based book-number recognition and RFID-based UID recognition use the same Spring Boot book entity and lookup service, connecting different identification methods to a common database structure.

| Implementation Area | Verified Repository Evidence |
|---|---|
| Book identification | YOLOv8, Tesseract OCR, and Claude Vision processing paths |
| Backend integration | Separate Spring Boot REST controllers and lookup service |
| Database integration | Unified JPA book entity and repository |
| Hardware integration | ESP32 firmware with MFRC522 RFID reader |
| RFID configuration | Four locally configured RFID tag UIDs |
| Mobile application | Three application sections: Camera, RFID, and Shelves |
| Verification | Correct, wrong, and unknown RFID response handling |

**Engineering outcome:** Developed an integrated prototype connecting AI-powered visual recognition, database-backed identification, embedded RFID hardware, and mobile application workflows.

*Note: No independently measured model accuracy, processing-time improvement, or inventory-efficiency percentage is claimed.*

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/Rahi022/SmartLib-AI-Powered-Library-Management-System.git

cd SmartLib-AI-Powered-Library-Management-System/SmarLIB_FINAL
```

### 2. Configure MySQL Database

Install and start MySQL Server.

Create the database:

```sql
CREATE DATABASE library_db;
```

Update the database connection settings in:

```text
backend/src/main/resources/application.properties
```

Configure the database username and password through your local environment.

Ensure the required tables and book records exist before running the backend.

### 3. Start Spring Boot Backend

Requirements: Java 17 and Maven.

```bash
cd backend

mvn clean install

mvn spring-boot:run
```

Backend:

```text
http://localhost:8080
```

Health Check:

```text
http://localhost:8080/api/test
```

### 4. Start Python AI Service

Requirements: Python, Tesseract OCR, and the dependencies in `requirements.txt`.

```bash
cd python-ocr-service

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python app.py
```

Configure the required Vision API credentials through environment variables.

### 5. Configure ESP32 RFID Hardware

Open the firmware project:

```text
esp32-rfid/
```

Configure:

- Wi-Fi SSID and password.
- Backend server IP address.
- Shelf identifier.
- RFID reader connections.

Upload the firmware using PlatformIO with the Arduino framework.

### 6. Mobile Application

The repository includes the React Native application source at:

```text
mobile-app/SmartLibApp.jsx
```

Run it within a compatible Expo React Native project with the required dependencies installed.

Configure the Python and Java backend addresses in the application before testing on a mobile device.

---

## ⚡ Engineering Challenges

| Challenge | Engineering Approach |
|---|---|
| Inconsistent book-label recognition | Multiple preprocessing and OCR approaches |
| Book localization in bookshelf images | YOLOv8 object detection |
| Recognition of difficult labels | Additional Vision API processing |
| AI-to-backend communication | Flask and Spring Boot API integration |
| Hardware-to-server communication | ESP32 Wi-Fi and HTTP integration |
| Shelf mismatch identification | Expected-shelf validation |
| Multiple identification methods | Shared database model and lookup service |

---

## 🚀 Future Enhancements

- Real-time CCTV-based shelf monitoring.
- Expanded RFID scanning across multiple shelves.
- Improved model evaluation and recognition benchmarking.
- Cloud-hosted backend and centralized database.
- Automated alerts for misplaced books.
- Expanded mobile application functionality.
- Performance optimization for large-scale library inventories.

---

## 👨‍💻 Contributors

This project was developed collaboratively as an academic engineering project.

| Contributor | Responsibilities |
|---|---|
| **Yug Patel** | ESP32 and RFID integration (Hardware), AI/OCR pipeline, and system debugging |
| **Rahi** | YOLO model development, Flask service, OpenCV preprocessing, and backend integration, Database design and management |
| **Yashvi** | UI/UX design, documentation, reports, and knowledge product |

---

## 📚 Key Learnings

Building SmartLib provided practical experience in connecting AI models with real-world software and hardware systems.

The project strengthened my understanding of computer vision pipelines, OCR processing, REST API development, database integration, embedded communication, and end-to-end application development.

It also demonstrated the engineering complexity involved in combining multiple independent technologies into a single integrated system.

---

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](SmarLIB_FINAL/LICENSE) file for details.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4776E6,50:243B55,100:141E30&height=120&section=footer" width="100%"/>

### ⭐ SmartLib – Connecting AI, Hardware & Intelligent Library Management

**Developed with curiosity, engineering, and collaboration.**

[GitHub Repository](https://github.com/Rahi022/SmartLib-AI-Powered-Library-Management-System)

</div>
