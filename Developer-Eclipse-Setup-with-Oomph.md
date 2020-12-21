The Eclipse setup with Oomph allows to automatically create a fully configured Eclipse IDE for the development of Lingua Franca.

1. Go to the [Eclipse download site](https://www.eclipse.org/downloads/index.php) (https://www.eclipse.org/downloads/index.php) and download the Eclipse Installer for your platform. The site does not advertise that it ships the Oomph Eclipse Installer but downloading Eclipse with the orange download button will give you the installer.\
You can skip this step if you already have the installer available on your system. 

2. Starting the installer will open a window that looks like this.\
[[img/oomph/simple_view.png | width=450px]]

3. Click the Hamburger button at the top right corner and switch to "Advanced Mode".

4. Oomph now wants you to select the base Eclipse distribution for your development. We recommend to use "Eclipse IDE for Java and DSL Developers". As product version we recommend to use "Latest Release (...)". Since 2020-09, Eclipse requires Java 11+ to run.\
Then press Next to continue with the project section.\
[[img/oomph/product_selection.png | width=550px]]

5. Next, we need to register the Lingua Franca specific setup in Oomph **(only once per installer)**. Click the green Plus button at the top right corner. Select "Github Projects" as catalog and paste the following URL into the "Resource URI" field.\
`https://raw.githubusercontent.com/icyphy/lingua-franca/master/oomph/LinguaFranca.setup`\
Then press OK.

6. Now Oomph lists the Lingua Franca setup in the "<User>" directory of the "Github Projects" catalog. Check the Lingua Franca entry. A new entry for Lingua Franca will appear in the table at the bottom of the window. Once you're done, click Next.\
[[img/oomph/project_selection.png | width=550px]]

7. Now you can further configure where and how your development Eclipse should be created. Check "Show all variables" to enable all possible configuration options. You can hover over the field labels to get a more detailed explanation of their effects.\
- If you already have cloned the LF repository and you want Eclipse to use this location instead of cloning it into the new IDE environment, you should adjust the "Git clone location rule".\
- If you do not have a Github account or an SSH key uploaded to Github, you should adjust the "Lingua Franca Github repository" entry to use https.\
- If the "JRE 11 location" is empty, you need to install and/or locate a JDK that has at least version 11.
[[img/oomph/project_configuration.png | width=550px]]

8. Click Next to get a summary of what will happen during installation. Click Finish to start.

9. Once the basic installation is complete, your new Eclipse will start. At this point, you can safely close the initial Oomph dialog (if not dismissed automatically). You will see a Welcome page that you can close. Shortly after the start an "Eclipse Updater" dialog will pop up. If it does not open automatically, you can click the button with the yellow and blue cycling arrows in the status bar at the bottom. Oomph will perform various operations to configure the Eclipse environment, including the initial code generation for the LF language. This may take some time. Wait until the setup is finished.\
If the setup fails to clone the repository via SHH, you might need to configure the location of your private key in Eclipse. In the Eclipse IDE, click the menu entry Window -> Preferences (on Mac Apple-Menu -> Preferences) and navigate to General -> Network Connections -> SSH2 in the tree view on the left and configure the SSH home directory and key names according to your computer.

10. When the setup dialog is closed, your LF development IDE is ready. Probably, Eclipse is still compiling some code but when this is finished as well, all error markers on the project should have disappeared. Now, you can start a runtime Eclipse to test the actual Lingua Franca end-user IDE. In the toolbar, click on the small arrow next to the green Start button. Either there is already is an entry named "Launch Runtime Eclipse" to start or you click on "Run Configurations...". Expand the "Eclipse Application" entry, select "Launch Runtime Eclipse" and click on "Run" at the bottom. Now an Eclipse starts where you can write LF programs and also get a diagram representation (but you fist need to open the diagram view by clicking on Window -> Show View -> Other and selecting Diagram in the "KIELER Lightweight Diagrams" folder).
