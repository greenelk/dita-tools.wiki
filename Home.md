Welcome to the dita-tools wiki!

## Plugin download

The latest version of the plug-in is [org.greenelk.ditatools-1.0.0-20150424.103428-1.jar](https://github.com/greenelk/dita-tools/raw/downloads/org/greenelk/org.greenelk.ditatools/1.0.0-SNAPSHOT/org.greenelk.ditatools-1.0.0-20150424.103428-1.jar).

## Installation instructions

To install, place this plugin jar into the **dropins** folder of the version of Eclipse you use.
If there isn't a dropins folder, just create one - it should be at the same level as your **plugins** folder.

After restarting Eclipse you can select projects, folders or files, then right-click and select _DITA Tools_ to see the options

## Build

The source is built using maven

 - Download and unzip the source https://github.com/greenelk/dita-tools/archive/master.zip 
 - cd to root of unzipped source
 - run _mvn package_
 - the built plugin jar can be found in the newly-created **target** directory

## Continuous Integration

The Continuous Integration website Travis-CI is used to automatically build the code and deliver it to the **downloads** branch. For more information, see https://travis-ci.org/greenelk/dita-tools
