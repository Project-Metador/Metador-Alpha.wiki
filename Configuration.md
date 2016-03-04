The metactrl.exe utility must have an XML based configuration passed to it as a command-line argument in order to launch the windows it will have control over.  The default configuration file is located at _"Local\Scenes\Default\Config\default.xml"_.  All configuration files must reside in the _"Local\Scenes\Default\Config"_ folder.

The _default.xml_ file contains two web browser applications but it's not limited to that type of application.  You can add one or more applications to the configuration for _Metador-Alpha_ to control.  The number of applications you can include is limited to 10.

If you do not have information for a particular XML element, fill it with the value of "0".

**Example Command-line Syntax**

    metador.exe --xml-file default.xml

**XML Elements Definition**

**node-server**: The node TCP socket information used to communicate with metactrl.exe.
* **address**: Node server IP address.
* **port**: Node server port number.

**window**: The application window Metador-Alpha will control.
* **id**: Unique window id value.
* **z**: Value indicator used for window stack placement. -1 = foreground, 0 = background.
* **title**: Window title.
* **application**: Application file location.
* **source**: Web browser content source file.
* **top**: Window position, top.
* **left**: Window position, left.
* **height**: Window dimension, height.
* **width**: Window dimension, width.

**Example Configuration XML File**

    <?xml version="1.0" encoding="utf-8"?>
    <scene>
        <node-server>
            <address>127.0.0.1</address>
            <port>8090</port>  
        </node-server>
        <window>
            <id>0</id>
            <z>-1</z>
            <title>MetadorLogo</title>   
            <application>..\\Application\\mctdor\\mctdor.exe</application>
            <source>http://localhost:8080/foreground.html</source>
            <top>-100</top>
            <left>560</left>      
            <height>800</height>
            <width>800</width>
        </window>
        <window>
            <id>1</id>
            <z>0</z>
            <title>MetadorOP</title>
            <application>..\\Application\\mcodor\\mcodor.exe</application>
            <source>http://localhost:8081/background.html</source>
            <top>0</top>
            <left>920</left>
            <height>1080</height>
            <width>80</width>   
        </window>  
    </scene>