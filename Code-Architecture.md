### Documentation on the code structure

The backend Rails app follows `Fat Model Skinny Controller` design pattern. The code is organized in MVC hierarchical way. 
* All database model class are inside [`models`](https://github.com/ksashikumar/Forli/tree/master/app/models) directory. 
* All constants that are used across the app are inside [`constants`](https://github.com/ksashikumar/Forli/tree/master/app/constants) directory.
* For the response JSON generation, Forli uses [`Active Model Serializer`](https://github.com/rails-api/active_model_serializers). The [`serializers`](https://github.com/ksashikumar/Forli/tree/master/app/serializers) directory contains all model serializers.
* For background jobs, Forli depends on [`Active Job`](http://guides.rubyonrails.org/active_job_basics.html). The [`jobs`](https://github.com/ksashikumar/Forli/tree/master/app/jobs) directory holds the code for jobs.

The `lib` directory holds the classes and modules for the core business logic. For now, the modules that are implemented are: 
* [`MetaInfo`](https://github.com/ksashikumar/Forli/tree/master/lib/meta_info) - Handles Voting and View count
* [`Notification`](https://github.com/ksashikumar/Forli/tree/master/lib/notification) - Handles Notifications 
* [`Redis`](https://github.com/ksashikumar/Forli/tree/master/lib/redis) - Contains keys and wrapper code to interact with Redis
* [`Reports`](https://github.com/ksashikumar/Forli/tree/master/lib/reports) - Contains code to update/get Reports data. For now, the data is persisted in Redis.
* [`Search`](https://github.com/ksashikumar/Forli/tree/master/lib/search) - Contains code for indexing data to Elasticsearch.
* [`Sentiment`](https://github.com/ksashikumar/Forli/tree/master/lib/sentiment) - Contains client code for `Algorithmia` service and the sentiment analyzer util code that are used across app.
* [`SpamFilter`](https://github.com/ksashikumar/Forli/tree/master/lib/spam_filter) - Contains client code for `Akismet` and the spam filter util code that are used across app.
* [`tasks`](https://github.com/ksashikumar/Forli/tree/master/lib/tasks) - Contains rake tasks required for the app.
