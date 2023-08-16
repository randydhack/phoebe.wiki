## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

  

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

  

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

  

### Log Out
  
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


# Phoebe

## Projects

### Creating Projects

* As a logged-in user, I want to be able to create a project by clicking the ‘Create Project Button’ that will bring you to a new page.
  * On the Create project page, I can name the project and choose a project photo


### Viewing Project

* As a logged-in user, I want to be able to view all the projects I own or am a member of, and when I click on a project, it will bring me to the project page.
  * When I am on the `/projects/id`:
    * I want to be directed to the corresponding project overview page.
    * I can view all the members and a description of the project if exist.
    * I can see a tab when click, which leads you to the project board page (`/projects/id/board/id`)


### Updating Project

* As a project owner, I want to be able to edit my project by clicking on the “Project Settings” button that will bring me to the project detail modal.
  * When I am on the server settings modal:
    * I should be able to change the server’s profile image, name, and description


### Deleting a Project

* As a logged-in user and the owner of the project, I can delete a project by clicking on the “Delete” in a dropdown next to the project's name on the overview page.
  * When I am on the "Delete Confirmation" modal:
    * I have the option to cancel or confirm the deletion of the project.
      * If I choose to confirm the deletion of the server
        * I would have to click “Confirm” to delete the project. 
    * After deleting the project, the project will not be in the project list anymore and I will be redirected to the profile home page, 
      `/user/home`.
  * If I click “Cancel”, nothing will happen and the confirmation box will close. 
    * I will still be on the “Project” page.


## Sections/Column

### Viewing Sections

* As a project owner or as a member.
    * I want to be able to view all the sections/columns associated with the Project board.

### Create Sections

* As a project owner, I want to be able to create a task by clicking on the “Add section” button on the project board.
    * I want to be able to name the section.


### Update Sections

* As a project owner, I want to be able to create a task by clicking on the "Section Name" on the project board.
    * I want to be able to update the name of the section.


### Delete Sections

* As a project owner, I want to be able to create a task by clicking on the "More Action" button in the section.
    * I want to be able to delete the section without confirmation.



## Cards Within Project Tasks

### Viewing a Card

* As a project owner or as a member, I want to be able to view the card by clicking on the task without a modal opening.
  * When I am on the card `/section/id/card/id`
    * I want to be able to see the card name, creator, description, and comment section.

### Create a Card

* As a project owner or as a member, I want to be able to create a card by clicking on the "Add Task" button in the section and the form slides out from the side.
   * I want be able to add a name to the task and a optional description. 

### Updating a Card

* As a project owner or as a member, I want to be able to create a card by clicking on the "Add Task" button in the section and a modal appears.
   * When clicking on the task:
     * I want to be able to change the name without a modal opening.
     * I want the edit page to slide from the side and open where I can edit the name and description.
   * When on the edit page:
     * I want to be able to select where to move the card to another section/column.
   * When holding down left click on the task: (Bonus)
     * I want to be able to drag and drop the task to any section of the project. 


### Deleting a Card

* As a project owner or as a member, I want to be able to create a card by clicking on the "More Options" button.
  * I want to be able to delete the card without any confirmation.


## Comments

### Viewing Comments

* As a project owner or as a member, I want to be able to view all comments for each card.
  * I want to see who messaged and have a timestamp displayed next to their name.

### Creating Comments

* As a project owner or as a member, I want to be able to create a comment for any cards.
  * I can click on the text input field to create and send a message.

### Updating Comments

* As a project owner or as a member, I want to be able to update only my own comments by clicking on the edit button.
  * I want the field to have the original comment upon on clicking edit.
  * I want to be able to cancel or confirm updates.

### Deleting Comments

* As a project owner or as a member, I want to be able to delete my own comments by clicking on the edit button.
  * I want to delete the comment without any confirmation.






