# APIs and Controller Design

This document outlines the initial API design and controller logic for our application, referencing the system architecture diagram.

## Architecture Overview

- **Architecture:** Monolithic backend—CV/YOLOv8, agentic AI, Claude, weather data, S3, and database are all integrated into a single application.
- **Frontend:** Apple iOS (SwiftUI) communicates with backend via **HTTPS**.
- **Backend:** Centralized handler manages image data, item database, weather, CV detection, AI, and storage.

***

## JSON Schema: Clothing Item

A **clothing item** object has the following structure:

```
{
  "item_id": 123,
  "type": 0,              // Example: 0 = "top", 1 = "bottom", 2 = "shoes", 3 = "accessory"
  "name": "navy blue blazer",
  "color": 0xffffff,
  "material": "cotton/wool",
  "image_url": "https://s3.amazonaws.com/bucket/blazer.jpg",
  "tags": ["formal", "business"],
  "created_at": 2025-09-30T18:34:00Z,
  "owner": "jareddiaz123"
}
```

***

## API Design

### 1. Image/CV Processing API

- **Endpoint:** `/api/image/cvdetect`
- **Method:** POST
- **Description:** Upload an image and run object (clothing) detection in a single step.
- **Example Request:**
  ```
  {
    "image": <binary blob>
  }
  ```
- **Example Response:**
  ```
  {
    "status": "success",
    "item_detected": <clothing object>
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Bad image or missing meta
  - `500` – Detection/Server error

***

### 2. Clothing Item APIs

**Post Clothing Item**

- **Endpoint:** `/api/item/post`
- **Method:** POST
- **Description:** Add a new clothing item to user's wardrobe.
- **Example Request:**
  ```
  {
    "item": <clothing object>
  }
  ```
- **Example Response:**
  ```
  {
    "status": "success",
    "item_id": "shoe04"
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Bad item or missing fields
  - `500` – Server error

***

**Get Clothing Items**

- **Endpoint:** `/api/item/get`
- **Method:** GET
- **Description:** Retrieve clothing items (optionally filtered by user, tag, item type).
- **Example Request:**  
  `GET /api/item/get?user_id=5&type=top`
- **Example Response:**
  ```
  {
    "items": [
      <clothing object>,
      ...
    ]
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `404` – No items found
  - `401` – Unauthorized

**Edit the laudry Laundry**

- **Endpoint:** `/api/item/patch`
- **Method:** POST
- **Description:** Send an item of clothing to laundry.
- **Example Request:**  
  ```
  {
    "is_dirty": <boolean>
  }
  ```
- **Example Response:**
  ```
  {
    "status": "success",
    "is_dirty": <boolean>
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `404` – No items found
  - `401` – Unauthorized

***

### 3. Agentic AI & Claude APIs

**Agentic AI (LangChain) – Get Outfit**

- **Endpoint:** `/api/ai/agent`
- **Method:** POST
- **Description:** Returns AI-suggested outfit using clothing item objects.
- **Example Request:**
  ```
  {
    "query": "What should I wear for a business casual meeting in cloudy weather?",
    "context": {
      "weather": {"temperature": 64, "conditions": "Cloudy"},
      "wardrobe": [<clothing object>, ...]
    }
  }
  ```
- **Example Response:**
  ```
  {
    "outfit": {
      "top": <clothing object>,
      "bottom": <clothing object>,
      "shoes": <clothing object>,
      "accessories": [<clothing object>, ...]
    },
    "text: "Here is an outfit that will impress your boss while keeping you warm in the cold today"
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Invalid query/context data
  - `500` – AI error

***

**Claude API Endpoint**

- **Endpoint:** `/api/ai/claude`
- **Method:** POST
- **Description:** Calls Claude for outfit feedback. 
- **Example Request:**
  ```
  {
    "prompt": "provide feedback on this outfit in the image. You can add suggestions given this wardrobe",
    "meta": {
      "image": <binary blob>, 
      "wardrobe": [
        {
          "item_id": "acc01",
          "type": "accessory",
          "name": "watch",
          //... etc.
        }
      ],
    }
  }
  ```
- **Example Response:**
  ```
  {
    "response": "This outfit looks okay, but it would benefit from more colorful shoes. Perhaps use your red high heels!",
    "meta": {"token_usage": 21}
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Bad prompt/meta
  - `500` – Claude error

***

### 4. User APIs

**User Login**

- **Endpoint:** `/api/user/login`
- **Method:** POST
- **Description:** Log in user, returns JWT or session token.
- **Example Request:**
  ```
  {
    "email": "test@domain.com",
    "password": "securePassword123"
  }
  ```
- **Example Response:**
  ```
  {
    "token": "jwt_abc123",
    "expires_in": 3600
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `401` – Invalid credentials
  - `500` – Server error

***

## Controllers and OS/SDK Integration

- The iOS frontend interacts with **PhotoKit**, **File System**, and **CoreLocation** using SwiftUI wrappers for image management and location tagging.
- Backend integrates YOLOv8, LangChain, Claude API, weather, item DB, and S3—all behind backend API endpoints.

***