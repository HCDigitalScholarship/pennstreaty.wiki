This page should give you a very detailed explanation on which templates points to which page on the website.
Templates for this project are all under `\templates` directory

* `index.html`<br/>
   template for homepage
* `indexheader.html` & `header.html`<br/>
   `indexheader.html` includes a slightly different picture to the one in `header.html`. `indexheader.html` is only for our homepage, other pages include `header.html`
* `map_legend.html`<br/>
   ***select a person*** section on the Overviewmap by Traveler<br/>
      [[images/map_legend.PNG]]
* `manuscirpts.html`
* `viewpage.html`
     JavaScript file included: `/static/js/cornplanter2.js` for popover feature
* `profiles.html`
* `org_detail.html`, `place_detail.html` and `person_detail.html`<br/>
   Details of organizations, place, and person. `organizations.html` and`place.html` is not used.
* `transcribe.html`
* `transcribe_detail.html`
    JavaScript file included: `/static/js/cornplanter3.js`
* StoryMapJS
    * `list_of_storymaps.html`
    * `/story_maps`folder <br/>
        template for each StoryMaps
* Admin templates
   * for **Review unapproved transcriptions**
        * `review_transcription_list.html`
        * `review_transcription.html`
   * `/admin` folder
      I think other templates for Admin are here, I have not worked in this folder.
* Search templates
  * all under `/search` folder<br/>
         **`/indexes` folder**: <br/> data templates to build the document the search engine will index
         **`search.html`**: template for `Search` from the header.