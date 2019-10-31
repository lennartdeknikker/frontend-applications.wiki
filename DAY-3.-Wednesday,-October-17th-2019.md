# Taken Steps
- I wrote some queries for
  - getting names, locations, descriptions and imaglinks of ancestor statues
  - getting a list of origin locations of ancestor statues, showing how much statues in the collection are found at that specific location
By doing that, I found out that there's a lot of double entries for most statues. Each entry has a different description and seems to be a different object on account of all properties except for the image link. 
  - That's why I then wrote a query to find out how many objects make use of the same image link.
The query gives back all different image links and the amount of objects that use it. I could use this to filter on double objects, but I chose not to since the doubles have different descriptions and namings and a lot of information would not be included. Instead I'll just treat them all as different objects neglecting the fact that some use the same picture.
- As you can see below, I exported the list of locations and corresponding amounts of statues as a .csv file, so I could plot them in Google MyMaps and get an idea of what the map should look like and how the different statues are spread based on their origin locations. ([map link](https://drive.google.com/open?id=1_lNtpDjU9-H7Ohc5QnoZX5jMFXLnd5iU&usp=sharing))
![origin locations](https://github.com/lennartdeknikker/frontend-applications/blob/master/wiki-resources/top%2010%20locaties%20beeldafkomst.jpg)