**Important Note:**
These tutorials assume a working knowledge of Java, as well as how to set up a project in the IDE of your choice or using Ant, Maven or Gradle.  Tutorials on how to do this may be added at a later date, but for now if you can't do this on your own, you'll definitely need to do a little research.
- - -
##Building and Testing

Before you can do any of the tutorials, you will need to clone and build the Jenjin repository, and make sure to add appropriate dependencies to your projects as you work on the tutorials.  

The Jenjin is built using Gradle, and can be build with a simple command on
any operating system that supports Java; simply run

`./gradlew build`

in the root project directory.  Windows users may need to run

`./gradlew.bat build`

In order for the tests to run properly, you must be running a MySQL server on localhost on port 3306,
with a database named "jenjinst_chatservertest", a user with permission to SELECT and UPDATE named "jenjinst_cstest" with
a password "chat_test"

This database must contain a table called "users" laid out in the following way:

**users**


| username      | password                                                          | salt                                             | loggedin   |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------ | ---------- |
| TestAccount01 | 8b678bbcf5cf2a60c6dc631b01d6b3c77d142d05eb521a62f73014cc987e0156  | 66db065da6853ec1dafb45933c77b3fdac9ce354a391e8d3 | 0          |
| TestAccount02 | 650f00f552d4df0147d236e240ccfc490444f4b358c4ff1d79f5fd90f57243bd  | e3c42b85a183d3f654a3d2bb3bc5ea607d0fb529d9b890d3 | 0          |

Any tests that utilize the login functionality will fail without this table.  If you want to build the Jenjin without running the tests, use ```./gradlew build -x test``` or ```./gradlew assemble```.  It is recommended, however, that you run the tests to make sure everything works properly.

The password and salt fields are necessary for the salted SAH256 hashing that is done to user passwords.

You can easily install the Jenjin into your local Maven repository by navigating to the directory where you cloned it in a command terminal, and running ```./gradlew install```.  This command will build the Jenjin and install it to your local repository.  You can also use ```./gradlew install -x test``` to prevent the tests from running.