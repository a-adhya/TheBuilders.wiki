# Storymap
<img width="598" height="632" alt="Screenshot 2025-09-30 at 5 22 14 PM" src="https://github.com/user-attachments/assets/8f5d3855-7d60-4e7f-8c2c-63c46b5c85ea" />

# Engine Architecture
<img width="723" height="448" alt="Screenshot 2025-09-30 at 6 04 08 PM" src="https://github.com/user-attachments/assets/fd43e280-824c-4f88-8d1d-aa888723a83e" />

# Model and Engine Architecture

## Overview

Our engine architecture serves as the **core middleware** between the frontend interface and backend logic. It manages user wardrobe data, processes clothing images via computer vision (CV), integrates contextual information through Agentic AI (e.g., weather, calendar events, location), and communicates with a large language model (**Claude API**) to generate outfit recommendations and provide feedback.

---

## Engine Components

### 1. Database Layer
- Stores user wardrobe data (clothing attributes, clean/dirty status).  
- Stores metadata for uploaded images (S3 URLs, CV labels).  
- Provides CRUD operations (create, read, update, delete).  
- **Technology:** PostgreSQL (tentative), Google Cloud Platform for image storage.  

---

### 2. Image Processing / Computer Vision Module
- Handles preprocessing of uploaded images.  
- Uses **YOLOv8** to detect and classify clothing items.  
- Writes labeled results back into the Database.  
- **Future extension:** Full-closet image analysis (extract items from a single photo).  

---

### 3. Agentic AI Module
- Retrieves contextual data that influences outfit recommendations.  
- Integrates with:  
  - **OpenWeatherMap API** → Real-time weather.  
  - **iOS CoreLocation SDK** → User location.  
  - **Google Calendar API** → Daily events.  
- Packages contextual info for LLM requests.  

---

### 4. LLM Interaction (Claude API)
- Generates personalized outfit recommendations using:  
  - Wardrobe data (Database + CV labels).  
  - Contextual data (weather, location, events).  
- Provides textual feedback on user-submitted outfit images.  
- **Technology:** Anthropic Claude API.  

---

### 5. Controller / API Layer
- RESTful API endpoints for frontend ↔ engine communication.  
- Example routes:  
  ```http
  POST /api/image/upload           # Upload image from frontend (iOS)
  POST /api/image/process          # Process uploaded image via YOLOv8 CV engine
  GET /api/image/url               # Retrieve processed image URL (stored in S3)
  GET /weather/query               # Gets weather data for coordinates
  POST /cv/detect                  # Runs YOLOv8 object detection
  POST /api/ai/agent               # Runs agentic reasoning via LangChain
  POST /api/ai/claude              # Calls Claude API endpoint  
  POST /api/user/login             # Log in user (OAuth/Email)
  GET /api/user/settings           # Get/update user settings


## Data and Control Flow

1. **Wardrobe Management**  
   - User adds clothing via form → Controller → Database stores item.  

2. **Image Upload and Labeling**  
   - User uploads image → Controller → CV module processes → Labels returned and stored in Database.  

3. **Outfit Recommendation**  
   - User requests recommendation → Controller pulls wardrobe data from Database → Agentic AI adds weather/location/events → Claude API generates outfit → Controller sends result back to frontend.  

4. **Feedback on Outfit**  
   - User uploads outfit photo → Controller forwards to Claude → Claude provides feedback → Controller returns response to frontend.  

---

## Third-Party SDKs and Tools

- **YOLOv8** – Computer vision for clothing detection and labeling.  
- **GCP** – Cloud storage for user-uploaded images.  
- **OpenWeatherMap API** – Provides real-time weather conditions.  
- **Google Calendar API** – Retrieves user’s schedule.  
- **iOS CoreLocation SDK** – Accesses user’s current location.  
- **Claude API (Anthropic)** – Large language model for outfit recommendations and feedback.  

