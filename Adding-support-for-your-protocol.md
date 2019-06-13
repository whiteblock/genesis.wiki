
# 1. Creating a compatible docker image.
In order to have a fully functional library which is compatible with the Genesis platform. You must first create a docker image.
Be sure to include the following debian dependencies inside the docker image : `iperf3 openssh-server iputils-ping vim tmux software-properties-common`. For more information about docker, click [here](https://docs.docker.com/). 