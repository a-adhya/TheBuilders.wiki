# Storymap
<img width="598" height="632" alt="Screenshot 2025-09-30 at 5 22 14 PM" src="https://github.com/user-attachments/assets/8f5d3855-7d60-4e7f-8c2c-63c46b5c85ea" />

# Engine Architecture
<img width="723" height="448" alt="Screenshot 2025-09-30 at 6 04 08 PM" src="https://github.com/user-attachments/assets/fd43e280-824c-4f88-8d1d-aa888723a83e" />
# 🛠️ Implementation Details by Block

## Wardrobe Manager
- **Implementation:** Flask/FastAPI backend, MongoDB schema for clothing items  
- **Integration:** APIs exposed for CRUD operations  

---

## Image Storage
- **Implementation:** AWS S3 with presigned upload/download URLs  
- **Integration:** Links stored in DB  

---

## CV Processing
- **Implementation:** YOLOv8 pre-trained + fine-tuned on clothing datasets  
- **Integration:** Runs inference, stores tags/labels in DB  

---

## Clean/Dirty State Tracker
- **Implementation:** Boolean/enum field in DB updated after outfits marked *worn*  

---

## Agentic AI Orchestrator
- **Implementation:** Middleware service that queries:
  - Weather API  
  - Location SDK  
  - Google Calendar API  
- **Integration:** Collects context, attaches to LLM prompt  

---

## 🎨 Outfit Suggestion Engine
- **Implementation:** Python module to format structured prompts  
- **Integration:** Calls Claude/OpenAI APIs, receives JSON/text suggestions  

---

## 🤖 AI General Feedback
- **Implementation:** Upload user image + context metadata → LLM feedback  
- **Integration:** Optional external CV pipeline for style matching  
