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

