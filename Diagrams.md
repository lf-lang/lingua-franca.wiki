To be able to render diagrams in the Lingua Franca Eclipse runtime, some Eclipse plugins are required. You can install these in the regular Eclipse editor; the LF runtime will inherit them.

* Go to `Help -> Install New Software -> Add Update Site`
* Add [http://rtsys.informatik.uni-kiel.de/~kieler/updatesite/](http://rtsys.informatik.uni-kiel.de/~kieler/updatesite/)
* Install: `Kieler Lightweight Diagrams Generic View`, `Kieler Lightweight Diagrams Runtime`, and `Kieler Vector Graphics Export`. For debugging purposes, it may also be useful to install the respective source packages, which are also available through the Kieler update site.

Now, start the LF Eclipse runtime as you normally would, open an `.lf` file and (next to the Console) click on the Diagram tab. A graphical rendering of the LF source should appear.