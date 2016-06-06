
	
This works because when you specify localhost, it tries to connect through unix sockets, whereas when you connect through 127.0.0.1 it tries to connect through standard TCP/IP. However, if you specify localhost, then it will use the default /tmp/mysql.sock unless you specify otherwise