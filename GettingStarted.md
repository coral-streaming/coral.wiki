## Getting Started with the Coral platform

This guide helps you to get started with the Coral platform. It shows how to check out the code, compile and test the code, start the platform and run the examples.

### Downloading the platform

#### Prerequisites

**Git** is required to download the latest version of the Coral platform. Git can be downloaded [here](http://git-scm.com).

**SBT** 0.13.x is required to run the Coral platform. Follow the instructions on how to install SBT on [this][http://www.scala-sbt.org] link. Scala will be downloaded automatically if SBT is run for the first time.

The location of the repository is [https://github.com/coral-streaming/coral.git][https://github.com/coral-streaming/coral.git]. Open a new terminal, go to a directory where you want to put the project and type “git clone https://github.com/coral-streaming/coral.git”. A new directory named “coral” will now be created with the project.
Type “cd coral” to go into the project directory.

#### Compiling and Starting the platform

In the project directory, type “sbt” to start SBT. After SBT has started up, type “project runtime-api”.
Now, the proper project is set and the main program can be started.
Type “run” to start the program. The program should respond by saying “Running io.coral.api.Boot”. This means that the Coral platform is now started up successfully.

#### Running the examples

The “examples” directory contains several examples for the platform. This directory can be found in the source trunk of the platform. The examples have been written in Python, but any language or method that supports HTTP can be used to create a new pipeline on the platform. Other methods are [Postman][https://www.getpostman.com] or curl, which is a command-line program for terminals.
 