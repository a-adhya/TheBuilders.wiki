## 🧭 Final UI/UX Overview

<p align="center">

  <img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="768" height="422" alt="UI/UX Flow Map Screenshot">

</p>

### 🔗 Figma Prototype (Limited Access)

[View Prototype on Figma](https://www.figma.com/design/Va6EnRp1I5IFr6sujx3vty/The-Builders?node-id=12-44&t=wl5OunbwgHf4ni4j-1)

This document describes our final UI/UX flow and design decisions for The Builders, along with justification for changes based on results from our Usability Testing and Final Demo Presentation.

---

## 🏠 Home Page

### Purpose

Provide a personalized starting point that integrates the user's avatar and real-time weather based on current location. These elements contextualize outfit recommendations and increase emotional engagement with the app.

### Features

- **Avatar dynamically reflects user identity** - Users can upload and update their avatar, which is displayed prominently on the home screen
- **Weather widget updates in real time using location data** - Automatically fetches current weather conditions using GPS coordinates via CoreLocation framework
- **Entry navigation to "Wardrobe," "Outfit Generator," and "AI Feedback"** - Quick access to all major app features

**Implementation:** The home view integrates `WeatherViewModel` to fetch weather data from Open-Meteo API and `AvatarManager` to display the user's uploaded avatar image. The weather widget automatically requests location permissions and updates when the app launches.

<p align="center">

  <img src="https://github.com/user-attachments/assets/1cf047c2-c3a3-4b3a-99de-0b5830e628a9" width="365" height="765" alt="Home Page Screenshot">

</p>

**Code Reference:**
- [HomeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/HomeView.swift#L11-L100) - Main home view implementation with avatar and weather integration
- [WeatherViewModel.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WeatherViewModel.swift#L1-L50) - Weather data fetching and state management

### Justification

During usability testing, users appreciated the avatar feature ("felt personal") and found the weather integration intuitive. Keeping these visible at the top improved perceived personalization and reduced confusion about where to start.

---

## 👕 Outfit Generator

<img width="448" height="410" alt="Screenshot 2025-11-05 at 9 07 20 PM" src="https://github.com/user-attachments/assets/33dbc0d2-591d-436e-a54b-b287eae34cdb" />

<img width="218" height="409" alt="Screenshot 2025-11-05 at 9 07 35 PM" src="https://github.com/user-attachments/assets/5a8b1edc-0e5a-4675-b75f-a683103a5ed7" />

### Purpose

Allow users to input preferences (weather, formality, color, occasion) and generate AI-suggested outfits from their wardrobe.

### Features

- **Instant outfit generation using wardrobe + weather data** - Uses Claude Haiku API with agentic tool calling to gather location and weather context before generating recommendations
- **"Regenerate" and "Accept" options to iterate suggestions** - Users can request new outfits or accept the current suggestion
- **User can see their outfits on avatar** - Try-on feature displays generated outfits on the user's avatar image

**Implementation:** The outfit generator implements an agentic loop that handles tool requests (`get_location`, `get_weather`) before returning final garment recommendations. The frontend uses a `while true` loop to process tool requests until garments are returned.

**Code Reference:**
- [OutfitGeneratorView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitGeneratorView.swift#L208-L290) - Outfit generation form and agentic loop implementation
- [OutfitGeneratedView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitGeneratedView.swift#L170-L242) - Display generated outfits with regeneration capability
- [OutfitTryOnView1.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitTryOnView1.swift#L223-L289) - Avatar try-on view with outfit visualization

---

## 🤖 AI Feedback

### Purpose

Offer conversational, AI-driven outfit suggestions and fashion tips. Users can upload an outfit photo and receive stylistic feedback.

### Features

- **Text and image-based feedback** - Supports both text messages and image uploads for comprehensive fashion advice
- **Casual conversational interface** - Chat-style UI with bot icon and message bubbles for natural interaction
- **Works even for guest users (limited context mode)** - Chat service doesn't require user authentication

**Implementation:** The feedback view uses `ChatService` to communicate with Claude API, supporting image uploads via MinIO storage. Images are uploaded to S3-compatible storage and sent to Claude as URL references. The chat maintains conversation history for context-aware responses.

<p align="center">

  <img src="https://github.com/user-attachments/assets/dd210102-2e09-4be9-ad86-3be38e82fa61" width="372" height="775" alt="AI Feedback Screenshot">

</p>

**Code Reference:**
- [FeedbackView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/FeedbackView.swift#L1-L100) - Chat interface with image upload support
- [ChatServiceAPI.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/ChatServiceAPI.swift#L171-L240) - Backend communication and message formatting
- [S3UploadService.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/S3UploadService.swift#L42-L74) - Image upload to MinIO storage

### Justification

Usability testing showed users found this feature intuitive but wanted clearer role distinction between "Chatbot advice" and "Outfit Generator." We adjusted placement and labels accordingly.

---

## 🧥 Wardrobe Management

### Purpose

Provide users with the ability to view, add, delete, and update their clothing items, including availability status (e.g., in laundry).

<img width="785" height="283" alt="Screenshot 2025-11-05 at 9 09 07 PM" src="https://github.com/user-attachments/assets/b10eae9d-bd91-43f1-93cb-a429a904fdaf" />

**Implementation:** The wardrobe view uses a category-based filtering system with tabs for Tops, Bottoms, Shoes, and Accessories. Items are displayed in a 2-column grid layout with cards showing item images, names, and categories. The view supports both regular wardrobe items and laundry items via a toggle switch.

**Code Reference:**
- [WardrobeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeView.swift#L10-L100) - Main wardrobe view with category filtering and laundry toggle
- [WardrobeManager.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeManager.swift#L1-L72) - Wardrobe data management and API communication

### ✏️ Change 1: Improved "Add Item" Button

**Old Issue:** Users didn't understand the "+" button purpose (avg 8 clicks to find).

**Fix:** Replaced ambiguous "+" icon with labeled "Add Item" button.

**Result:** Task completion time improved significantly; users now understood the function without trial and error.

**Code Reference:**
- [WardrobeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeView.swift#L80-L95) - "Add Item" button implementation

---

### 🧺 Change 2: Laundry Basket Page

| Old Behavior | Problem | New Behavior |
|--------------|---------|--------------|
| Tap item → unclear toggle | Users didn't know item was added to laundry | Added clear icon + disappearing item animation |
| No confirmation screen | Users unsure if successful | Added "Laundry Basket" page and feedback alert |

<img width="237" height="454" alt="Screenshot 2025-11-05 at 9 09 45 PM" src="https://github.com/user-attachments/assets/5f3b89a4-b5ad-455d-bf9b-555745cb2287" />

### Purpose

Provide visibility and control over items marked as "in laundry."

### Design Changes

- Dedicated "Laundry Basket" view added - Toggle switch filters wardrobe to show only items marked as dirty/in laundry
- Users can remove items from laundry to restore to wardrobe - Restore button appears on laundry items
- Clear visual separation from main wardrobe - Toggle clearly indicates when viewing laundry vs. regular wardrobe

**Implementation:** The laundry feature uses a boolean `dirty` field in the garment database schema. The wardrobe view filters items based on the `showLaundry` toggle state, and provides separate actions for sending items to laundry or restoring them.

**Code Reference:**
- [WardrobeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeView.swift#L128-L160) - Laundry toggle and filtering logic
- [ClothingItemCard.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/ClothingItemCard.swift#L1-L100) - Item card with laundry action buttons

### Justification

**Before:** Users previously confused "Add Clothing" and "Add to Laundry."

**After:** After implementing a separate page, **100% of test participants** correctly identified its function.

---

## 📸 Add Clothing Item

### Purpose

Allow users to add new clothing items to their wardrobe with optional AI-powered field auto-completion.

### Features

- **Image upload with AI classification** - Users can upload photos that are automatically analyzed by YOLOv8 models to detect category and color
- **Manual form entry** - Users can also manually fill out all fields (name, category, material, color)
- **Confidence-based auto-fill** - AI only auto-fills fields when confidence is above 60% threshold

**Implementation:** The add item view supports both camera capture and photo library selection. When an image is uploaded, users can tap "Fill Fields With AI" to trigger the classification endpoint. The YOLOv8 models return category and color predictions with confidence scores, and only high-confidence results (>0.6) are applied to the form.

**Code Reference:**
- [AddClothingItemView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/AddClothingItemView.swift#L150-L188) - AI classification integration and form auto-fill
- [AddClothingItemView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/AddClothingItemView.swift#L400-L450) - Image upload and garment creation submission

---

## 📹 Video Demonstrations

**"Best of" Video:** [https://youtu.be/1gjtmfNheEY](https://youtu.be/1gjtmfNheEY)

**Full Demo Video:** [Link to be added]