In this tutorial, we will implement a download server using the Jenjin.

This server will have a small set of requirements, including the following:

1. Create a list of files in a resources directory
2. Create a list of MD5 hashes corresponding to said files
3. Send list of files to client
4. Send files requested by client.

This will require creating a new Executable Message class, two new BaseMessage classes, and implementing a new Server class.  (These classes are already in the master branch of this repository, but we'll be reimplementing them here.)  Notice that this will require no new implementation of the Client class; by including the two new BaseMessage extensions in the client JAR, we will be be extending the client.

Two new projects will be created, one for the client, and one for the server.  You'll need to build the Jenjin from the master branch and add the jgcf-1.1.*.jar to the client and server project dependencies, and add jgsf-1.1.*.jar to the server project dependencies.

**Note:** We will be building these projects using Gradle; the Gradle Wrapper is included in the master branch of this repository, and no knowledge of how Gradle works or Gradle installation will be required.  However, I absolutely recommend Gradle and you can start learning about it here: http://www.gradle.org/  You can use the build.gradle files in this repository as an example for these tutorials.

To create this functionality, we will be taking the following steps:

1. Implement DownloadServer class
	* This needs to be implemented so that we can make a list of resource files, and their MD5 hashes. 
2. Implement FileListMessage class
	* This class must be implemented to communicate the file list between the client and server.
3. Implement FileMessage class
	* This class must be implemented to send files to the client.
4. Implement the FileRequest class
	* This class must be implemented to request files from the server.
5. Implement the ExecutableFileRequest class
	* This class must be implemented so that the server knows what to do with all these messages!

I'll be using the same directory structure as the other projects in this repository, like so:
* *Project Root*
	* build.gradle
	* settings.gradle
	* downloadServer
		* build.gradle
		* src
			* main
				* java
					* com
						* jenjinstudios
							* downloadserver
								* DownloadServer.java
								* ExecutableFileRequst.java
	* downloadClient
		* build.gradle
		* src
			* main
				* java
					* com
						* jenjinstudios
							* downloadclient
								* FileMessage.java
								* FileListMessage.java
								* FileRequest.java

This file structure actually already exists in the repository, so you can check it out for reference.