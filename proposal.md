# 1. Project Description

Our web application allows users to upload or connect their SocialNetwork X account (Pinterest or Google Photos) to analyze images of people’s outfits. The system uses Google Cloud Vision API to detect clothing items, colors, textures, and patterns. The extracted visual data is then passed to Google Gemini API, which classifies the style, era, and fashion influences of each outfit and provides recommendations for purchasing similar clothing items online. The main purpose of the application is to help users identify, understand, and shop for fashion styles seen in their own photos or social media feeds. Users can explore their wardrobe or trending outfits, learn about the era and style, and discover options to purchase similar items. All processed results are stored in a Google-hosted database (Firestore or Datastore), allowing users to maintain a history of analyzed outfits, retrieve past analyses, and track fashion trends over time. 

# 2. Mockup

### 1). On this home page, user can click the "Try it now " button which lead user to the dashboard(after sign in).

![Home](https://github.com/user-attachments/assets/a1138485-2599-498b-9bdb-d9c2dacfd017)


### 2). Here is where user to sigin and create account.


![sigin_page](https://github.com/user-attachments/assets/205de1fb-0d4f-4b03-9158-5631d129ead5)


### 3).This is the dashbaord page, where user can see the image they upload before, and also a "New Vintage" button which used to navigate to the upload image page.

![dashboard](https://github.com/user-attachments/assets/9897faa5-5bec-4acd-860c-3e01b99fa60e)


### 4). Here is the result page. In this page, it will output the reuslt from Vision API and Gemini. First we will check the image url in user' history or not. If not, we will feed the image to Vision API. And then we will feed the output from Vision API to Google Gemini. Gemini can tell us the era shopping tips... 


<img width="1833" height="1216" alt="image" src="https://github.com/user-attachments/assets/4c4c9657-8563-4270-afc2-02f8603ae9be" />

<img width="1845" height="1206" alt="image" src="https://github.com/user-attachments/assets/527f1e4d-376c-4676-a631-03e5d8b73949" />





# 3. System Diagram
![VintageVision_v3](https://github.com/user-attachments/assets/52430307-c8f2-4ec5-be99-e53dbad7b00b)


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

