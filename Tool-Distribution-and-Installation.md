# Distribution

**AgathaSemanticVisualizer** is distributed as a python web-server, which requires to be run on an accessible computer.
In other words, it needs to be installed on a host computer where the following conditions are satisfied:
1. Python is available/installable
2. Host allows to use port-forwarding/has direct access to web-browser
3. Host provides interface for storing/exchange files

Most of Windows/MacOS/Linux computers should work fine for this purpose. It is also possible to install the tool on a remote server and use [port forwarding](https://en.wikipedia.org/wiki/Port_forwarding) to access the interface through a web browser. 

This particular way of distribution the tool was chosen because of the nature of used approach. It involves a lot of interactivity, and the most important (conceptually and computationally) parts are recalculated on-the-fly. 

# Installation

Installation is expected to be OS-agnostic (Windows, Linux and MacOS should not have noticeable differences in installation).

`Anaconda` is recommended to manage python environments.

## Steps

1. Clone this git repo: 

    `git clone https://github.com/IlyaTyagin/AgathaSemanticVisualizer`

    If `git` is not accessible, you can simply download the code in `.zip` format. 

2. Install requirements: `pip install -r requirements.txt`
