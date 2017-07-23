### Implementation of Spam Filtering

Each of the `discussion`, `answer` & `reply` contents go through [`Akismet's`](https://akismet.com) Spam Filtering service. Since it is an HTTP call to the service, the computation is pushed to the background. The sidekiq worker that does this is in: [`app/jobs/spam_filter/spam_check_job.rb`](https://github.com/ksashikumar/Forli/blob/master/app/jobs/spam_filter/spam_check_job.rb). 

The Akismet client stub code implementation is in: [`lib/spam_filter/akismet_client.rb`](https://github.com/ksashikumar/Forli/blob/master/lib/spam_filter/akismet_client.rb)

The Akisment API key is stored in `AKISMET_API_KEY` environment variable.