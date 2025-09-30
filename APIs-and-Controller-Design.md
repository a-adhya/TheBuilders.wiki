This document outlines the initial API design and controller logic for our application, referencing the system architecture diagram.

## Architecture Overview

- **Architecture:** We use a **monolithic** architecture, meaning the backend engine, computer vision (CV), and agentic AI modules all run together as a single process. This makes deployment and development simpler but tightly couples all server features.
- **Frontend:** Apple iOS app (SwiftUI) communicates with the backend engine using **HTTPS** for secure, encrypted data transfer.
- **Backend:** Centralized handler manages CV (YOLOv8 SDK), Agentic AI (LangChain), OpenWeather, Claude API, S3 bucket, and database.

## API Design

### 1. Image Upload & Processing APIs

| Endpoint                                 | Method | Description                                         | Example Request                              | Example Response                                       |
|-------------------------------------------|--------|-----------------------------------------------------|-----------------------------------------------|--------------------------------------------------------|
| `/api/image/upload`                       | POST   | Upload image from frontend (iOS)                    | `{ "image": <blob>, "meta": {...} }`         | `{ "status": "success", "id": "xyz" }`                 |
| `/api/image/process`                      | POST   | Process uploaded image via YOLOv8 CV engine         | `{ "image_id": "xyz" }`                      | `{ "detections": [...] }`                              |
| `/api/image/url`                          | GET    | Retrieve processed image URL (stored in S3)         | `{ "image_id": "xyz" }`                      | `{ "url": "https://s3........"}`                       |

#### iOS Integration
- Uses **PhotoKit**, local **File System**, and **CoreLocation** to select, cache, and annotate images before uploading via HTTPS.

***

### 2. Data and Weather APIs

| Endpoint                  | Method | Description                        | Example Request                      | Example Response                       |
|---------------------------|--------|------------------------------------|--------------------------------------|----------------------------------------|
| `/api/weather/query`      | GET    | Gets weather data for coordinates  | `{ "lat": 42.2, "lon": -83.7 }`      | `{ "weather": {...} }`                 |
| `/api/cv/detect`          | POST   | Runs YOLOv8 object detection       | `{ "image": <blob> }`                | `{ "results": [...] }`                 |

***

### 3. Agentic AI & Claude APIs

| Endpoint                  | Method | Description                               | Example Request                             | Example Response                          |
|---------------------------|--------|-------------------------------------------|---------------------------------------------|--------------------------------------------|
| `/api/ai/agent`           | POST   | Runs agentic reasoning via LangChain      | `{ "query": "...", "context": {...} }`      | `{ "answer": "...", "steps": [...] }`      |
| `/api/ai/claude`          | POST   | Calls Claude API endpoint                 | `{ "prompt": "...", "meta": {...} }`        | `{ "response": "...", "meta": {...} }`     |

***

### 4. Data Persistence APIs

| Endpoint                  | Method | Description                                 | Example Request                                | Example Response                       |
|---------------------------|--------|---------------------------------------------|------------------------------------------------|----------------------------------------|
| `/api/db/save`            | POST   | Stores user session/data in database        | `{ "user_id": 5, "data": {...} }`              | `{ "status": "ok", "db_id": 55 }`      |
| `/api/db/query`           | GET    | Retrieve historical user results/sessions   | `{ "user_id": 5 }`                             | `{ "history": [...] }`                 |

***

### 5. User APIs

| Endpoint                  | Method | Description                      | Example Request                    | Example Response                |
|---------------------------|--------|----------------------------------|------------------------------------|---------------------------------|
| `/api/user/login`         | POST   | Log in user (OAuth/Email)        | `{ "email": "...", ... }`          | `{ "token": "...", ...}`        |
| `/api/user/settings`      | GET    | Get/update user settings         | `{ "user_id": 5 }`                 | `{ "settings": {...} }`         |

***

## Security Note

- **All frontend-backend communication uses HTTPS** for encryption and security. No unencrypted HTTP is allowed.

***

## Controllers and OS/SDK Integration

- The iOS frontend interacts with **PhotoKit**, **File System**, and **CoreLocation** using SwiftUI wrappers for image management and location tagging.
- Backend uses YOLOv8 SDK for vision tasks, OpenWeather for weather, LangChain for agentic AI, and Claude API—all abstracted behind backend endpoints.

***

## Engine Architecture
<img width="1157" height="723" alt="image" src="https://github.com/user-attachments/assets/58177a72-5005-4815-980f-bf608d6016c5" />
