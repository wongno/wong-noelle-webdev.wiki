
User to User Relation
User: bob, password: bob
1. User login (login as alice)
2. User navigates to search for other users at bottom of profile page
3. search for dan and hit go, this will return the existing adopter dan
4. User clicks on 'dan', which adds dan to alice's list of users she is following
5. the user will be directed to dan's profile page with shows that alice is now on the list of dan's followers
6. click the profile button to see that on alice's profile, she is following dan
This demonstrates that users can follow other users.

User to Domain Object
user: bob, password: bob
1. User logins (bob)
2. User navigates to search via clicking the search pets button at bottom of profile page.
3. make sure to type in the location bar before hitting go (may need to hit go twice) ex '91108' or 'Los Angeles, CA' other formats will not work
4. User will be directed to pet page
5. click the follow button, this will adding it to the Users list of pets on their profile page
this shows that users can follow pets and have a history of which pets they have seen.  
you can do the same with searching shelters as well.

Domain Object to Domain Object
User: bob, password: bob
1. (logged in as bob)
2. Navigate to your list of shelters you have looked at the bottom of the profile page
3. click on the shelter name "sweet pawz and meows rescue" 
4. you will be navigated to the shelter's profile, click view our pets (may need to click twice takes a second to load)
5. pet photos and their names will appear
this shows the relationship that shelters have lists of pets

Use Case 4 - Provide URL to GitHub Wiki with DETAILED Instructions to test searching a third party API and display summary results use case, e.g., search for movies, recipes, sports team, jobs, non profit organizations, and display a #summarized list of results *
User:bob, password:bob
1. As an adopter, login and navigate to the search pets button at the bottom of the page.
2. Now at the search page, you MUST at least enter in location.  Accepts either City, State ex 'Los Angeles, CA' or ZIP code ex '02115'
3. Hit the Go button and results will appear at the bottom of the page.
4. These will show a thumbnail image with the pet's name above. 
5. click on one of these to view its detailed page

Use Case 5 - Provide URL to GitHub Wiki with DETAILED Instructions to test detail view of a search result, e.g., click on a particular movie, recipe, sports team, job, non profit organization, and display a detailed view of the domain object that merges remote data from API with local data in local database *

1. As an adopter, login and navigate to the search pets button at the bottom of the page.
2. Now at the search page, you MUST at least enter in location.  Accepts either City, State ex 'Los Angeles, CA' or ZIP code ex '02115'
3. Hit the Go button and results will appear at the bottom of the page.
4. These will show a thumbnail image with the pet's name above. 
5. click on one of these to view its detailed page
6. the detailed page will have a lot more information compared to the basic search, you can also navigate to the pet's shelter page from the pet's detail page.

Use Case 6 - Provide URL to GitHub Wiki with DETAILED Instructions to test profile view providing access to user information and access to all data related to the user, e.g., summary list of users being followed, summary list of articles/posts/reviews written by the user, etc.

1. If a user follows or unfollows a shelter or pet, their list of what they are following will reflect that change.
2. Users can edit their own information by change the input fields and clicking the check-mark to save. 
3. when they log out and log in, these changes will still be there.

A user views all other users related to the user
user: bob, password bob
1. user logged in and scrolls down to search users
2. search for dan and click dans name, this will add dan to bob's list of 'following'
3. on dan's page, you can see that he is following other people or that others are following him
this demonstrates how one user can view users related to that user.

Admin functionality does not exist and can't be tested
