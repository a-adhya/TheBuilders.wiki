# Storymap
<img width="598" height="632" alt="Screenshot 2025-09-30 at 5 22 14 PM" src="https://github.com/user-attachments/assets/8f5d3855-7d60-4e7f-8c2c-63c46b5c85ea" />

# Engine Architecture
<img width="920" height="701" alt="Screenshot 2025-12-08 at 5 34 38 PM" src="https://github.com/user-attachments/assets/f08b0b9c-e76f-4bc1-9957-28cae9f2d162" />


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
   - [Tool Definition](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/src/services/outfit_generator_service.py#L136-L142) - Backend tool schema definition
   - [iOS LocationService](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/LocationService.swift#L44-L76) - GPS coordinate retrieval implementation

2. **`get_weather`** - Fetches current weather data for a location

   - Uses **Open-Meteo API** (free, no API key required)
   - Endpoint: `https://api.open-meteo.com/v1/forecast`
   - Returns formatted weather string: temperature (°F), humidity (%), wind speed (mph), condition (Clear, Rain, Snow, etc.), daily high/low
   - Weather codes mapped from WMO (World Meteorological Organization) standards
   - [Tool Definition](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/src/services/outfit_generator_service.py#L144-L155) - Backend tool schema definition

   - [Weather API Implementation](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/src/services/outfit_generator_service.py#L33-L81) - Open-Meteo API call and weather code mapping

3. **`print_outfit_garments`** - Final tool that outputs selected garment IDs
   - Claude uses this after gathering all context to return the outfit recommendation
   - [Tool Definition](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/src/services/outfit_generator_service.py#L116-L134) - Backend tool schema definition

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

- [Agentic Loop Implementation](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitGeneratorView.swift#L224-L290) - Frontend agentic loop with tool request handling

- [Tool Result Formatting](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitGenerationHelper.swift#L7-L66) - Helper functions for formatting location tool results

- [Backend Agentic Loop](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/src/services/outfit_generator_service.py#L182-L298) - Backend tool execution and loop management

**Benefits:**

- Dynamic context gathering based on Claude's reasoning
- No hardcoded weather fetching - only when needed
- Extensible: Easy to add new tools (calendar events, style preferences, etc.)
---

### 4. LLM Interaction (Claude API, Gemini API)

We use Claude for both agentic workflows and general LLM usage. The Agentic section above has outlined the agentic usage. 

### Claude 
We use Claude to allow users to interact with a chat bot. Most of this functionality is captured in the [Chat Service](https://github.com/a-adhya/TheBuilders/blob/main/src/services/chat_service.py#L9) and somewhat follows code given in tutorials. The flow for this usage would involve the frontend requesting to use chat, which would cause the backend to prompt the Claude API as shown above.

### Gemini
We use Gemini API for avatar generation. This includes the initial generation of an avatar as well as putting clothes on the avatar. We are able to generate avatars and previews of avatars using wardrobe data, avatar data, and images of the user. The system uses the Gemini Nano Banana model to generate user avatars. Avatars are produced by supplying the model with a user-provided image along with a structured [prompt](https://github.com/a-adhya/TheBuilders/blob/main/src/services/avatar_service.py#L60) that guides the model to create consistent avatar outputs. An example of this can be seen below:

<img width="524" height="280" alt="Screenshot 2025-11-24 at 8 04 01 PM" src="https://github.com/user-attachments/assets/e05c622d-12a6-4148-b298-2756041f0fc7" />


To generate clothing try-on previews, the application provides the previously created avatar and a formatted [prompt](https://github.com/a-adhya/TheBuilders/blob/main/src/services/avatar_service.py#L127-L165) describing the clothing items to be applied. Because of cost constraints, the model is not given actual images of the clothing; using a model capable of image-based clothing conditioning would have cost approximately fifty cents per request, making it impractical for our current workflow.


---

## Third-Party SDKs and Tools

- **YOLOv8** – Computer vision for clothing detection and labeling.  
- **GCP** – Cloud storage for user-uploaded images.  
- **OpenMeteo API** – Provides real-time weather conditions.    
- **iOS CoreLocation SDK** – Accesses user’s current location.  
- **Claude API (Anthropic)** – Large language model for outfit recommendations and feedback.  

