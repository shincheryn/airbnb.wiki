## List of All Spots
* On the landing page of the site, Users should see a tile list of all the spots.
* Each spot tile in the tile list should have a thumbnail image, the city, and the state of the spot.
* Each spot tile in the tile list should have a tooltip with the the name of the spot as the tooltip's text.
* Each spot tile in the tile list should have a star rating of "New" (if there are no review for that spot) or the average star rating of the spot as a decimal.
* Each spot tile in the tile list should have the price for the spot followed by the label "night".
* Clicking any part of the spot tile should navigate to that spot's detail page.


## View Spot Details
* On the spot's detail page, the following information should be present: a Heading `<spot name>`, Location: `<city>, <state>, <country>`, Images (1 large image and 4 small images), Text: Hosted by `<first name>, <last name>`, Paragraph: `<description>`, and the callout information box on the right, below the images.
* The callout information box on the right of the spot's detail page should state the price for the spot followed by the label "night", and have a "Reserve" button.
* When the "Reserve" button on the spot's detail page is clicked, it should open an alert with the text "Feature coming soon".

## View Rating and Reviews
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE NOT posted a review yet, a "Post Your Review" button shows between the rating/reviews heading and the list of reviews.
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they are an owner of, the "Post Your Review" button should be hidden.
* If the current user is logged-in and they are viewing a spot's detail page for a spot that they HAVE posted a review for, the "Post Your Review" button should be hidden.
* If the current user is NOT logged-in and they are viewing a spot's detail page for a spot, the "Post Your Review" button should be hidden.
* Clicking "Post Your Review", opens a modal popup window containing the new review form.
* On the new review form, there should be a title at the top with the text "How was your stay?".
* There should be a comment text area with a placeholder of "Leave your review here...".
* There should be a star rating input ranging from 1 to 5 stars followed by a label of "Stars".
* The submit button should have the text of "Submit Your Review".
* The "Submit Your Review" button is disabled when there are fewer than 10 characters in the comment text area and when the star rating input has no stars selected.
* If a server error occurs, show it below the title. (But that shouldn't happen under normal circumstances).
* When the review is successfully created, the newly created review should show up at the top of the reviews list.
* When the review is successfully created, the average star rating and review summary info should be updated in both places.
* Closing the model resets any errors and clears all data entered. Once it reopens, it must be in the default state (no errors, empty inputs, button disabled).

## Manage Spots
* When opening the user drop down menu and selecting "Manage Spots", it should navigate the user to the spot management page which shows the the list of all the spots created by the user.
* The spot management page should contain a heading with the text "Manage Spots".
* If no spots have been posted yet by the user, show a "Create a New Spot" link, which links to the new spot form page, instead of the spot list.
* The spot management page should contain a spot tile list similar to the one in the landing page (thumbnail image, location, rating, price).
* Each spot in the spot tile list on the spot management page should contain an additional two buttons, "Update" and "Delete" buttons, below the city and state.
* Clicking any part of the spot tile should navigate to that spot's detail page.

## Update a Spot
* Clicking "Update" on one of the spot tiles on the spot management page navigates the user to the update spot form which looks like the same as the create a new spot form, but pre-populated with the values stored in the database for the spot that was clicked, the title changed to "Update your Spot", and with a submit button text of "Update your Spot". Image URL inputs on the update spot form are optional for MVP.
* When the update form submission is successful, the user is navigated to the updated spot's details page.
* The updated spot's detail page should display the updated information. No refresh should be necessary.

## Delete a Spot
* Clicking "Delete" on one of the spot tiles on the spot management page opens a confirmation modal popup that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to remove this spot?", a Red button: "Yes (Delete Spot)", and a Dark grey button: "No (Keep Spot)".
* After a spot is deleted, it should be removed from the spot list in the spot management page and in the landing page. No refresh should be necessary.

## Delete a Review
* On a review that the logged-in user has posted, there should be a "Delete" button below the review's comment.
* On a review that the logged-in user did NOT post, the "Delete" button should be hidden.
* Clicking the "Delete" button on a review will open a confirmation modal popup window that should contain: a Title: "Confirm Delete", a Message: "Are you sure you want to delete this review?", a Red button: "Yes (Delete Review)", and a Dark grey button: "No (Keep Review)".
* Clicking the "Delete" button on a review should not delete the review. Clicking the "Yes (Delete Review)" button in the confirmation modal should delete the review.
* After a review is deleted, it should be removed from the review list in the review management page and in the spot's detail page. No refresh should be necessary.