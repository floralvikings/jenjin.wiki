For our first tutorial, we'll be creating a chat program.  First, we'll define the requirements, then we'll create the client.  Finally, we'll create the server.

## Requirements
First, we'll establish a set of requirements for the client.  After we've established those, we'll set up the requirements for the server.

#### Client Requirements
1. Connect to server.
2. Send username to server.
3. Send chat messages to server.
4. Receive chat broadcasts from server.
5. Allow users to input chat messages.
6. Display chat messages to user.

#### Server requirements
1. Listen for client connections.
2. Assign usernames to clients as they are sent.
3. Receive chat messages from clients, and broadcast them to all connected clients.

## Setting up your projects
These tutorials are all built and run using Java 7, so you'll need to upgrade if you haven't yet.  If you'd prefer to use Java 6, it's easy to change the code to Java 6 standards, which we'll discuss at the end of this tutorial.

Since the Jenjin uses Gradle, we'll build this tutorial with Gradle as well.  Here, we'll learn how to structure your directories for both the client and server so that Gradle can properly build them, and what kind of build scripts gradle will need.

I recommend using IntelliJIDEA, because it has both git and Gradle integration, allowing you to clone the Jenjin, and import Gradle projects.

Before starting these tutorials, you will need to install the Jenjin to the local .m2 repository.  This can be accomplished easily by opening a command terminal, navigating to the Jenjin project root, and running the following command:

```shell
./gradlew install -x test 
```

### Gradle Wrapper

Gradle has a self-contained wrapper, which can be found in the Jenjin project root directory.  The files you will need are "gradlew", "gradlew.bat", and the "gradle" directory.  Simply copy these from the Jenjin project root into your project root.

### Directory Structure
In order for Gradle to properly discover and build source files, you must use the following directory structure.

| _Project Root_  
|--build.gradle  
|--settings.gradle  
|--chatServer/  
|----build.gradle  
|----src/  
|------main/  
|--------java/  
|--------resources/  
|--chatClient  
|----build.gradle  
|----src/  
|------main/  
|--------java/  
|--------resources/  

Your source files will go in the "java" directory, and your XML files (which we'll discuss later) will go in the "resources" directory for the project in which they'll be used.

### build.gradle
You'll need to create a file called build.gradle in the project root.  In it, place the following code:

```gradle
// This is all necessary boilerplate code, don't worry about it overmuch.
allprojects {
    // Specifies the group and version for all projects.
    group = 'jenjin.tutorials'
    version = '1.0'
}

subprojects {
    // Allow subprojects to use maven repositories.
    apply plugin: 'maven'
    // Subprojects will be built with Java 7
    apply plugin: 'java'
    sourceCompatibility = 7
    targetCompatibility = 7

    repositories {
        // Enable use of the local maven repository.
        mavenLocal()
        // Enable use of the Maven central repository.
        mavenRepo url: "http://repo.maven.apache.org/maven2"
    }
}
```

### settings.gradle
Along with the build.gradle file, you'll need a settings.gradle file in the project root directory.  In this file, place the following code:

```gradle
// Name each project
rootProject.name = 'Jenjin_Chat_Tutorial'
include ':chatClient', ':chatServer'

// Specify the location of each project.
project(':chatServer').projectDir = "$rootDir/chatServer" as File
project(':chatClient').projectDir = "$rootDir/chatClient" as File
```
### Building
If you've properly copied over the gradle wrapper, build your project is as easy as opening a command terminal, navigating to the project root directory, and running the following command:

```shell
./gradlew build jar 
```

This will compile and package your projects.  The jar file will be located in the "build/libs/" directory under each project.  Once you've created the proper build.gradle files, you should be able to simply run these jar files and see your program in action!

## Client
Our first piece of real programming will be the client.  We'll break it into four major chunk: The build script, the Messages.xml file, the ChatClient class, and the GUI.

### Build Script
First, to set up the project's dependencies and resource packaging, we'll need to create a build.gradle file in the ```chatClient``` directory under the Project Root.  Once you've created the file, add the following code to it:

```gradle
description = 'Jenjin Chat Program tutorial client.'


dependencies {
    compile project(':jgcf')
}
```

This is all we'll need in this file for now; we'll be adding more to it later, when we're getting ready to build the final version of the Chat Client.

### Messages
Next, we need to establish what types of messages will be passed between the Client and Server.  This is done by creating an XML file called Messages.xml, and placing it in the same directory as the built project.  Before we discuss the specifics of how this file is created, let's define what kind of messages we will need:

1. A message from the **Client** to the **Server** specifying a username.
	* When a user connects to the sever, they will be prompted to enter a username.  This message will handle sending that to the server.  Remember, there's no form of authentication in this program, so no password or other information is needed.
2. Chat messages sent from the **Client** to the **Server**
	* These will be called Chat Messages.  Each Chat Message will contain a string with the user's input.  The Server already knows the Client's username, so there's no need to send that.
3. Broadcast messages sent from the **Server** to each **Client**.
	* The Server will rebroadcast messages that it receives from clients, with the client's username attached so that other clients know who sent what message.

### ChatClient
### GUI
#### ChatClientFrame
#### MessagePanel
#### MessageInputPanel
## Server
### Build Script
### ExecutableMessages
#### ExecutableChatMessage
#### ExecutableChatUsername
### ChatClientHandler
### Driver