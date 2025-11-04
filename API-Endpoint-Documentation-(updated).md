# TheBuilders API Documentation

## Overview
REST API for managing garments and generating outfits.

## Base URL
`http://localhost:8000`

## Endpoints

### Create Garment
`POST /create_garment`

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
`PATCH /garments/{id}`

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
`GET /api/item/get`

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

### Generate Outfit
`POST /generate_outfit`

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