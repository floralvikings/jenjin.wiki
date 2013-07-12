The Jenjin is an easy-to-use, extensible Client/Server framework.  Although the Jenjin was originally conceived for Massively Multiplayer Online Games, it is theoretically possible to use the Jenjin for any purpose.  From chat programs to a simple HTTP server, there is almost nothing that can't be done with it.

To use the Jenjin, there are a few classes you need to know about (Examples coming soon!):

### Server Classes
#### Server
The Server class runs a regularly timed update loop.  Each iteration of the loop, actions which must be synchronized with one another are executed.  It's easy to hook into this update loop to perform synchronized, thread-safe actions.  The ClientHandler class does so automatically.
#### ExecutableMessage
The ExecutableMessage class is extended to perform actions that are executed synchronously or asynchronously with the rest of the server.  Each implementation of the ExecutableMessage class takes in a specific type of BaseMessage; this pairing is handled automatically by the Jenjin, so no action is required to link these two manually.  

So, for example, imagine we have a class which extends BaseMessage called RequestSomethingMessage.  If you create a class which extends ExecutableMessage called RequestSomethingExecutable, and make the second parameter of the constructor a RequestSomethingMessage, the Jenjin will automatically create a link between these.  Any time the server receives a RequestSomethingMessage, a RequestSomethingExecutable will be created and queued to the server's update cycle.  The declaration and constructor for such a class looks like this:

```java
public class RequestSomethingExecutable extends ExecutableMessage
{
	public RequestSomethingExecutable(ClientHandler handler, RequestSomethingMessage message)
	{
		super(handler, message);
	}
}
```

The ExecutableMessage class contains two important methods: ```runSynced``` and ```runAsync```.  These methods are extended to define the action to be taken by the server.

#### ClientHandler
The ClientHandler class is extended to retain specific information about a client on the server.  It can be used to store user information.

### Client Classes
#### Client
The Client class is used to send messages and retrieve message from the server.  It can also be used to store client-side information.
#### BaseMessage
The BaseMessage class is the parent class of all messages that are sent between the Client and Server.  Each subclass will have an ID number unique to that class; this is how the Jenjin's messaging streams identifies a message that comes across the socket.  Each message must also pass every piece of information to be sent over the socket into the constructor.

For example, say we have a class called RequestSomethingMessage, that sends an int, and a String.  The declaration and constructor for the class would look like this:

```java
public class RequestSomethingMessage extends BaseMessage
{
	// 1000 must be unique from any other message id.
	public static final short ID = 1000;

	public RequestSomethingMessage(int someInt, String someString)
	{
		super(ID, someInt, someString);
	}
}
```

It's important to note that each BaseMessage subclass must exist in the Server classpath as well as the Client.  The easiest way to do this is include the Client project as a dependency for the Server project.