![](https://i.imgur.com/O8K2OE4.png)

### Upload Procedure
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

### Download Procedure
Instead ServerRobban@Volvo740.se now wants to download his pretty car picture "volvo740.jpg". For that we need some data, but Meshdep has got you covered. On query file additions have a few fields (see SQL tab in the wiki) that make it possible to download and delete the files once uploaded. So what is the typical procedure for a download?
1. ServerRobban@Volvo740.se clicks the download button on the bootstrap card sub-element button download, this calls [jQuery.fileDownload](https://github.com/johnculviner/jquery.fileDownload) which then proceeds to make a POST request to download the file.<br>
2. The Flask app receives the call and creates a .mjob for the node-server.py to process.<br>
3. The node-server.py contacts the correct node by using the mid which was provided in the request and then requests a transfer node through the NodeServer class.<br>
4. The node responds with a new socket port that the ServerFileHandler may contact to download the file.<br>
5. The node-server.py stores the file in **/tmp**<br>
6. The Flask app is now scanning for a file to be the correct size before starting the upload to the user, once it's done it replies to the client with the data and the download of his sweet car starts.<br>

If anything is unclear with the above refer to Upload Procedure above as this is more abstract compared to that example, the procedures are very similiar when it comes to Download/Upload.

### Delete Procedure
ServerRobban@Volvo740.se accidentally uploaded a ugly Saab, he wants it gone from his directory so he decides to delete it. What happends?<br>
1. The client sends an jQuery.ajax post to the Flask app with "Saab.jpg" and "ServerRobban@Volvo740.se"<br>
2. The Flask app creates an .mjob out of this.<br>
3. The node-server.py is continously scanning for an .mjob and once it finds the .mjob it sends a send_del_req through the NodeServer class with it's NHT subcomponent, it includes the info needed for deletion as specified above.<br>
4. The node.py receives it and proceeds to delete through our fileops module.<br>
5. Once completed it queries the database to delete it.<br>
6. The user should see the file disappear in a few seconds.<br>