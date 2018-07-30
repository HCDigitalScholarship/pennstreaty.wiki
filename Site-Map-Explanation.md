# Site Map
 All of the pages that have been developed so far are pretty general, and really just represent examples of things that could go on the website.  My goal was to get working examples of things we might want and to do that, I just ended up kind of randomly placing the web content throughout the site.  So, to help you navigate the QI site and what examples and demos are where, I've made a sitemap with explanations of what's on each page below:
## Home Page: localhost:8000/
This is just a general homepage with a lot of Latin, lorem ipsum text

## Journeys
### Travel Routes: localhost:8000/travelRoutes
StoryMaps are listed on this page. StoryMaps enable readers to track the routes of travelers and the corresponding text in the manuscripts.
### Map Gallery: localhost:8000/mapgallery
This page holds manuscript maps and printed maps showing the roads and the distances between Quaker meeting houses.
### Overview Maps: localhost:8000/overviewmap_traveler
This page includes three overview maps:
* Organized by Travelers: a collection of the places that the Quaker travelers either stayed at or passed through. 
* Organized by Date: the routes the Quakers traveled over time. 
* Organized by Popular Locations: This map shows how many pins there are in each area

## Explore
### Transcribed Manuscripts: localhost:8000/manuscripts
One of the major features of this project is to view transcribed manuscripts in our database. Each link on the manuscript page will direct you to the first page of a manuscript. 
* The metadata of the manuscript is included in the first fieldset box.
* To jump to other pages of this manuscript, type in the page number and hit `Enter` key or click the `Go` button. 
* The search bar allows you search within a specific manuscript.
* Within the right column, the text of the transcribed manuscript pages is displayed. Clicking the links within the text should give you small popover boxes which include overview information about person/organization/place, and links to an individual page of person/organization/place with more detailed information.
**IMPORTANT!!
To let the popover pop up, for each text,  you need to click a link first, then click somewhere else on this page, and click the link again. The popover window will display on the second time, and it will work fine for all clicks on this text later.**

### Quakers and Indians: localhost:8000/profiles/
This page is a kind of boring DataTables view of the people, places, and organizations that are available in the current database.  You can download PDF, CSV and Excel of the database by the row of buttons before the Datatable. To see and learn more about the current database, both Mike and Laurie should have accounts and be able to create a new one for you in the localhost: 8000/admin page.

## Transcribe: 
This page(localhost:8000/transcribe) brings you to the page where shows the list of manuscripts have not been transcribed, and where users could actually start viewing and transcribing documents.  
localhost:8000/transcribepage/page_id_tei is where users can actually transcribe a manuscript page by page.  On this page, we use Openseadragon(link to Openseadragon wiki)  to view image. Once you submit your transcription, the transcription goes into Admin. It is added under PendingTranscription model class and listed in "Review Unapproved transcription". If your transcription is approved, the text will be displayed in the transcription form. You will always be able to edit existing transcriptions and add new transcriptions.

## About
### Historical Background: localhost:8000/historicalbackground/
Historical background of this project
### Using this site: localhost:8000/usingthissite
This page gives you a quick guide on using this site
### Bibliography
Bibliography of this project
### Credits: localhost:8000/credits
This page includes people who have contributed to this project.
### Contact us: localhost:8000/contact

