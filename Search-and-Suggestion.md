### Implementation details of Search

For search, Forli is dependent on `Elasticsearch(5.5)`. [Searchkick](https://github.com/ankane/searchkick) gem is used to communicate with Elasticsearch. Searchkick provides flexible and easy API to interact with Elasticsearch. 

The Similar questions API is built with Searchkick's [`similar`](http://www.rubydoc.info/gems/searchkick/0.7.6/Searchkick/Similar:similar) API which uses [`more_like_this`](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-mlt-query.html) Elasticsearch Query API.

Questions and Tag suggestion API is built with the default filtering API. 

All the search and suggestions API implementation could be find in: [`app/controllers/search_controller.rb`](https://github.com/ksashikumar/Forli/blob/master/app/controllers/search_controller.rb)

The indexing logic is done in: [`lib/search/searchable.rb`](https://github.com/ksashikumar/Forli/blob/master/lib/search/searchable.rb)

After each `create` and `update` of the ES indexed columns, the data is pushed to background for ES indexing 