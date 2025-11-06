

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

- Avatar dynamically reflects user identity
- Weather widget updates in real time using location data
- Entry navigation to "Wardrobe," "Outfit Generator," and "AI Feedback"

<p align="center">
  <img src="https://github.com/user-attachments/assets/1cf047c2-c3a3-4b3a-99de-0b5830e628a9" width="365" height="765" alt="Home Page Screenshot">
</p>

### Justification

During usability testing, users appreciated the avatar feature ("felt personal") and found the weather integration intuitive. Keeping these visible at the top improved perceived personalization and reduced confusion about where to start.

---

## 👕 Outfit Generator

<img width="448" height="410" alt="Screenshot 2025-11-05 at 9 07 20 PM" src="https://github.com/user-attachments/assets/33dbc0d2-591d-436e-a54b-b287eae34cdb" />

<img width="218" height="409" alt="Screenshot 2025-11-05 at 9 07 35 PM" src="https://github.com/user-attachments/assets/5a8b1edc-0e5a-4675-b75f-a683103a5ed7" />


### Purpose

Allow users to input preferences (weather, formality, color, occasion) and generate AI-suggested outfits from their wardrobe.

### Features

- Instant outfit generation using wardrobe + weather data
- "Regenerate" and "Accept" options to iterate suggestions
- User can see their outfits on avatar


---

## 🤖 AI Feedback

### Purpose

Offer conversational, AI-driven outfit suggestions and fashion tips. Users can upload an outfit photo and receive stylistic feedback.

### Features

- Text and image-based feedback
- Casual conversational interface
- Works even for guest users (limited context mode)

<p align="center">
  <img src="https://github.com/user-attachments/assets/dd210102-2e09-4be9-ad86-3be38e82fa61" width="372" height="775" alt="AI Feedback Screenshot">
</p>

### Justification

Usability testing showed users found this feature intuitive but wanted clearer role distinction between "Chatbot advice" and "Outfit Generator." We adjusted placement and labels accordingly.

---

## 🧥 Wardrobe Management

### Purpose

Provide users with the ability to view, add, delete, and update their clothing items, including availability status (e.g., in laundry).

<img width="785" height="283" alt="Screenshot 2025-11-05 at 9 09 07 PM" src="https://github.com/user-attachments/assets/b10eae9d-bd91-43f1-93cb-a429a904fdaf" />



### ✏️ Change 1: Improved "Add Item" Button

**Old Issue:** Users didn't understand the "+" button purpose (avg 8 clicks to find).

**Fix:** Replaced ambiguous "+" icon with labeled "Add Item" button.

**Result:** Task completion time improved significantly; users now understood the function without trial and error.

---

### 🧺 Change 2:  Laundry Basket Page

| Old Behavior | Problem | New Behavior |
|--------------|---------|--------------|
| Tap item → unclear toggle | Users didn't know item was added to laundry | Added clear icon + disappearing item animation |
| No confirmation screen | Users unsure if successful | Added "Laundry Basket" page and feedback alert |

<img width="237" height="454" alt="Screenshot 2025-11-05 at 9 09 45 PM" src="https://github.com/user-attachments/assets/6f3b89a4-b5ad-455d-bf9b-555745cb2287" />


### Purpose

Provide visibility and control over items marked as "in laundry."

### Design Changes

- Dedicated "Laundry Basket" view added
- Users can remove items from laundry to restore to wardrobe
- Clear visual separation from main wardrobe

### Justification

**Before:** Users previously confused "Add Clothing" and "Add to Laundry."

**After:** After implementing a separate page, **100% of test participants** correctly identified its function.

---

## 📹 Video Demonstrations

**"Best of" Video:** [https://youtu.be/1gjtmfNheEY](https://youtu.be/1gjtmfNheEY)

**Full Demo Video:** [Link to be added]

