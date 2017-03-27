The following guide is for those who have never written a Node.js service. It will go through everything you need to both install node, and get an environment up and running.

To make things easier, there is an assumption that you will have a Qlik Sense Server deployment installed and running on the machine you are trying to do Node.js development on. If this is the case, you do not need to install Node.js onto the machine because it comes packaged with the Qlik Sense Server installation. If you are *not* running on a machine with Qlik Sense Server installed, you can install Node.js [**here**](https://nodejs.org/).


####Development Environment####  
Before we get started, you will need a development environment where you can write your code. [**Visual Studio Code**](https://code.visualstudio.com/) is a great open-sourced option that can also debug Node.js code. You can download and install this before you continue.


####NPM####  
If you have Qlik Sense Server installed, which means you did *not* download the Node.js standalone installer, you will need to download and install NPM. If you have already ran the Node.js installer, you can skip this step.

First, you must find the latest version of NPM which you can find [**here**](https://github.com/npm/npm/releases). The release tagged `Latest release` with a green tag is the version you want. Scroll down to `Downloads` and click on `Source code (zip)`.

1 - Once you have downloaded the source code, unzip the file and navigate into the `npm-<version>/bin` folder.  
2 - **Copy** the three npm files (`npm`, `npm.cmd`, nad `npm-cli.js`)in to `C:\Program Files\Qlik\Sense\ServiceDispatcher\Node`.  
3 - Create a folder called `node_modules` in `C:\Program Files\Qlik\Sense\ServiceDispatcher\Node`. You will need admin rights to do this.  
4 - Rename the downloaded and extracted `npm-<version>` folder to `npm`, then **move** the entire `npm` folder into `node_modules`. The end results should be: `C:\Program Files\Qlik\Sense\ServiceDispatcher\Node\node_modules\npm\` The npm folder should have all the root files from the downloaded source.  

After this is all done, you will need to add the `Node` folder to your Windows Path.

You can do this by:
- Opening the `Control Panel` and selecting `System`.
- Select the `Advanced system settings` on the left.
- Click the `Environment Variables...` button.
- Under `System Variables`, select `Path`, then click `Edit`.
- Add the following folder location `C:\Program Files\Qlik\Sense\ServiceDispatcher\Node\`. Note that every path in the environment variable should be separated by a single semicolon, so there should be 1 before and 1 after the folder location.

You can test that npm is working but opening a new windows command prompt and typing in `npm` and hitting enter.


####Creating a Node.js module
The easiest way to get started is to create a Node.js module that will keep track of all your settings and dependencies.

You can do this by creating a folder locally where ever you want to store your module.

After you've created the folder, open the command prompt and navigate to your newly created folder.

In the command prompt window, type `npm init`.

This will take you through a series of prompts. The values in `()` are default values, so you can just press `enter` if you want to use them.


####Installing qrs-interact
With the command prompt still open after typing `npm init`, type `npm install --save qrs-interact` then hit `enter`. qrs-interact is now installed!


####Opening Module in VS Code
Once you've installed VS Code, NPM, and created a module, you can now open your module in VS Code. Open the VS Code application, and from the `File` menu, choose `Open Folder`. The folder name will appear on the left with one `package.json` file listed. Beside the folder name, click the icon that looks like a page with a `+` simple, the mouse over should say `New File`. You will need to name the file `index.js`. This is the file where you can start writing code.


####Setting Default Debugger
To set up Node.js debugging, first you must select the `Debug` open on the far left panel *(icon is a circle with a bug inside and a line through it)* in VS Code. At the top left, you will see `Debug`, a play icon, then a dropdown menu that says `No Configuration`. To the right of that, you will also see a gear icon: `Configure or Fix 'launch.json'`. Click the gear icon and select `Node.js` from the `Select Environment` menu. Setting up the debugger is now done, you can select `Explorer` *(first icon on the far left panel)* to view all your files. Open up `index.js` and you are ready to code!