#### Dependencies
Download Client project (See [Tutorial: Download Client](https://github.com/floralvikings/jenjin/wiki/Tutorial:-Download-Client))

jgsf.jar (Jenjin project)

jgcf.jar (Jenjin project)

- - -

In this tutorial we will implement the server to complement the Download Client we created earlier.  The server's list of requirements is fairly small:

1. Make list of files in "resources" directory
2. Get MD5 Hash of said files
3. Send list of files and hashes on request from clients
4. Send individual files on request from clients.

To implement this program, we will need a new implementation of the Server class, and a new ExecutableMessage class.

#### DownloadServer

This class must first implement ```Server```.  Because we will not be using a special implementation of ClientHandler, the we will extend Server<ClientHandler> to simplify the coding process.  We'll have to specify a UPS (updates-per-second) and port number on which the server will listen.  The constructor will take a string specifying the location of the files to be sent to the client.  Finally, we need to define an Array for the Files, and their hashes.

```java
import com.jenjinstudios.clientutil.file.FileUtil;
import com.jenjinstudios.jgsf.ClientHandler;
import com.jenjinstudios.jgsf.Server;

import java.io.File;
import java.util.TreeSet;

public class DownloadServer extends Server<ClientHandler>
{
	/** The updates-per-second of this server. */
	public static final int UPS = 50;
	/** The port on which this server listens. */
	public static final int PORT = 51018;
	/** The directory in which to look for files to send to the client. */
	private final String rootDirectory;
	/** The array of file hashes from the root directory. */
	private final String[] fileHashArray;
	/** The array of filenames, with the root directory stripped from the path. */
	private final String[] strippedArray;

	public DownloadServer(String clientFileDirectory)
	{
		// Call the superclass constructor with the Updates-Per-Second, the port number, and the 
		// class of ClientHandler to be used by the server.
		super(UPS, PORT, ClientHandler.class);
		// Get the root resources directory.
		rootDirectory = clientFileDirectory;
		File rootFile = new File(rootDirectory);
		// Get the contents of the specified directory and sub-directories.
		TreeSet<File> fileList = FileUtil.getContentsRecursive(rootFile);
		// Convert the Set to an array of Files
		File[] fileListArray = fileList.toArray(new File[fileList.size()]);
		// Strip the resource directory from the file names
		strippedArray = FileUtil.stripDirectory(rootDirectory, fileListArray);
		// Get an array of the file hashes.
		fileHashArray = new String[fileListArray.length];
		for (int i = 0; i < fileListArray.length; i++)
			fileHashArray[i] = FileUtil.getMD5Checksum(fileListArray[i]);
	}

	public String[] getFileHashArray()
	{
		return fileHashArray;
	}

	public String[] getFileListArray()
	{
		return strippedArray;
	}

	public String getRootDirectory()
	{
		return rootDirectory;
	}
}
```

#### ExecutableFileRequest

Now, in order to tell the server what the hell to actually do when things are requested!  When the client requests a file, it sends a FileMessage with a string specifying the file name.  IF the client wants the list of files and hashes, it sends the same type of message with an empty string.

In order for the ExecutableMessage to be properly invoked, it must implement a constructor with the parameters ```ClientHandler``` and ```BaseMessage```.  This allows the reflective message selection process to automatically register and invoke the message when a message is received.
```java
public class ExecutableFileRequest extends ExecutableMessage
{
	/** The client handler which created this executable message. */
	private final ClientHandler clientHandler;
	/** The server which will execute this message. */
	private final DownloadServer server;
	/** The message sent by the client. */
	private final FileRequest message;
	/** The requested file. */
	private final String requestedFile;

	public ExecutableFileRequest(ClientHandler clientHandler, FileRequest message)
	{
		super(clientHandler, message);
		this.message = message;
		this.clientHandler = clientHandler;
		this.server = (DownloadServer) clientHandler.getServer();
		requestedFile = this.message.fileName;
	}
}
```

To process messages, we have to implement ExecutableMessage, and override it's ```runSynced``` and ```runASync``` methods.  Since the server is reading from files, it's probably a good idea to make access to them synchronized and thread safe.  This can be easily done in the ```runSynced``` method, like so:

```java
public class ExecutableFileRequest extends ExecutableMessage
{
	/** The client handler which created this executable message. */
	private final ClientHandler clientHandler;
	/** The server which will execute this message. */
	private final DownloadServer server;
	/** The message sent by the client. */
	private final FileRequest message;
	/** The requested file. */
	private final String requestedFile;

	public ExecutableFileRequest(ClientHandler clientHandler, FileRequest message)
	{
		super(clientHandler, message);
		this.message = message;
		this.clientHandler = clientHandler;
		this.server = (DownloadServer) clientHandler.getServer();
		requestedFile = this.message.fileName;
	}

	public void runSynced()
	{
		if (requestedFile.equals(""))
		{
			// If the file message is requesting a blank string, it means to send a file list.
			String[] fileArray = server.getFileListArray();
			String[] hashArray = server.getFileHashArray();
			FileListMessage listMessage = new FileListMessage(fileArray, hashArray);
			clientHandler.queueMessage(listMessage);
		} else
		{
			// We have to append the server's root directory to the beginning of the requested file name
			String fileName = server.getRootDirectory() + message.fileName;
			try
			{
				// This grabs the bytes from the file
				byte[] bytes = FileUtil.getFileBytes(new File(fileName));
				// Makes the message
				FileMessage fileMessage = new FileMessage(requestedFile, bytes);
				// And adds it to the client handler's "outgoing" queue.
				clientHandler.queueMessage(fileMessage);
			} catch (IOException e)
			{
				// Client requested invalid file.  Ignore.
			}
		}
	}

	public void runASync()
	{

	}
}
```

- - -

And that's it!  To see this client and server in action, create a main class and place in the following code:

```java
downloadServer = new DownloadServer("resources/");
downloadServer.blockingStart();

client = new DownloadClient("localhost", DownloadServer.PORT);
client.blockingStart();
// This method is designed to block until the file list has been received.
client.requestFileList();
// This method is designed to block until all needed files have been downloaded.
client.requestNeededFiles();
client.shutdown();
downloadServer.shutdown();
```

This will make a client and server; the server looks in the "resources/" directory for any files.  The client then requests these files, and downloads any that are needed to the root working directory.  This may seem trivial - it simply moves files up one directory.  But remember, any client could connect to the running server and get the same results.