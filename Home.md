# Welcome to the triffid wiki!

## Triffid BTS

### Day 1 - Monday
Much excite! We were assigned our groups and MASS-ive Attack was formed.

We spent the morning deciding what to build for our two-week final project, going over the pros and cons of a few ideas. We discussed our personal goals for the project and put together a charter that emphasised having fun, supporting each other in our learning and working hard to build something we are all proud of.

After deciding to build a plant tracker app for mobile with a MERN stack, we spent the afternoon working out the MVP. We wrote user stories and identified the different features for the MVP and beyond. Then we did some solo work, learning about the MERN.

### Day 2 - Tuesday

We put together some mockups for our plant tracker app, Triffid. This helped us work out what our database should include and we made a couple of class diagrams for the first two classes we'd need: users and plants.

Then we split into pairs by running .sample(2) on an array of our names :) 

Margarida and Samantha got to work on the front end, while Annabel and Symion started on the back end.

### Day 3 - Wednesday

As previously agreed and following Agile principles, we’ve swapped pairs and while Annabel and Samantha worked on the back end, Symion and Margarida dedicated to the front end. 
The back end pair added authentication feature, guaranteeing that users can only access the app if they are logged in. In order to reduce user friction, the login implementation will generate a JWT that will last for four weeks. 
On the front end, apart from login and sign up features, a Plant Card view was created and, subsequently, stylised.  
By the end of the day, both teams reconvened for a quick retro and reviewed each other’s work, merging pull requests.

### Day 4 - Thursday

We split into two pairs for the day - Annabel and Symion worked on the front end and Margarida and Samantha on the back end. The front end team built the forms for user signup, login and for adding a plant. Margarida and Samantha familiarised themselves with the back end and looked into linking a user when adding a plant to their terrarium.

### Day 5 - Friday

We swapped pairs again, as planned, and Symion & Samantha worked on the front end while Annabel & Margarida worked on the back end. S & S worked on linking the login and signup buttons to different pages. A & M worked on linking plants to a specific user.

We finished the day debugging the back end as a team, finally managing to link plants with their user! We planned to work over the weekend, with a goal of finishing our MVP and linking the front and back end by the end of Sunday.

### Day 6 - Saturday

We decided to work more informally over the weekend, working as a team instead of pairing (and allowing longer breaks for dog walks in the snow!). The morning's task was to work on the front end, allowing users to only access their list of plants when signed in. Sadly Margarida wasn't feeling well, so took the afternoon to rest.

In the afternoon we linked the front end with the back end, which went much more smoothly than expected! Motivated by our progress, we worked into the early evening, trying to implement React's Context API to only allow authenticated users to access the plants pages of the app. We came close, but tiredness beat us, and we decided to finish in the morning.

### Day 7 - Sunday

We began the day optimistic that we'd finish implementing Context quickly and then talk through with Margarida what she'd missed the day before. It proved more complex to understand than we'd expected! A few hours and lots of talking through each step with each other later and we had finally done it! We then reviewed all our pull requests from the day before, filling Margarida in on what was happening in the code.

Our next challenge was navigation. We spent a lengthy amount of time rearranging navigators and screen components on the main app file, to no avail. After consulting many articles and youtube tutorials, Annabel solved it! We needed to create a main navigation file. 

We finished the day very happy with what we'd achieved over the weekend and feeling excited to add new features over the next few days.

### Day 8 - Monday

Because none of us had experience with the MERN stack, we started the project prioritising building the app, in order to learn how each component worked. Consequently we neglected testing... Today was the day to focus on this! Annabel and Samantha set up testing in the backend, while Margarida and Symion continued building features and debugging in the front end.

We decided to use Jest for testing and to connect to a temporary database in memory, specifically for testing. After accidentally deleting all the contents of our existing database several times, we figured out how to connect to, clear and close our test database. Meanwhile, Symion and Margarida created a logout button, linked the edit and delete plant functionalities to the server, and attempted to add a date picker for selecting the last date the plant was watered. Adding a date picker was quite the challenge, and it was definitely Symion vs. the date picker for a while. By late evening the date picker still wouldn't comply...

### Day 9 - Tuesday

8:00am: Symion overcame the date picker! Today was quite a day. It started off with Hyko (Annabel's husky) finding a large chunk of tiger bread in the park that he refused to hand over. With the feature lock deadline fast approaching (Wednesday evening) we decided to each focus on one thing, while staying muted on the same Zoom call, in case anyone needed help. Annabel worked on adding Toast notifications within the app, Margarida worked on the 'Discover' feature, integrating Trefle, a botanical data API, into the app, Samantha worked on testing and Symion added a water button for updating when a plant has been watered.

By the afternoon, Hyko had found a large loaf of bread, the entire thing which he held firmly between his jaws. It took some outsmarting and clever manipulation from Annabel to retrieve it from him - this being the perfect analogy for the rest of our day. We came up against several obstacles - how to manipulate a Date object to calculate when a plant would be thirsty, how to add plant images, how to avoid wiping the database each time we ran our new tests, and what to do about the mouse in Margarida's kitchen. But we overcame (almost) all of them! And finished the day moving many cards from the 'Doing' column into 'Done' on our Trello board :D .

### Day 10 - Wednesday

After 9 long days of intense working, the tiredness caught up with us today! However, as the feature freeze deadline was Wednesday evening, this motivated us to overcome the final few hurdles. Margarida and Symion finished setting up the Discover feature with the Trefle API, adding links from the different plants to a Google search of the specific plant. Meanwhile, Annabel and Samantha continued unit testing the backend. We regrouped several times to debug various issues, such as making the default plant image appear when no photo is uploaded and fixing autocapitalisation in signup.

We finished the day tired, but happy to have created a mobile app with in app notifications and several useful features, including one that integrates an external API.

### Day 11 - Thursday

