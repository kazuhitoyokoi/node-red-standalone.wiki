# Requirements in standalone Node-RED

## Summary

The standalone Node-RED is a desktop version of Node-RED which includes Node-RED, Node.js, nodes and browser engine using Chromium.

<img src="standalone_nodered.png" width="500px">

*Screenshot of the standalone Node-RED*

It can be installed as a general application like VS code.
And it is also suitable for offline use cases because it contains all necessary components to execute Node-RED.
This document describes the main use cases and requirements.

## Author

 - @kazuhitoyokoi

## Use cases and requirements

<img src="usecases.png" width="500px">

*Diagram of use cases*

### Use case 1: Standalone application for flow development
In use case 1, users use Node-RED as a desktop application like VS Code.
With the Node-RED installer, it will be easy for users to set up the Node-RED environment.
Especially, the targets are users who have no CLI skills to install Node-RED using commands like `npm install`.

#### Requirements
 - Disabling browser access in desktop application mode

   Users use Node-RED inside the desktop application window.
   Therefore, the flow editor endpoint should be disabled to avoid browser access from other computers.

 - Installer

   To set up the Node-RED environment easily, the Node-RED installer will be provided.
   When users want to grade the standalone Node-RED to the newer version manually, the installer can overwrite the current version. The version-down will also be supported by the previous version of the installer.

 - Automated version-up

   In addition to manual updating by the installer, the automated version-up will be supported.
   After releasing the new version of the standalone Node-RED, each standalone Node-RED notifies the update and users can install it by just clicking the update button.
  
 - Node installation

   As same as original Node-RED, user can install nodes from user settings on the standalone Node-RED.
   If the installer prepares npm command (or standalone Node-RED uses npm module in dependencies), users can reduce procedures to install the npm command.

 - Projects feature as default

   The standalone Node-RED behaves as IDE application like VS Code or Eclipse.
   Therefore, users may want to switch multiple projects for various environments on their single computer.
   Additionally, they need git functionality as default to proceed with team development or backup their flows.

 - Dark mode CSS

   The dark mode CSS, `node-red-contrib-theme-midnight-red` is available from npm.
   It is a good opportunity to use this CSS because the standalone Node-RED can obtain dark mode settings from the OS directly and switch the modes.

 - Windows and macOS support

   As of March 2020, the Windows share is 89% and macOS share is 9% in the desktop environments according to [NetMarketShare](https://netmarketshare.com/operating-system-market-share.aspx?options=%7B%22filter%22%3A%7B%22%24and%22%3A%5B%7B%22deviceType%22%3A%7B%22%24in%22%3A%5B%22Desktop%2Flaptop%22%5D%7D%7D%5D%7D%2C%22dateLabel%22%3A%22Custom%22%2C%22attributes%22%3A%22share%22%2C%22group%22%3A%22platform%22%2C%22sort%22%3A%7B%22share%22%3A-1%7D%2C%22id%22%3A%22platformsDesktop%22%2C%22dateInterval%22%3A%22Monthly%22%2C%22dateStart%22%3A%222020-03%22%2C%22dateEnd%22%3A%222020-03%22%2C%22segments%22%3A%22-1000%22%7D) research.
   When both OSs are supported, the standalone Node-RED can run on 98% user environments in total.

### Use case 2: Edge gateway tool to handle sensor data
In use case 2, the standalone Node-RED is used as an edge gateway in the edge environment like a factory or car equipment.
Using Node-RED, the gateway collects sensor data and visualizes them to understand what's happened on the edge side.
As needed, the Node-RED analyzes the data with edge processors or sends the data to cloud databases to obtain more insightful results over many edge gateways.

#### Requirements
 - Collecting sensor data

   When we use the container version of Node-RED on the edge side, we tend to encounter difficulties to connect sensors because docker settings are required to point devices.
   To solve the situation, the standalone Node-RED directly connects serial ports, GPIO, camera or microphone to collect data.

 - Database

   To store sensor data, some database nodes are bundled as default.
   Above all, SQLite node is the most suitable for the local environment because it can run without the database server.

 - Image and audio data handling

   To handle image data in the video as a sensor use case, nodes that upload, visualize and analyze them are supported.
   For audio data, nodes that upload and play them are included.

 - Disabling version up

   Some users may want to make running Node-RED stable in edge environments to avoid risks of changing code except critical bugs.
   For this situation, the standalone Node-RED supports no- version-up option to stop the version-up process.

 - Raspbian support

   Current Raspian OS includes Node-RED but the standalone Node-RED supports Raspbian on behalf of Linux for ARMv7 CPU.
   If the standalone Node-RED is able to be executed on ARMv7 CPU, it will be runnable on various ARM-based IoT gateways.

### Use case 3: Dashboard portable app
In use case 3, the standalone Node-RED runs as a dashboard application.
The application supports Kiosk mode with a full screen to provide UI for users. 
To distribute the application easily via USB drive or application stores, the application can be a single exe file.

#### Requirements
 - Dashboard nodes
 
   To use dashboard UI, dashboard nodes are included as default.
   Some UI nodes and world map nodes can be bundled to provide various components for the dashboard.

 - Blocking power-saving mode

   In terms of controller UI to handle and monitor devices, the dashboard always needs to be displayed for users.
   To avoid the black screen in the power-saving mode, the standalone Node-RED disables this mode.

 - Disable flow editor

   For the case when flow developers and dashboard users are different, the standalone Node-RED can disable the endpoint of the flow editor.
   In this case, users can see the dashboard UI only inside the application window.

 - Single exe file

   The single exe file including Node-RED, nodes, Node.js and Chromium is useful to make it portable.
   To store data, the original Node-RED uses `.node-red` directory under the home directory as the default.
   The normal standalone Node-RED uses the same home directory.
   On the other hand, portable standalone Node-RED should use the same directory as an exe file because a portable application will be carried using a USB drive.
   These cases are specified in the building process.

### Use case 4: BaaS which provide REST API
In use case 4, the standalone Node-RED is for server-side applications.
Especially, it is used for BaaS for REST API.
It aims to handle the server as the same process as possible.
To realize it, the standalone Node-RED supports auto startup, logging, and other functionalities.

#### Requirements
 - System tray icon without window

   In the case of server mode, the standalone Node-RED doesn't have a window on the desktop.
   Instead of that, the system tray has a Node-RED icon like the tray icon of Apache HTTP Server. 
   From the system tray, administrators can see the Node-RED process and execute some events (e.g. an event to open flow editor using system default browser) from the menu.

 - Auto startup

   After the server machine is booted, the standalone Node-RED is also started automatically.
   Ideally, the standalone Node-RED behaves as a daemon process on the server.

 - Multi-process
 
   To accommodate a lot of Node-RED processes that run on a single server in the Docker case, the administrator allocates appropriate port numbers and user directory to use different containers.
   To realize the same usage as Docker container, the standalone Node-RED requires options to change port numbers and user directories.

 - Logging

   If the standalone Node-RED was crashed suddenly, the user needs to check log files to understand the reason for the crash.
   To support this case, the standalone Node-RED outputs the log data with metrics and audit options to system log directories with log rotating style.
   The crash report of application is also useful to understand the reason for the crash by the standalone Node-RED distributors.

 - REST API specification

   It is necessary for REST API users to understand what REST API has been provided and how to access the REST API.
   To obtain specifications of the backend API, the node, `node-red-node-swagger` is supported.

 - Ubuntu and RHEL support

   As a free Linux OS, Ubuntu is the most major in terms of market share. And RHEL is suitable for production use.
   For server mode of standalone Node-RED, both Linux OSs are required.

### Build
To customize the standalone Node-RED based on the above use cases, distributors are able to build the original version of the standalone Node-RED after modifying the source code which is cloned from the git repository.

#### Requirements
 - Package including flow, settings.js file, and nodes

   Built artifact includes nodes, default flows and default settings.js file which was specified in the build process.
   When the standalone Node-RED starts for the first time in case of no `.node-red` directory inside the user home path, the directory is created and both default flows and settings.js are saved in the created directory.
   Thanks to the above handling, the user can see the default flow on the flow editor.
   After modifying the flow and clicking the deploy button, the default flow is overwritten by the modified flow.
   In Kiosk mode, the dashboard is started using default flow which defined dashboard flow. 
   After the first execution, users can edit the settings.js file as usual.
   Because nodes are specified in the dependency of the package.json, there's no need to copy them to the `.node-red` directory in the process.

 - Packaging for distributing
 
   In the packaging process, the distributor can specify the type of artifacts. For example, installer, single exe file, dmg package, deb package, and rpm package.
   In the future, the deb and rpm package can be used to update the distributed Node-RED environment when applying OS security patches.

## History
  - 2020-04-17 - Initial document
