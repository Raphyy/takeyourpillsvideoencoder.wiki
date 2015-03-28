# Downloads #

[![](http://takeyourpills.fr/wp-content/uploads/typve/wiki/windowsDownload.png)](http://take-your-pills-video-encoder.googlecode.com/files/typve-1.0.0.66-windows.msi)

[![](http://takeyourpills.fr/wp-content/uploads/typve/wiki/linuxX64Download.png)](http://take-your-pills-video-encoder.googlecode.com/files/typve-1.0.0.66-linux-x64.deb)

[![](http://takeyourpills.fr/wp-content/uploads/typve/wiki/linuxX86Download.png)](http://take-your-pills-video-encoder.googlecode.com/files/typve-1.0.0.66-linux-x86.deb)

# Presentation #

**Take Your Pills Video Encoder** is a **free and simple video encoder for JW Player** because we know encoding videos can be painful!

You can easily:
  * Encode your videos into different formats:
    * **Standard Definition**: 640x360
    * **High Definition**: 1280x720 and 1920x1080
    * **User-defined** format to be defined:
      * Resolution
      * Part: select the part you want to keep (for example from 3s to 10s)
  * **Extract an image** as a preview

Here is the main window:

![](http://takeyourpills.fr/wp-content/uploads/typve/wiki/windowsMain.png)
![http://takeyourpills.fr/wp-content/uploads/typve/wiki/windowsMain.png](http://takeyourpills.fr/wp-content/uploads/typve/wiki/windowsMain.png)
![http://takeyourpills.fr/wp-content/uploads/typve/wiki/linuxMain.png](http://takeyourpills.fr/wp-content/uploads/typve/wiki/linuxMain.png)

Here is the preview window:

![http://takeyourpills.fr/wp-content/uploads/typve/wiki/windowsPreview.png](http://takeyourpills.fr/wp-content/uploads/typve/wiki/windowsPreview.png)
![http://takeyourpills.fr/wp-content/uploads/typve/wiki/linuxPreview.png](http://takeyourpills.fr/wp-content/uploads/typve/wiki/linuxPreview.png)



# Included in the package #

## Windows ##

Take Your Pills is a standalone application which means everything you need is already included in the package:
  * **Take Your Pills Video Encoder files**: application, config file and DDLs
  * **FFMPEG files**: application and DDLs
  * **MP4Box files**: application and DDLs

## Linux ##

As explained previously, everything you need is already included in the package except the GPAC library but this dependency will be satisfied during the package installation.



# Personalize Command Lines #

If the used-defined mode doesn't fully suit your needs, you still have the possibility to personalize the command lines you want **Take Your Pills Video Encoder** to executes. Since all command lines are stored in a XML file (_config.xml_), you can simply edit it:
  * Windows: in the application's directory
  * Linux: `/usr/lib/typve/config.xml`

![http://takeyourpills.fr/wp-content/uploads/typve/wiki/config.xml.png](http://takeyourpills.fr/wp-content/uploads/typve/wiki/config.xml.png)

**Take Your Pills Video Encoder** recognizes the following tags from the config file:
  * **_{internal.ffmpeg}_** points to the FFMPEG application
  * **_{internal.ffmpeg.preset.fastfirstpass}_** points to the first pass preset file for FFMPEG
  * **_{internal.ffmpeg.preset.hq}_** points to the final pass preset file for FFMPEG
  * **_{internal.mp4box}_** points to the MP4Box application
  * **_{internal.mp4box.temp}_** is the temporary folder used by MP4Box, automatically generated
  * **_{user.file.input}_**  is the input from the main form
  * **_{user.file.output.`<` EXTENSION `>`}_** where **_`<` EXTENSION `>`_** can be whatever you want (AVI, MP4, JPG, ...)
  * **_{user.preview.time}_** is the input from the main or preview form
  * **_{user.resize.resolution}_** is the input from the main form
  * **_{user.resize.bitrate}_** is automatically computed from the user-defined resolution
  * **_{user.resize.bitratetolerance}_** is automatically computed from the user-defined resolution
  * **_{user.cut.time.start}_** is the input from the main form
  * **_{user.cut.time.stop}_** is the input from the main form

Your choice is not limited to applications (FFMPEG and MP4Box) included in the package: you can call any application that's already installed. You just have to replace **_{internal.ffmpeg}_** and **_{internal.mp4box}_** tags with another application, for example:
  * `C:\Windows\System32\calc.exe` (not sure this is useful...)
  * `mencoder`
  * ...

Remember, a log file is created after every execution of **Take Your Pills Video Encoder**; this can help you if you are trying to define your own command lines:
  * Windows: `C:\Users\<LOGIN>\AppData\Local\VirtualStore\Program Files (x86)\Take Your Pills Video Encoder\1.0.0.66`
  * Linux: `/home/<LOGIN>/typve.log`


# Report Issues #

If you experience any problems or bugs, you can tell us about it here:

https://github.com/Raphyy/takeyourpillsvideoencoder/issues