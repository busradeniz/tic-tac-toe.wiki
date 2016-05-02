You will implement the server and the client side of a Tic Tac Toe game based on RPC XML.
You can use any tic tac toe engine written in Python you can find on the internet (or write one if you wish so)
A user can log on and play with the computer. Your design should allow multiple game sessions simultaneously.

**Design phase (till 2.5.2016):**

In this phase you will design your system and provide a design document clearly explaining it. Your design should incorporate below items:
* How to open up the internals to the client? Provide an XMLRPC API documentation that is complete in terms of the functions, arguments, error cases etc. (This means a Python programmer should be able to write a tic tac toe client only using the API documentation and without exploring the server code)
* Provide a couple of scenarios using the message flow between client and server.
* How will you handle multiple games simultaneously? Technically explain your design in terms of threads, processes, queues etc. Provide drawings whenever necessary.
* Provide the flow of events in your internal design when various requests come from the client.
* Explain the key data structures in the design.
* Try to make your design as robust as possible. For example think about cases where the client or the server does not respond.
