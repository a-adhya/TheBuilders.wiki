<h1 data-start="217" data-end="242">🧭 Final UI/UX Overview</h1>
&lt;p align="center"&gt;
  &lt;img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="768" height="422" alt="UI/UX Flow Map Screenshot"&gt;
&lt;/p&gt;
<h3 data-start="420" data-end="561">🔗 <a data-start="427" data-end="561" class="decorated-link" rel="noopener" target="_new" href="https://www.figma.com/proto/Va6EnRp1I5IFr6sujx3vty/The-Builders?node-id=12-44&amp;t=N4YxENa75giu1lIY-1">Figma Prototype (Limited Access)<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></h3>
<p data-start="563" data-end="768">This document describes our final UI/UX flow and design decisions for <strong data-start="633" data-end="649">The Builders</strong>, along with justification for changes based on results from our <strong data-start="714" data-end="735">Usability Testing</strong> and <strong data-start="740" data-end="767">Final Demo Presentation</strong>.</p>
<hr data-start="770" data-end="773">
<h1 data-start="775" data-end="794">🎨 Design Summary</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Module | Main Function | Key Updates (Post-Testing)
-- | -- | --
🏠 Home Page | Entry point showing avatar, weather, and navigation | Clearer layout; Weather + Avatar personalized to user
👗 Wardrobe | Add, update, delete, and manage clothing items | Redesigned Add Item & Laundry interactions
🎲 Outfit Generator | Generate outfit using wardrobe + weather | Refined interaction flow, faster response
🤖 AI Feedback | Chatbot with fashion feedback | More natural AI conversation UI
🧺 Laundry Page | Manage clothes in laundry | Added dedicated view after user confusion

</div></div>
&lt;p align="center"&gt;
  &lt;img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="360" alt="Laundry Change Illustration"&gt;
&lt;/p&gt;
<p data-start="5027" data-end="5228"><strong data-start="5027" data-end="5054">Testing Video Evidence:</strong><br data-start="5054" data-end="5057">
Users failed to locate the laundry function (00:02, 00:21 in Best-of Video).<br data-start="5133" data-end="5136">
Adding visual feedback and a dedicated Laundry view improved recognition rates dramatically.</p>
<hr data-start="5230" data-end="5233">
<h1 data-start="5235" data-end="5259">🧺 Laundry Basket Page</h1>
<p data-start="5261" data-end="5341"><strong data-start="5261" data-end="5273">Purpose:</strong><br data-start="5273" data-end="5276">
Provide visibility and control over items marked as “in laundry.”</p>
<p data-start="5343" data-end="5362"><strong data-start="5343" data-end="5362">Design Changes:</strong></p>
<ul data-start="5363" data-end="5519">
<li data-start="5363" data-end="5405">
<p data-start="5365" data-end="5405">Dedicated “Laundry Basket” view added.</p>
</li>
<li data-start="5406" data-end="5473">
<p data-start="5408" data-end="5473">Users can <strong data-start="5418" data-end="5447">remove items from laundry</strong> to restore to wardrobe.</p>
</li>
<li data-start="5474" data-end="5519">
<p data-start="5476" data-end="5519">Clear visual separation from main wardrobe.</p>
</li>
</ul>
<p data-start="5521" data-end="5703"><strong data-start="5521" data-end="5539">Justification:</strong><br data-start="5539" data-end="5542">
Users previously confused “Add Clothing” and “Add to Laundry.”<br data-start="5604" data-end="5607">
After implementing a separate page, 100% of test participants correctly identified its function.</p>🧭 Final UI/UX Overview
<p align="center"> <img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="768" height="422" alt="UI/UX Flow Map Screenshot"> </p>
🔗 [Figma Prototype (Limited Access)](https://www.figma.com/proto/Va6EnRp1I5IFr6sujx3vty/The-Builders?node-id=12-44&t=N4YxENa75giu1lIY-1)

This document describes our final UI/UX flow and design decisions for The Builders, along with justification for changes based on results from our Usability Testing and Final Demo Presentation.

🎨 Design Summary
Module	Main Function	Key Updates (Post-Testing)
🏠 Home Page	Entry point showing avatar, weather, and navigation	Clearer layout; Weather + Avatar personalized to user
👗 Wardrobe	Add, update, delete, and manage clothing items	Redesigned Add Item & Laundry interactions
🎲 Outfit Generator	Generate outfit using wardrobe + weather	Refined interaction flow, faster response
🤖 AI Feedback	Chatbot with fashion feedback	More natural AI conversation UI
🧺 Laundry Page	Manage clothes in laundry	Added dedicated view after user confusion
🏠 Home Page

Purpose:
Provide a personalized starting point that integrates the user’s avatar and real-time weather based on current location. These elements contextualize outfit recommendations and increase emotional engagement with the app.

Features:

Avatar dynamically reflects user identity.

Weather widget updates in real time using location data.

Entry navigation to “Wardrobe,” “Outfit Generator,” and “AI Feedback.”

<p align="center"> <img src="https://github.com/user-attachments/assets/1cf047c2-c3a3-4b3a-99de-0b5830e628a9" width="365" height="765" alt="Home Page Screenshot"> </p>

Justification:
During usability testing, users appreciated the avatar feature (“felt personal”) and found the weather integration intuitive. Keeping these visible at the top improved perceived personalization and reduced confusion about where to start.

👕 Outfit Generator

Purpose:
Allow users to input preferences (weather, formality, color, occasion) and generate AI-suggested outfits from their wardrobe.

Features:

Instant outfit generation using wardrobe + weather data.

“Regenerate” and “Accept” options to iterate suggestions.

Items moved automatically to “Laundry” upon acceptance.

<p align="center"> <img src="https://github.com/user-attachments/assets/48037702-f0b0-4bc6-b989-67ea1f0f4a15" width="360" height="766" alt="Outfit Generator Screenshot"> </p>

Testing Insight:
Users generated preferred outfits within 1 click on average (expected ≤3).
Improvement: Reduced generation time from 20s → 5s and clarified buttons to prevent confusion between “Generate” and “Feedback” features.

🤖 AI Feedback

Purpose:
Offer conversational, AI-driven outfit suggestions and fashion tips.
Users can upload an outfit photo and receive stylistic feedback.

Features:

Text and image-based feedback.

Casual conversational interface.

Works even for guest users (limited context mode).

<p align="center"> <img src="https://github.com/user-attachments/assets/dd210102-2e09-4be9-ad86-3be38e82fa61" width="372" height="775" alt="AI Feedback Screenshot"> </p>

Justification:
Usability testing showed users found this feature intuitive but wanted clearer role distinction between “Chatbot advice” and “Outfit Generator.” We adjusted placement and labels accordingly.

🧥 Wardrobe Management

Purpose:
Provide users with the ability to view, add, delete, and update their clothing items, including availability status (e.g., in laundry).

<p align="center"> <img src="https://github.com/user-attachments/assets/e5af6a28-b8ea-4851-9f9a-1b286e00631e" width="372" height="774" alt="Wardrobe Screenshot"> </p>
✏️ Change 1: Improved “Add Item” Button

Old Issue: Users didn’t understand the “+” button purpose (avg 8 clicks to find).

Fix: Replaced ambiguous “+” icon with labeled “Add Item” button.

Result:
Task completion time improved significantly; users now understood the function without trial and error.

🧺 Change 2: Laundry Mechanic Overhaul
Old Behavior	Problem	New Behavior
Tap item → unclear toggle	Users didn’t know item was added to laundry	Added clear icon + disappearing item animation
No confirmation screen	Users unsure if successful	Added “Laundry Basket” page and feedback alert
<p align="center"> <img src="https://github.com/user-attachments/assets/55409161-dbb2-4ecd-99e7-14b74de48acd" width="360" alt="Laundry Change Illustration"> </p>

Testing Video Evidence:
Users failed to locate the laundry function (00:02, 00:21 in Best-of Video).
Adding visual feedback and a dedicated Laundry view improved recognition rates dramatically.

🧺 Laundry Basket Page

Purpose:
Provide visibility and control over items marked as “in laundry.”

Design Changes:

Dedicated “Laundry Basket” view added.

Users can remove items from laundry to restore to wardrobe.

Clear visual separation from main wardrobe.

Justification:
Users previously confused “Add Clothing” and “Add to Laundry.”
After implementing a separate page, 100% of test participants correctly identified its function.