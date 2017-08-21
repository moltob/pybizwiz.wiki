Collection of a few reminders how to do different things during development and deployment.

# New release

Create a [new release](https://github.com/moltob/pybizwiz/releases/new) tag via Github.

Travis will then test & build that tag and upon success upload it to [dockerhub](https://hub.docker.com/r/mpagel/bizwiz/), from where it then can be installed on the target environment.

# Local creation and test of Docker container

Starting in the Windows development environment:

    > vagrant up
    > vagrant ssh

Then, at the Linux prompt:

    $ bin/deploy.sh  # clones repo to subfolder and builds docker image
    $ bin/docker-run <name>  # runs the new image as container

Finally, you can connect a shell to the running container:

    $ sudo docker ps -a

Find the `<name>` of the running container. Then:

    $ sudo docker exec -ti <name> sh
