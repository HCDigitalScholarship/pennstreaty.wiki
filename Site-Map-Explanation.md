# Site Map
 All of the pages that have been developed so far are pretty general, and really just represent examples of things that could go on the website.  My goal was to get working examples of things we might want, and to do that, I just ended up kind of randomly placing the web content throghout the site.  So, to help you navigate the QI site and what examples and demos are where, I've made a site map with explanations of what's on each page below:
## Home Page: localhost:8000/
This is just a general home page with a lot of Latin, lorem ipsum text
## About
###Penn's Treaty: localhost:8000/about/
This page has an example of how the transcription viewer and transcription could work--with sliders that come out when a person name, place, or organization is clicked.  You can also see more metadata about the actual document, and the actual image.
### Quakers and Indians: localhost:8000/profiles/
This page is a kind of boring DataTables view of the people, places, and organizations that are available in the current database.  To see and learn more about the current SQLite database, both Mike and Laurie should have accounts and be able to create a new one for you in the localhost:8000/admin page.
##Transcription: https://ds-omeka.haverford.edu/qi/collections/browse/
This page brings you to the QI Omeka site where a user could actually start viewing and transcribing documents.  I think the real site should definitely have a link to this Omeka page in the menu of the Django site.
##Available Texts: localhost:8000/texts/
This page gives you a few demos and examples of bringing in information from the Omeka API (https://ds-omeka.haverford.edu/qi/api/items).  (Also, note that you can view either 0, 40, x number, or all of the items in the Omeka site by changing the Omeka Settings > API > Results per page).  
To be more explicit, this page of the website brings in all available metadata about each item in the Omeka site into the DataTables you see (I have set the max number of API results we can see to 50 in the Omeka settings).  This page also shows an example of how a user could view a image of a transcription and its corresponding metadata/available transcription which is also bringing all this information in from the Omeka API results page (https://ds-omeka.haverford.edu/qi/api/items).
## localhost:8000/storymap/
This page shows a demo of how storymapjs can be set up using Omeka information to show images and captions.
