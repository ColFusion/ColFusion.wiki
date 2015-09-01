# To setup local development environment follow these steps:

1. Install:  
  [Java 8 including JDK](http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html),  
  [Tomcat 8](https://tomcat.apache.org/download-80.cgi),  
  [git](https://git-scm.com/downloads),  
  [virtual box](https://www.virtualbox.org/wiki/Downloads),  
  [vagrant](https://www.vagrantup.com/),  
  [maven 3](https://maven.apache.org/download.cgi),  
  [Eclipse IDE for Java EE](https://eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/marsr) (or if you prefer other Java IDE),  
  [SourceTree](https://www.sourcetreeapp.com/) (or if your prefer any other tool to manage git with GUI if you need it).

  Bellow instructions will be for Eclipse IDE only.

2. Anywhere on your computer create a folder and call it 'Colfusion'. Next three steps should be run in the terminal.

3. Clone this repository into folder created in step 2.

   > run `cd Colfusion && git clone https://github.com/ColFusion/ColFusion.git`

   Now you should have this folder structure:  
       >Colfusion\>Coflusion\>files from this repo

4. `cd` to Colfusion/Colfusion and run `./setup.sh`

   Now you should have this folder structure:  
     Colfusion \> Coflusion \> files from this repo  
     _________ \> ColfusionOpenRefine \> files from [this](https://github.com/ColFusion/ColfusionOpenRefine) repo  
     _________ \> ColfusionServer \> files from [this](https://github.com/ColFusion/ColfusionServer) repo  
     _________ \> ColfusionWeb \> files from [this](https://github.com/ColFusion/ColfusionWeb) repo  
     _________ \> PentahoKettle \> files from [this](https://github.com/ColFusion/PentahoKettle) repo  

5. Add `ColfusionOpenRefine` and `ColfusionServer` to your Java IDE.  
To add projects, for example, right click in Project Explorer in Eclipse and select `Import -> Import ...`  
Import `ColfusionServer` as `Maven->Existing Maven Project` and `ColfusionOpenRefine` as `General->Existing Project into Workspace`. After import `colfusionserverwar` and `OpenRefine` projects might show errors. If those errors only in xml and js files and there are 18 of them, then just ignore them for now.  

  You can use any text editor you like for the `ColfusionWeb` to edit html, javascript and php code (for example Sublime Text). You can just ignore the `PentahoKettle` folder but don't delete or move it.

6. Add `colfusionserverwar` project to Tomcat server in Eclipse. For that open `Servers` view. If you don't have any servers added there yet, then click on `No servers are available. Click this link to create a new server...` and follow pop up window instructions to add `Tomcat 8`. Then, or if you already have Tomcat server added, simply right click on the server and select `Add and Remove...` and add `colfusionserverwar`.

7. In the `Project Explorer`, expand the `Servers` node and then its child. Double click to edit `server.xml` file. Scroll all the way down and remove `##${maven.build.timestamp}` from the path attribute of the context tag. This will need to be fixed.

8. If you plan to run OpenRefine from Eclipse, then add two project dependencies. Right click on OpenRefine in Project Explorer and select `Properties`. Then select `Java Build Path` and then `Projects`. Click `Add` and add `colfusionserverdal` and `colfusionserverutil`.

9. Add all repos to your github GUI application (if you want to use any GUI for git).

Setup is complete. Go [here](How-to-run-the-project) for instructions on how to run the project.