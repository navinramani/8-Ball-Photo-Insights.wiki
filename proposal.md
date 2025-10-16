# 1. Project Description

Our web application allows users to upload or connect their SocialNetwork X account (Pinterest or Google Photos) to analyze images of people’s outfits. The system uses Google Cloud Vision API to detect clothing items, colors, textures, and patterns. The extracted visual data is then passed to Google Gemini API, which classifies the style, era, and fashion influences of each outfit and provides recommendations for purchasing similar clothing items online. The main purpose of the application is to help users identify, understand, and shop for fashion styles seen in their own photos or social media feeds. Users can explore their wardrobe or trending outfits, learn about the era and style, and discover options to purchase similar items. All processed results are stored in a Google-hosted database (Firestore or Datastore), allowing users to maintain a history of analyzed outfits, retrieve past analyses, and track fashion trends over time. 

# 2. Mockup

### 1). On this page, users can upload an image by clicking the select image button, insert an image URL or connect to Google/Pinterest user account.

![BeforeUpload](https://github.com/user-attachments/assets/941fece1-2912-43f1-8e11-262083862e48)


### 2). After uploading, the selected image will be displayed as shown below. Users can then click the Analyze button to begin processing.

![AfterUpload](https://github.com/user-attachments/assets/69eb33a6-c463-49b5-9c3e-76433ee98e34)


### 3).While the system is analyzing the image, the page will look like this:

![Analyzing](https://github.com/user-attachments/assets/4129371c-eaeb-40e3-859c-f48ed9c23871)

### 4). Finally, the analysis results will be displayed in the following format, including:era, style tags, top-3 candidates, shopping tips...

![Resultjpg](https://github.com/user-attachments/assets/959baa94-5521-4a2b-a2c3-682fa64da59d)


# 3. System Diagram
![5152343172192078692](https://github.com/user-attachments/assets/6106f764-5aea-4f61-b867-21fe8a8c5b8d)


# 4. Flow of Control Details (steps in processing with technical details - what you are doing/using)
### Flow Control Structure

1.  Start
    
    *   Check user access to the application.
        
2.  Upload Image
    
    *   Options:
        
        *   Select Image Button
            
        *   Insert Image URL
            
        *   Connect to Google/Pinterest Account
            
    *   After the user's choice, the following actions can occur:
        
        *   Image Uploaded: Display uploaded image.
            
        *   Invalid Input: Return to step 2 for the user to try again.
            
3.  Display Uploaded Image
    
    *   Action: Show the selected image on the page.
        
4.  Click Analyze Button
    
    *   Decision Point:
        
        *   If the user clicks "Analyze":
            
            *   Proceed to process the image.
                
        *   If not clicked, remain on the current screen.
            
5.  Process Photo
    
    *   Action: Use Google Vision API and Google Gemini to analyze the uploaded photo.
        
6.  Display Analysis Results
    
    *   Results Format:
        
        *   Era
            
        *   Style Tags
            
        *   Top-3 Candidates
            
        *   Shopping Tips
            
7.  Store Analysis Data
    
    *   Action: Store analysis results along with the photo URL hash in Google Datastore or Firestore.
        
8.  End
    
    *   Return to step 2 for further analysis or close the application.

