**Static File Servers**

By default their are 2 static file servers running on localhost, ports 8080 and 8081.

**SSE**

The Server-Sent Events listens on localhost, port 8081.

There are 

**Window Z Order Request**

Metador-Alpha can control the application window position in the display layer stack by passing a request command from _node_ to the _metactrl_ utility.

The command is delimited using two ":" characters comprised of:

    <command>:<window handle>:<z order>

Request Syntax: 
    
    <MNSCRQ>Set-Window-Z-Order:<window handle>:bottom</MNSCRQ>

The `<z order>` options are "bottom" and "topmost".

The window handles are stored in "metactrl-socket.server.windowHandles[]".  The use case is located in the _"Local\meta-node-server.js"_ file in a node express get request.