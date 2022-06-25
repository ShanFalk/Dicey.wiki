## A. Replace default README File
**User Story**
> •	As an Uninvolved Developer, I want to be able to access completed Readme file so that I can understand more about this project. 

### Acceptance Criteria
> •	Readme located at the root of the project has been updated with info from the wiki.   
<br>
<br>
<br>

## B. Replace default favicon File
**User Story**
> •	As a User, I want to see an updated favicon so that I can easily identify the application in a list of tabs. 

### Acceptance Criteria
> •	Favicon has been updated from the default icon provided by the project starter.
<br>
<br>
<br>

## C. Deploy for the first time
**User Story**
> •	As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.
 
### Acceptance Criteria
> •	The cloned starter app has been deployed to Heroku.
<br>
<br>
<br>

## D. Splash Page
**User Story**
> •	As a user, I want to quickly learn/be reminded what the site is about, and be feel enthusiastic about using it, and have a convenient area to access or any related functionality.

### Acceptance Criteria
> •	There should be a content section that explains/shows/illustrates what the site is about <br>
> •	There should be stylistic content that complements with the why/purpose and attitude of the site <br>
> •	There should be links that allow easy access and navigation into the site<br><br>
<br>
<br>
<br>

## E. Users

### E1. Sign up // Authorize User
**User Story**
> •	As an unregistered and unauthorized user, I want to be able to register for authorized user access to the site... so that I can make content purchases, store purchases in an online library, and upload my own homebrew content for sale.

### Acceptance Criteria:
> •	There should be a nav link to a page or module containing a sign-up form <br>
> •	The sign-up form should clearly indicate what information is required of the user <br>
> •	If the sign-up form is submitted with invalid data, the form should re-render with error messages <br>
> •	If sign-up form is submitted correctly, the user should be redirected to the site home page <br><br>

### E2. Log in // Authenticate User
**User Story**
> •	As a registered and unauthorized user, I want to be able to login for authorized user access to the site... so that I can make content purchases, store purchases in an online library, and upload my own homebrew content for sale.

### Acceptance Criteria
> •	There should be a nav link to a page or module containing a login form <br>
> •	The login form should clearly indicate what information is required of the user <br>
> •	If the login form is submitted with invalid data, the form should re-render with error messages <br>
> •	If the login form is submitted correctly, the user should be redirected to the site home page <br><br>

### E4. Error Handling
**User Story**
> •	As a Developer, I want to validate the Login/Signup forms being submitted so my users can consistently access the site, have access to their resources, and have their resources be protected. 

### Acceptance Criteria
> •	Log In: Catch, generate and display error if the username/password combination is wrong, or the user does not exist the login fails. <br>
> •	Log In: Catch, generate and display errors to the end user if fields are invalid. <br>
> •	Sign Up: Catch, generate and display error if if the username/email already exists.<br>
> •	Sign Up: Catch, generate and display errors to the end user if fields are invalid.  <br><br>


### E5. Logout Functionality**
**User Story**
> •	As a logged-in User, I can log out of my account so I can ensure it isn’t used without my permission. 

### Acceptance Criteria
> •	A link/button appears in the navigation for Log Out (only when logged in)<br>
> •	When clicking this button/link the session ends and the user is logged out<br>
> •	When refreshing the page or traveling to other pages the user does not appear to be logged in <br>
> •	The logged out user can log in with a separate account without issue. <br><br>
<br>
<br>
<br>

## F. Brew (Content) Posts/Listings

### F1. Read - Collective
**User Story**
•	As a user, I am able to navigate to a page that displays 'Brews' (Content) Posts/Listings... so that I can (a) see and peruse items that are interesting to me.

### Acceptance Criteria
> •	There should be a nav link to the this general content display page<br>
> •	The list of 'Brew' postings should be clearly laid out and distinguished from one another<br>
> •	Each 'Brew' posting should include a link to a page dedicated to that particular resource page<br><br>

### F2. Read - Single
**User Story**
> •	As a user, I am able to navigate to a page that displays the details of a particular 'Brews' (Content) Posts/Listings... so that I can see and peruse the item's details, as well as add it to the shopping cart if I wish to acquire it.

### Acceptance Criteria
> •	Whenever 'Brew' postings are listed, I am able to click on an attached link to access its particular page<br>
> •	The 'Brew' posting's details should be clearly laid out<br>
> •	There is a link to add the particular 'Brew' posting to the shopping cart<br><br>

### F3. Create
**User Story**
> •	As a logged in user, I can create a new 'Brew' posting by uploading self-created TTRPG content in pdf form... so that I can share my own creations on the site and make money from their sale.
 
### Acceptance Criteria
> •	There should be a button in the nav bar to take me to a form for creating  new 'Brew' posting.<br>
> •	The question form should clearly indicate what information is necessary
> •	Implement AWS S3 to store campaign PDFs
> •	If the question form is submitted with invalid data, the form should re-render with error messages<br>
> •	If the question form is submitted correctly, I should be redirected to a new 'Brew' posting page<br><br>

### F4. Update
**User Story**
> •	As a logged in user, I can edit certain aspects of any 'Brew' posting I have uploaded myself... so that I can make changes to my 'Brew' posting as desired.

### Acceptance Criteria
> •	There must be new values in order to submit edit request<br>
> •	There must be a button that allows only the owner of a post to edit it<br>
> •	If there are submission errors, display those errors to user<br>
> •	A button should reveal an edit form with clear labels<br>
> •	A user should be able to cancel their edit<br><br>

### F5. Brew (Content) Posts/Listings Tags
**User Story**
•	As a user, I am able to use descriptive tags to search categories of brew postings, and to label my own brew posting uploads... so that I can conveniently peruse relevant material and enable others to do the same.

### Acceptance Criteria
> •	There should be dropdown tag menu in the brew upload form.<br>
> •	Content on the main page is recommended through tag.<br>
> •	Search can use tags<br><br>
<br>
<br>
<br>


## G. Reviews/Ratings

### G1. Read
**User Story**
> •	As a user, when I navigate to a particular 'Brews' (Content) Post/Listing page, I can see any/all reviews and ratings given for that item... so that I can get a better understanding of it and make a well-informed purchase.

### Acceptance Criteria
> •	The list of reviews and ratings should be grouped together on the particular/singular Post/Listing page, as well as easy to read and distinguish from one another<br>
> •	The answers should be displayed in descending order of chronology<br><br>
	
### G2. Create
**User Story**
> •	As a logged in user, if I can leave a review/rating on any the page of any 'Brew' content I purchase... so that I can support the community by helping them making well-informed purchases, and promoting good work.

### Acceptance Criteria:
> •	There should be a review/rating form on the 'Brew' content page for creating a new answer post for users who have bought that item.<br>
> •	There should be a link/form next to each item listed in a user's personal library.<br>
> •	The review/rating form should clearly indicate what information is necessary<br>
> •	If the review/rating form is submitted with without input or with too much, the form should re-render with error messages<br>
> •	If the review/rating form is submitted correctly, I will remain on whatever view I was at. If on the particular Brew' content page, I can see my newly add review/rating <br><br>

### G3. Update
**User Story**
> •	As a logged-in user, I can edit my own review/rating... so that I can make changes to my review/ratings as desired.

### Acceptance Criteria:
> •	There must be input values in order to submit the edit request<br>
> •	There must be a button that allows only the owner of a post to edit it<br>
> •	If there are submission errors, display those errors to user<br>
> •	A button should reveal an edit form with clear labels<br>
> •	A user should be able to cancel their edit <br><br>

### G4. Delete
**User Story**
> •	As a logged in user, I can delete my own review/rating... so that I can remove my own content if I decide to.

### Acceptance Criteria:
> •	Should only be able to delete the post if the logged in user owns the review/rating. <br>
> •	Display a confirmation before deleting a review/rating with a cancel button <br>
<br>
<br>
<br>

## H. Search Bar
**User Story**
> •	As a user, I want to be able to search for 'Brew' content by inputting related text or tags from any view I am currently on... so  that I can find specific 'Brew' content quickly.

### Acceptance Criteria
> •	Display a search bar in the navbar <br>   
<br>
<br>
<br>

## I. Shopping Cart
### I1. Add
**User Story**
> •	As I user, I want to be able to add particular 'Brew' content items to my shopping cart... so that I can group together, review and make purchases of selected items when ready.
### Acceptance Criteria
> •	 Particular 'Brew' content pages features an intuitively, and clearly located 'add to cart' button that when clicked, adds the respective item to the shopping cart<br>
> •	 When the 'Brew' content page's 'add to cart' button is clicked and the item is successfully registered in the cart, a confirmation message is displayed to the user stating the item is successfully added <br><br>


### I2. Read
**User Story**
> •	As I user, I want to be able to view the items I have in the shopping cart... so that I can review, make changes and a make a purchases of selected items at my convenience/discretion.

### Acceptance Criteria
> •	The user has access to a shopping cart view/page<br>
> •	The navbar features an intuitively, and clearly located link/button to the shopping cart<br>
> •	The shopping cart displays the list of items already added to cart by the user; each individual item includes links to that particular item's page, as well as an option to delete it<br><br>

### I3. Delete
**User Story**
> •	As I user, I want to be able to remove items I have in the shopping cart... so that I can make selection without committing to a purchase and purchase only those items that I want.

### Acceptance Criteria
> •	Each listed item in the the shopping cart features a button that when clicked will delete the item from the user's shipping cart<br>
> •	When a item's 'delete' button is clicked, the shopping card page dynamically re-renders to display the updated list, and a message confirming the item's deletion<br><br>


### I4. Checkout
**User Story**
> •	As I user, I want to be able to checkout, proceeding from the shopping cart... so that I can make a purchase of select 'Brew' content items.

### Acceptance Criteria
> •	A separate checkout page exits for processing checkout
> •	The shopping cart page features an intuitive, and clearly located link/button taking the user to a checkout page if the shopping cart has items<br>
> •	The checkout page features a list of items selected for purchase, the total amount of the items, and processing for payment<br>
> •	At the end of payment input, the checkout page features a button to confirm payment<br>
> •	When payment is confirmed, the selected items are added, (1) the shopping cart is cleared, the selected items are sent to the user's personal library, and (3) a success message is display (at checkout) for several seconds before the user is redirected to their personal library.<br><br>
<br>
<br>
<br>


## J. Personal Library
**User Story**
> •	As a user I want to be able to view, access and download the list of 'Brew' content items I've purchase. 

### Acceptance Criteria
> •	The authenticated user has access to the personal library page<br>
> •	The navbar features an intuitively, and clearly located link/button to the personal library page<br>
> •	If an unauthenticated user clicks a link to the personal library page, that user is redirected to the login/signup page/modal; upon successful authentication/registration, that user is redirected back tot he personal library page again<br>
> •	The personal library page displays a list of 'Brew' content items that the user has added/purchased.
> •	Each ....
<br>
<br>
<br>



<br>
<br>
<br>