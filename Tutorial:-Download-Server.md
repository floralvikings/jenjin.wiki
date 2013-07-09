In this tutorial, we will implement a download server using the Jenjin.

This server will have a small set of requirements, including the following:

1. Create a list of files in a resources directory
2. Create a list of MD5 hashes corresponding to said files
3. Send list of files to client
4. Send files requested by client.

This will require creating a new Executable Message class, three new BaseMessage classes, a new Server class, and a new Client class.  This may sound daunting at first, but as you will see the Jenjin framework makes this rather easy.

Two new projects will be created, one for the client, and one for the server.  You'll need to build the Jenjin from the master branch and add the jgcf-1.1.*.jar to the client and server project dependencies, and add jgsf-1.1.*.jar to the server project dependencies.

**Note:** We will be building these projects using Gradle; the Gradle Wrapper is included in the master branch of this repository, and no knowledge of how Gradle works or Gradle installation will be required.  However, I absolutely recommend Gradle and you can start learning about it here: http://www.gradle.org/  You can use the build.gradle files in this repository as an example for these tutorials.

To create this functionality, we will be taking the following steps:

1. Implement the client
	* It may sound backwards, but since the client is usually simpler than the server, creating it first will give us a better set of requirements for the server.
	1. Implement the three BaseMessage classes.
	2. Implement the DownloadClient class.
2. Implement the Server
	* Once the client is finished, the server's requirements will be crystal clear.  
	1. Implement the ExecutableFileRequest class.
	2. Implement the DownloadServer class.

So! Let's get started.

First we need to define what messages will be needed.  The client will need to request specific files from the server, so that needs a class.  We'll call it FileRequest.  The client will have to request the list of files from the server, so we'll make a class for that; let's call it FileListMessage.  Finally, we'll need a class to send files from the server to the client; it will be called FileMessage.

So, as a quick recap, we have FileRequest, FileListMessage, and FileMessage.  

### Client

#### FileRequest
Let's take a look at the implementation for each, starting with FileRequest.

```java
import com.jenjinstudios.io.BaseMessage;

public class FileRequest extends BaseMessage
{
}
```

Each BaseMessage implementation must have a unique ```short``` as an identifier.  This must be different from the ID of any other BaseMessage class.  This is set in the superclass constructor, which must be called in the constructor of the class.

```java
import com.jenjinstudios.io.BaseMessage;

public class FileRequest extends BaseMessage
{
	public static final short ID = 100;

	public FileRequest()
	{
		super(ID);
	}
}
```
Now, the FileRequest class must have a way to specify which file is requested.  The Jenjin IO stream implementation allows for efficient sending of Strings, so we'll use one and specify the file name.  The superclass constructor takes a VarArgs argument after the ID, so we'll just pass it to the super class and let it take care of the dirty work.

```java
import com.jenjinstudios.io.BaseMessage;

public class FileRequest extends BaseMessage
{
	public static final short ID = 100;
	public final String fileName;

	public FileRequest(String fileName)
	{
		super(ID, fileName);
		this.fileName = fileName;
	}
}
```

#### FileListMessage

The FileListMessage class is much the same as the FileRequest class.  Remember, it needs to send an array of file names, and the MD5 hash of each files. See if you can figure out how it works!

```java
import com.jenjinstudios.io.BaseMessage;

public class FileListMessage extends BaseMessage
{
	public static final short ID = 101;
	public final String[] FILE_LIST;
	public final String[] MD5_HASH_LIST;

	public FileListMessage(String[] fileList, String[] hashes)
	{
		super(ID, fileList, hashes);
		this.FILE_LIST = fileList;
		this.MD5_HASH_LIST = hashes;
	}
}
```

Notice that the Jenjin IO streams are capable of sending String arrays; just pass them to the superclass!  For this class, we're passing an array of Strings for the file names, and another for the MD5 hashes.  The filename at a given index of the ```FILE_LIST``` array will have the hash at the same index of the ```MD5_HASH_LIST``` array.

#### FileMessage

Now that we've got a small introduction into creating BaseMessage implementations, let's look at the FileMessage class.

```java
import com.jenjinstudios.io.BaseMessage;

public class FileMessage extends BaseMessage
{
	public static final short ID = 8;
	public final String FILENAME;
	public final byte[] BYTES;

	public FileMessage(String filename, byte[] fileBytes)
	{
		super(ID, filename, fileBytes);
		FILENAME = filename;
		BYTES = fileBytes;
	}
}
```

For this class, ```FILENAME``` indicates the name of the file (duh...) and the ```byte``` array ```BYTES``` contains the raw bytes of said file.  Again, the IO streams built into the Jenjin can handle an array of bytes.  Currently, the IO streams can handle any primitive, as well as Strings, String arrays, and byte arrays.

And that's it for the BaseMessage implementations!  With less than 100 lines, we were able to create three new implementations of the class, that will be automatically registered with the Jenjin IO streams and capable of being sent by Client and Server alike.

#### DownloadClient

So, since we've finished the BaseMessage implementations, let's move on to the DownloadClient class itself.  First we need to extend ```Client```:
```java
import com.jenjinstudios.jgcf.Client;
import com.jenjinstudios.clientutil.file.FileUtil;

public class DownloadClient extends Client
{
	/** Counts the number of files downloaded. */
	private int numReceivedFiles;
	/** Flags whether the client has received files. */
	private boolean receivedAllFiles;
	/** Flags whether the file list has been received. Volatile to be thread safe.*/
	private volatile boolean hasReceivedFileList;
	/** The FileListMessage sent by the server, if any. */
	private ArrayList<String> fileList;

	public DownloadClient(String address, int port)
	{
		super(address, port);
	}
}
```
Next, we'll add a couple of methods to handle message processing.  This one handles checking whether files in a FileListMessage exist, and whether their checksum is correct.
```java
	protected void processFileListMessage(FileListMessage message)
	{
		// We only want to process the file list once.
		if (fileList != null)
			return;
		// Initialize the file list.
		fileList = new ArrayList<>();
		String[] files = message.FILE_LIST;
		String[] hashes = message.MD5_HASH_LIST;
		// Iterate through the files and check if the hash for the client side file is correct.
		for (int i = 0; i < files.length; i++)
		{
			String currentFileName = files[i];
			File currentFile = new File(currentFileName);
			String currentHash = hashes[i];
			// Check to see if the file doesn't exist, and if it does, make sure the checksum is correct
 			// FileUtil located in the jgcf library.
			if (!currentFile.exists() || !FileUtil.getMD5Checksum(currentFile).equals(currentHash))
				fileList.add(currentFile.getPath());
		}
	}
```
And this one processes a FileMessage from the server, writing to the file on the client side.
```java
	protected void processFileMessage(FileMessage message) throws IOException
	{
		// Get the file name from the message
		String fileName = message.FILENAME;
		File newFile = new File(fileName);
		// Create directories, if needed
		File parent = newFile.getParentFile();
		if (parent != null) parent.mkdirs();
		// Delete the file if it already exists
		if (newFile.exists())
			if (!newFile.delete())
				throw new IOException("Unable to delete file: " + fileName);
		// Try and create the new file
		if (!newFile.createNewFile())
			throw new IOException("Error creating new file: " + fileName);
		// Write the bytes from the message into the file.
		FileOutputStream outputStream = new FileOutputStream(newFile);
		outputStream.write(message.BYTES);
		outputStream.close();
		// increment the number of received files.
		numReceivedFiles++;
		if (numReceivedFiles == fileList.size() - 1)
			receivedAllFiles = true;
	}
```

Now the client has methods for handling messages, but how are those methods called?  To make sure the messages get sent to the right methods, we will override the ```Client.processMessage``` method.
```java
	@Override
	public void processMessage(Object message) throws IOException
	{
		if (message instanceof FileMessage)
		{
			processFileMessage((FileMessage) message);
		} else if (message instanceof FileListMessage)
		{
			processFileListMessage((FileListMessage) message);
			hasReceivedFileList = true;
		} else
			super.processMessage(message);
	}
```

Now if the DownloadClient receives either a FileMessage or FileListMessage it will process them properly.  Finally, we add a pair of methods used to send messages to the server, and accessor methods for ```fileList``` and ```receivedAllFiles```.
```java
	public boolean hasReceivedAllFiles()
	{
		return receivedAllFiles;
	}

	public ArrayList<String> getFileList()
	{
		return fileList;
	}

	public final void requestFileList()
	{
		// queueMessage is called to add a message to the "outgoing" messages of the client.
		// To request the file list, we simply send a FileRequest with an empty file name.
		queueMessage(new FileRequest(""));
		// This little loop stalls the thread until the file list has been received.
		while (!hasReceivedFileList)
			try
			{
				Thread.sleep(1);
			} catch (InterruptedException ignored)
			{

			}
	}

	public final void requestNeededFiles()
	{
		if (fileList == null)
			return;
		// queueMessage is called to add a message to the "outgoing" messages of the client.
		for (String fileName : fileList)
			queueMessage(new FileRequest(fileName));
		// This little loop blocks the thread until all needed files have been received.
		while (!receivedAllFiles)
			try
			{
				Thread.sleep(1);
			} catch (InterruptedException ignored)
			{
				
			}
	}
```

There we go!  That's all we need for the DownloadClient.  It could be cut even shorter, but I decided that I wanted the ```requestFileList``` and the ```requestNeededFiles``` methods to be blocking, so that after calling them the client will be guaranteed to have the file list and necessary files after the respective methods are called.