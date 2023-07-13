## User Stories

### Users

#### Account Creation

* As an unregistered and unauthorized user, I want to be able to create a new account on the website by filling out a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my name, email, password, and other required information on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

#### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

#### Log Out

* As a logged-in user, I want to be able to log out of my account via an easy to find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying several popular businesses.
      * So that I can easily log out to keep my information secure.

### Business Page - CRUD

#### Create Business

* As a logged-in user, I want to be able to create a new business that I own.
  * When I'm on the `/business/new` page:
    * I can enter the basic information about my business, such as the hours of operation, address, phone number, photos, and website.
    * I can submit the information and create a new business page.
      * So that I can promote my business to potential customers.

#### View Business Page

* As a logged-in or logged-out user, I want to be able to view a business page for individual businesses.
  * When I'm on the `/business/:id` page:
    * I can view the basic information about the business, such as the hours of operation, address, category, rating, number of reviews, phone number, images, and website link.
    * I can view the reviews and ratings left by other users for the business.
      * So that I can make an informed decision about whether to visit the business.

#### Update Business Page

* As a logged-in user, I want to be able to update the information on my business page.
  * When I'm on the `/business/:id/edit` page:
    * I can edit the basic information about my business, such as the hours of operation, address, category, rating, number of reviews, phone number, images, and website link.
    * I can submit the updated information and save the changes to my business page.
      * So that I can keep my customers informed about any changes to my business.

#### Delete Business Page

* As a logged-in user, I want to be able to delete my business page.


### Search / Filters

#### Search for Businesses

* As a logged-in or logged-out user, I want to be able to search for businesses by name, rating, price range, and category.
  * When I'm on the `/search` page:
    * I can enter a search query for a business name, rating, price range, or category.
    * I can view the search results for businesses that match my query.
      * So that I can easily find businesses that I am interested in.

#### Filter Search Results

* As a logged-in or logged-out user, I want to be able to filter my search results by name, rating, price range, and category.
  * When I'm on the `/search` page:
    * I can select filters to refine my search results by name, rating, price range, and category.
    * I can view the filtered search results for businesses that match my query and filters.
      * So that I can easily find businesses that meet my specific needs and preferences.

### Reviews / Ratings - CRUD

#### Leave Review and Rating

* As a logged-in user, I want to be able to leave a review and rating for a business.
  * When I'm on the `/business/:id` page:
    * I can enter a review and rating, and any related images, for the business.
    * I can submit the review and rating and have it displayed on the business page.
      * So that I can share my experience with other users and help them make informed decisions about the business.

#### Edit Review and Rating

* As a logged-in user, I want to be able to edit my own review and rating for a business.
  * When I'm on the `/business/:id` page:
    * I can edit my own review, images, and rating for the business.
    * I can submit the updated review and rating and have it displayed on the business page.
      * So that I can correct any errors or update my opinion of the business.

#### Delete Review and Rating

* As a logged-in user, I want to be able to delete my own review and rating for a business.
  * When I'm on the `/business/:id` page:
    * I can delete my own review and rating for the business.
    * The review and rating will no longer be displayed on the business page.
      * So that I can remove my opinion of the business if I change my mind or if the business is no longer relevant.

#### Images - CRD

* As a logged-in user, I want to be able to upload images for businesses I own or for other businesses I have visited.
  * When I'm on the `/business/:id` page:
    * I can upload an image related to the business or my experience there.
    * The image will be displayed on the business page, along with any relevant reviews or ratings.
      * So that I can share images of the business with other users and provide a better understanding of the business or my experience there.

* As a logged-in or logged-out user, I want to be able to view images uploaded by other users for businesses and profiles.
  * When I'm on the `/business/:id` page:
    * I can view any images that have been uploaded for the business or by the user.
      * So that I can get a better sense of the business or the user's experience. 

* As a logged-in user, I want to be able to delete my own images.
  * When I'm on the `/business/:id` page:
    * I can delete any image I have uploaded for the business.
    * The image will no longer be displayed on the business page.
      * So that I can remove any images that are no longer relevant or that I no longer want to share.

### Bonus Features

#### Reviews Interaction

* As a logged-in user, I want to be able to mark reviews as funny, cool, useful, etc.
  * When I'm on the `/business/:id` page:
    * I can mark a review as funny, cool, useful, etc.
    * The review will display the number of marks received from other users.
      * So that I can express my opinion of a review and see the opinions of other users.

#### Profile Page

* As a logged-in user, I want to be able to view a profile page that displays my reviews and ratings.
  * When I'm on the `/profile` page:
    * I can view my profile information, including my name, email, and a list of my reviews and ratings.
      * So that I can keep track of my activity on the site and see my contributions to the community.

#### Friends Network

* As a logged-in user, I want to be able to add friends to my network and view their reviews and ratings.
  * When I'm on the `/friends` page:
    * I can search for other users on the site and add them to my friends network.
    * I can view the reviews and ratings of my friends on their profile pages.
      * So that I can connect with other users on the site and see their opinions of businesses.

#### View Businesses on a Map

* As a logged-in or logged-out user, I want to be able to view businesses on a map.
  * When I'm on the `/map` page:
    * I can view the businesses displayed on a map.
    * I can click on a business marker to view the basic information about the business and a link to the business page.
      * So that I can easily visualize the location of businesses and plan my visit accordingly.

#### Filter Businesses on a Map

* As a logged-in or logged-out user, I want to be able to filter the businesses displayed on a map by location.
  * When I'm on the `/map` page:
    * I can select filters to refine the businesses displayed on the map by location.
    * I can view the filtered businesses displayed on the map.
      * So that I can easily find businesses that are located in specific areas.


