# Introduction

If you run into a limitation of JNIBWAPI, such as a method in [Game](https://code.google.com/p/bwapi/wiki/Game) that is not implemented, you may want to improve JNIBWAPI by modifying the C++/Java interface. This tutorial outlines how to recompile the client-bridge DLL, and how to add a new function to the JNI interface.

# Requirements

First, follow the setup guide on the [getting started page](https://github.com/JNIBWAPI/JNIBWAPI/wiki/Getting-Started).

You will also need:
 * [Visual C++ 2008 Express](http://go.microsoft.com/?linkid=7729279) installed (the dll requires Platform Toolset v90)
 * _[Visual C++ 2010 Express](http://go.microsoft.com/fwlink/?LinkId=323467) (not actually sure if this is needed!)_
 * [Visual Studio 2012 Express](http://www.microsoft.com/en-us/download/details.aspx?id=34673) or newer (to open the project files)

Ensure the JAVA_HOME environment variable exists and is set to a Java JDK (1.7+) folder ([how to set JAVA_HOME](https://stackoverflow.com/questions/2619584/how-to-set-java-home-on-windows-7)).

## Setting Up Visual Studio (2012+)

Simply open `src/c/client-bridge.vcxproj` and try building the project (release, win32).

If you get an error about missing `jni.h`, make sure your JAVA_HOME is set correctly then restart Visual Studio.

## Visual Studio 2008

Note: This method is no longer recommended

In order to recompile the client module (to add the new native method that we're going to use), it is suggested that you use VS2008 Express to compile the BWAPI project that we are about to assemble. At the time of this writing, it is the only IDE with official support from the BWAPI team.

To get started, we'll need to extract the contents of the BWAPI zip file (available on the BWAPI downloads page) to a folder. Remove the contents of BWAPI_3.7/ExampleAIClient/Source/, and copy client-bridge.cpp and jnibwapi_JNIBWAPI.h from jnibwapi/src/c/ to that folder. Rename client-bridge.cpp to ExampleAIClient.cpp.

Open ExampleProjects.sln in VS2008 Express. You'll see the various BWAPI example projects in the solution explorer. We are interested in ExampleAIClient.

First, we need to add the new header file that we generated to the project (Solution Explorer->ExampleAIClient->Header Files->Add->Existing Item->ExampleAIClient/Source/jnibwapi_JNIBWAPI.h).

Secondly, we're going to need to add the JNI header files from the JDK to our include path so that our project can include them. (Solution Explorer->ExampleAIClient->Properties->C/C++->Additional Include Directories). You need to add your java/jdk1.7.0_XX/include and java/jdk1.7.0_XX/include/win32 folders to this list of directories.

Finally, we want to make sure that our ExampleAIClient project exports a dynamic library (.dll), not an executable (.exe). You can set this in (Solution Explorer->Properties->Configuration Properties->General->Configuration Type).

# Adding a new native method

This example will create a simple print function to allow us access to `BWAPI::Game->printf()`

To begin with, we will add the new method in Java. Open `JNIBWAPI.java` and add the following line:

`public native void printText(String text);`

Recompile your JNIBWAPI project.

# Generating the new C++ header

Included in the JNIBWAPI distributable/repository is a simple batch file that will generate a C++ header containing the appropriate declarations. It works by reading from `JNIBWAPI.java`, so if you add a new native method to `JNIBWAPI.java`, and run the batch file, it will automatically generate the new C++ declarations for you.

This means that you must not edit the header file (`jnibwapi_JNIBWAPI.h`) by hand - it is supposed to be machine generated from your Java class containing the interface.

To generate the new header file, simply run `src/c/GenerateJNIHeader.bat`

# Implementing the new function

Open up jnibwapi_JNIBWAPI.h and have a look at the interface declarations. We're interested in the one that we just added to the interface (printText). It should look like this:

	/*
	 * Class:     jnibwapi_JNIBWAPI.h
	 * Method:    printText
	 * Signature: (Ljava/lang/String;)V
	 */
	JNIEXPORT void JNICALL Java_jnibwapi_JNIBWAPI_printText
	  (JNIEnv *, jobject, jstring);

We'll be implementing this function in client-bridge.cpp (or ExampleAIClient.cpp if you used the VS2008 method above).

	JNIEXPORT void JNICALL Java_jnibwapi_JNIBWAPI_printText
	  (JNIEnv * env, jobject jObj, jstring message)
	{
			const char *messagechars = env->GetStringUTFChars(message, 0);
			Broodwar->printf(messagechars);
			env->ReleaseStringUTFChars(message, messagechars);
	}

First, we need to convert the message string to an ASCII C-String, (java strings are unicode). That is why we make a call to the JNIEnv to convert it. Note that with integers (and I think floats and doubles too?) you will not need to make a call to the environment in order to convert them to their C++ equivalents - implicit conversion allows us to return a C++ int for a JNI function returning a jint, and use a jint in place of a C++ int in our C++ code, etc.

Secondly, we make the call to BWAPI that we wanted - printf - in order to display the string in Starcraft:Brood War. Finally, we call ReleaseStringUTFChars which just indicates to the JNI environment that the native method no longer needs the UTF-8 string returned by GetStringUTFChars, freeing up the memory allocated for string conversion.

Save, set the project output to "Release" and "Win32" (drop down box at the top of the Visual Studio window) and then build the project.

If you copied the `client-bridge-x86.dll` and `client-bridge-amd64.dll` from `release/` during the Getting Started guide, copy the newly compiled ones out of the release folder to replace the older ones in the main JNIBWAPI directory.

You should now be able to use the new native method in your JNIBWAPI project simply by making a call to that method eg: bwapi.printText("Hello World!"); 