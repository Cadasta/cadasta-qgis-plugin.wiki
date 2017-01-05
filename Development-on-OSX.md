# Development under OSX

In this document we will walk you through the different activities you will need to do as an OSX developer wishing to work on the Cadasta QGIS Plugin codebase.

## Installation of version control tools

### Setup Git for OSX

To check out the code for development, you first need to install a git client.

**Option 1:**

You can get detailed instructions including a native OSX client here:
https://help.github.com/articles/set-up-git#platform-mac


**Option 2:**

More simply, on Yosemite or newer versions of OSX, just type ``git`` in a console window and you will be prompted to install xcode (which will provide git and other useful developer tools).

## Check out the code and the test data

In this section we actually check out the source code and the test data using the tools we installed above.

### Clone the code repository

First open a bash prompt. The repository can now be cloned by issuing the
commands listed below.


```bash
   cd ~
   mkdir -p .qgis2/python/plugins
   cd .qgis2/python/plugins/
   git clone https://<your username>@github.com/kartoza/cadasta-qgis-plugin.git
```

**Note**: The items in angle brackets above should be replaced with your personal details as required.

When the final command above runs, you should see something like this in the console when the clone process is completed::

```bash
   git clone https://<your username>@github.com/kartoza/cadasta-qgis-plugin.git
   Cloning into 'cadasta-qgis-plugin'...
   remote: Counting objects: 5002, done.
   remote: Compressing objects: 100% (1526/1526), done.
   remote: Total 5002 (delta 3505), reused 4835 (delta 3338)
   Receiving objects: 100% (5002/5002), 2.38 MiB | 7 KiB/s, done.
   Resolving deltas: 100% (3505/3505), done.
```

## Install QGIS

Download the latest stable QGIS installer by carefully following the instructions at http://www.qgis.org/en/site/forusers/download.html

After opening QGIS you need to enable the plugin from the plugin menu by doing
``Plugins --> Manage Plugins`` and then search for the Cadasta plugin in the list and enable it.

## OSX Caveats

Our primary development platform is Linux (specifically Ubuntu Linux). Some
features of the development environment - particularly the **Make** tools do not
run on OSX without first installing XCode and the XCode command line tools. Even with
make installed the OSX environment does not have feature parity with the
Linux platform.

# PyCharm Setup

[PyCharm](http://www.jetbrains.com/pycharm/) is our preferred and supported IDE for Cadasta.

To set up PyCharm on OSX you should first download and install your copy as per the instructions on the PyCharm web site as linked in the paragraph above. After PyCharm is installed (you will need to install a JDK too - PyCharm will direct you to install it with an appropriate link).

**Note:** We do not store the PyCharm .idea directory in the source of Cadasta, so make sure to set your git rules to **ignore** it. After installing PyCharm, open it and open the Cadasta checkout folder. 

1) Create a new python environment profile in Preferences --> Project Interpreter --> Python Interpreters called ``Python with QGIS libs`` and add the following paths to it::

```
/Applications/QGIS.app/Contents/Resources/python
# Needed for processing framework imports
/Applications/QGIS.app/Contents/Resources/python/plugins/
```

2) Edit your unittest defaults and ensure the key / value pairs below are added:

``Run --> Edit Configurations --> Defaults --> Python Tests --> Unit tests`` then
and click the ellipses (...) next to ``Environment Variables`` set these options:

```
QGIS_PREFIX_PATH : /Applications/QGIS.app/contents/MacOS
# Obselete I think
PYTHONPATH : $PYTHONPATH:/Applications/QGIS.app/contents/Resources/python:/Applications/QGIS.app/Contents/Resources/python/plugins/
```

### Known Issue
Since the mac package doesnt put the test module in the QGIS.app bundle we can't run test that uses `QtTest`. You will get `ImportError: No module named QtTest` for running it.