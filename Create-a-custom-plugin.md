WARNING: Tutorial not completed yet. Work in progress.

In this tutorial you will learn how to build your own DSP plugin for your Aurora DSP. 

This tutorial requires the following software: 
* Aurora Repository Release v2.2.0 or higher
* Sigma Studio 4.5.x
* Python 2.7

This tutorial requires the following skills:
* Some basic knowledge about HTML if you want to build your own GUI
* Knowledge how to work with the command line (terminal)

## Building DSP Schematic with SigmaStudio
First you should visit the directory _SOURCES/SIGMASTUDIO/template_ of the Aurora repository.
Copy the content of this directory to a new directory and rename the file _template.dspproj_ to a name you like for your plugin, e.g. myplugin.dspproj.

Now open the file _myplugin.dspproj_ in Sigma Studio and switch to the schematic page _plugin_. This is where you define your plugin by inserting DSP blocks and connecting them by wires. You can have a look into the plugins that come with the Aurora repository to see some examples.

After you have finished the design of your plugin (and hopefully saved it) click on _Link Compile Connect_. Sigma Studio will now compile your design for the DSP and report errors, if you did something wrong. Please, fix these errors first before you proceed. After successful compilation click on _Export System Files_ and select the same directory where _myplugin.dspproj_ is located.

Congrats, the first step on your way to your own plugin is done. Take a coffee and some chocolate.

## Naming Convention
TODO

## Building HTML GUI
TODO

## Compiling the Aurora Plugin
The final step is to compile the Aurora plugin. Therefore, you call the python script _sigma2aurora.py_, which you can find in _SOURCES/sigma2aurora_.
Call it with the following arguments:

`python sigma2aurora.py <path_to_myplugin/myplugin.dspproj> <myplugin> --gui <path_to_my_html/dsp.html> --version <version>`

`<path_to_myplugin/myplugin.dspproj>` This is the path to your SigmaStudio project you made in the fist step.

`<myplugin>` The name of your plugin that will be printed on e.g. the display (if you have connected one).

`--gui <path_to_my_html/dsp.html>` This optional argument is the path to your HTML GUI that you have built in step 2. If you don't specify it, _sigma2aurora.py_ will make a default GUI only with a minimum set of controls.

`--version <version>` Specifies the firmware version that you plugin requires.

After running _sigma2aurora.py_ check the output for errors and fix them. You may also check for warnings and decide for each warning if you want to fix it or not.

If everything worked well you can find your custom plugin in a folder with the plugin name you specified. Upload this directory to your Aurora DSP like you would do it for any other plugin.
Now put away you chocolate and enjoy your custom plug in. Happy DSP'ing! 
