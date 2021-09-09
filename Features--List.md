## Images:
    C - Add images via AWS S3 or URL, look into drag and drop
    R - See All Images
    U - Edit the image (change URL? or is there an "edit tool" suite we can find somewhere?) EDIT THE CAPTION
    D - Delete Images if you are owner.

## Likes: Icon on each image
    C - Like an image (Toggle, AJAX)
    R - See images you have liked and number of likes
    U/D - Unlike an image(count goes down, doesn't show up in things you have liked)

## Commenting:
    C - Create comment for any image(maybe show an extra bit that says this person liked it?) ?Have to click image before able to comment, or can you comment from the "Gallery" page?
    R - Read other comments after clicking an image, have names and likes
    D - Delete comment

## Following/Photo Feed: Ordered by most recently uploaded at the top.
    C - Can see all that images owned by someone who you are following as a logged in user, anti-follow(Discovery) shows images that are from people you have not followed
    R - Can see all people who you followed
    U/D - Unfollow someone.

### Bonus:
Direct Messaging:
Between two people. LinkedIn as template
Hashtags:
Have a designated flag that indicates something is a "Hashtag". Flag makes it so our site reads it as a button and you can click on it and brings you to the "Gallery" page where everything is filtered to having that specific "Hashtag". Would have to use a search through Comment.commentBody

### Other features:
*     User Profile:
         Shows people who I am following.
         Show number of followers/list of all followers
         Your uploaded images
         Place to upload a new photo
         Images you 'liked'
         User profile picture maybe boolean in images table to indicate it is a profile picture another upload, image not posted to "Gallery"
         User profile biography (Name/UserName, ?location as geotagging?, short something bio limit 500char?)
         Place to Edit Password/Email/UserName(UserName and Email will have to have validation for uniqueness, password for length/complexity)
         Commenting shows your display name(Username)
*     Dark Mode
*     Login/splash Home Page with only login and link to sign up/Demo login
*     404 landing for anything but what we create
*     On Hover show Like, Comment button, Name of image owner, etc.
        Image "Card" that contains like button, comment button, top 3 comments
*     @Media query for mobile things

[DB SCHEMA](https://dbdiagram.io/d/6137f85a825b5b0146f79ee7)
Followers: userId is the followee, the person being followed by followee is followingId