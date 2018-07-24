# My App Name (TBD)
This app creates a QR code with a picture stored in it that has the user’s social media handles. 
​
## Audience
This app will benefit anyone who uses more than one social media platform so that they can give their contact information all at once. 
​
## Experience
Users will open the app and enter their social media usernames and links. Users will be able to have a QR code generated so that others can scan it to receive their social media handles. 
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
- socialMediaInfo model 
	- CompanyLogo: UIImage
	- CompanyName: String
	- Username: String
​
## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
-UserDisplayCell subclass of UITableViewCell to display social media options
​
## Controllers
[What controllers will we need? What will they do?]
- SocialMediaInfoController has an array of social media username/link info 
- EnteringDataController has the image and title of the social media company and a text field where users can enter their usernames 
- QRViewController displays a QR code created with screenshotted information entered into SocialMediaInfoController that was sent to Google’s photo API 
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
- QR Code Library/Framework: https://github.com/aschuch/QRCode 
- QR Code Reader: https://github.com/yannickl/QRCodeReader.swift 
​
# Weekly Milestone
## Week 4 - Usable Build
- Set up Storyboard
- Set up controllers
- Create all the buttons/labels needed on storyboards and make outlets 
   - SocialMediaInfoController
   - EnteringDataController
   - QRViewController
- Create custom username cell
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Implement QR Code creator + Google API
- User Testing 
- Update UI design 
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Finalize layout and design for UI
- Push to app store
- App descriptions 
- Name

