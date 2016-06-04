#Diff Viewer Installation and Configuration Guide
This guide describes how you can set up the Diff Viewer feature.
The Diff Viewer feature makes it possible to compare two different builds to each other.
In three easy step, you are ready to compare your own builds:
1. Install  [GraphicsMagick] (http://www.graphicsmagick.org/)
2. Add a comparison configuration
3. (Re-)import the configured build

## 1. Install  [GraphicsMagick] (http://www.graphicsmagick.org/) 
The GraphicsMagick Image Processing System calls itself the the swiss army knife of image processing.
It is used in the Diff Viewer feature for performant screenshot comparisons.

### Installation on Linux
Simply run the following command:

   ```
   sudo apt-get install graphicsmagick
   ```


If there is any error, add the ppa:dhor/myway repository:

   ```
   sudo add-apt-repository ppa:dhor/myway
   sudo apt-get update
   sudo apt-get install graphicsmagick
   ```

For more informations refer to http://www.graphicsmagick.org/INSTALL-unix.html

http://www.graphicsmagick.org/INSTALL-unix.html

### Installation on Windows
Download and run the latest GraphicsMagick installer for Windows with administrator privilieges.
https://sourceforge.net/projects/graphicsmagick/files/latest/download?source=files

Follow the installation Guide:
* You can leave the default settings.
* After the installation reopen all cmd windows or eclipse, so that they get the new path variables.

Detailed process:

**Welcome**
 * click [next]

**License Agreement**
 * Select
    ** [x] I accept the agreement
    ** [ ] I do not accept the agreement
 * click [next]
 
**Information**
 * click [Next>]

**Select Destination Location**
 * Browse to your preferred installation folder
 * click [Next>]

**Select Start Menu Folder**
 * Browse to your preferred start menu folder
 * click [Next>]

** Select Additional Tasks **
* Select 
  ** [ ] Create a desktop icon 
  ** [X] **Update executable search path (IMPORTANT!)**
  ** [ ] Associate supported file extensions
  ** [ ] Install PerlMagick for ActiveState Perl v...
  ** [ ] Install ImageMagickObject OLE Control for VBscript, Visual Basic, and WSH
 * click [Next>]

**Ready to Install**
 * Check your selected folders
 * click [Next>]

**Information**
 * click [Next>]

**Completing ...**
 * [ ] View index.html
 * click [Finish>]

**Reopen all cmd windows or eclipse, so that they get the new path variables**

For more informations refer to http://www.graphicsmagick.org/INSTALL-windows.html

## 2. Add a comparison configuration


## 3. (Re-)import the configured build