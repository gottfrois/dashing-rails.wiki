So it looks like I was able to get dashing-rails to run under Apache and Passenger. Why would I want to do this? 

a) I have an existing Apache infrastructure.

b) Puma under Apache is extremely hacky (and not in a good way). Each Puma instance must run under its own port. And restarting Apache wont restart Puma...yuck. 

c) I like being able to assign vhosts on the fly and have everything run under port 80

By default Passenger likes to kill off threads to save on resources. And when if kills off the thread that the Rufus scheduler is running under then Dashing dies. So I had to add the following to my httpd.conf to make it function properly:

RailsAppSpawnerIdleTime 0

PassengerMinInstances 1

This basically prevents Passenger from killing the scheduler thread. So far, so good. I can pull up the dashboard on multiple browsers simultaneously and she doesn't die now after a few minutes. 

I don't have a service that's going to be hit by a large number of users. So buyer beware. This works for me but it may or may not work for you.