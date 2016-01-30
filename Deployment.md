# Deployment
To deploy the site, there are some steps that needs to be taken. Here is a list of those items:

1. Clone the repository from Github
2. Build the project on the server
3. Unzip the built version (ignore this step if you use the --directory option in step 2)
4. npm install
5. Setup the settings and bring the scripts (may need some enhancements)
6. Start the project

## 1. Clone from repository
In order to clone the repository, you need to first log into the machine that the program is going to be hosted. You can SSH into the machine using the credentials provided. You will have to use the Root user for this step (probably).
After you are logged in to the machine, change directory to
`/var/www/vhosts/ourladyofbethlehem.org/httpdocs/enrollment_application`. In this directory, there is a script -- `getLatestFromGithub` -- that clones the newest version of the code from Github repository (from a branch called 'Production') into a directory labeled with the date. If this process goes smoothly, you will have a new directory that is named with the following format: `%Y%m%d%H%M%S`. For example, if the date is Jan 29, 2016 and it is 3:30:45pm, the directory name will be `20130129153045`. This directory would contain all the code that is required to for the project.

## 2. Build
After you have successfully downloaded the project into the server, you can start the build process. You can do so by first changing directory into the newly downloaded directory (for example, the 20130129153045 directory) and then executing the following command.
`meteor build bin`
You can optionally use the `--directory` option so you can skip the unzipping part.
if the build is complete, you will have a new directory named `bin` where you will have a zipped file (unless you use the `--directory` option).

## 3. Unzipping the Build Directory (SKIP IF YOU USED `--directory` IN STEP 2)
When you have the built version of the code in a zipped format inside the `bin` directory, all you need to do is to unzip the file to be able to use it. You can use the following command to unzip the file:
`tar -zxvf 20130129153045.tar.gz` (replace 20130129153045 with your file name)
When execution of this command is done, you will have a new directory called `bundle` where the real executable code exists.

## 4. NPM Install
Now that we have the executable code, we need to install it. Since meteor will create its executable code versions as a node program, you can install them using the `npm`. First change directory into `bundle/program/server` and the execute `npm install`.

## 5. Setup the `Settings.json` and the Start Script
In this step, we are going to bring all the necessary files to be able to run the program on the server. One of those files is the settings file for meteor. This file is located in the downloaded code from github (located `/var/www/vhosts/ourladyofbethlehem.org/httpdocs/enrollment_application/<SOME_DATE>/settings/production`) and needs to be copied to in the `bundle` directory. You can do so using this command (executed from the `bundle` directory):
`cp ../../settings/production/settings.json .`
This command, will copy the `settings.json` into the bundle directory. You will also need another script called `start` that would help you start the program. The start script is located in the `enrollment_application` directory (cp `/var/www/vhosts/ourladyofbethlehem.org/httpdocs/enrollment_application/start .`)

## 6. Start the Site
It's finally time to start the application. We are currently using a service called `forever` to run the `main.js` script for a long period of time. The actual command is written in the start script. You can simply run the `start` script.
`bash start`
This command, will start the `main.js` program on the port `3000` where we have previously setup a proxy server that would correctly reroute the application. This way the client, does not need to put the port number in the address bar to access the site (just because that would be ridiculous). Once that command is ran, you can check the site at `www.ourladyofbethlehem.org/waitlistapp`

For testing purposes, you can pass the port number to the `start` script and it will start the application on that port. It's worth noting that all the running sites (on different ports) will be sharing the same database (MongoDB). To check and see what all the forever is running, you can use the `forever list` command and see how many instances of the main.js is it running. You can stop particular processes running on forever using the `forever stop <UID>`

