# Creating a new CFML application

***

You do not need to create a specific CFML/ColdFusion application in order to use the features of this plugin.
Any file that has a .CFM, .CFC, .CFS or .CFML extension will automatically enable all the features.  You can clone
an existing repository or create an Empty Project and everything will still work the same.

If you are starting a new CFML project from scratch, it is recommended to use the New Application wizard.  This will
template out your application.cfc, setup a base directory structure and enable features like Docker or Database
integration

### Creating an application using the New Project Wizard
***

<img width="600" alt="Wiki-NewApp-SelectProject" src="https://github.com/user-attachments/assets/a48513dc-7dad-4d94-8bf6-a26a0850eb0f" />

1. Launch IntelliJ IDEA (make sure the plugin is already installed)
2. On the welcome screen, click on the New Project... button.
3. Select ColdFusion Application from the selection on the left.
   1. Name - This is the name that IntelliJ will call your project.  It is not included your final project or 
source code
   2. Location - This is where your project folder will be located.  This will include all of your project files 
(including your .git and other metadata folders), so it is not recommended that lives within your web or applicaiton
server root.
   3. Create Git repository - Do you want the IDE to auto-setup a base GIT repository for you.  You can always add the
git metadata later.
   4. Application Name - This is the name of your CFML application.  This *is* included in your source code and can be
found in the application.cfc later on.
   5. Lucee Version - The version of the Lucee runtime to target.
   6. Docker-Enabled Project - Should the setup wizard build a Dockerfile and docker-compose.yml file for you.  You can
add these files later, and if you do select this, you can easily remove them.
   7. Include Database Server - If you selected that you want this project to be docker-enabled, you can include the
docker compose components to include a database server.  This option will also add items within your application.cfc 
as well as create other supporting files to support a database within the project.
   8. Database Type - Which database flavor do you wish to use for this project. Options include MySQL, MariaDB, 
Postgres and Microsoft SQL.
   9. Include Reverse Proxy - Do you want an http/https reverse proxy included in the project.  This will setup the
configuration and metadata for Traefik.
4. Click Next to create the project.  