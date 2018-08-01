Admin of QI, besides using Django-built in features, includes three custom features.
### Review unapproved transcriptions
  When a user submits a part of working transcription for an individual page from a manuscript on e.g. http://159.203.172.178/transcribepage/HC12_24093_001, the transcription will be added to `Pending Transcription` class.  `Review unapproved transcriptions` lists all items under `Pending Transcription` 
          
   You can either `Approve` or `Delete` a pending transcription. If you approve the submitted transcription, this item will be deleted from `PendingTranscription` class, and the texts of the approved transcription will be added to `fulltext` attribute of the corresponding page under `Page` class. You can see the texts in `/admin/QI/page/id_tei of that page`. And on http://159.203.172.178/transcribepage/HC12_24093_001, the approved transcription will be displayed in the `TranscribeForm`. Other users will still be able to make modifications to it. 
       
   If you delete the submitted transcription, this item will be removed from `PendingTranscription`, and the transcription will not be displayed on the transcribing page.
  
   If there are multiple version of transcription for one page, the older version of transcription which you have approved before will be highlighted with red, and the newly submitted transcription will be highlighted with green.
### Covert XML document into pages connected to a manuscript
Whenever you make changes in `transform.xslt`, to see the changes, you will need to import the XML file for manuscripts from here.
### Add a StoryMap from an XML file