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
  "item_id": "abc123",
  "type": "top",              // Example: "top", "bottom", "shoes", "accessory"
  "name": "navy blue blazer",
  "size": "M",
  "color": "navy blue",
  "brand": "Express",
  "material": "cotton/wool",
  "image_url": "https://s3.amazonaws.com/bucket/blazer.jpg",
  "tags": ["formal", "business"],
  "added_by": "user_id",
  "created_at": "2025-09-30T18:34:00Z"
}
```

***

## API Design

### 1. Image/CV Processing API (merged)

- **Endpoint:** `/api/image/cvdetect`
- **Method:** POST
- **Description:** Upload an image and run object (clothing) detection in a single step.
- **Example Request:**
  ```
  {
    "image": <binary blob>,
    "meta": {
      "user_id": "5",
      "timestamp": "2025-09-30T18:34:00Z",
      "location": {"lat": 42.2, "lon": -83.7},
      "description": "Closet snapshot"
    }
  }
  ```
- **Example Response:**
  ```
  {
    "status": "success",
    "image_id": "img987",
    "items_detected": [
      {
        "item_id": "top01",
        "type": "top",
        "name": "white t shirt",
        "size": "L",
        "color": "white",
        "brand": "Uniqlo",
        "material": "cotton",
        "image_url": "https://s3.amazonaws.com/bucket/tshirt.jpg",
        "tags": ["casual"],
        "added_by": "5",
        "created_at": "2025-09-30T18:34:00Z"
      },
      {
        "item_id": "bottom01",
        "type": "bottom",
        "name": "blue jeans",
        "size": "32",
        "color": "blue",
        "brand": "Levi's",
        "material": "denim",
        "image_url": "https://s3.amazonaws.com/bucket/jeans.jpg",
        "tags": ["casual"],
        "added_by": "5",
        "created_at": "2025-09-30T18:34:00Z"
      }
    ]
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Bad image or missing meta
  - `500` – Detection/Server error

*(Insert diagram showing frontend sends image to backend, backend calls CV/YOLO, detected clothing items returned)*

***

### 2. Clothing Item APIs

**Post Clothing Item**

- **Endpoint:** `/api/item/post`
- **Method:** POST
- **Description:** Add a new clothing item to user's wardrobe.
- **Example Request:**
  ```
  {
    "item": {
      "type": "shoes",
      "name": "brown loafers",
      "size": "10",
      "color": "brown",
      "brand": "Cole Haan",
      "material": "leather",
      "image_url": "https://s3.amazonaws.com/bucket/loafers.jpg",
      "tags": ["business", "casual"],
      "added_by": "user_id",
      "created_at": "2025-09-30T18:36:00Z"
    }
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

*(Insert diagram: frontend posts item to backend, backend stores to database and/or S3)*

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
      {
        "item_id": "top01",
        "type": "top",
        "name": "white t shirt",
        "size": "L",
        "color": "white",
        "brand": "Uniqlo",
        "material": "cotton",
        "image_url": "https://s3.amazonaws.com/bucket/tshirt.jpg",
        "tags": ["casual"],
        "added_by": "5",
        "created_at": "2025-09-30T18:34:00Z"
      }
    ]
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `404` – No items found
  - `401` – Unauthorized

*(Insert diagram: backend queries database with filters, returns items to frontend)*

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
      "wardrobe": [{
        "item_id": "top01", "type": "top", "name": "white t shirt", ... // JSON as above
      }, {
        "item_id": "shoe04", "type": "shoes", "name": "brown loafers", ...
      }]
    }
  }
  ```
- **Example Response:**
  ```
  {
    "outfit": {
      "top": {
        "item_id": "blazer08",
        "type": "top",
        "name": "navy blue blazer",
        "size": "M",
        "color": "navy blue",
        "brand": "Express",
        //... etc (see clothing item schema above)
      },
      "bottom": {
        "item_id": "slack03",
        "type": "bottom",
        "name": "gray slacks",
        //... etc.
      },
      "shoes": {
        "item_id": "shoe04",
        "type": "shoes",
        "name": "brown loafers",
        //... etc.
      },
      "accessories": [
        {
          "item_id": "acc01",
          "type": "accessory",
          "name": "watch",
          //... etc.
        }
      ]
    }
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Invalid query/context data
  - `500` – AI error

*(Insert diagram: frontend posts context to backend, backend agentic AI selects items and returns full outfit)*

***

**Claude API Endpoint**

- **Endpoint:** `/api/ai/claude`
- **Method:** POST
- **Description:** Calls Claude for summarization and natural language generation.
- **Example Request:**
  ```
  {
    "prompt": "Summarize my formal outfits.",
    "meta": {
      "user_id": "5",
      "filter": "tag=formal"
    }
  }
  ```
- **Example Response:**
  ```
  {
    "response": "Your formal outfits include navy blazers, gray slacks, and brown loafers.",
    "meta": {"token_usage": 21}
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `400` – Bad prompt/meta
  - `500` – Claude error

*(Insert diagram: backend sends prompt and filtered wardrobe items to Claude, returns summary)*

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

**User Settings**

- **Endpoint:** `/api/user/settings`
- **Method:** GET
- **Description:** Get/update settings.
- **Example Request:**  
  `GET /api/user/settings?user_id=5`
- **Example Response:**
  ```
  {
    "settings": {
      "preferred_temperatures": [60, 75],
      "formal_favorites": true,
      "notification_opt_out": false
    }
  }
  ```
- **Response Codes:**
  - `200` – Success
  - `401` – Unauthorized
  - `404` – User not found

***

## Controllers and OS/SDK Integration

- The iOS frontend interacts with **PhotoKit**, **File System**, and **CoreLocation** using SwiftUI wrappers for image management and location tagging.
- Backend integrates YOLOv8, LangChain, Claude API, weather, item DB, and S3—all behind backend API endpoints.

***