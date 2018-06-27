Client code:
`
#! /usr/bin/env python3

	import socket, select, string, sys, platform

	def prompt():
		sys.stdout.write('<me> ')
		sys.stdout.flush()

	def brexit():
		exitmsg = "exit"
		s.send(exitmsg.encode('ascii'))
		s.close()
		exit()

	# Check if user is on Windows and if so, exit because it's not compatible
	if platform.system() is "Windows":
		print("Only Linux/Unix is supported as of right now. Exiting...")
		exit()

	s = socket.socket()
	host = "10.2.0.60"
	port = 10666

	try:
		s.connect((host,port))
	except:
		print("Unable to connect to server on " + host + ":" + str(port))
		exit()

	print("Connected to the server! Send '\\exit' to disconnect or '\\nickname <name>' to change your name.")
	prompt()

	while 1:
		sockets = [sys.stdin, s]
		read_sockets, write_sockets, error_sockets = select.select(sockets, [], [])

		for sock in read_sockets:
			# Message from the server
			if sock == s:
				data = sock.recv(4096)
				if not data:
					print("Server connection lost")
					exit()
				else:
					sys.stdout.write(data.decode('ascii'))
					prompt()
			else:
				# User has sent a message
				msg = sys.stdin.readline()
				if msg == "exit":
					brexit()
				else:
					s.send(msg.encode('ascii'))
					prompt()
`