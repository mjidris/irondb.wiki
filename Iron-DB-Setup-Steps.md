## Iron DB Setup Steps
 
1. Clone repo onto your local system by typing the following into terminal `git clone https://github.com/mjidris/irondb.git` 
2. Install **Docker** Community Edition from https://docs.docker.com/v17.12/install/
3. Download **Node** from https://nodejs.org/en The download will include **NPM**.
4. Install **Gulp** with `npm install gulp-cli -g`
5. Run the Docker application, you can confirm it is running by typing `docker info` or `docker version` into terminal.
6. Change into the root directory of the project folder and enter `./iron.sh -i` to install all the docker images. This may take a while. You can verify all your images were installed by typing `docker images` into your terminal.


7. Run the images with `./iron.sh -l`

8. Open a web browser and navigate to http://localhost:3001 to view the website.
 
9. Shutdown all the images with `.iron/sh -s`
 
**Note:** I setup the system on a mac using terminal. These steps should work with any bash terminal on linux. For windows command line will not be able to run the iron.sh shell script. You may be able to get it to run in powershell though.
