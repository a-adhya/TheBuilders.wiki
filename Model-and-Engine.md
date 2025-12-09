# Storymap
<img width="598" height="632" alt="Screenshot 2025-09-30 at 5 22 14 PM" src="https://github.com/user-attachments/assets/8f5d3855-7d60-4e7f-8c2c-63c46b5c85ea" />

# Engine Architecture
<img width="920" height="701" alt="Screenshot 2025-12-08 at 5 34 38 PM" src="https://github.com/user-attachments/assets/cd90431a-a029-44dd-a7c3-bff90dd7067d" />



# Model and Engine Architecture

## Overview

We use a monolith design. In our engine, we have an API server (labeled as backend main handler in the above diagram), storage options (sql and blob), and different third party APIs. Overall, our engine will manages user wardrobe data, processes clothing images via computer vision (CV), integrates contextual information through Agentic AI (e.g., weather, calendar events, location), and communicates with various large language models (**Claude API and Gemini Nano Banana**) to generate outfit recommendations, provide outfit feedback, and create avatars for our users.

## Engine Components

### 1. Databases

The first database we use is MySQL 8.0, serviced via a docker container. Within our database layer, we have several tables. For example, we have the **Garments Table**, which stores clothing items with attributes (id, owner, category, material, color, name, image_url, dirty status, created_at) and the **Users Table**, which user accounts with authentication (id, username, hashed_password, created_at). Within the database layer with use SQLALchemy ORM for data persistence.

We also use a local blob storage called MiniIO (an S3-compatible object storage) also being serviced via docker containers. Within this blob storage, we have two buckets: `images` (for garment photos) and `avatars` (for user avatar images). Within each of these buckets, images are stored under normalized paths, determined by the backend service.

We use these databases at various flows throughout our app. We have outlined these flows below.
- **Garment Creation**: The backend receives the request. From there, it persists the clothing attributes, such as category, name, and the generated image URL to the MySQL database ([Code](https://github.com/a-adhya/TheBuilders/blob/main/src/services/garment_service.py#L30-L53)). The [frontend](https://github.com/a-adhya/TheBuilders/blob/main/ios/The%20Builders/S3UploadService.swift#L42-L74) uses this generated image url to upload the image of the garment to the blob storage. This flow can seem a bit odd at first. Why don't we send the image bytes to the backend? We chose to not send bytes to the backend to avoid unnecessary client traffic; there is no reason to send all these bytes to the backend to simply resend them to blob storage. It makes more sense to just directly upload the bytes to blob storage from the frontend!
- **Garment Read/Update/Delete**: The backend receives the request and performs the corresponding operation to the MySQL database ([CRUD Operations](https://github.com/a-adhya/TheBuilders/blob/main/src/services/garment_service.py#L55-L132))
- **Image Retrieval**: Since only the backend knows where clothing is stored, the frontend must use the image url stored in the MySQL database to interact with MinIO. Once it has this url, the frontend directly interacts with MinIO. ([Code](https://github.com/a-adhya/TheBuilders/blob/main/ios/The%20Builders/ClothingItemCard.swift#L81-L101))

---

### 2. Image Processing / Computer Vision Module

When users upload images, we give them the option of labelling their clothing using CV. In this process, we first [preprocess](https://github.com/a-adhya/TheBuilders/blob/main/src/services/classification_service.py#L91-L112) the uploaded images. Once we have preprocessed these images, we pass the data to two specialized models trained on clothing data. We outline these models in detail below.

#### Model Details
The CV module uses **Ultralytics YOLOv8** with two specialized models:

1. **Clothing Type Detection Model** (`yolov8n_clothing_type_object_detection.pt`)
This model optimized for identifying clothing items within images. For each detected object, the model outputs a bounding box and an associated class prediction. These class labels are then mapped to the app’s internal clothing enum, which includes the following categories: SHIRT, TSHIRT, JACKET, SWEATER, JEANS, PANTS, SHORTS, SHOES, and ACCESSORY.

2. **Color Classification Model** (`yolov8n_color_custom_classification_best.pt`)
The application includes a classification model responsible for determining the dominant color of each detected clothing item. It operates on the cropped image regions produced by the clothing type detection stage and outputs a predicted color for each item, represented as a hexadecimal color code.

As stated earlier, this functionality is relied upon when users are uploading clothing items. We have provided a detailed flow of this below.
**Garment Labeling:** First, the frontend sends a request to the backend to label a given image. First, we preprocess the image as described above. Then, we run our [type detection model](https://github.com/a-adhya/TheBuilders/blob/main/src/services/classification_service.py#L118-L163) to determine what kind of clothing item it is. We then run our [color detection model](https://github.com/a-adhya/TheBuilders/blob/main/src/services/classification_service.py#L165-L206).  These results are then returned in JSON format and used by the frontend to auto-populate garment creation forms.

---

### 3. Agentic AI Module

- Retrieves contextual data that influences outfit recommendations.
- Integrates with:
  - **Open-Meteo API** → Real-time weather.
  - **iOS CoreLocation SDK** → User location.
- Packages contextual info for LLM requests.

#### Implementation Details

The Agentic AI module implements a **tool-calling loop** that allows Claude to request additional context before generating outfit recommendations. This creates a dynamic, multi-step interaction rather than a single API call.

**Tool Definitions:**

1. **`get_location`** - Requests user's GPS coordinates from iOS device
   - Triggered by Claude when weather context is needed
   - iOS `LocationService` uses CoreLocation framework to get coordinates
   - Returns latitude/longitude as JSON: `{"lat": X, "lon": Y}`
   - Requires user permission (handled automatically by iOS)

2. **`get_weather`** - Fetches current weather data for a location
   - Uses **Open-Meteo API** (free, no API key required)
   - Endpoint: `https://api.open-meteo.com/v1/forecast`
   - Returns formatted weather string: temperature (°F), humidity (%), wind speed (mph), condition (Clear, Rain, Snow, etc.), daily high/low
   - Weather codes mapped from WMO (World Meteorological Organization) standards

3. **`print_outfit_garments`** - Final tool that outputs selected garment IDs
   - Claude uses this after gathering all context to return the outfit recommendation

**Agentic Loop Flow:**
1. User requests outfit → Initial message sent to Claude with wardrobe data and context
2. Claude analyzes request → May call `get_location` tool
3. iOS app receives tool request → Gets GPS coordinates via CoreLocation
4. Coordinates sent back to backend → Backend calls `get_weather` tool
5. Weather data returned to Claude → Claude uses weather + wardrobe to generate outfit
6. Claude calls `print_outfit_garments` → Returns list of garment IDs
7. Backend matches IDs to actual garments → Returns outfit to frontend

**Frontend Integration:**
- iOS views implement `while true` loops to handle tool requests
- `OutfitGenerationResult` enum: `.garments([GarmentDTO])` or `.toolRequest(messages, toolName)`
- Location permission handled via `NSLocationWhenInUseUsageDescription` in Info.plist
- Tool results formatted as JSON strings for Anthropic API compatibility

**Benefits:**
- Dynamic context gathering based on Claude's reasoning
- No hardcoded weather fetching - only when needed
- Extensible: Easy to add new tools (calendar events, style preferences, etc.)

---

### 4. LLM Interaction (Claude API, Gemini API)

### Claude 
- Generates personalized outfit recommendations using:
  - Wardrobe data (Database + CV labels).
  - Contextual data (weather, location, events).
- Provides textual feedback on user-submitted outfit images.
- **Technology:** Anthropic Claude API.

Most of this functionality is captured by the Outfit Generation service, which we have outlined below.
**Outfit Generation Service:**
- Uses **Claude Haiku 4.5** model (`claude-haiku-4-5-20251001`) for fast, cost-effective responses
- Implements **tool calling** with `tool_choice: {"type": "any"}` to allow Claude to use tools as needed
- System prompt includes wardrobe data (all available garments with attributes) and user context (occasion, preferences, mood)

### Gemini API
- Generates user avatars and previews of avatars wearing outfits using:
  - Wardrobe data
  - Avatar data

 Most of this functionality is captured by the Avatar Service, which we have outlined below.
**Avatar Service:**
- Uses Gemini Nano Banana model for creating avatars.
- We create avatars by providing the model with an image of the user and a formatted prompt to ensure consistent avatar output
- We create previews of users trying on clothes by providing the model with the avatar from above and a formatted prompt to describe the clothing items to put on the avatar. Due to cost limitations, we were not able to provide the model with images of the clothes; the model with such capabilities would have been 50 cents per request.


---
## Data and Control Flow

### 1. Wardrobe Management

User adds clothing via form → Controller → Database stores item.

#### Detailed Flow:

1. User fills form (name, category, material, color) or uploads image
2. If image uploaded: `/classify` endpoint processes image → CV returns category/color → Form auto-populated
3. User submits → `POST /garments` → API validates (color hex, required fields) → `GarmentService.create()`
4. Service generates image URL path → Image uploaded to MinIO via `PUT` request
5. Garment record created in MySQL with image URL → Response returned to frontend

---

### 2. Image Upload and Labeling

User uploads image → Controller → CV module processes → Labels returned and stored in Database.

#### Detailed Flow:

1. User selects image in iOS app → Image converted to JPEG (80% quality)
2. `POST /classify` with image data (multipart/form-data)
3. `ClothingClassificationService.classify_image()` called
4. YOLOv8 type detection model runs → Bounding boxes extracted
5. Color classification runs on detected regions → Results aggregated
6. Response: `{category: "Tops", category_confidence: 0.95, color: "#808080", color_confidence: 0.87, success: true}`
7. Frontend uses results to pre-fill garment creation form

---

### 3. Outfit Recommendation

User requests recommendation → Controller pulls wardrobe data from Database → Agentic AI adds weather/location/events → Claude API generates outfit → Controller sends result back to frontend.

#### Detailed Flow:

1. User fills context form (occasion, preferences, mood) → `POST /generate/{user_id}`
2. Backend queries database: `GET /garments/{user_id}` → Returns all user's garments
3. `OutfitGeneratorService.generate_outfit()` called with wardrobe + context
4. Initial message sent to Claude with tools: `get_location`, `get_weather`, `print_outfit_garments`
5. **Agentic Loop Begins:**
   - Claude may call `get_location` → iOS gets GPS → Returns coordinates
   - Backend receives coordinates → Calls `get_weather` tool → Fetches from Open-Meteo API
   - Weather data returned to Claude → Claude analyzes wardrobe + weather + context
   - Claude calls `print_outfit_garments` with garment IDs → Loop ends
6. Backend matches garment IDs to actual `GarmentResponse` objects
7. Response: `{response_type: "garments", garments: [GarmentDTO...]}`
8. Frontend converts DTOs to `Outfit` model (top, bottom, shoes, accessories) → Displays to user

---

### 4. Feedback on Outfit

User uploads outfit photo → Controller forwards to Claude → Claude provides feedback → Controller returns response to frontend.

#### Detailed Flow:

1. User uploads outfit image(s) in chat → Images uploaded to MinIO → URLs generated
2. `POST /chat` with conversation history + image URLs
3. `ChatService.generate_response()` formats messages for Claude
4. Images included as content blocks: `{type: "image", source: {type: "url", url: "..."}}`
5. Claude analyzes outfit photo + conversation context → Generates fashion advice
6. Response text returned → Displayed in chat bubble
---

## Third-Party SDKs and Tools

- **YOLOv8** – Computer vision for clothing detection and labeling.  
- **GCP** – Cloud storage for user-uploaded images.  
- **OpenMeteo API** – Provides real-time weather conditions.    
- **iOS CoreLocation SDK** – Accesses user’s current location.  
- **Claude API (Anthropic)** – Large language model for outfit recommendations and feedback.  

