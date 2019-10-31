# Course Subjects
- Guest lecture about frameworks by Voorhoede

# Taken Steps
- I loaded all the queries into the application
- Removed the mock data and made the application use the obtained data.
- Instead of making a clickable map to have users pick locations, it seemed better to start with a location listing and make an issue to convert this to a clickable map later. This makes it possible to get a working prototype of the application sooner. Since the application is divided in different components, it shouldn't be too hard to change the menu later on.
- Loaded the obtained list of statue locations into the menu.
- made the list view obtain all statues and filter the shown objects based on selected locations. The list view will not load before the user selects a location.
- After that, it was easy to similarly pass a selected object to the detail view and have it show the corresponding description, extent etc.
- Then I had to update my CSS files to change the positioning of the different components and make it look like the design I made earlier. I had to make some changes in the design, since I will not be using the clickable map. I'm not really happy with the component structure after making these changes, so I made an issue to review and change how these are embedded.