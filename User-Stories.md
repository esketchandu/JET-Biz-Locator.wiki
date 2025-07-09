# User Stories

## **Users**

### Sign up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the `/signup page:`
- I would like to enter my email, username, and password on a clearly laid-out form.
- I would like the website to log me in upon successful completion of the sign-up form.
 
So that I can seamlessly access the site's features like leaving reviews or posting businesses.
When I enter invalid data on the sign-up form:
- I would like to see helpful validation messages.
- I would like the form to repopulate my valid inputs (except password) so I can try again easily.

### Log In
As a registered and unauthorized user, I want to log in through a login form.
When I'm on the `/login page:`
- I can enter my email and password to log in.
- I want to be redirected to the hompage after logging in.

So that I can access my account and start writing or editing reviews.
If I enter invalid login info:
- I should see a validation error without losing my input.

### Demo User
As a guest, I want to try the site as a demo user without signing up.
When I'm on the `/signup` or `/login page:`
- I can click a "Demo User" button that logs me in with a demo account.

So that I can explore features like searching businesses and reading reviews.

### Log Out
As a logged-in user, I want to log out using a button in the nav bar.

From any Page:
- I can log out and be redirected to the homepage.
So that I can keep my account secure.


## **Businesses**

### Create Business
As a logged-in user, I want to add my business to the site.

When I'm on the `/business/new` page:
- I can fill in the business name, address, category, description, and price level.
- I can optionally upload photos.

So that my business is visible to other users and open for reviews.

### View Businesses
As any user, I want to browse all listsed businesses.

**When I'm on** `/`(homepage) or `/businesses` page:
- I can view businesses in a list or grid layout
- Each business card shows its name, average star rating, category, and preview image.

**So that** I can learn more and decide whether to visit or review it.

### Edit Business
As a logged-in user who owns a business, I want to edit it.
**When I'm on** `/business/current`
- I can click "Edit" or update the business info.

**So that** I can keep my listing accurate.

### Delete Business
As a logged-in user who owns a business, I want to delete it.

**When I'm on** `/business/current`
- I can click "Delete" and confirm to remove the business.

**So that** I can take down the listing if I close the business or added it by mistake.


## **Reviews**

### Create Review
As a logged-in user, I want to leave a revew for a business.
**When I'm on** `/businesses/:id:`
- I can click “Write a Review,” give a star rating (1–5), title, and written content.

**So that** I can share my experience with others.

### **View Reviews**
As any user, I want to read reviews for a business.

**When I'm on** `/businesses/:id:`
- I can see all reviews sorted by newest and most helpful.
- Each review shows the user, star rating, date, and text.

**So that** I can judge if a business is worth visiting.

### **Add Review**
As a logged-in user, I want to write a review for a bsuiness.

When I'm on `/businesses/:id:`
- I can rate a business (1 to 5 stars), write a review, and post it.

So that I can share my experience with others.


### **Edit Review**
As a logged-in user, I want to update a review I wrote.
**When I'm on** `/businesses/:id:`
- I can click "Edit" on my review and update the rating or text.

**So that** I can reflect a more recent experience and fix errors.

### **Delete Review**
As a logged-in user, I want to delete my review.
When I'm on `/businesses/:id:`
- I can click "Delete" on my review.

**So that** I can remove feedback I no longer agree with.

## **Search & Filter**

### **Search Business**

As any user, I want to search by business name or keyword.
**When I'm using the search bar**
- I see martching businesses in a dropdown or reesults page.

**So that** I can find places I'm looking for quickly.

### **Filter Businesses**

As any user, I want to filter results by each category, rating, price.
**When I use filters on the home or business page:**
- The list updates to show matching businesses.

**So that** I can narrow down my choices based on preferences.

## Images

### Upload Images

As a logged-in user, I want to upload images for a business I visited.
**When I'm on** `/businesses/:id:`
- I can click "Add Photo" to upload a file

**So that** I can share visuals of the business with otheres

### View Business Images
As any user, I want to view phootos of a business.

When I'm on `/businesses/:id:`
- I can brows all images posted by users.

So that I can visually assess the place before visiting.

### Delete Images
As a logged-in user, I want to delete images I uploaded.
**When viewing my photo gallery:**
- I can click "Delete" on my own photos.

**So that** I can delete my image if I uploaded the wrong one or changed my mind.

---

### View Business Location on Map (Bonus)
As an user, I want to see business locations on a map.

When I'm on the business detail page:
- I can view a map with a pin marking the address.

So that I can plan my visit easily.

### Add Friends (Bonus)

As a logged-in user, I want to add other users as friends.

On a user's profile or search results:
- I can click "Add Friend".

so that I can connect with people I trust


### View Friends (Bonus)
As a logged-in user, I want to see reviews written by my friends.

On the homepage or business pages:
- I can filter or highlight reviews written by people I've added.

So that I can rely on opinions from people I know.




