# Running a local copy

1. [Prerequisites](https://github.com/VikopAppCreatingTeam/vi-organizer/wiki/Running-a-local-copy#prerequisites)
2. [Installation](https://github.com/VikopAppCreatingTeam/vi-organizer/wiki/Running-a-local-copy#installataion)
3. [Opening project](https://github.com/VikopAppCreatingTeam/vi-organizer/wiki/Running-a-local-copy#opening-project)
4. [Deployment](https://github.com/VikopAppCreatingTeam/vi-organizer/wiki/Running-a-local-copy#deployment)
5. [Common bugs](https://github.com/VikopAppCreatingTeam/vi-organizer/wiki/Running-a-local-copy#common-bugs)



### Prerequisites

* some kind of **IDE** (we will use Intellij IDEA here),
* **MongoDB**, [[how to]](https://docs.mongodb.com/manual/administration/install-community/)
* **npm**, [[how to]](https://blog.npmjs.org/post/85484771375/how-to-install-npm)
* **git** [[how to]](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### Installataion

1. Go to directory where you want the project folder to be placed.
2. In terminal, type in following commands:

```shell
git clone https://github.com/VikopAppCreatingTeam/vi-organizer.git
cd ./vi-organizer/src/main/ui
npm install
```
### Opening project

* #### File >> Open >> Select `vi-organizer` directory

Make sure to enable annotation processing:
![](https://s1.gifyu.com/images/deepin-screen-recorder_sun-awt-X11-XDialogPeer_20180915094725.gif)



### Deployment

1. Run MongoDB (
[Windows](https://docs.mongodb.com/v3.2/tutorial/install-mongodb-on-windows/#run-mongodb-community-edition) 
/ [OS X](https://docs.mongodb.com/v3.2/tutorial/install-mongodb-on-os-x/#run-mongodb)
/ Linux: `sudo mongod`)
2. Just run both configurations that are present (`VIORGANIZERAPPLICATION` and `start`) using [run/debug configurations](https://www.jetbrains.com/help/idea/creating-and-editing-run-debug-configurations.html)

_If you are deploying project for the first time, you have to go to the [package.json](https://github.com/VikopAppCreatingTeam/vi-organizer/blob/develop/src/main/ui/angular.json) file and press the green arrow button next to the line with **start** script label which will save run configuration._

![](https://s1.gifyu.com/images/image9bed5633b37db30e.png)

### Common bugs:

1. When running MongoDB in Linux:

> exception in initAndListen: NonExistentPath: Data directory /data/db not found., terminating

Solution: in terminal, type in `sudo mkdir -p /data/db`