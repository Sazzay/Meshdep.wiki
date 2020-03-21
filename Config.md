### Configuration
By default, the repository has 3 extensionless files called initial_web, initial_server and initial_db. These indicate to the programs web_server.py, node_server.py and node.py that it's marked for initial configuration, which will take you through a step by step input() process to determine what configuration you want for your program.<br>

If you the templates, you can find them below and manually configuring by setting them up in the conf folder and removing initial files, this is not necessary but good if you don't wanna get prompted every time on start up.<br>

When configuring make sure to pay attention to what the parenthesis are saying, it can be a little confusing while configuring node.py as it is requesting two ip addresses. To clarify this:<br>

**[CONFIG] IP address (.. to listen to): ** means that it is configuring the devices IP address where as the next option, that is **[CONFIG] IP address (.. to connect to): ** is configuring the connection to the remote node_server.py

## Templates, place in Meshdep/conf/<confname>.mconf

### db.mconf
{<br>
"Host": "127.0.0.1", <br>
"Port": "3306", <br>
"User": "root", <br>
"Password": "root", <br>
"Database": "meshdep", <br>
"PoolSize": "10"<br>
}<br>

### node.mconf
{<br>
"IP": "127.0.0.1", <br>
"Remote": "127.0.0.1",<br>
"RemotePort": "6220"<br>
}<br>

### server.mconf
{<br>
"IP": "192.168.1.240", <br>
"Port": "6220",<br>
"MaxNodes": "3"<br>
}<br>

