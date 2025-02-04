Building
---------------
To build and launch the app on connected Ubuntu Touch Focal device :
- Install [clickable](https://github.com/bhdouglass/clickable).
- Clone this repo with it submodules : ```$ git clone --recurse-submodules git@github.com:QRouland/UTPass.git``` or ```$ git clone --recurse-submodules https://github.com/qrouland/UTPass```
- Move to app directory: ```$ cd UTPass```
- Build libs : ```$ clickable build --arch arm64```
- Build & Run the app : ```$ clickable chain```

For more options/details see the [clickable documentation](http://clickable.bhdouglass.com/en/latest/index.html)

Custom clickable command
---------------

-   ```$ clickable script style``` : reformat the code (Required [astyle](https://astyle.sourceforge.net/) & [qmlformat](https://doc.qt.io/qt-6//qtqml-tooling-qmlformat.html) to be installed)

Test
---------------

TODO