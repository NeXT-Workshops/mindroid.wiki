### Downloads
[IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/#section=windows)

[Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

[Android-SDK Command Line Tools](https://developer.android.com/studio/index.html#downloads) (Go to "Get just the command line tools", no need for Android Studio)

***
_General hint: do this with a good internet-connection, as this can save you quite some time_

### Install and import
1. Install Java and IntelliJ with the Installer

2. Create the Folder "C:\Users\\[username]\AppData\Local\Android\Sdk" (where [username] is replaced by your Windows username)
   * Place the folder "tools" from the downloaded Android-SDK zip-package inside. 

3. Navigate with command line to "\tools\bin" inside the just created folder 
   * run    sdkmanager.bat "platform;android-25"

3. In the project-folder "androidApp" create the file "local.properties" 
   * Add the line "sdk.dir=C:/\Users/&#92;[username]/&#92;AppData/\Local/\Android/\Sdk"

4. Run IntelliJ, choose Default settings. 
   * Click 'Import Project' and select the 'androidApp' in the 'impl' folder 
   * Create Project from existing Sources
   * Click 'Next' until asked for SDK
   * Add Java JDK from Path "C:\Program Files\Java\jdk1.8.0_<version>". Click 'Finish'.
5. When asked about "Unliked Gradle project?", click "Import Gradle project" and "OK"
   * wait for Gradle download to finish
   * allow any firewall warnings.
6. Gradle will say "Failed to find Build Tools ..."
   * go to File -> Project Structure -> SDKs and add the Android SDK from "C:\Users\\[username]\AppData\Local\Android\Sdk"
   * click "Install Build Tools..."
7. As you get more errors, again click 'Install' in the errors
8. Now Gradle build should run without errors

The other Projects can be imported in the same manner, without the need to download anything else.