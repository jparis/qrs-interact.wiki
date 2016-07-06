The following guide is for those who have never written a Node.js service. It will go through everything you need to both install node, and get an environment up and running.

To make things easier, there is an assumption that you will have a Qlik Sense Server deployment installed and running on the machine you are trying to do Node.js development on. If this is the case, you do not need to install Node.js onto the machine because it comes packaged with the Qlik Sense Server installation. If you are *not* running on a machine with Qlik Sense Server installed, you can install Node.js [**here**](https://nodejs.org/).


####Development Environment####
Before we get started, you will need a development environment where you can write your code. [**Visual Studio Code**](https://code.visualstudio.com/) is a great open-sourced option that can also debug Node.js code. You can download and install this before you continue.


####NPM####
If you have Qlik Sense Server installed, which means you did *not* download the Node.js standalone installer, you will need to download and install NPM. If you have already ran the Node.js installer, you can skip this step.

First, you must find the latest version of NPM which you can find [**here**](https://github.com/npm/npm/releases). The release tagged `Latest release` with a green tag is the version you want. Scroll down to `Downloads` and click on `Source code (zip)`.