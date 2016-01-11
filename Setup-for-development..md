## Step 1 - Download Qt Creator source and build.
First clone this repository and follow there build instruction, [Qt Creator Source](https://github.com/qtproject/qt-creator). Note: Recommended to perform out of source build.

```
mkdir qt-creator-build
cd qt-creator-build
qmake -r ../qt-creator/qtcreator.pro
```

## Step 2 - Update build file.
Update these [two line](https://github.com/Levi-Armstrong/ros_qtc_plugins/blob/master/project_manager/ros_project_manager.pro#L1-L2) with the correct paths.

## Step 3 - Build Plugin.
Recommend opening the .pro file in qt creator build, do not use the version built from source. The version build from source is for testing the plugin not development.

## Step 4 - Testing Plugin.
Now you should be able to navigate to the source build of Qt Creator and launch the development version. To verify that the plugin exist, goto File>New File or Project>Projects>Import Project>Import ROS Workspace. If the Import ROS Workspace is present then everything built correctly and is ready for development and testing.
