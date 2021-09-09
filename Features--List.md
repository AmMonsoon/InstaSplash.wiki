## Images:
* _**Create:**_ Add images via desktop or URL, `Users` choice
* _**Read:**_ See All Images
* _**Update:**_ Edit the image caption
* _**Delete:**_ Delete Images if you are owner.

## Likes:
* _**Create:**_ Like an image
* _**Read:**_ See images you have liked and number of likes
* _**Update/Delete:**_ Unlike an image

## Commenting:
* _**Create:**_ Create comment for any image 
* _**Read:**_ Read other comments after clicking an image
* _**Delete:**_ Delete comments owned by `User`

## Following/Photo Feed:
* _**Create:**_ Can see all that images owned by specific `Users` based on follow status
* _**Read:**_ Can see all people who you have followed
* _**Update/Delete:**_ Unfollow someone

***

***


### Bonus:
* Direct Messaging:
  * Between two people. LinkedIn as template
* Hashtags:
  * Have a designated flag that indicates something is a "Hashtag"; that "Hashtag" becomes a clickable button that will bring you to the Gallery view of all images with that Hashtag.

### Other features:
* User Profile:
  * Shows people who I am following.
  * Show number of followers/list of all followers
  * Your uploaded images
  * Place to upload a new photo
  * Images you 'liked'
  * User profile picture maybe boolean in images table to indicate it is a profile picture another upload, image not posted to "Gallery"
  * User profile biography (Name/UserName, ?location as geotagging?, short something bio limit 500char)
  * Place to Edit Password/Email/UserName(UserName and Email will have to have validation for uniqueness, password for length/complexity)
  * Commenting shows your display name(Username)
* Dark Mode
* Login/splash Home Page with only login and link to sign up/Demo login
* 404 landing for anything but what we create
* On Hover show Like, Comment button, Name of image owner, etc.
  * Image "Card" that contains like button, comment button, top 3 comments
* @Media query for mobile things

[DB SCHEMA](https://dbdiagram.io/d/6137f85a825b5b0146f79ee7)

Followers: userId is the followee, the person being followed by followee is followingId