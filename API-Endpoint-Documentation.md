# TheBuilders API Documentation

## Overview
- RESTful API endpoints for frontend ↔ engine communication.  

## Base URL
`http://localhost:8000`

## Endpoints

### Create Garment
`POST /garments`

Create a new garment in the user's wardrobe. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L100-L122)

**Request Body:**
```json
{
    "owner": int,
    "category": string,
    "material": string,
    "color": string,
    "name": string,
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

Update an existing garment's properties. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L126-L156)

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

Retrieve garments for a specific user. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L160-L179)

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

Delete a garment in the user's wardrobe. Returns the garment that was deleted. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L250-L265)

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

Generate an outfit from a user's wardrobe items. This section describes the agentic endpoint contract and how the frontend should handle `tool_request` responses. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L183-L213)

**Path Parameters:**
- `user_id` (required, integer): Owner's ID

**Request Body:**
- `optional_string` (optional, string): Context for outfit generation (e.g., "casual", "formal", free-form text)
- `previous_messages` (optional, array of objects): A conversation state previously returned by the service. When present the service will resume the agentic loop using these messages instead of initializing a new conversation.

Example request (new generation):

```json
{
  "optional_string": "lightweight rain jacket for commuting",
  "previous_messages": null
}
```

Example request (resuming a paused tool request):

```json
{
  "optional_string": "lightweight rain jacket for commuting",
  "previous_messages": [
    {"role":"user","content":"..."},
    {"role":"assistant","content":[{"type":"tool_use","name":"get_location","input":{}}]},
    {"role":"user","content":[{"type":"tool_result","tool_use_id":"abc123","content":{"lat":12.34,"lon":56.78}}]}
  ]
}
```

Important: the server treats `previous_messages` as an opaque JSON-serializable array of dicts. The structure used by the service is a simple list of objects with `role` and `content` fields; `content` may be a string or a list of tool blocks / tool results.

Response: `200 OK`

The response always includes a required `response_type` string which tells the frontend what to do next. Two main values are used:

- `response_type: "tool_request"`
  - The service needs the frontend to collect data (a tool result) and re-post the request with updated `previous_messages`.
  - When `response_type` is `tool_request` the response includes a `previous_messages` field containing the conversation state the frontend should display/store and then update with the tool result.

  Example `tool_request` response:

  ```json
  {
    "response_type": "tool_request",
    "previous_messages": [
      {"role":"user","content":"..."},
      {"role":"assistant","content":[{"type":"tool_use","name":"get_location","input":{}}]},
      {"role":"user","content":[{"type":"tool_result","tool_use_id":"resp-id","content":"No location provided."}]}
    ]
  }
  ```

  Frontend behavior for `tool_request`:
  - Prompt the device to collect the required tool result (e.g., request GPS from the device for `get_location`).
  - Inspect `previous_messages` to find the **last** user object. It will take this format:
   
  ```json
   {
      "role":"user",
      "content":[
            {
               "type": "tool_result",
               "tool_use_id": "resp-id",
               "content": "No location provided."
            }
         ]
   }
  ```
  - Update `content[0].content to contain the tool result (e.g. the longitude and latitude of the device location). If the tool fails, leave the object unchanged. 
  - Re-submit the same `POST /generate/{user_id}` request, now including the updated `previous_messages`.

- `response_type: "garments"`
  - The agent finished and selected garment objects are provided in `garments`.
  - `garments` is an array of garment objects (same shape as `GarmentResponse` used elsewhere in the API).

  Example `garments` response:

  ```json
  {
    "response_type": "garments",
    "garments": [
      {
        "id": 1,
        "owner": 123,
        "category": "SHIRT",
        "material": "COTTON",
        "color": "#112233",
        "name": "Blue T-Shirt",
        "image_url": "/img/shirt.jpg",
        "dirty": false,
        "created_at": "2003-09-24T00:00:00"
      },
      ...
    ]
  }
  ```


### Chat with Fashion Expert  
`POST /chat`

Get expert fashion advice from a chatbot powered by Anthropic Claude, with full conversation context. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L216-L246)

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


### Create Avatar
`POST /users/{user_id}/avatar`

Creates an avatar for a given user. This endpoint will interact with the Gemini API. Specifically, it will call the [Gemini API](https://github.com/a-adhya/TheBuilders/blob/main/src/services/avatar_service.py#L22-L58) with the image provided in the request + a [prompt](https://github.com/a-adhya/TheBuilders/blob/main/src/services/avatar_service.py#L60-L91) we have engineered to return a uniform, neutral avatar in the form of bytes. We then take these bytes from the Gemini API and upload it to blob storage. The key for the avatar will be generated using the users id. We then ultimately return this CDN key. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L269-L286)

**Request Body:**
```json
{
    "user_id": int,
    "image": bytes,
}
```

**Response:** `201 Created`
```json
{
    "avatar_url": str, # the link for the CDN; will be the avatar image
}
```

### Try On Clothes
`POST /users/{user_id}/tryon`

Returns an AI generated image of the given users avatar trying on garments. We call Gemini using the same code outlined in the above section. However, we modify our [prompt](https://github.com/a-adhya/TheBuilders/blob/main/src/services/avatar_service.py#L127-L169) to include descriptions of the giving clothing items so that Gemini will put them on the avatar. Additionally, we return the raw bytes generated by Gemini. We elected to not persist this image to our blob storage since it is only viewed by the user once. [Code Pointer](https://github.com/a-adhya/TheBuilders/blob/main/src/api/server.py#L327-L343)

**Request Body:**
```json
{
    "user_id": int,
    "garments": list[int],
}
```

**Response:** `201 Created`
```
image bytes
```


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