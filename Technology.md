![](https://i.imgur.com/zkWsEmb.png)

### Procedure
So what is going on here, well let's assume that we have the user ServerRobban@Volvo740.se making a request to upload a file "volvo740.jpg" to the website. The request would be performed as follows:<br>
1. A POST file upload is sent using [jQuery.fileUpload](https://github.com/blueimp/jQuery-File-Upload) containing relevant data.<br>
2. The Flask app receives the request under the wrapper @app.route('/api/upload', methods=['POST']) and proceeds to process the data by downloading the file to a relative temporary folder **/tmp**<br>
3. The Flask app creates a .mjob file in relative folder **/jobs** which contains a JSON dictionary about the user, ServerRobban@Volvo740.se, the filename volvo740.jpg, file size, and some other relevant data(see web-server.py)<br>
4. Meanwhile, the node-server.py is always running in a while loop checking for .mjob(s). The node-server.py program picks a .mjob up and processes it, after it is done it cleans up data after a few seconds.<br>
5. node-server.py will request from NodeServer thread to find the most suitable node by broadcasting a request for what space each node has and then comparing the result, returning the one with most availble space<br>
6. It proceeds to request a new file transfer socket connection through the instantiated NodeServer thread and sub-threads (NHT, Node threads).<br>
7. The NodeClient will respond with a port to the NodeServer which requested it after opening a socket through NodeFileHandler, along with the transfer id to keep check on what file was transfered from what user.<br>
8. The transfer proceeds by opening a ServerFileHandler with relevant data fields.<br>
9. When the node is finished receiving the file an entry is queried into the database with the file information, the upload chain is now complete and the user should see the file momentarily.<br>
10. ServerRobban@Volvo740.se happy customer<br>