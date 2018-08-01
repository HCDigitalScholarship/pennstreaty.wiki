QI uses Solr as its backend searching engine and Haystack as a search plugin for Django. Currently, the version of Solr is 7.4.0, and Django-haystack is 2.8.1.<br/>
### Important!!<br/>
**Whenever you make any changes to Search index, you will need to update or rebuild index<br>
Run either ```python3 manage.py update_index``` or start afresh with ```python manage.py rebuild_index```.<br/>
If you encounter errors, you can see more details of the error message on http://159.203.172.178:8984/solr/#/~logging**<br/>
##
We have a running Solr port built on the dev site,  
```
cd /opt/solr-7.4.0 
bin/solr status 
```
will tell you where and if the Solr port is running. It should be running on 8984
Go to `http://159.203.172.178:8984/solr/` for Admin of our Solr port.<br/>
The core I created for this project names QIcore. The path to our Solr core in Terminal is:
`/opt/solr-7.4.0/server/solr/QIcore/conf`

## Components for Django-haystack search
* Backend searching engine: Solr 7.4.0, documentaion for how to install Solr, create a core is on https://lucene.apache.org/solr/guide/7_4/installing-solr.html
* In `settings.py`: <br/>
Add `haystack` To `INSTALLED_APPS`
set up `HAYSTACK_CONNECTIONS` and other Haystack Settings (line93-103)
* SearchIndexes `srv/QI/QI/search_indexes.py`:
They are similar to Django Models in that they are field-based and manipulate/store data.SearchIndex objects are the way Haystack determines what data should be placed in the search index and handles the flow of data in based on the SearchIndexes you create.<br/>
    * data templates: under `/srv/QI/templates/search/indexes`</br>
           They pre-render an objects's search result template DURING indexing. However, I actually do not understand why we need them.

* A template for `Search`: `\templates\search.html`<br/>
There are a lot you can do with search template for Haystack. Documentaion is on https://django-haystack.readthedocs.io/en/v2.8.1/templatetags.html
   * Faceting (Refine search results)<br/>
     We are currently struggling on it. Documentation is on https://django-haystack.readthedocs.io/en/v2.8.1/faceting.html
* URL path and its View:
   * `urls.py`: line 60 
```
path('search/',include('haystack.urls')),
```
   * `views.py`: line 102-103 
```
def search(request):
    return render(request, 'search/search.html')
```