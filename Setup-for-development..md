## Step 1 - Download the latest version of Qt
This [link](http://www.qt.io/download/) will take you through installing the latest version of Qt.

After installation you need to tell qtchooser where to find this install. Replace the two lines in the file below with the location to the bin (~/QT/5.6/gcc_64/bin) lib (~/QT/5.6/gcc_64/lib).

```
sudo gedit /usr/lib/x86_64-linux-gnu/qt-default/qtchooser/default.conf 
```

## Step 2 - Download Qt Creator source and build.
First clone the Qt Creator repository and follow there build instruction, [Qt Creator Source](https://github.com/qtproject/qt-creator). Note: Recommended to perform out of source build.

Install prerequisites
```
sudo apt-get install build-essential 
sudo apt-get install libgl1-mesa-dev
sudo apt-get install checkinstall
```

Install QTermWidget
```
mkdir ~/qtc_source
cd ~/qtc_source
git clone https://github.com/lxde/qtermwidget.git
mkdir qtermwidget-build
cd qtermwidget-build
cmake ../qtermwidget
make -j6
sudo touch /etc/mylibs.conf
echo /usr/local/lib | sudo tee -a /etc/mylibs.conf
echo /usr/local/lib/x86_64-linux-gnu | sudo tee -a /etc/mylibs.conf
echo include /etc/mylibs.conf | sudo tee -a /etc/ld.so.conf
sudo ldconfig
```

Build Qt Creator from source
```
cd ~/qtc_source
git clone https://github.com/qtproject/qt-creator.git
mkdir qt-creator-build
cd qt-creator-build
qmake -r ../qt-creator/qtcreator.pro
make -j6
```

Create Desktop Icon
```
sudo touch /usr/share/applications/Qt-Creator.desktop
sudo gedit /usr/share/applications/Qt-Creator.desktop
```
Add text below to file

```
[Desktop Entry]
Version=1.0
Encoding=UTF-8
Type=Application
Name=QtCreator
Comment=QtCreator
NoDsiplay=true
Exec=(Add Home Path)/qtc_source/qt-creator-build/bin/qtcreator
Icon=(Add Home Path)/Qt/5.6/gcc_64/doc/global/template/images/Qt-logo.png
Name[en_US]=Qt-Creator
```
## Step 3 - Update build file.
Update these [two line](https://github.com/Levi-Armstrong/ros_qtc_plugins/blob/master/project_manager/ros_project_manager.pro#L1-L2) with the correct paths located where the Qt Creator repository was cloned.

```
QTC_SOURCE = $$(HOME)/qtc_source/qt-creator
QTC_BUILD = $$(HOME)/qtc_source/qt-creator-build
```

## Step 4 - Build Plugin.
Recommend opening this projects .pro file in qt creator, do not use the version built from source. The version built from source is for testing the plugin not development.

## Step 5 - Testing Plugin.
Now you should be able to navigate to the source build of Qt Creator and launch the development version. To verify that the plugin exist, goto File>New File or Project>Projects>Import Project>Import ROS Workspace. If the Import ROS Workspace is present then everything built correctly and is ready for development and testing.
