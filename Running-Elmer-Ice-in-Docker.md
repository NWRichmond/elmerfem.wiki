A Docker image is available on [Docker Hub](https://hub.docker.com/r/nwrichmond/elmerice/) and is intended to be a turnkey solution to running Elmer/Ice in a basic Ubuntu Linux environment. Docker is available for [Windows](https://www.docker.com/products/docker-desktop), [Mac](https://www.docker.com/products/docker-desktop), and Linux (e.g., [Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)).

To download the Elmer/Ice image, issue the command:

**```docker pull nwrichmond/elmerice```**

To run the Elmer/Ice container with a shared volume (a directory shared by the container and your local machine), issue the following command from the directory you wish to share with the Elmer\Ice container:

( Mac and Linux users)

**```docker run -v $(pwd):/home/glacier/shared_directory -it --name=elmerice_instance nwrichmond/elmerice```**

( Windows Users: same as above, except replace ```$(pwd)``` with ```${pwd}``` )

Note that the container starts in **```/home/glacier```** , so use **```cd shared_directory```** or **```cd /home/glacier/shared_directory```** to navigate to the directory which can be used to pass data back and forth between the container and your local machine.

The elmerice image runs with the user "glacier" with sudo privileges (no password required). To install new packages (for example, gmsh and octave), you can use the command:

**```sudo apt update && sudo apt install -y gmsh octave```**
***