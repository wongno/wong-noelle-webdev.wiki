#Use Case 1 - Provide URL to GitHub Wiki with DETAILED Instructions to test user to user relation use case, e.g., user #follows a user, user sends message to another user, user comments on the timeline of another user, etc. *

#User to User Relation
1. User logins in
2. User navigates to search via clicking the search pets button at bottom of profile page
3. User scrolls down to search for shelters by location and searches for a shelter with ZIP code or City, State
4. User clicks on one of the shelter results and navigates to that Shelter's detail page.
5. User follows the shelter by clicking their follow button.
6. User can navigate back to their profile page via the profile icon at the bottom of the page.
7. The new shelter will be added to the user's list of followed shelters.

#Use Case 2 - Provide URL to GitHub Wiki with DETAILED Instructions to test user to domain object use case, e.g., user #likes/reviews/comments on a movie, etc. *

#User to Domain Object
1. User logins in
2. User navigates to search via clicking the search pets button at bottom of profile page.
3. User clicks on one of the resulting pets and navigates to its details page
4. User follows pet, adding it to the Users list of interested pets on their profile page.

#Use Case 3 - Provide URL to GitHub Wiki with DETAILED Instructions to test domain object to domain object use case, e.g., #add a song to a playlist, add events to a calendar, organize food items into a menu, etc. *

#Domain Object to Domain Object
1. As a shelter you have or can create a list of pets.
2. Navigate to your petList button at the bottom of the page.
3. Here, create a pet by navigating to the plus sign in the top corner.
4. This will take you to the create pet page where you must enter in info to create a pet. Once you hit submit, you will be taken back to the list of animals with the new pet created.
5. or you can click on the cog in the same line as the pet you want to edit/delete
6. on the pet's edit page you can delete the pet, once you do, you will automatically be navigated to the pet-list page with the changed list.
#Use Case 4 - Provide URL to GitHub Wiki with DETAILED Instructions to test searching a third party API and display #summary results use case, e.g., search for movies, recipes, sports team, jobs, non profit organizations, and display a #summarized list of results *

1. As an adopter, login and navigate to the search pets button at the bottom of the page.
2. Now at the search page, you MUST at least enter in location.  Accepts either City, State ex 'Los Angeles, CA' or ZIP code ex '02115'
3. Hit the Go button and results will appear at the bottom of the page.
4. These will show a thumbnail image with the pet's name above. 
5. click on one of these to view its detailed page or click more to show more results
Use Case 5 - Provide URL to GitHub Wiki with DETAILED Instructions to test detail view of a search result, e.g., click on a particular movie, recipe, sports team, job, non profit organization, and display a detailed view of the domain object that merges remote data from API with local data in local database *

#Petfinder Api
1. As an adopter, login and navigate to the search pets button at the bottom of the page.
2. Now at the search page, you MUST at least enter in location.  Accepts either City, State ex 'Los Angeles, CA' or ZIP code ex '02115'
3. Hit the Go button and results will appear at the bottom of the page.
4. These will show a thumbnail image with the pet's name above. 
5. click on one of these to view its detailed page
6. the detailed page will have a lot more information compared to the basic search, you can also navigate to the pet's shelter page from the pet's detail page.

# Use Case 6 - Provide URL to GitHub Wiki with DETAILED Instructions to test profile view providing access to user #information and access to all data related to the user, e.g., summary list of users being followed, summary list of #articles/posts/reviews written by the user, etc.

1. If a user follows or unfollows a shelter or pet, their list of what they are following will reflect that change.
2. Users can edit their own information by change the input fields and clicking the check-mark to save. 
3. when they log out and log in, these changes will still be there.
