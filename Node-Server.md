**Static File Servers**

By default there are 2 static file servers running on localhost, ports 8080 and 8081.

**SSE**

The Server-Sent Events listens on localhost, port 8081.

**TCP Control Socket**

The _node_ server uses the metactrl.exe utility file to control the properties of the application windows under it's control.  It listens on localhost, port 8090.

**Window Z Order Request**

Metador-Alpha can control the application window position in the display layer stack by passing a request command from _node_ to the _metactrl_ utility.

The command is delimited using two ":" characters comprised of:

    <command>:<window handle>:<z order>

Request Syntax Example: 
    
    <MNSCRQ>Set-Window-Z-Order:<window handle>:bottom</MNSCRQ>

The `<z order>` options are "bottom" and "topmost".

The window handles are stored in "metactrl-socket.server.windowHandles[]".  The use case is located in the _"Local\meta-node-server.js"_ file in a node express get request.