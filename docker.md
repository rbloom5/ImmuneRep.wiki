## Get Docker Running
### Mac
Install docker and boot2docker. boot2docker allows you to run a lightweight linux VM on a Mac.   
    `brew install docker`  
    `brew install boot2docker`  
 ***Update on this, I actually had better luck downloading boot2docker from here: https://github.com/boot2docker/osx-installer/releases/tag/v1.3.2, with the default homebrew installation I was missing a lot of dependencies for some reason..**** -Ryan

Initialize and start a vm using boot2docker.  
    `boot2docker init`  
    `boot2docker up`  
After the `init`, it will give you information about public and private keys. After `up`, it will ask you to run a few `export` commands in the terminal. Do it.

Now you're running docker in a linux VM on your Mac!

### Linux  
`sudo apt-get install docker.io`

## Pull Required Docker Images
I've created an image that has all the vdj processing software installed on it. Add it to your local images.  
    `docker pull rzeller/vdj-process`  


## Process Data
Now you can create a docker container that performs vdj processing. This is the command:  
`docker run -d -v <host-data-directory>:/home/data/ rzeller/vdj-process /home/vdjfasta/bin/fasta-vdj-pipeline.pl --file=/home/data/<file-to-process> --verbose=1`  
I'll walk you through each part so you know how to use it.

`docker run` is for running a command in a new container.

The '-d' option daemonizes the process so it will run in the background.

`-v <host-data-directory>:/home/data/` mounts a volume on the host to the container. In other words, it makes it so the container can access a directory on the host through the container's file structure. The `-v` option is for mounting volumes. `<host-data-directory>` should be replaced with the path for the directory where data is stored on the host computer (your computer or AWS instance), for me that's `/Users/Robby/Documents/Factor14/ImmuneRepertoire/data/`. The local directory `home/data/` is where the volume will appear within the container.

`rzeller/vdj-process` is the name of the image that the container is created from. This specific image has all the vdj processing software on it (vjdfasta, hmmer, ncbi-blast).

After that is the command that we want the container to execute `/home/vdjfasta/bin/fasta-vdj-pipeline.pl --file=/home/data/<file-to-process> --verbose=1`. This is the vdjfasta processing pipeline using the verbose option, but you can run any command that the container can run.



