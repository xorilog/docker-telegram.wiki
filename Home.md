Welcome to the docker-telegram wiki!

The doc says the error

### QXcbConnection: Could not connect to display unix:0
can be solved with

xhost +

In fact the more restrictive

xhost +local:docker

is enough

