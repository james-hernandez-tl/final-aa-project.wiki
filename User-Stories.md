USER

## Sign up ## 


* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form. 
     * When I'm on the /signup page:
          * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
          * I would like the website to log me in and redirect me to the last page i was on upon successful completion of the sign-up form.
               So that I can seamlessly access the site's functionality
     * When I enter invalid data on the sign-up form:
          * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entires 
            So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
     * When I'm on the /login page:
          * I would like to be able to enter my email and password on a clearly laid out form.
          * I would like the website to log me in upon successful completion of the lob-up form.So that I can seamlessly access the site's functionality
     * When I enter invalid data on the log-up form:
          * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries
        So that I can try again without needing to refill forms I entered valid data into.

## Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
     * While on any page of the site:
          * I can log out of my account and be redirected to the home page which shows recommend sets based on sets that have the highest rating .
So that I can easily log out to keep my information secure.


## Viewing Sets 
* As a logged in or logged out user, I want to be able to view a selection of recommend sets on the home page
* when logged in and on the /sets page:
    * you will be able to see all sets you have created even if they're not published yet.
    * Each set will have an ellipse that will show a pop up menu listing things they can do:
          * Edit
          * Delete
*on /sets/:setId:
    * when not logged in:
          * you will be able to look through the set and be able to flip the flash cards to study
    * when logged in:
          * you will be able to look through the set and be able to flip the flash cards to study
          * you will be able to rate the set on a scale from 1 to 5
          * you will be able to save the set to a folder
    * when its your set:
          * you will be able to look through the set and be able to flip the flash cards to study
          * you will be able to save the set to a folder
          * you will be able to edit and delete the set


## Create Set
* As a logged in and on /sets/new you will be shown a form to create your own set:
       * the set will need a name
       * you will be able to make cards with a question and a answer pair
       * at the end of the form you will have the option to put mark the set as a draft or as complete, when on "draft" no one else will be able to see your set, but if "complete" is selected your set will be able to shown when someone searches for it or on the home page. You will need a name for set to click either button and both buttons will redirect you to /sets 

## Edit a Set
* after clicking edit a set anywhere on the app you will be redirected to /sets/new/:setId
      * you will see the form to create a set but filled out your data
      * you will be able to change the name , and change question answer pairs for the sets 
## Delete a Set.
* after deleting a set you will be redirected to /sets

## Viewing Folders
* when signed in the nav bar will have a folders link that will redirect you to /folders
      * in /folders:
            * you will be able to see all the folders youve created along with buttons to create a folder
            * every folder will have an delete folder button which will open a modal to make sure you want to delete
    
      * in /folders/:folderId
            * you will set a list of all the sets in that folder , for the sets that belong to you, you will be see the ellipes to edit and delete
            * you will be able to click any of these sets to redirect you to /sets/:setId

## create a folder 
* there will be able create folder button in the nav bar , clicking it will pop up a modal to give a name for the folder and have a create folder button
* after creating the folder the modal will disappear  