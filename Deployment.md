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
After you are logged in to the machine, change directory to /var/www/vhosts/ourladyofbethlehem.org/httpdocs/enrollment_application. In this directory, there is a script that clones the newest version of the code from Github repository (from a branch called 'Production') into a directory labeled with the date. If this process goes smoothly, you will have a new directory that is named with the following format: %Y%m%d%H%M%S. For example, if the date is Jan 29, 2016