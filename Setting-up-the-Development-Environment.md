# Local Development Environment

## Required Software

To begin, you will need to download both git and ant as well as the standard Java JDK. You may even want an IDE, whatever best fits your own personal style, but here are the links for a few things:

- Ant: https://ant.apache.org/bindownload.cgi
- Git: https://git-scm.com/downloads
- Java JDK: http://www.oracle.com/technetwork/java/javase/downloads/index.html

## Github checkout

You most likely already have this, but in case you do not and want to get started you will need to clone the repository:

    git clone https://github.com/jbsouthe/cloudComputing.git

This will create a local copy of files at the most current level.

## Build javadoc files for reference

To build the project javadoc files run the ant command with the target of docs:

    ant docs
    Buildfile: /Users/john.southerland/Google Drive/Code/cloudComputing/build.xml
    
    init:
        [mkdir] Created dir: /Users/john.southerland/Google Drive/Code/cloudComputing/build/classes
        [mkdir] Created dir: /Users/john.southerland/Google Drive/Code/cloudComputing/build/test
        [mkdir] Created dir: /Users/john.southerland/Google Drive/Code/cloudComputing/javadocs
        [mkdir] Created dir: /Users/john.southerland/Google Drive/Code/cloudComputing/dist
    
    docs:
      [javadoc] /Users/john.southerland/Google Drive/Code/cloudComputing/src contains source files in the default package, you must specify them as source files not packages.
      [javadoc] Generating Javadoc
      [javadoc] Javadoc execution
      [javadoc] Loading source files for package DAO...
      [javadoc] Loading source files for package DTO...
      [javadoc] Loading source files for package Entity...
      [javadoc] Loading source files for package ServerService...
      [javadoc] Loading source files for package Service...
      [javadoc] Loading source files for package com.DAO...
      [javadoc] Loading source files for package com.DTO...
      [javadoc] Loading source files for package com.servlets...
      [javadoc] Loading source files for package edu.utdallas...
      [javadoc] Loading source files for package org.json...
      [javadoc] Loading source files for package org.sampleapp...
      [javadoc] Loading source files for package org.sampleapp.dto...
      [javadoc] Loading source files for package org.sampleapp.exceptions...
      [javadoc] Loading source files for package org.sampleapp.services...
      [javadoc] Loading source files for package org.sampleapp.tokenhandler...
      [javadoc] Loading source files for package org.sampleapp.utils...
      [javadoc] Loading source files for package robocode...
      [javadoc] Loading source files for package servlets...
      [javadoc] Constructing Javadoc information...
      [javadoc] Standard Doclet version 1.8.0_144
      [javadoc] Building tree for all the packages and classes...
      [javadoc] Building index for all the packages and classes...
      [javadoc] Building index for all classes...
      [javadoc] Generating /Users/john.southerland/Google Drive/Code/cloudComputing/javadocs/help-doc.html...
      [javadoc] 18 errors
      [javadoc] 55 warnings
      
      BUILD SUCCESSFUL
      Total time: 7 seconds

## Compiling the project

To compile the java code and ensure it is correct, the default build descriptor is compile so just run:

    ant

## Deploying to the local tomcat development instance

To build and deploy to the local tomcat server run:

    ant deploy


## Starting the Development tomcat server

Tomcat is installed and configured for the web application in the root of the development tree. This installation will run on Windows as well as Unix operating systems. simply start the server with the command, on linux and Mac OS X:

    ./apache-tomcat-7.0.81/bin/startup.sh

or, on Windows:

    .\apache-tomcat-7.0.81\bin\startup.bat

If you get an error that CATALINA_HOME is not defined, set your `CATALINA_HOME` environmental variable to wherever CloudComputing\apache-tomcat-6.0.35 is located on your machine. Make sure to add `%CATALINA_HOME%\bin` to your PATH.

## Stopping the Development tomcat server

When you want to stop the server, run the following commands.

On linux and Mac OS X:

    ./apache-tomcat-7.0.81/bin/shutdown.sh

or, on Windows:

    .\apache-tomcat-7.0.81\bin\shutdown.bat

# Install local mysql database

To run the application, you will need a local mysql database. This can't be distributed easily, but we can document the install and config process to simplify getting up to speed. 

## Download mysql for your Operating System

Community versions of the mysql product can be downloaded here: https://dev.mysql.com/downloads/

At a minimum install mysql server, but also consider installing MySQL Workbench for administrative access to the database. On first login with this tool the root user will have to change password from the temporary install password to the one below.

## Access configuration for the legacy web code

The legacy code uses the following connection information throughout the application in variable ways, for now, and until we clean this up, please make sure to create the root user with password "root" and use the default mysql server port 3306

    <Resource name="jdbc/testdb" auth="Container"
              type="javax.sql.DataSource" driverClassName="com.mysql.jdbc.Driver"
              url="jdbc:mysql://localhost:3306/robocode"
              username="root" password="root" maxActive="20" maxIdle="10" maxWait="-1"/>
    </Context>

This was recently updated, because the password is actually hard coded in the tsp files as "root"

## Creating the robocode schema

We have a backup of a working legacy database, this can be restored by running the sql script connected to the mysql database. On a Mac or Unix OS this can be done on the command line or within Workbench on any OS. As an example, here is the command on the former:

    mysql -u root -p < ./dba/robocode-john091617.sql 
    Enter password: 

This creates the needed tables for the legacy application, it should begin working if you have everything correctly configured.

If the above command fails to start the needed tables, install and start MySQL workbench, goto file->run sql script, 
then browse and enter the sql file from .dba/ directory.

# Running Robocode

Once you have all the prerequisites installed and Tomcat is running, go to http://localhost:8080/roboweb to access the application. If you see a login screen then use the userid: admin with password: admin to login.

On Node 5, Robocode is running on 8082.