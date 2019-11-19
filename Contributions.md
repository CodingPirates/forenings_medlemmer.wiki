## Contributing 
You are more than welcome to contribute to the system, this guide gives you a 
quick setup for how to create a local development setup and creating a pull request. 

## Setup guide 
The system uses docker and thus you must have [docker-compose][docker-guide] installed.
If you use Ubuntu 18.04 (LTS), you can use [this guide][docker-ubuntu-guide] to set up Docker. 
Once docker is installed fork this repo and clone your own repo to your machine. 
The file [.env.example][env-file] contains all configuration variables, you must 
copy the file to `.env`. The values in the example file are suitable for development purposes 
as is, but you can change port, password, etc to your preference. 


```bash
$ git clone link_to_your_fork
$ cd forenings_medlemmer
$ cp .env.examle .env
# Open .env in your editor of choice and fill it out
$ docker-compose up
```

To create a user for the admin interface run the command
```bash
$ docker-compose run web ./manage.py createsuperuser
```

Once you have implemented your contribution create a pull request, 
the pull request will automatically have [circleCI][circleCI-link] run tests against it. 
Once all tests pass it will be deployed to a temporary heroku instance with the url 
`https://medlemssystem-staging-pr-(#pr_number).herokuapp.com`. 


## Communication 
You can either pick a card from the [project page][project-link], assign yourself and ask for 
help. You are also more than welcome in our slack where we havde the channel #medlemssystem_dev, 
join our [slack here][slackInvite]. You'll be invited shortly after you have requested access to Slack.

[env-file]: https://github.com/Rotendahl/forenings_medlemmer/blob/master/.env.example
[docker-guide]: https://docs.docker.com/compose/install/
[docker-ubuntu-guide]: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
[circleCI-link]: https://circleci.com/gh/Rotendahl/workflows/forenings_medlemmer
[project-link]: https://github.com/CodingPirates/forenings_medlemmer/projects/2
[slackInvite]: https://slackinvite.codingpirates.dk