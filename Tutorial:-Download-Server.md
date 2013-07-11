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