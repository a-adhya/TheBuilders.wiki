# TheBuilders API Documentation

## Overview
REST API for managing garments and generating outfits.

## Base URL
`http://localhost:8000`

## Endpoints

### Create Garment
`POST /garments`

Create a new garment in the user's wardrobe.

**Request Body:**
```json
{
    "owner": int,
    "category": string,
    "material": string,
    "color": string,
    "name": string,
    "image_url": string,
    "dirty": boolean
}
```

**Response:** `201 Created`
```json
{
    "id": int,
    "owner": int,
    "category": string,
    "material": string,
    "color": string,
    "name": string,
    "image_url": string,
    "dirty": boolean,
    "created_at": string
}
```

### Update Garment
`PATCH /garments/{garment_id}`

Update an existing garment's properties.

**Parameters:**
- `id` (path parameter, integer): Garment ID

**Request Body:**
Partial garment object with fields to update
```json
{
    "color": string,
    "name": string,
    "dirty": boolean
}
```

**Response:** `200 OK`
Returns updated garment object

**Error Responses:**
- `404` Not Found: Garment doesn't exist
- `500` Internal Server Error

### Get Wardrobe
`GET /garments/{user_id}`

Retrieve garments for a specific user.

**Query Parameters:**
- `user_id` (required, integer): Owner's ID
- `category` (optional, string): Filter by garment category

**Response:** `200 OK`
```json
{
    "garments": [
        {
            "id": int,
            "owner": int,
            "category": string,
            "material": string,
            "color": string,
            "name": string,
            "image_url": string,
            "dirty": boolean,
            "created_at": string
        }
    ]
}
```

### Delete Garment
`DELETE /garments/{garment_id}`

Delete a garment in the user's wardrobe. Returns the garment that was deleted.

**Response:** `200 Created`
```json
{
    "id": int,
    "owner": int,
    "category": string,
    "material": string,
    "color": string,
    "name": string,
    "image_url": string,
    "dirty": boolean,
    "created_at": string
}
```

### Generate Outfit
`POST /generate/{user_id}`

Generate an outfit from user's wardrobe items.

**Query Parameters:**
- `user_id` (required, integer): Owner's ID

**Request Body:**
```json
{
    "optional_string": string  // Context for outfit generation
}
```

**Response:** `200 OK`
```json
{
    "garments": [
        {
            "id": int,
            "owner": int,
            "category": string,
            "material": string,
            "color": string,
            "name": string,
            "image_url": string,
            "dirty": boolean,
            "created_at": string
        }
    ]
}
```

### Chat with Fashion Expert  
`POST /chat`

Get expert fashion advice from a chatbot powered by Anthropic Claude, with full conversation context.

**Request Body:**  
A conversation history as a list of message objects. Each message must include a `role` (`"user"` or `"assistant"`) and a `content` string.

```json
{
    "messages": [
        {"role": "user", "content": "What should I wear to a wedding?"},
        {"role": "assistant", "content": "Let me help you with wedding attire."},
        {"role": "user", "content": "It's an outdoor wedding."}
    ]
}
```

Chats also accept images, which can be sent with an altered message object.

```json
{
  "messages": [
    {"role": "user", "content": [
        {"type": "image", "source": {"type": "url", "url": "https://.../img1.jpg"}},
        {"type": "text", "text": "How does this look?"}
    ]},
    {"role": "assistant", "content": "Great! I would recommend darker pants."},
    {"role": "user", "content": "Are you sure?"}
  ]
}
```

**NOTE:** If you submit an image larger than 8000x8000 px, it will be rejected. If you submit more than 20 images in one API request, this limit is 2000x2000 px. The total maximum images allowed in one API request (no matter the size) is 100. The client should check for this requirement before calling the API in order to avoid a 500 server error response. 

**System Prompt:**  
Always set to:  
`You are a fashion expert tasked with providing expert fashion advice.`

**Response:** `200 OK`  
Returns the assistant's reply as a string.

```json
{
    "response": "For an outdoor wedding, I recommend a light linen suit or a flowy dress in pastel colors."
}
```

**Error Responses:**
- `400` Bad Request: `messages` missing or not a list
- `500` Internal Server Error: Unexpected error or no text returned from Claude


## Enums

### Category
- `SHIRT`
- `PANTS`
- `DRESS`
- `SKIRT`
- `JACKET`
- `SHOES`
- `ACCESSORY`

### Material
- `COTTON`
- `WOOL`
- `SILK`
- `POLYESTER`
- `LEATHER`
- `DENIM`
- `OTHER`

## Notes
- All dates are in ISO 8601 format
- Colors must be valid hex codes (e.g., "#123456")
- All endpoints may return `500 Internal Server Error` for unexpected errors