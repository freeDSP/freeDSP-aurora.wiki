WARNING: Tutorial not completed yet. Work in progress.

In this tutorial you will learn how to build your own DSP plugin for your Aurora DSP. 

This tutorial requires the following software: 
* Aurora Repository Release v2.2.0 or higher
* Sigma Studio 4.5.x
* Python 2.7

This tutorial requires the following skills:
* Some basic knowledge about HTML if you want to build your own GUI

## Building DSP Schematic with SigmaStudio
First you should visit the folder _SOURCES/SIGMASTUDIO/template_ of the Aurora repository.
Copy the content of this folder to a new folder and rename the file _template.dspproj_ to a name you like for your plugin, e.g. myplugin.dspproj.

Now open the file _myplugin.dspproj_ in Sigma Studio and switch to the schematic page _plugin_. This is where you define your plugin by inserting DSP blocks and connecting them with wires. You can have a look into the plugins that come with the Aurora repository to see some examples.

After you have finished the design of your plugin (and hopefully saved it) click on _Link Compile Connect_. Sigma Studio will now compile your design for the DSP and report errors, if you did something wrong. Please, fix these errors first before you proceed. After successful compilation click on _Export System Files_ and select the same folder where _myplugin.dspproj_ is located.

Congrats, the first step on your way to your own plugin is done. Take a coffee and some chocolate.

## Naming Convention
TODO

## Building HTML GUI
TODO

## Converting to Aurora Plugin
TODO