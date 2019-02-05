## Installing Java

We recommend [OpenJDK](https://jdk.java.net)'s versions of Java over [Oracle](https://www.oracle.com/technetwork/java/javase/downloads/index.html)'s 
as they offer many advantages (for more information visit [dzone.com](https://dzone.com/articles/eliminating-java-update-confusion)).

#### Windows
1. Download the latest version of Java from [jdk.java.net](https://jdk.java.net/11/).
2. Unzip the downloaded archive to a folder of your choice, for example, `C:\Program Files\Java\…`.
3. Open your start menu and search for `Environment Variables`. In the Environment Variables window create a new variable called `JAVA_HOME` with 
its value being the folder your Java is installed in; in our case `C:\Program Files\Java\jdk-11.0.2`. Now select the `Path` variable and add the 
binaries folder of Java as value; in our case `C:\Program Files\Java\jdk-11.0.2\bin`.
4. Apply the changes made to the environmental variables by clicking `OK`.

#### Linux
Install Java using the package manager of your choice or if you are using Debian or Ubuntu, by calling `sudo apt-get install openjdk-11-jre` in a 
terminal window.

#### macOS
Download the latest version of Java from [jdk.java.net](https://jdk.java.net/11/) and unzip the downloaded archive to 
`/Library/Java/JavaVirtualMachines/`.

---

##### Testing if Java was installed successfully
Open a command prompt window on Windows or a terminal window on Linux and macOS. Type `java -version` and hit enter. If a message similar to 
`openjdk version "11.0.2" 2019-01-15` is shown Java has been installed correctly and `.jar` files can be executed by simply double-clicking them.
