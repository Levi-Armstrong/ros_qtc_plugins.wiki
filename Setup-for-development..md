## Step 1 - Download the latest version of Qt
This [link](http://www.qt.io/download/) will take you through installing the latest version of Qt.

## Step 2 - Download Qt Creator source and build.
First clone the Qt Creator repository and follow there build instruction, [Qt Creator Source](https://github.com/qtproject/qt-creator). Note: Recommended to perform out of source build.

```
mkdir /home/username/qtc_source
cd /home/username/qtc_source
git clone https://github.com/qtproject/qt-creator.git
mkdir qt-creator-build
cd qt-creator-build
qmake -r ../qt-creator/qtcreator.pro
```

## Step 3 - Update build file.
Update these [two line](https://github.com/Levi-Armstrong/ros_qtc_plugins/blob/master/project_manager/ros_project_manager.pro#L1-L2) with the correct paths located where the Qt Creator repository was cloned.

```
QTC_SOURCE = /home/username/qtc_source/qt-creator
QTC_BUILD = /home/username/qtc_source/qt-creator-build
```

## Step 4 - Build Plugin.
Recommend opening the this projects .pro file in qt creator, do not use the version built from source. The version built from source is for testing the plugin not development.

## Step 5 - Testing Plugin.
Now you should be able to navigate to the source build of Qt Creator and launch the development version. To verify that the plugin exist, goto File>New File or Project>Projects>Import Project>Import ROS Workspace. If the Import ROS Workspace is present then everything built correctly and is ready for development and testing.
