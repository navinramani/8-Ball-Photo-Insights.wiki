1. Project Description

Our web application allows users to upload or connect their SocialNetwork X account (Pinterest or Google Photos) to analyze images of people’s outfits. The system uses Google Cloud Vision API to detect clothing items, colors, textures, and patterns. The extracted visual data is then passed to Google Gemini API, which classifies the style, era, and fashion influences of each outfit and provides recommendations for purchasing similar clothing items online. The main purpose of the application is to help users identify, understand, and shop for fashion styles seen in their own photos or social media feeds. Users can explore their wardrobe or trending outfits, learn about the era and style, and discover options to purchase similar items. All processed results are stored in a Google-hosted database (Firestore or Datastore), allowing users to maintain a history of analyzed outfits, retrieve past analyses, and track fashion trends over time. 

2. Mockup
3. System Diagram
Welcome to the 8-Ball-Photo-Insights wiki!
<img width="800" height="1600" alt="8Ball_Flow" src="https://github.com/user-attachments/assets/224b75f2-6ee3-45c4-a683-5a5264c38fc8" />
4. Flow of Control Details (steps in processing with technical details - what you are doing/using)