<html><head></head><body><h1>4. View UI/UX</h1>
<p><strong>Jump to bottom</strong></p>
<hr>
<h2>🧭 Final UI/UX Overview</h2>
&lt;p align="center"&gt;
  &lt;img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="768" height="422" alt="UI/UX Flow Map Screenshot"&gt;
&lt;/p&gt;
<h3>🔗 Figma Prototype (Limited Access)</h3>
<p><a href="https://claude.ai/chat/LINK_HERE">View Prototype on Figma</a></p>
<p>This document describes our final UI/UX flow and design decisions for The Builders, along with justification for changes based on results from our Usability Testing and Final Demo Presentation.</p>
<hr>
<h2>🎨 Design Summary</h2>

Module | Main Function | Key Updates (Post-Testing)
-- | -- | --
🏠 Home Page | Entry point showing avatar, weather, and navigation | Clearer layout; Weather + Avatar personalized to user
👗 Wardrobe | Add, update, delete, and manage clothing items | Redesigned Add Item & Laundry interactions
🎲 Outfit Generator | Generate outfit using wardrobe + weather | Refined interaction flow, faster response
🤖 AI Feedback | Chatbot with fashion feedback | More natural AI conversation UI
🧺 Laundry Page | Manage clothes in laundry | Added dedicated view after user confusion


&lt;p align="center"&gt;
  &lt;img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="360" alt="Laundry Change Illustration"&gt;
&lt;/p&gt;
<p><strong>Testing Video Evidence:</strong></p>
<ul>
<li>Users failed to locate the laundry function (00:02, 00:21 in Best-of Video)</li>
<li>Adding visual feedback and a dedicated Laundry view improved recognition rates dramatically</li>
</ul>
<hr>
<h2>🧺 Laundry Basket Page</h2>
<h3>Purpose</h3>
<p>Provide visibility and control over items marked as "in laundry."</p>
<h3>Design Changes</h3>
<ul>
<li>Dedicated "Laundry Basket" view added</li>
<li>Users can remove items from laundry to restore to wardrobe</li>
<li>Clear visual separation from main wardrobe</li>
</ul>
<h3>Justification</h3>
<p><strong>Before:</strong> Users previously confused "Add Clothing" and "Add to Laundry."</p>
<p><strong>After:</strong> After implementing a separate page, <strong>100% of test participants</strong> correctly identified its function.</p>
<hr>
<h2>📹 Video Demonstrations</h2>
<p><strong>"Best of" Video:</strong> <a href="https://youtu.be/1gjtmfNheEY">https://youtu.be/1gjtmfNheEY</a></p>
<p><strong>Full Demo Video:</strong> [Link to be added]</p>
<hr>
<h2>📚 Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/LINK_HERE">Home</a></li>
<li><a href="https://claude.ai/chat/LINK_HERE">1. Getting Started</a></li>
<li><a href="https://claude.ai/chat/LINK_HERE">2. Model and Architecture</a></li>
<li><a href="https://claude.ai/chat/LINK_HERE">3. APIs and Backend</a></li>
<li><strong>4. View UI/UX</strong> (Current Page)
<ul>
<li>Final UI/UX Overview</li>
<li>Design Summary</li>
<li>Home Page</li>
<li>Outfit Generator</li>
<li>AI Feedback</li>
<li>Wardrobe Management</li>
<li>Laundry Basket Page</li>
</ul>
</li>
<li><a href="https://claude.ai/chat/LINK_HERE">5. Team Roster</a></li>
</ul>
<hr>
<p><strong>Clone this wiki locally:</strong></p>
<pre><code>https://github.com/YOUR_REPO/The-Builders.wiki.git
</code></pre>
<hr>
<p><em>Last Updated: December 2024</em><br>
<em>Contributors: The Builders Team</em></p></body></html># 4. View UI/UX

**Jump to bottom**

---

## 🧭 Final UI/UX Overview

<p align="center">
  <img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="768" height="422" alt="UI/UX Flow Map Screenshot">
</p>

### 🔗 Figma Prototype (Limited Access)

[[View Prototype on Figma](https://claude.ai/chat/LINK_HERE)](LINK_HERE)

This document describes our final UI/UX flow and design decisions for The Builders, along with justification for changes based on results from our Usability Testing and Final Demo Presentation.

---

## 🎨 Design Summary

| Module | Main Function | Key Updates (Post-Testing) |
|--------|---------------|----------------------------|
| 🏠 Home Page | Entry point showing avatar, weather, and navigation | Clearer layout; Weather + Avatar personalized to user |
| 👗 Wardrobe | Add, update, delete, and manage clothing items | Redesigned Add Item & Laundry interactions |
| 🎲 Outfit Generator | Generate outfit using wardrobe + weather | Refined interaction flow, faster response |
| 🤖 AI Feedback | Chatbot with fashion feedback | More natural AI conversation UI |
| 🧺 Laundry Page | Manage clothes in laundry | Added dedicated view after user confusion |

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

### Purpose

Allow users to input preferences (weather, formality, color, occasion) and generate AI-suggested outfits from their wardrobe.

### Features

- Instant outfit generation using wardrobe + weather data
- "Regenerate" and "Accept" options to iterate suggestions
- Items moved automatically to "Laundry" upon acceptance

<p align="center">
  <img src="https://github.com/user-attachments/assets/48037702-f0b0-4bc6-b989-67ea1f0f4a15" width="360" height="766" alt="Outfit Generator Screenshot">
</p>

### Testing Insight

**Performance:** Users generated preferred outfits within **1 click on average** (expected ≤3).

**Improvement:** Reduced generation time from **20s → 5s** and clarified buttons to prevent confusion between "Generate" and "Feedback" features.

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/e5af6a28-b8ea-4851-9f9a-1b286e00631e" width="372" height="774" alt="Wardrobe Screenshot">
</p>

### ✏️ Change 1: Improved "Add Item" Button

**Old Issue:** Users didn't understand the "+" button purpose (avg 8 clicks to find).

**Fix:** Replaced ambiguous "+" icon with labeled "Add Item" button.

**Result:** Task completion time improved significantly; users now understood the function without trial and error.

---

### 🧺 Change 2: Laundry Mechanic Overhaul

| Old Behavior | Problem | New Behavior |
|--------------|---------|--------------|
| Tap item → unclear toggle | Users didn't know item was added to laundry | Added clear icon + disappearing item animation |
| No confirmation screen | Users unsure if successful | Added "Laundry Basket" page and feedback alert |

<p align="center">
  <img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="360" alt="Laundry Change Illustration">
</p>

**Testing Video Evidence:**
- Users failed to locate the laundry function (00:02, 00:21 in Best-of Video)
- Adding visual feedback and a dedicated Laundry view improved recognition rates dramatically

---

## 🧺 Laundry Basket Page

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

---

## 📚 Pages

- [[Home](https://claude.ai/chat/LINK_HERE)](LINK_HERE)
- [[1. Getting Started](https://claude.ai/chat/LINK_HERE)](LINK_HERE)
- [[2. Model and Architecture](https://claude.ai/chat/LINK_HERE)](LINK_HERE)
- [[3. APIs and Backend](https://claude.ai/chat/LINK_HERE)](LINK_HERE)
- **4. View UI/UX** (Current Page)
  - Final UI/UX Overview
  - Design Summary
  - Home Page
  - Outfit Generator
  - AI Feedback
  - Wardrobe Management
  - Laundry Basket Page
