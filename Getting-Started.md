# Getting started -- write your first plugin
This is a brief step-by-step tutorial for getting started with Pidesco by writing a plugin to it.

## Fetch Pidesco components
As a first step you should fetch the Pidesco components from this repository. Each of the following directory contains an Eclipse project:
* `pt.iscte.pidesco` (main component)
* `pt.iscte.pidesco.projectbrowser` (project browser view)
* `pt.iscte.pidesco.javaeditor` (Java editor)

## Write the plugin
1 Create new Plug-in project in Eclipse

![](https://cloud.githubusercontent.com/assets/11671748/10883835/787ba618-816c-11e5-9568-f542ef36c233.png)

2 Add dependencies in MANIFEST.MF view (Dependencies tab)

* `pt.iscte.pidesco`  (main component)
* `org.eclipse.swt` (for graphical interface widgets)

3 Create extension in MANIFEST.MF / plugin.xml view (Extensions tab)

* select extension point pt.iscte.pidesco.view
* set _id_ and _name_ of the view

![](https://cloud.githubusercontent.com/assets/11671748/10883926/05133532-816d-11e5-8cd3-92dc9e562660.png)

4 Create a folder named **images** in the project root, and copy some icon file into it (such as this one ![](https://cloud.githubusercontent.com/assets/11671748/10884020/97ada9ea-816d-11e5-9dc5-79f5d659e5a8.png))

5 Develop a class that implements [pt.iscte.pidesco.extensibility.PidescoView](https://github.com/andre-santos-pt/pidesco/blob/master/pt.iscte.pidesco/src/pt/iscte/pidesco/extensibility/PidescoView.java) and set the extension parameter accordingly. You can optionally define an icon for the view.

![](https://cloud.githubusercontent.com/assets/11671748/10883856/9254c862-816c-11e5-8451-587eb242ce72.png)

## Test the plugin
Create a Run Configuration in Eclipse and launch.

![](https://cloud.githubusercontent.com/assets/11671748/10884192/84670484-816e-11e5-93ca-124e500b64b2.png)

![](https://cloud.githubusercontent.com/assets/11671748/10884194/87b94ade-816e-11e5-8801-75db8d160820.png)
