# ✉️ Post
### *Details: 
(Any asterisk on keyword ‘details’ is referring to this list).
- Reactions
- Comments
- Contents
- Images
- Likes on comments
- Date created
- Date updated

## Create
### User Story:
As a La-Te user, I would like to create posts updating my followers and other La-Ters know what I'm up to.

### Acceptance Criteria:
- Only the logged in user can create posts on their page 
- Ability to upload photos as well as text.
- Modal nicely populates on screen for easy access to post your post.
- On creation of the post, the page must rerender said user's individual page.

## Read
### User Story:
As a La-Ter, I would want the ability to find the details* of a post that I want to either visit, or just learn more about. Easily finding the location, reactions, and comments on the user’s page is important to me as this information is what will allow me to make my decision in donating to this user.

### Acceptance Criteria:
- User does not need to be logged in to see user's pages
- User does not need to be logged in to see user's comments
- Able to easily find and read a user's page details*
  - Details* are placed in easy to read locations with adequate whitespace for readability.

## Update
### User Story:
It is important for me to be able to adjust the details* of my page such as the posts, avatar, and header images to reflect the most current status of my brand for the public.
 
### Acceptance Criteria:
- The user must be logged in as the owner of the page to edit any of its details*.
  - The option to edit details* only appears when logged in as the authorized user
  - Edit Details button allows you to edit the post details
- Upon updating a post's details*, the user is redirected to the user's individual page.


## Delete 
### User Story:
As a La-Ter in such unpredictable times, it is important for me to have the freedom to immediately remove my posts from the site whenever I see fit. 

### Acceptance Criteria:
- User must be logged in as authorized owner for delete button to appear
- Authorized user is able to delete the post with the click of a button
  - Feature will have confirmation step to prevent accidental deletions 
  - When a business is deleted:
    - All related details* are deleted with it.
    - The user is notified that their post has been removed from their La-Te page.
    - If a post is deleted, all of its comments and reactions are also deleted.
- The user is redirected to their main page after deleting a post.

# 📝 Comments
## Create
### User Story:
As a logged in La-Ter, I would like to be able to leave detailed comments and a reactions of a post that I've found. I want to be able to inform other La-Ters if a user is worth donating to or if it should be avoided.

### Acceptance Criteria:
- Only logged in users can leave a comments.
- Able to leave a comment that contains a description and a reaction (🤗, 😥, 🤯, 👍, 👎, ❤️).
- Display a button at the bottom of a post labeled “Leave a Comment” for logged in users that are not owners of that post.
- Clicking the “Leave a Comment” button opens a textarea to leave a comment.

## Read
### User Story:
As a La-Ter, I want to be able to read comments about my posts to see how they are being received. Comments should be displayed on a individual's post, ordered by date, so that other La-Ters can have the most up to date information about the post they intend to visit.

### Acceptance Criteria:
- Comments of a post must be displayed at the bottom of that user's post.
- Comments should be ordered by the most recent comment to the oldest.
- All comments should feature:
  - The user that posted the comment
  - The date the comment was posted (or updated)
  - The description of the comment 
  - The reaction (if applicable)

## Update
### User Story:
As a La-Ter, I would like the opportunity to edit an existing comment that I have written for a business if I had suddenly changed my mind or if I made a typo.

### Acceptance Criteria:
- Allow logged in users to click an “Edit Comment” button to edit a commentthey have already written.
  - Able to change or add to the existing description.
  - Able to change the existing reaction to a new one.
- Unlike to create, clicking on the “Edit Comment” button will either navigate to a new page with the form, or display a modal.
- The displayed date of the comment changes from when it was created to when it was edited.


## Delete 
### User Story:
As a La-Ter, I would like to be able to delete a comment that I left for a post if I feel that my comment was inaccurate of my experience, or if I accidentally left a comment on the wrong post.

### Acceptance Criteria:
- Allows logged in users to see a “Delete Comment” button next to their own comments that can be clicked to delete that comment.
- Notification stating if you're sure you want to delete your comment.
- After a comment is deleted, the user is redirected to the post page that comment was left on.

# ☕ Lattes

## Create
### User Story:
As a La-Ter I would like to purchase a latte of a fellow user and attach a message.

### Acceptance Criteria:
- Lattes amount to purchase must appear clear and concise.
- Display the amount in which 1(n) latte will cost.
- Comment box should appear under the Buy a Latte amount.
- Donation price button sticks out with updated amount to donate.

## Read
### User Story:
As a La-Ter I want my messages and how much I've donated to show to the user I've donated to.

### Acceptance Criteria:
- "User has bought Other User a latte" will display on donatee's feed.
- User avatar should be posted with the message.
- User's avatar should be clickable.

# 😨 Reactions

## Create
### User Story:
As a La-Ter, I want to be able to apply reactions to posts so that I can share just what a post is making me feel. I also want the ability to add reactions later on, just in case I have a sudden change of heart. 

### Acceptance Criteria:
- Only logged in users with a registered business can create a tag for their business
- Users can add tags to their business either upon creating the business or by clicking on a small icon on their business details page that allows them to type in/select a category to their business.
- Tags can be 2 words at most

## Read
### User Story:
As a La-Ter, I would like to be able to see how many reactions a post has and what type of reactions people are giving.

### Acceptance Criteria:
- All users can easily find and read reactions associated to a post
- Reactions are clickable icon that opens a menu of other reactions
- Reactions take up minimal space, but are visible for each post on a page.

## Update
### User Story:
As a La-Ter, I would like to be able to update reactions for a post. 

### Acceptance Criteria:
- Only an authorized user are about to update reactions through the click of a button
- Styled edit icon on the post allows the user to select which reaction to be removed/added

# 🧑🏻‍🤝‍🧑🏻 Followers

## Create
### User Story:
As a La-Ter, I want to be able to follow other La-Ters and be updated with who follows me. 

### Acceptance Criteria:
- Only logged in users can follow other users
- You cannot follow yourself.

## Read
### User Story:
As a La-Ter, I want to see how many people follow me and who exactly is following me. 

### Acceptance Criteria:
- Only logged in users can see who follows them
- Users do not have to be logged in to see how many followers any given user has.

## Delete
### User Story: 
As a La-Ter, I want the option to unfollow someone in case I have a change of heart or if they start posting things I'm not a fan of.

### Acceptance Criteria:
- Have a unfollow button live when you are currently following someone.
- Let it be easy to click an icon to just unfollow with ease
- Confirmation message should appear
