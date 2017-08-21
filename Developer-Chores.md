Collection of a few reminders how to do different things during development and deployment.

# New release

1. Create a [new release](https://github.com/moltob/pybizwiz/releases/new) tag via Github.

Travis will then test & build that tag and upon succeess upload it to dockerhub, from where it then can be installed on the target environment.