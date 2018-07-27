# Site Map
 All of the pages that have been developed so far are pretty general, and really just represent examples of things that could go on the website.  My goal was to get working examples of things we might want, and to do that, I just ended up kind of randomly placing the web content throughout the site.  So, to help you navigate the QI site and what examples and demos are where, I've made a site map with explanations of what's on each page below:
## Home Page: localhost:8000/
This is just a general home page with a lot of Latin, lorem ipsum text
## About
### Historical Background: localhost:8000/historicalbackground/
###
### Credits: localhost:8000/credits
Informations 

## Transcribed Manuscripts:localhost:8000/

## Quakers and Indians: localhost:8000/profiles/
This page is a kind of boring DataTables view of the people, places, and organizations that are available in the current database.  You can download PDF, CSV and Excel of the database by the row of buttons before the datatabe. To see and learn more about the current database, both Mike and Laurie should have accounts and be able to create a new one for you in the local host: 8000/admin page.

## Transcription: 
This page(localhost:8000/transcribe) brings you to the page where shows the list of manuscripts have not been transcribed, and where users could actually start viewing and transcribing documents.  
localhost:8000/transcribepage/page_id_tei is where users can actually transcribe a manuscript page by page.  On this page, we use Openseadragon(link to Openseadragon wiki)  to view image. Once you submit your transcription, the transcription goes into Admin. It is added under PendingTranscription model class and listed in "Review Unapproved transcription". If your transcription is approved, the text will be displayed in the transcription form. You will always be able to edit existingtranscriptions and add new transcriptions.



## localhost:8000/storymap/
This page shows an overview of all the Storymaps in our current database. Each storymap