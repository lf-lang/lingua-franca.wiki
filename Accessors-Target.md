# Accessors Target

The accessors target is designed for internet-of-things applications. Reactions are written in JavaScript and applications run in Node.js.

Applications can also be run in [CapeCode](https://capecode.org) (**FIXME:** add documentation for doing that).

## Getting Started with Node

- [Install Node.js](https://nodejs.org/en/download/), which  installs the `node` and `npm` (node package manager) executables.

- *Optional*: Update `npm`, to the most recent version.  Typically, this is done with

  ```
  sudo npm install npm -g
  ```

  See [Installing Node](https://docs.npmjs.com/getting-started/installing-node) for details.

- Create a directory in which you would like to work, e.g.

  ```
  mkdir ~/node
  cd ~/node
  ```

  **Do not put this directory inside the Lingua Franca directory tree** because the Node modules you are about to install will confuse the build system in Lingua Franca. Change to your new directory.

- Install the Node Accessor Host module:

  ```
  npm install @terraswarm/accessors
  ```

## Creating a Project

To create project in the Lingua Franca IDE, open Eclipse and your Lingua Franca project (see [Eclipse Instructions](Downloading-and-Building#eclipse-instructions). Right click on the first project in the PackageExplorer, `org.icyphy.linguafranca` and select Run As->Eclipse Application. A new Eclipse opens.

- Create a General project: File->New-Project, then Project->General. Unselect `Use default location` and browse to the `~/node` directory that you created above. **Do not create a Java project, because it will get confused by the node_modules directory.**

- Create a `src` directory: File->New->Folder.

- Create a `HelloWorld.lf` file in the `src` directory: File->New->File.

- **Important:** When asked if you want to convert to xtext project, answer **yes**.

- Enter into this file the following minimal JavaScript reactor:

  ```
  target Accessors;
  reactor Main {
      timer t;
      reaction(t) {=
          console.log("Hello World");
      =}
  }
  ```

- Save the file. A `src-gen` folder should have appeared next to your `src` folder containing a generated file `HelloWorld.js` and supporting files.

- Run the generated code:

  ```
  cd ~/node/src-gen
  node HelloWorld.js -timeout 0
  ```

## Browsing and Running the Tests

A number of test reactors are included in the Lingua Franca repository. Unfortunately, because Eclipse and npm do not get along very well, you cannot run these tests within the Lingua Franca directory tree (or at least we have not figured out a clean way to do that). To browse and run them, you can copy them into the project you created above.  Assuming that your clone of the Lingua Franca repository is in ~/git/lingua-franca and your project is ~/node, do this:

```
  cp ~/git/lingua-franca/xtext/org.icyphy.linguafranca/src/test/src/Accessors/*.lf ~/node/src
```
Then, in Eclipse, right click on the project and select Refresh. The test reactors are now in your project. You can browse them and run them in a manner similar to what you did with HelloWorld above.

## Using the Accessors Library

The [Accessors Project](https://accessors.org) includes a significant [library](https://ptolemy.berkeley.edu/accessors/library/index.html) of components (called "accessors") that can be used directly in Lingua Franca by importing them and then instantiating them as reactors. Many of these accessors themselves require **modules**, and not all of those modules have (yet) implementations compatible with Node.js. **FIXME:** Create a directory of compatible accessors that have been tested in Node.js. To set up to use these accessors, first install those modules that do have Node.js implementations:

- Change into the directory in which you are working:

  ```
  cd ~/node
  ```

- Install various modules used by various accessors in the library:

  ```
  npm install @accessors-modules/text-display
  ```

  **FIXME**: The following remain to be checked on Node.js:

  ```
    npm install @accessors-modules/http-client
    npm install @accessors-modules/cameras
    npm install @accessors-modules/image-display
    npm install @accessors-modules/udp-socket
    npm install @accessors-modules/discovery
    npm install @accessors-modules/serial
    npm install @accessors-modules/socket
    npm install @accessors-modules/http-server
    npm install @accessors-modules/web-socket-client
    npm install @accessors-modules/web-socket-server
  ```

  **FIXME**: All of the above that have been verified should be included as dependencies (as @accessors-modules/local-storage is) by editing the package.json file in accessors/web, and then [re-publishing the node modules](https://wiki.eecs.berkeley.edu/accessors/Main/NPMUpload)

  **FIXME**: Some modules have no npm version yet (volunteers to create these?): user-interface, computer-vision, face-detector, mqtt, speech-recognition, wifi-scanner, iot-auth, geolocation.

- Create a `.js` file such as `test.js` with the following contents:

  ```
  var accessors = require('@terraswarm/accessors');
  var accessor = accessors.instantiate("myAccessor", "test/auto/RampJSDisplay");
  accessor.initialize();
  ```

  **FIXME:** This functionality should be created in LF-generated .js files whenever there is a  Main reactor in the file.

- In the shell, invoke `node` on that file:

  ```
  node accessors.js
  
  ```

  The output should look something like this:

  ```
    Reading accessor at: /tmp/accessors/node_modules/@terraswarm/accessors/test/auto/RampJSDisplay.js
    Reading accessor at: /tmp/accessors/node_modules/@terraswarm/accessors/test/TestDisplay.js
    Reading accessor at: /tmp/accessors/node_modules/@terraswarm/accessors/test/TestSpontaneous.js
    Instantiated accessor RampJSDisplay with class test/auto/RampJSDisplay
    1
    2
    3
      C-c C-c
    ^CnodeHost.js: About to invoke wrapup().
    nodeHost.js: invoking wrapup() for accessor: myAccessor.TestDisplay
    nodeHost.js: invoking wrapup() for accessor: myAccessor.TestSpontaneous
    nodeHost.js: invoking wrapup() for accessor: JavaScriptRamp
  
  ```

See [more information about the Node accessor host](https://wiki.eecs.berkeley.edu/accessors/Main/NodeHost).