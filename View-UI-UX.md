# 🧭 Final UI/UX Overview

<p align="center">
<img width="516" height="615" alt="Screenshot 2025-12-07 at 6 08 08 PM" src="https://github.com/user-attachments/assets/b97b3310-43f7-4e05-b818-e4842cf7bcac" />

 
</p>

**🔗 Figma Prototype (Limited Access)**

[View Prototype on Figma](https://www.figma.com/design/Va6EnRp1I5IFr6sujx3vty/The-Builders?node-id=12-44&t=wl5OunbwgHf4ni4j-1)

This document describes our final UI/UX flow and design decisions for The Builders, along with justification for changes based on results from our Usability Testing. 

---

# 🏠 Home Page & Avatar System

<img width="840" height="394" alt="Screenshot 2025-12-07 at 6 13 18 PM" src="https://github.com/user-attachments/assets/19f127dc-897d-4441-bb16-cba76e65d290" />



**GitHub Source:**

HomeView.swift
https://github.com/a-adhya/TheBuilders/blob/main/ios/The%20Builders/HomeView.swift

AvatarManager.swift
https://github.com/a-adhya/TheBuilders/blob/main/ios/The%20Builders/AvatarAPI.swift

**Description of the Feature**

The Home Page acts as the user’s personalized entry point into the app. The centerpiece of the interface is the avatar, which users generate by uploading a full-body image. The avatar appears consistently at the top of the screen and updates dynamically as new outfits are accepted through the Outfit Generator feature.

The page also displays real-time weather information. The temperature, conditions, and iconography are designed to set immediate context for outfit planning.

Users can then navigate directly to the Wardrobe, Outfit Generator, or AI Feedback through prominent entry tiles, reducing friction and guiding first-time users.

**Justification**

Usability testing demonstrated that users consistently found the avatar feature emotionally engaging and helpful in contextualizing the app’s recommendations. Participants described the avatar as “personal” and “motivating” because it made the app feel tailored to them. This aligns with qualitative findings showing that users found the personalized avatar “useful” compared to static UI elements. 

Weather visibility also improved users’ understanding of how outfit recommendations were generated. In the quantitative tests, users achieved the expected goal of viewing weather-based outfits in exactly two clicks (expected ≤2), confirming that surfacing contextual information directly on the Home Page reduced unnecessary navigation steps.

---

## 👕 Outfit Generator

<img width="448" height="410" alt="Screenshot 2025-11-05 at 9 07 20 PM" src="https://github.com/user-attachments/assets/33dbc0d2-591d-436e-a54b-b287eae34cdb" />

<img width="218" height="409" alt="Screenshot 2025-11-05 at 9 07 35 PM" src="https://github.com/user-attachments/assets/5a8b1edc-0e5a-4675-b75f-a683103a5ed7" />

**Code Reference:**
- [OutfitGeneratorView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitGeneratorView.swift#L208-L290) - Outfit generation form and agentic loop implementation
- [OutfitGeneratedView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitGeneratedView.swift#L170-L242) - Display generated outfits with regeneration capability
- [OutfitTryOnView1.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/OutfitTryOnView1.swift#L223-L289) - Avatar try-on view with outfit visualization

**Description**

The Outfit Generator allows users to specify conditions they want the AI to consider—such as formality, color preferences, or occasion. The agentic AI pipeline automatically retrieves weather and location context, gathers wardrobe availability data, and generates an outfit assembled from items the user owns.

Users can regenerate outfits repeatedly, view the recommended look on their avatar, and accept the one they prefer. After acceptance, the user chooses whether to mark the worn items as “in laundry.”

**Justification**

Users found the core mechanics of the Outfit Generator intuitive, as seen in qualitative results showing that both the Outfit Generator and AI Feedback “were pretty intuitive.” 

Quantitative metrics reinforced this:

Time until first outfit suggestion:
Expected ≤20 seconds; actual average = 5 seconds
This delivered a significantly faster response time than anticipated, reducing user uncertainty and strengthening trust in the system. 

Regeneration behavior:
Users reached a preferred outfit in an average of 1 click (expected ≤3), confirming the usefulness of the regenerate button and the relevance of initial suggestions. 

Users also appreciated seeing outfits directly on their avatars, which helped them evaluate compatibility with their style. This reinforcement through visualization made the feature feel both practical and personally relevant.

---

## 🤖 AI Feedback

<img width="548" height="415" alt="Screenshot 2025-12-07 at 6 21 07 PM" src="https://github.com/user-attachments/assets/a9885b87-6947-4e39-98f3-402747e48e46" />



**Code Reference:**
- [FeedbackView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/FeedbackView.swift#L1-L100) - Chat interface with image upload support
- [ChatServiceAPI.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/ChatServiceAPI.swift#L171-L240) - Backend communication and message formatting
- [S3UploadService.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/S3UploadService.swift#L42-L74) - Image upload to MinIO storage

**Description**

The AI Feedback section offers general styling advice in a conversational format. Users can ask questions, upload pictures of outfits for critique, and receive tailored suggestions. The image-upload pipeline uses MinIO/S3 storage, and messages maintain conversational state for coherent responses.

**Justification**

Usability testing confirmed that this feature was intuitive: users easily understood how to ask for advice and how to upload an image. However, results revealed a crucial confusion point—many users could not distinguish between AI Feedback and Outfit Generator. 

In the quantitative evaluation, clarity of chatbot answers averaged 3.5/5, slightly below the expected 4.0 threshold. This indicated that while the chat interaction model worked, the role and purpose of this feature needed clearer framing. 

In response, we redesigned the labels, page layout, and entry points to emphasize the differences:

Outfit Generator = automated, wardrobe-based recommendations

AI Feedback = open-ended style conversations and photo-based critique

The restructuring significantly reduced misuse and helped users form accurate mental models.



---

## 🧥 Wardrobe Management

<img width="333" height="314" alt="Screenshot 2025-12-07 at 6 29 55 PM" src="https://github.com/user-attachments/assets/903250f2-72ee-4bcb-b37d-5a833c4b18e6" />



**Code Reference:**
- [WardrobeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeView.swift#L10-L100) - Main wardrobe view with category filtering and laundry toggle
- [WardrobeManager.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeManager.swift#L1-L72) - Wardrobe data management and API communication


**Description**

The Wardrobe allows users to view, add, edit, delete, and categorize their clothing items. Items can be added via manual text entry or through image upload with computer vision–assisted auto-classification. Users can also mark items as “in laundry,” filtering the wardrobe based on availability.

**Justification**

Usability test results decisively guided changes to the Wardrobe’s design. The data showed clear usability issues:

**1. Users struggled to identify the “Add to Laundry” function**

Qualitative feedback indicated that the laundry icon was “not easily recognizable,” and users were often unsure whether the action succeeded. 

Quantitatively, the average time to toggle laundry status was 15 seconds, exceeding the expected 10-second benchmark. 

Design Change:
We redesigned the iconography and added a disappearing animation to confirm the action. After the update, users immediately understood when an item moved to laundry.

**2. Users were confused by the original ‘+’ add button**

Qualitative observations captured that users assumed the ‘+’ button had a different purpose and often failed to add items correctly. 

Quantitatively, adding clothing required 8 clicks on average, far exceeding the expected ≤3 clicks. 

Design Change:
Replacing the ambiguous ‘+’ with an explicit “Add Item” button dramatically improved discoverability and reduced task errors.

**3. No clear separation between wardrobe and laundry views**

Users were unable to differentiate between “Add to Laundry” and “Add Clothing.” 

Design Change:
We introduced a dedicated Laundry Basket page, with a toggle that filters between clean and dirty items. 


**Code Reference:**
- [WardrobeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeView.swift#L80-L95) - "Add Item" button implementation
- [WardrobeView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/WardrobeView.swift#L128-L160) - Laundry toggle and filtering logic
- [ClothingItemCard.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/ClothingItemCard.swift#L1-L100) - Item card with laundry action buttons


---

## Add Clothing Item

<img width="515" height="337" alt="Screenshot 2025-12-07 at 6 31 16 PM" src="https://github.com/user-attachments/assets/94cd9647-a986-42b1-9f0a-be0811c51157" />


**Code Reference:**
- [AddClothingItemView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/AddClothingItemView.swift#L150-L188) - AI classification integration and form auto-fill
- [AddClothingItemView.swift](https://github.com/a-adhya/TheBuilders/blob/c840f6ad0071cad50503b3a8e0f26efdac29714d/ios/The%20Builders/AddClothingItemView.swift#L400-L450) - Image upload and garment creation submission

**Description**

Users can upload images of clothing items and allow the computer vision model (YOLOv8) to classify category and color, auto-filling form fields when confidence exceeds 50%. Manual entry is always available for users who prefer more control.

**Justification**

The original add-item mechanism was one of the most problematic features in testing. By introducing an explicit “Add Item” button and revising the workflow into a structured form, users demonstrated much faster task completion and fewer misclicks. The addition of optional AI-powered auto-fill also reduced cognitive load for users adding multiple items.


---

## 📹 Video Demonstrations

**"Best of" Video:** [https://youtu.be/1gjtmfNheEY](https://youtu.be/1gjtmfNheEY)

**Full Demo Video:** [Link to be added]