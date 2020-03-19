**Purpose:**
This repository was made to support development during a student project in distributed systems. The system, in broad strokes, can be described as a network of a server, a flask web server and clients running on remote systems. The overall purpose of the system, however, is to store files for front-end users connecting to the web-server. These files can later be downloaded on another system using their credentials, or deleted for that matter.

**A typical request from the website might look like this:**
User sends request '/api/upload' using jquery.fileUpload, post data provided in the jquery.ajax request is then interpreted in the flask route '/api/upload'. The '/api/upload' constructs a .mjob file that the node-server.py is watching for in it's main loop. The server selects the most suitable node, contacts it for opening a new socket to transfer over (as to not cause problems with multiple users requesting transfers or downloads). After this completes, the node adds an entry to the database and the user will have it updated through the 1 second polling function.

**More abstract request chain (tl;dr the above):**<br>
_Front-end web_ =><br>
_Flask web-server_=><br>
_Create .mjob_ =><br>
_Nodeserver perform .mjob_ =><br>
_Nodeclient process data_<br>

A more in depth example of the above can be found under Technology on the right.
