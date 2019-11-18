Welcome to the blmFriends wiki!

## Background and Overview
------
The Bureau of Land Management (BLM) is responsible for overseeing approximately 250 million acres or ⅛ of the entire country. While the agency maintains regulated zones for some recreational activity, there are many areas of the BLM outside of these boundaries which contain unlisted camp sites, hiking trails, and other attractions. BLMFriends offers to be the first unofficial guidebook for finding and planning your camping trips to these areas of untapped wilderness. 

BLMFriends is a MERN stack project and will provide:
* A database of campsites, areas of interest, reviews, and user profiles using MongoDB
* Directions and the locations of listed campsites through Google Maps API
* The ability for users to create and review their own campsites 

## Functionality & MVP
------
* User Authorization: sign up and log in
* Google Maps API integration: a user can view and select camping experience locations within BLM territory
* Campsites: a new site can be created, along with information about what is available near the site, any special instructions to access the site, photos, and any further recreation (such as hiking nearby) that the uploader may wish to share about their experience
* Reviews/Ratings: users can review and rate campsite experiences posted by other users
* Search/Filter: users can narrow down listed campsites/experiences based on search terms and location
* User Profile: a user will be able to add personal information and see the experiences they have posted

#### Bonus Features
* Comments/Marks: users can reply to campsite reviews, and mark whether they were helpful or not
* Bookmarks: users can save campsites that they are interested in visiting
* Live Location: users can view sites near them and see how far away they are

## Technologies & Technical Challenges
------
BLMFriends is a web application built with MERN stack (MongoDB, Express.js, React and Node.js).

**Technologies:**
* Backend: Express.js and MongoDB 

* Frontend: React and Node.js

* Google Map API

* Amazon Web Service

**Technical Challenges**
* Adding hiking trails to Google Map API.

## Group Members & Work Breakdown
------
BLMFriend was created by: [**Max Li**](https://github.com/Maxmusli), [**Adrian Rampy**](https://github.com/ahrampy), and [**Will Smith**](https://github.com/smithw94)

`Day 1`
-
Build, push, and fork BLMFriend react web application to [GitHub repository](https://github.com/ahrampy/blmFriends)
* **Adrian**: User authentication and password management with MongoDB, BCrypt, and JWT
* **Max**: Dynamic index/homepage for campsites
* **Will**: Campsite search-by-name functionality

`Day 2`
-
AM Standup meeting, PM submit GitHub issues for team review
* **Adrian**: Styling of login/signup pages and completed user-authentication
* **Max**: Completed campsite show page
* **Will**: Filter available campsite by attributes

`Day 3`
-
* **Adrian**: Incorporated Google Map API to list campsite location
* **Max**: Campsite review/comment area
* **Will**: User setting/account page

`Day 4`
-
AM standup meeting, PM submit GitHub issues for team review
* **Adrian**: Completed Google Map campsite locations and directions
* **Max**: Campsite review responses and rankings
* **Will**: User review and camping history

`Day 5`
-
AM standup meeting, PM Heroku push
* **Adrian**: Mobile-friendly map view
* **Max**: CSS/style campsite review
* **Will**: User bookmarks and campsite wish-list
