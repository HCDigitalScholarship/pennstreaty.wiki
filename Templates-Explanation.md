This page should give you a very detailed explanation on which templates points to which page on the website.
Templates for this project are all under `\templates` directory

* `index.html`<br/>
   template for homepage
* `indexheader.html` & `header.html`<br/>
   `indexheader.html` includes a slightly different picture to the one in `header.html`. `indexheader.html` is only for our homepage, other pages include `header.html`
* `map_legend.html`<br/>
   ***select a person*** section on the Overviewmap by Traveler<br/>
      [[images/map_legend.PNG]]
* `manuscirpts.html`<br/>
 http://159.203.172.178/manuscripts/
* `viewpage.html`<br/>
     JavaScript file included: `/static/js/newcornplanter2.js` for popover feature<br/>
http://159.203.172.178/page/SW_JC1797_001
[[images/viewpage.PNG]]
* `profiles.html`<br/>
http://159.203.172.178/profiles
* `org_detail.html`, `place_detail.html` and `person_detail.html`<br/>
   Details of organizations, place, and person. `organizations.html` and `place.html` is not used.
* `transcribe.html`<br/>
http://159.203.172.178/transcribe
* `transcribe_detail.html`
    JavaScript file included: `/static/js/cornplanter3.js`<br/>
http://159.203.172.178/transcribepage/HC11_21149_001
* StoryMapJS
    * `list_of_storymaps.html`<br/>
http://159.203.172.178/travelRoutes/
    * `/story_maps`folder <br/>
        template for each StoryMaps<br/>
http://159.203.172.178/travelRoutes/SW_WH1793/
* Admin templates
   * for **Review unapproved transcriptions**
        * `review_transcription_list.html`<br/>
http://159.203.172.178/admin/review_transcriptions/
        * `review_transcription.html`<br/>
        [[images/review_transcription.PNG]]
   * `/admin` folder
      I think other templates for Admin are here, I have not worked in this folder.
* Search templates
  * all under `/search` folder<br/>
         **`/indexes` folder**: <br/> data templates to build the document the search engine will index
         **`search.html`**: template for `Search` from the header.