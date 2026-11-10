Debugging applications with the IntelliLucee plugin requires a DAP connection to your code.  The DAP connection is available only within Lucee based engines and BoxLang based engines.  BoxLang requires that you enable debugging mode in the Commandbox configuration, and Lucee requires that you install the Debugger Extension and configure a few items.

Instructions below on how to setup Lucee 7+ engines running both within Docker and on a raw OS:

## Setup

### Lucee 7 on Docker
1. Add the [Lucee Debugger Extension ](https://download.lucee.org/extension.cfm?groupId=org.lucee&artifactId=debugger-extension) to your environment.  This is typically done by adding the following environment variable to your `Dockerfile`.     `ENV LUCEE_EXTENSIONS="org.lucee:debugger-extension:3.0.0.8"`
2. Configure the Extension's `LUCEE_DAP_SECRET`, `LUCEE_DAP_PORT`, `LUCEE_DAP_HOST` variables within your `Dockerfile`.  For Docker deployments, `LUCEE_DAP_HOST` must be set to `0.0.0.0`

```
ENV LUCEE_DAP_SECRET=secret
ENV LUCEE_DAP_PORT=10000
ENV LUCEE_DAP_HOST=0.0.0.0
```

<img width="350" alt="image" src="https://github.com/user-attachments/assets/36b53bf6-b175-4b33-81d8-2900a5a031eb" />

3. Expose your DAP port to your Docker host.  This is usually done via the `docker-compose.yml` file.  Within the Lucee service, add the following lines:

```
    ports:
      - "10000:10000"
```

4. Rebuild and restart your Docker container to pick up the new environment variables.
5. Within the IDE, Click on the `Run`, then `Edit Configurations...` to open the Run/Debug Configurations dialog box.
6. Click the [+] and select Lucee Debugger Extension from the list.
7. Fill out the host, port and DAP secret.  DAP Secret is the secret above, and the port number should match the port.  The host would refer to where you exposed the port, usually `localhost` or `127.0.0.1`.
8. Fill out the path mappings.  Point the IDE path to the root of your web project.  Point the Server Path to where the file resides in the Docker container.  If you are using the official Lucee Docker images, this would typically be `/var/www/`.   Essentially, index.cfm on one side needs to match index.cfm on the other side.
9. Click on Debug... to launch the debugger.  If your machine can talk to the remote DAP server, you should see the DAP console show up.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6a9a12b6-2ef3-435f-b3fa-2135b154c9fc" />

### Lucee 7 on OS Installs
1. Add the [Lucee Debugger Extension](https://download.lucee.org/extension.cfm?groupId=org.lucee&artifactId=debugger-extension) to your environment.  Most likely you will do this by logging into the Lucee Administrator, and adding the extension from the official list.
2. Configure the Extension's `LUCEE_DAP_SECRET`, `LUCEE_DAP_PORT`, `LUCEE_DAP_HOST` variables.  This is typically done from the command line (batch files, bash script, etc), or the OS's environment variable configuration. 
3. Restart Lucee to pick up the environment variables. 
4. Within the IDE, Click on the `Run`, then `Edit Configurations...` to open the Run/Debug Configurations dialog box.
5. Click the [+] and select Lucee Debugger Extension from the list.
6. Fill out the host, port and DAP secret.  DAP Secret is the secret above, and the port number should match the port.  The host would refer to where you exposed the port, usually `localhost` or `127.0.0.1`.
7. Fill out the path mappings.  Point the IDE path to the root of your web project.  Point the Server Path to where the file resides in the Docker container.  If you are using the official Lucee Docker images, this would typically be `/var/www/`.   Essentially, index.cfm on one side needs to match index.cfm on the other side.
8. Click on Debug... to launch the debugger.  If your machine can talk to the remote DAP server, you should see the DAP console show up.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6a9a12b6-2ef3-435f-b3fa-2135b154c9fc" />

## Usage

Most of the debugger activities will occur in the Debug tab, usually located on the bottom of your IDE.  When the Debugger extension connects, the Console tab should pop up and report back the Extension version number and the version of Lucee.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f3761cf0-faca-4547-9d4c-a942fb4fcc21" />

### Console
The console view will report back communication between the IDE and the debugger extension.  If DAP Debugging is enabled, it will report back when new breakpoints are set (and the file name/line number), as well as other useful information. 

Any errors produced by the application (things normally shown in the exceptions.log) will automatically be shown in the Debug Console.

### Threads and Variables
The threads and variables view will show the current paused threads (threads that reached a breakpoint or a stop state), variables that exist in that thread at the current state, and the ability to view and manipulate the variables.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/258e4529-d6ce-4fa7-88e2-9e74e0ed8370" />

When a thread is stopped, all the variables will be populated along the right pane.  You can add additional variable watches along the top of the variable view (things like `x + 2`).   

When the thread is stopped, you can click the icons along the top of the thread list to control the flow of the application.  The Resume button will continue the processing as if the breakpoint wasn't hit.  Step Over will stop at the next line, but NOT jump into any functions that may be called in that line.  Step Into will continue to the next execution point, jumping INTO a function that may be called. Step Out will exit any current functions to the previously called function.

### Setting Breakpoints
To set a breakpoint within a page or script, click on the gutter to the left of the code in the IDE, but to the right of the line number.  The line number will turn into a red dot and the breakpoint line will be highlighted red.  If you have the debugger extension in debug mode, the console will show that the debugger breakpoint was set.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a17e70b2-0ff0-40b4-826f-fdba302e4058" />

When the breakpoint is hit on a page execution, the Threads and Variables tab should pop up, showing the current thread.  If you are calling the page in the web browser, it may look like the page load either became stuck or failed.  If you do not continue execution before the thread buffer times out (default: 50 seconds),  the page in the browser may not re-attach to the thread, but the thread will continue to execute in the background. 