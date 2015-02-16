# Introduction

This guide will help you get JNIBWAPI up and running on your computer. Here is a [short demo video](https://www.youtube.com/watch?v=4yUy7j7skRQ) of the example 5-pool bot included in JNIBWAPI. To get a better idea of what you can do with JNIBWAPI, there is lots of information over at the [BWAPI project page](https://bwapi.github.io/) and the [old BWAPI project page](https://code.google.com/p/bwapi/) - note that the documentation relevant to JNIBWAPI 1.0 is for BWAPI 3.7.4.

# Setting up JNIBWAPI

## Requirements

Make sure you have the following components:
 * [Starcraft & Brood War](http://us.blizzard.com/en-us/games/sc/) and [1.16.1 update](http://ftp.blizzard.com/pub/broodwar/patches/PC/BW-1161.exe)
 * Windows (Mac/Linux are unsupported)
 * Java JDK 1.7+ (32-bit recommended)
 * [BWAPI 3.7.4](https://github.com/bwapi/bwapi/releases/download/v3.7.4/BWAPI.3.7.4.7z)
 * Chaoslauncher (included with BWAPI)
 * [JNIBWAPI 0.4+](https://drive.google.com/folderview?id=0Bxdd3L2Qj5lxamZUSUpOLVZ6c2M)
 * [Eclipse IDE](https://eclipse.org/downloads/) (any Java compiler/IDE will work but project files for Eclipse are provided to make setup easier)
 * Visual Studio 2008 (the dll requires Platform Toolset v90 - **not required** if you are not changing the C++ code)

# Setup

1. Install Starcraft and Brood War expansion
1. Update to latest version (1.16.1)
1. Extract BWAPI files from zip
1. Follow the "Build Instructions" in the README in the BWAPI files
    * Note: make sure to run vcredist_x86.exe (included in the BWAPI files)
    * Note: the BWAPI instructions are aimed at those intending to compile bots in C++. You can skip any steps to do with compiling the BWAPI project if you are not changing any C++ code.
1. Edit `<Starcraft dir>/bwapi-data/bwapi.ini`:
    * Change line 8 "`ai = bwapi-data\AI\ExampleAIModule.dll, bwapi-data\AI\TestAIModule.dll`" to "`ai = NULL`".
    * Remove line 9. 
1. Extract JNIBWAPI files
1. In the release directory of JNIBWAPI, right-click `run.bat` and select `Run as Administrator`
    * Expected output: "Loaded client bridge library." "Bridge: BWAPI Client launched!" "Bridge: Connecting..."
    * If output is not as expected, see Troubleshooting below
1. Start Chaoslauncher _as an Administrator_ and activate the BWAPI Injector Release and W-Mode plugins
1. Start the Starcraft game
    * Expected output: "Connected" "Bridge: waiting to enter match..." 
1. Begin a custom game as Zerg (the race the example AI is designed to play)
1. The JNIBWAPI player should take control of the player's units and begin ordering units
    * Note: the game will freeze for a minute or two the first time a new map is played as [BWTA](https://code.google.com/p/bwta/) has to analyze the map 

# Your First JNIBWAPI Project

Assuming that you have followed the previous guide, you should have an extracted copy of JNIBWAPI and be able to run the example AI. Now let's modify it!

1. In your JNIBWAPI directory, copy `client-bridge-x86.dll` and `client-bridge-amd64.dll` from `release/` into the top level directory
    * Advanced: alternatively you can change the Working Directory of any run configurations you create (eg. in step 3), to the release/ directory. This is preferable if you are changing the C++ code as it will output DLLs to the release directory.
1. Run Eclipse _as an Administrator_, create a New Java Project, uncheck "Use default location" and set the location to be your JNIBWAPI folder. It should be able to determine the rest for itself. Click Finish.
1. Expand the project and look in the package `jnibwapi`. Right click `ExampleAIClient.java`, select Run As, then select Java application.
1. Ensure that the behaviour is as in the previous guide (you have just completed the equivalent of Step 7)
1. You are now ready to duplicate ExampleAIClient.java to your own class and begin development. Take a look at the documentation to find the available commands. 

Note that when using the provided .dll, certain files need to remain in the expected location. In particular `BWAPIEventListener.java` and `JNIBWAPI.java` should be left in the jnibwapi package. The core of your AI (equivalent to `ExampleAIClient.java`) can be anywhere, and is recommended to be outside the jnibwapi package.

# Troubleshooting

## "Native code library failed to load"

If you receive the error "Native code library failed to load" when running your bot, it is likely a problem of using 32-bit or 64-bit Java. Try installing 32-bit Java and telling Eclipse or the batch file to use it. To use a 32-bit JRE in Eclipse, go to: Run > Run Configurations > "JRE" tab > Installed JREs. To change it in the batch file, specify the full path to the 32-bit Java, usually: C:\Program Files (x86)\Java\jre7\bin\java.exe

## Freeze at the beginning of a match

If the game freezes for one or two minutes at the beginning of the match, it is because you're running a new map for the first time. [BWTA](https://code.google.com/p/bwta/) is used to analyze the map, which takes some time. This should only happen once on every map.

## "Failed to load AI module NULL"

Displayed inside StarCraft at the start of a match. This means that your bot was unable to connect to the game. First check if it is really running. Then try starting the game again a few times (this sometimes happens for no apparent reason). 