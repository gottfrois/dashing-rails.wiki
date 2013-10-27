Dashing uses [rufus-scheduler](http://rubygems.org/gems/rufus-scheduler) to schedule jobs.

To create a new job within your dashing application, simply do:

    rails g dashing:job sample_job

The above command will create a new file called `sample_job.rb` in `app/jobs/`