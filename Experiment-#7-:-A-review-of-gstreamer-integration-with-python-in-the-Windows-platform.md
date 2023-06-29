# Experiment: Check if camera image acquisition function using gstreamer can be written using python 

## Results and recommendations 
* results
  It was confirmed that it is possible to create an app that functions as a camera image loopback using gstreamer using Python.
* instructions
  1. Visit https://www.msys2.org/ and install msys2.
  2. Visit https://packages.msys2.org/package/ and install the packages in the list below. At this time, run ucrt64 and then run the following command.
     * ```pacman -S mingw-w64-ucrt-x86_64-gtk4```
     * ```pacman -S mingw-w64-ucrt-x86_64-python3.11```
     * ```pacman -S mingw-w64-ucrt-x86_64-python-gobject```
     * ```pacman -S mingw-w64-ucrt-x86_64-gstreamer```
     * ```pacman -S mingw-w64-ucrt-x86_64-gst-python```
     * ```pacman -S mingw-w64-ucrt-x86_64-gst-plugin-gtk```
     * ```pacman -S mingw-w64-ucrt-x86_64-gst-plugins-good```
     * ```pacman -S mingw-w64-ucrt-x86_64-gst-plugin-opencv```
     * ```pacman -S mingw-w64-ucrt-x86_64-gst-plugins-ugly```
     * ```pacman -S mingw-w64-ucrt-x86_64-python-opencv```

## Objective 
Team members are not familiar with the win32 api and C++ language, so it is expected that there may not be enough speed during development. Therefore, if all team members can create camera image acquisition and gstreamer control functions with the familiar Python language at a certain level, changing the development language can be a great benefit. So, it is necessary to check whether it is possible to change the development language through this experiment.

## Status
Concluded

## Expected outcomes
Results on whether it is possible or impossible to use gstreamer and camera with python

## Resources required
Python, Windows PC

## Experiment description
Build a python development environment and create a sample app that loops back camera images using gstreamer.

## Duration
~ 6/29

## Links and references
https://gstreamer.freedesktop.org/
https://www.msys2.org/
https://packages.msys2.org/package/

