#### Table of Contents
   [1.1 Install Dependencies"_Important Don't Skip_"](#section1.1)  
   [1.1.1 Install latest stable version of Qt Creator](#section1.1.1)  
   [1.1.2 Install latest version of Qt Creator](#section1.1.2)  
   [1.1.3 Setup Ubuntu to allow debugging/ptrace](#section1.1.3)  
   [1.2 Setting Theme's and Scheme's](#section1.2)  
   [1.2.1 Qt Creator Theme](#section1.2.1)  
   [1.2.2 Syntax Color Schemes](#section1.2.2)  
   [1.3 Add ROS File Types](#section1.3)  
   [1.4 Add ROS Code Format](#section1.4)  
   [1.5 Import ROS Workspace](#section1.5)  
   [1.6 Setup Build Settings for Catkin Workspace](#section1.6)  
   [1.7 Setup Run Settings for Catkin Workspace](#section1.7)  
   [1.8 Debug Catkin Workspace](#section1.8)  
   [1.8.1 Debug a single file](#section1.8.1)  
   [1.8.2 Attach to a running process (Default when working with ROS)](#section1.8.2)  
   [1.9 Preventing Qt Creator form stepping into Boost, Eigen, etc.](#section1.9)  
   [1.10 Setup Clang Formatting](#section1.10)  

<a name="section1.1"/>
## 1.1 Install Dependencies "_Important Don't Skip_"
<a name="section1.1.1"/>
### 1.1.1 Install latest stable version of Qt Creator
Goto this [link](http://www.qt.io/download/) and follow the instruction.

<a name="section1.1.2"/>
### 1.1.2 Install latest version of Qt Creator
If you would like to have a dark theme you will need version 3.3.1 or higher and the process bellow explains how to get the latest version to date. The same process should work for later versions.
   1. First uninstall Qt Creator if it has been installed from apt-get
      * `sudo apt-get remove --purge qtcreator`
   2. Change directory to you home directory:
      * `cd /home/username`
   3. Download executable:
      * `wget http://download.qt.io/official_releases/qtcreator/3.4/3.4.1/qt-creator-opensource-linux-x86_64-3.4.1.run`
   4. Make .run file an executable:
      * `chmod +x qt-creator-opensource-linux-x86_64-3.4.1.run`
   5. Execute file:
      * `./qt-creator-opensource-linux-x86_64-3.4.1.run`
   6. Follow the instruction in the GUI
   7. Remove executable:
      * `rm qt-creator-opensource-linux-x86_64-3.4.1.run`
   8. Next create a desktop shortcut:
      * `ln -s ~/.local/share/applications/QtProject-qtcreator.desktop ~/Desktop/QtCreator.desktop`
   9. Now add it to your local bin directory so you can launch qtcreator from the command line:
      * `sudo ln -s /home/username/qtcreator-3.4.1/bin/qtcreator /usr/local/bin/qtcreator`

<a name="section1.1.3"/>
### 1.1.3 Setup Ubuntu to allow debugging/ptrace
   1. Open file:
      * `sudo gedit /etc/rc.local`
   2. Add this line before the exit 0 line:
      * `echo 0 | tee /proc/sys/kernel/yama/ptrace_scope`
   3. Reboot computer

<a name="section1.2"/>
## 1.2 Setting Theme's and Scheme's

<a name="section1.2.1"/>
### 1.2.1 Qt Creator Theme
If version 3.3.1 or higher was installed you are able to set the theme to dark following the steps bellow.
   1. Open Qt Creator
   2. Goto: <kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Environment</kbd> > <kbd>General</kbd>
   3. There should be a setting for Theme in the "User Interface" group containing a drop down box with two options "default or dark".

<a name="section1.2.2"/>
### 1.2.2 Syntax Color Schemes
   1. Open Qt Creator
   2. Goto: <kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Text Editor</kbd> > <kbd>Font & Colors</kbd>
   3. There is a drop down box in the "Color Scheme" group where you select different syntax color schemes.
   4. Addition schemes can be added as explained the below links.
      * https://github.com/procedural/qtcreator-themes
      * https://github.com/alexpana/qt-creator-wombat-theme

<a name="section1.3"/>
## 1.3 Add ROS File Types
This allows Qt Creator to recognize file types like *.launch as xml for syntax highlighting and specifies that it needs to be included during the project import.
   1. Open Qt Creator
   2. Goto: <kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Environment</kbd> > <kbd>MIME Types</kbd>
   3. The table below is a start to a list of extension to be added:

| MIME Type | Extensions |
| --------- | ---------- |
| application/xml | *.launch; *.xacro; *.urdf |
| text/plain | *.srv; *.msg|

<a name="section1.4"/>
## 1.4 Add ROS Code Format
  1. Download this xml file.
     * Note: File has not been uploaded yet so for now create an xml file named ROS.xml and copy the code below in to the file and save it.
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE QtCreatorCodeStyle>
<!-- Written by Qt Creator 2.4.1, 2014-11-18T11:09:25. -->
<QtCreator>
 <data>
  <variable>CodeStyleData</variable>
  <valuemap type="QVariantMap">
   <value type="bool" key="AlignAssignments">false</value>
   <value type="bool" key="AutoSpacesForTabs">false</value>
   <value type="bool" key="ExtraPaddingForConditionsIfConfusingAlign">true</value>
   <value type="bool" key="IndentAccessSpecifiers">false</value>
   <value type="bool" key="IndentBlockBody">true</value>
   <value type="bool" key="IndentBlockBraces">false</value>
   <value type="bool" key="IndentBlocksRelativeToSwitchLabels">false</value>
   <value type="bool" key="IndentClassBraces">false</value>
   <value type="bool" key="IndentControlFlowRelativeToSwitchLabels">true</value>
   <value type="bool" key="IndentDeclarationsRelativeToAccessSpecifiers">true</value>
   <value type="bool" key="IndentEnumBraces">false</value>
   <value type="bool" key="IndentFunctionBody">true</value>
   <value type="bool" key="IndentFunctionBraces">false</value>
   <value type="bool" key="IndentNamespaceBody">false</value>
   <value type="bool" key="IndentNamespaceBraces">false</value>
   <value type="int" key="IndentSize">2</value>
   <value type="bool" key="IndentStatementsRelativeToSwitchLabels">true</value>
   <value type="bool" key="IndentSwitchLabels">false</value>
   <value type="int" key="PaddingMode">2</value>
   <value type="bool" key="SpacesForTabs">true</value>
   <value type="int" key="TabSize">2</value>
  </valuemap>
 </data>
 <data>
  <variable>DisplayName</variable>
  <value type="QString">ROS</value>
 </data>
</QtCreator>
```
  2. Open Qt Creator
  3. Goto: <kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>C++</kbd> > <kbd>Code Style</kbd>
  4. Select <kbd>Import…</kbd> and browse to the file downloaded in step 1. The Current Settings should say ROS.
  5. Goto: <kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Qt Quick</kbd> > <kbd>Code Style</kbd> and repeat step 4.
  6. Also need to change indent size to 2 space: <kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Text Editor</kbd> > <kbd>Behavior</kbd>

<a name="section1.5"/>
## 1.5 Import ROS Workspace
   1. Goto: <kbd>File</kbd> > <kbd>New File or Project...</kbd> > <kbd>Import Existing Project</kbd> > <kbd>Choose...</kbd>
   2. Enter a Project Name and <kbd>Browse...</kbd> to the ROS project workspace then select <kbd>Next ></kbd>
   3. If everything was setup correctly in section 1, all necessary folder and files should be selected for import.
   4. Add the list below to the **"Show files matching:"** textbox. _Note: It is not a complete list._
      * \*.c; *.cc; *.cpp; *.cp; *.cxx; *.c++; *.h; *.hh; *.hpp; *.hxx; *rst; *.launch; *.txt; *.xml; *.xacro; *.urdf; *.yaml; *.rviz; *.stl; *.STL; *.srv; *.msg; *.dae; *.srdf; *.py;
   5. Select <kbd>Apply Filter</kbd>
   6. Select <kbd>Next ></kbd>
   7. Select <kbd>Finished</kbd>
   8. If the **"Project Browser"** is not visible press: <kbd>Alt</kbd>+<kbd>0</kbd>

<a name="section1.6"/>
## 1.6 Setup Build Settings for Catkin Workspace
   1. First open the project, then navigate to the <kbd>Projects</kbd> > <kbd>Build Settings</kbd>
   2. Remove existing **"Build Steps"**.
   3. Add a custom build step <kbd>Add Build Step</kbd> > <kbd>Custom Process Step</kbd> as shown below.
      * Command: catkin_make
      * Arguments: -DCMAKE_BUILD_TYPE=Debug
      * Working directory: %{buildDir}
   4. Remove existing **"Clean Steps"**.
   5. Add a custom clean step <kbd>Add Clean Step</kbd> > <kbd>Custom Process Step</kbd> as shown below.
      * Command: rm
      * Arguments: -rf ./devel ./build
      * Working directory: %{buildDir}

<a name="section1.7"/>
## 1.7 Setup Run Settings for Catkin Workspace
   1. First open the project, then navigate to the <kbd>Projects</kbd> > <kbd>Run Settings</kbd>
   2. Add a **"Run Configuration"** by selecting the <kbd>Add</kbd> > <kbd>Custom Executable</kbd>
   3. Next select the <kbd>Browse...</kbd> associated with the executable field and browse to the executable  you wish to debug in the workspace *devel* directory.
   4. Now everything should be setup and ready to begin debugging.

<a name="section1.8"/>
## 1.8 Debug Catkin Workspace

<a name="section1.8.1"/>
### 1.8.1 Debug a single file
   1. Open a terminal and start a *roscore*
   2. Open another terminal and browse to the catkin workspace and source directory.
   3. Next open qt creator from this terminal using the command below and open project.
      * Command: `qtcreator &`
   4. Now from the terminal launch the project you wish to debug. (optional: if using launch file)
   5. Next in qt creator browse to the file you wish to debug and insert break points.
   6. Now select the start debugger button. 
      * Note: If using launch file it will kill the currently running executable generated from step 4 and start a new executable.
   7. Now depending on where the break points were placed qt should be stopped at a break point.

<a name="section1.8.2"/>
### 1.8.2 Attach to a running process (Default when working with ROS)
   1. Open a terminal and browse to the catkin workspace and source directory.
   2. Next open qt creator from this terminal using the command below and open project.
      * Command: $ qtcreator &
   3. Now from the terminal launch the project you wish to debug. (optional: if using launch file)
   4. Next in Qt Creator browse to the file you wish to debug and insert break points.
   5. <kbd>Menu Bar</kbd> > <kbd>Debug</kbd> > <kbd>Start Debugging</kbd> > <kbd>Attach to Running Process</kbd>
   6. Now select the Process ID and then click the button <kbd>Attach to Process</kbd>. 
   7. Now depending on where the breakpoints were placed in qt, it should be stopped at a break point when it reaches one.
      * Note: Sometime it will be paused at a ros::spin, so check after it has attached and if it is passed and not at a inserted breakpoint click the continue button in the debugger.

<a name="section1.9"/>
## 1.9 Preventing Qt Creator form stepping into Boost, Eigen, etc.

   1. First clone this repository https://github.com/Levi-Armstrong/gdb-7.7.1.git 
   2. Follow the instruction in the README file
      a. ./configure
      b. make
      c. make install
   3. Goto:<kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Debugger</kbd> > <kbd>GDB</kbd>
   4. Add the following code below to the "Additional Startup Commands"
  ```
  skip pending on
  python
  for root, dirs, files in os.walk("/usr/include/boost/"):
    for file in files:
      if file.endswith(".hpp"): 
        cmd = "skip file " + os.path.join(root, file)
        gdb.execute(cmd, True)

  for root, dirs, files in os.walk("/usr/include/eigen3/Eigen/"):
    for file in files:
      if file.endswith(".hpp"): 
        cmd = "skip file " + os.path.join(root, file)
        gdb.execute(cmd, True)
  end
  skip enable
  ```
   4. Now when you are stepping through your code it should not step into Boost or Eigen. You can also add additional directories following the same process.
   5. Also if you would like to skip a particular function refer to the GDB documentation for instruction. It is something along the lines of `skip function function_name`.

<a name="section1.10"/>
## 1.10 Setup Clang Formatting
   1. Install Clang `sudo apt-get install clang-format-3.6`
   2. Goto:<kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Environment</kbd> > <kbd>External Tools</kbd>
   3. Select: <kbd>Add</kbd> > <kbd>Add Tool</kbd>
   4. Fill in the information bellow.
      * Description: Clang Cpp Format
      * Executable: /usr/bin/clang-format-3.6
      * Arguments: -style="{Language: Cpp, AccessModifierOffset: -2, AlignAfterOpenBracket: true, AlignEscapedNewlinesLeft: false, AlignOperands:   true, AlignTrailingComments: true, AllowAllParametersOfDeclarationOnNextLine: true, AllowShortBlocksOnASingleLine: false, AllowShortCaseLabelsOnASingleLine: false, AllowShortIfStatementsOnASingleLine: false, AllowShortLoopsOnASingleLine: false, AllowShortFunctionsOnASingleLine: All, AlwaysBreakAfterDefinitionReturnType: false, AlwaysBreakTemplateDeclarations: false, AlwaysBreakBeforeMultilineStrings: false, BreakBeforeBinaryOperators: None, BreakBeforeTernaryOperators: true, BreakConstructorInitializersBeforeComma: false, BinPackParameters: true, BinPackArguments: true, ColumnLimit:     80, ConstructorInitializerAllOnOneLineOrOnePerLine: false, ConstructorInitializerIndentWidth: 4, DerivePointerAlignment: false, ExperimentalAutoDetectBinPacking: false, IndentCaseLabels: false, IndentWrappedFunctionNames: false, IndentFunctionDeclarationAfterType: false, MaxEmptyLinesToKeep: 1, KeepEmptyLinesAtTheStartOfBlocks: true, NamespaceIndentation: None, ObjCBlockIndentWidth: 2, ObjCSpaceAfterProperty: false, ObjCSpaceBeforeProtocolList: true, PenaltyBreakBeforeFirstCallParameter: 19, PenaltyBreakComment: 300, PenaltyBreakString: 1000, PenaltyBreakFirstLessLess: 120, PenaltyExcessCharacter: 1000000, PenaltyReturnTypeOnItsOwnLine: 60, PointerAlignment: Left , SpacesBeforeTrailingComments: 1, Cpp11BracedListStyle: true, Standard: Cpp11, IndentWidth: 2, TabWidth: 8, UseTab: Never, BreakBeforeBraces: Allman, SpacesInParentheses: false, SpacesInSquareBrackets: false, SpacesInAngles:  false, SpaceInEmptyParentheses: false, SpacesInCStyleCastParentheses: false, SpaceAfterCStyleCast: false, SpacesInContainerLiterals: true, SpaceBeforeAssignmentOperators: true, ContinuationIndentWidth: 4, CommentPragmas:  '^ IWYU pragma:', ForEachMacros:   [ foreach, Q_FOREACH, BOOST_FOREACH ], SpaceBeforeParens: ControlStatements, DisableFormat:   false}" -i %{CurrentDocument:FilePath}
      * Working directory: %{CurrentProject:Path}
      * Output: Show in Pane
      * Error output: Show in Pane
      * Environment: No Changes to apply.
      * Modifies current document: Checked
   4. Select <kbd>Apply</kbd>
   5. Now lets add a quick key.
   6. Goto:<kbd>Tools</kbd> > <kbd>Options</kbd> > <kbd>Environment</kbd> > <kbd>Keyboard</kbd>
   7. In the filter box type "Clang" and you should pull up the new tool.
   8. In the Shortcut section enter the Target text box and press <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>k</kbd> to set the shortcut.
   9. Now to apply the Clang format to a C++ file open the file in Qt Creator and press <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>k</kbd> and the file should be formatted correctly.