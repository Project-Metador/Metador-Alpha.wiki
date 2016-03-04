## Metador TCP Communication Socket

Directly after the initial application launch, _node_ and _metactrl_ will connect with one another and validate that this is the first time they are communicating with each other by sending an acknowledgement tag to the other party.

**Acknowledgement Tags**

    <MNSA1> Metador Node Server Acknowledgement
    <MCSA1> Metador Control Server Acknowledgement

Upon acknowledgement _node_ will send a request to _metactrl_ for the application window handles.  These are the window applications listed in the _"Local\Scenes\Default\Config\default.xml"_ file.  The request and reply data is wrapped in their own identification open and close tags.

**Request Tags**

    <MNSCRQ>...</MNSCRQ> Metador Node Server Control Request
    <MCSRQ>...</MCSRQ>   Metador Control Server Request

**Reply Tags**

    <MNSCR>...</MNSCR>  Metador Node Server Control Reply
    <MCSR>...</MCSR>    Metador Control Server Reply

**Example:**

Request: 

    <MNSCRQ>Get-Window-Handles</MNSCRQ>

Reply:

    <MCSR>
        <window-handles>
            <window>
                <id>0</id>
                <handle>handle1</handle>
            </window>
            <window>
                <id>2</id>`
                <handle>handle2</handle>
            </window>
        </window-handles>
    </MCSR>