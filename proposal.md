# 1. Project Description

Our web application allows users to upload or connect their SocialNetwork X account (Pinterest or Google Photos) to analyze images of people’s outfits. The system uses Google Cloud Vision API to detect clothing items, colors, textures, and patterns. The extracted visual data is then passed to Google Gemini API, which classifies the style, era, and fashion influences of each outfit and provides recommendations for purchasing similar clothing items online. The main purpose of the application is to help users identify, understand, and shop for fashion styles seen in their own photos or social media feeds. Users can explore their wardrobe or trending outfits, learn about the era and style, and discover options to purchase similar items. All processed results are stored in a Google-hosted database (Firestore or Datastore), allowing users to maintain a history of analyzed outfits, retrieve past analyses, and track fashion trends over time. 

# 2. Mockup

### 1). On this page, users can upload an image by clicking the Upload button, or insert an image URL.
![UploadPage](https://github.com/user-attachments/assets/3f190286-66b0-45ad-8d22-312738b6e8fd)

### 2). After uploading, the selected image will be displayed as shown below. Users can then click the Analyze button to begin processing.

![AfterUploadImage](https://github.com/user-attachments/assets/5258ba95-4467-49b1-8eeb-bbf6358fb585)

### 3).While the system is analyzing the image, the page will look like this:

![Analyzing](https://github.com/user-attachments/assets/4129371c-eaeb-40e3-859c-f48ed9c23871)

### 4). Finally, the analysis results will be displayed in the following format, including:era, style tags, top-3 candidates, shopping tips...

![Resultjpg](https://github.com/user-attachments/assets/959baa94-5521-4a2b-a2c3-682fa64da59d)


# 3. System Diagram
Welcome to the 8-Ball-Photo-Insights wiki!
<img width="800" height="1600" alt="8Ball_Flow" src="https://github.com/user-attachments/assets/224b75f2-6ee3-45c4-a683-5a5264c38fc8" />
# 4. Flow of Control Details (steps in processing with technical details - what you are doing/using)