In order to properly build GameSense (and other projects), Git BASH is required. You can download it [here](https://gitforwindows.org/).
You might also need JDK 8, which can be found [here](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html).
An IDE such as IntelliJ is also recommended for editing, but not required for directly building.

**Building (using command prompt):**
1. Open the command prompt and type `git clone https://github.com/IUDevman/gamesense-client`. This will create the project files in your default `C:/users/User` directory.
2. Go to the newly created directory by typing `cd gamesense-client`.
3. Now run the task 'gradlew setupDecompWorkspace'. This may take a while, but that's alright.
4. Once that is complete, run the task `gradlew clean build`.
5. The client is now built. You can run the release jar in minecraft. It can be found at `gamesense-client/build/libs/jar-release.jar`.

