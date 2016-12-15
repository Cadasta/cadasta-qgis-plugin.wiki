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
