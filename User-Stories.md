## Users
  ### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
    - I can log out of my account and be redirected to a '/' page.
      - So that I can easily log out to keep my information secure.

## Images
### New Image
  - As a logged in user, i would like to be able to post new Images
     - When i'm on the `/images` page:
        - I would like to view a feed of the people the user is following
          - Were i can input the comment, clarifying details or select tags* which pertain to the image (add new tags)*
### Viewing Images
  - As a logged in or logged out user, i would like to be able to view a selection of the most popular Images
    - When i'm on the `/` (home) page
      - I can view the content of users followed
        - So that i can click on an image i will be able to view comments and likes on that image
    - When i'm on the `/images` page
      - I can view most recent images
        - So that i can click on the most recent images and read the comments on that image or like the image
    - I can search for an image by followed user or by tag*
      - I can view the ten most popular images that match that search
        - So that i can click on an image and read the comments on that image or like the image
  - As a logged in or logged out user, i would like to be able to view a specific image/follower
    - When i'm on the `/images/:id` page
      - As a logged in user i would like to be able to post a comment or like
        - Enter a comment into for an image in a textbox on the bottom of the page
      - As a logged in user i would like to be able to toggle a like for an image
        - Click on the toggle like button that appears next to the image or on the image
      - As a logged in user i would like to be able to comment on the image
        - Enter a comment in to a comment form below the image and hit a submit button
      - As a logged in user i would like to be able to comment on an comment to a comment
        - Enter a comment in to a comment form below the comment and hit a submit button
### Update Image
  - As a logged in user, i would like to be able to update an image that
    - When i'm on on the `/Image/:id` page
      - I can click on "Edit" to make permanent change to the image that I have posted
        - So that I can fix any errors that I made in the original image.
### Delete Image
  - As a logged in user, i would like to be able to delete a image that i have posted
    - Submit a delete request to the `/images/:id` where the image was posted by the same user that is currently logged in
 
## Comments
### Create Comments
  - As a logged in user, i would like to be able to create comments that are associated to images
    - When I am on the `/images/:id` page
      - I can comment on the image
        - So that I can ask for clarification or give my opinion on an image
  
### View Comments
  - As a logged in or demo user, i would like to be able to view comments that are associate to images
    - When I am on the `/images/:id` page
      - I can view all the comments that are on a specific image
        - So that I can see what everybody else is saying about a particular image
  - As a logged in or demo user, i would like to be able to view comments that are associate to images
    - When I am on the `/images/:id` page
      - I can view all the comments that are on an image
        - So that I can see what everybody else is saying about a particular image
### Update Comments
  - As a logged in user, i would like to be able to update comments that I have made to an image
    - When I am on the `/image/:id` page
      - I can edit comments that I have made
        - So that I can clarify or modify comments that I have made on a image
  - As a logged in user, i would like to be able to update comments that I have made to images
    - When I am on the `/images/:id` page
      - I can edit comments that I have made
        - So that I can clarify or modify comments that I have made on an image
### Delete Comments
  - As a logged in user, i would like to be able to delete an image comment that I have posted
    - When I am on the `/images/:id` page
      - Delete a comment that i have made at `/images/:id/comments`
        - So that I can remove comments on images that I feel are no longer applicable
  - As a logged in user, i would like to be able to delete an images comment that I have posted
    - When I am on the `/images/:id` page
      - Delete a comment that i have made at `/images/:id/comments`
        - So that I can remove comments on images that I feel are no longer applicable

## *Tags
### Create Tags
  - As a logged in user, i would like to be able to create tags for categories of images
    - When i'm on the `/tags` page
      - I can click "Create" to make a new tag and give it a description
        - So that future images can be found by my tag.
    - When i'm on the `/images/new` page
      - I can create new tags that apply to my images
        - So that anybody can find my images by the tag later
### View Tags
  - As a logged in or logged out user, i would like to be able to view all the tags
    - When i'm on the `/tags` page
      - I can click on a tag and see all the images that pertain to that tag
        - So that I can find images on topics that I am interested in
### Update Tags
  - As a logged in user, i would like to be able to update tags that I have created
    - When i'm on the `/tags/:id` page
      - I can click on a tag and edit it's properties
        - So that I can make it more descriptive towards what I had originally intended.
### Delete Tags
  - As a logged in user, i would like to be able to delete tags that I have created
    - When i'm on the `/tags/:id` page
      - I can click on a tag and delete it
        - So that I can remove tags which have not gotten any use, or which I am no longer interested in

* refers to bonus features