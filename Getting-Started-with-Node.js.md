The following guide is for those who have never written a Node.js service. It will go through everything you need to both install node, and get an environment up and running.

To make things easier, there is an assumption that you will have a Qlik Sense Server deployment installed and running on the machine you are trying to do Node.js development on. If this is the case, you do not need to install Node.js onto the machine because it comes packaged with the Qlik Sense Server installation. If you are *not* running on a machine with Qlik Sense Server installed, you can install Node.js [**here**](https://nodejs.org/).


####Development Environment####
Before we get started, you will need a development environment where you can write your code. [**Visual Studio Code**](https://code.visualstudio.com/) is a great open-sourced option that can also debug Node.js code. You can download and install this before you continue.


####NPM####
If you have Qlik Sense Server installed, which means you did *not* download the Node.js standalone installer, you will need to download and install NPM. If you have already ran the Node.js installer, you can skip this step.

First, you must find the latest version of NPM which you can find [**here**](https://github.com/npm/npm/releases). The release tagged `Latest release` with a green tag is the version you want. Scroll down to `Downloads` and click on `Source code (zip)`.

Once you have downloaded the source code, unzip the file to the location that you want to store node at. For example you might have `C:\tools\npm-<version>`. You will then need to add the binary folder to your Windows PATH.

You can do this by:
- Start the System Control Panel applet (Start - Settings - Control Panel - System).
- Select the Advanced tab.
- Click the Environment Variables button.
- Under System Variables, select Path, then click Edit.
- Add your npm binary folder here (example 'c:\tools\npm-3.10.3\bin'). Note that every path in the environment variable should be seperated by a single semicolon.

You can test that npm is working but opening a new windows command prompt and typing in `npm` and hitting enter.


####Creating a Node.js module
The easiest way to get started is to create a Node.js module that will keep track of all your settings and dependencies.