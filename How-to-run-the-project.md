1. `cd` to Colfusion/Colfusion and run `./up.sh`
2. if you need OpenRefine  
  2.1 if you need to debug it, then run from your IDE  
    2.1.1 Build by right clicking on `build.xml` in Project Explorer and selecting `Run as -> Ant Build`  
    2.1.2 Run by right clicking on `IDEs->eclipse->Refine.launch` in Project Explorer and selecting `Run/Debug as -> Refine`  
  2.2 if you don't need to debug it, then you simply run it from from terminal:  
    2.2.1 `cd` to Colfusion/CofusionOpenRefine and run `./refine` (make sure ColfusionServer project was build before that with maven)
3. Run `Tomcat` server (right click on it in `Servers` tab and select `Start`)

ColfusionWeb will be accessible at http://192.168.33.10/  
MySQL, Neo4j, Karte will be accessible at http://192.168.33.11/  
ColfusionServer (REST) and OpenRefine will run on your local host os.

To stop everything, just stop tomcat in eclipse, and OpenRefine (if you run in eclipse) or kill it if you run it in the terminal. Then either run `./suspend.sh` in Colfusion/Colfusion folder (if you want to make colfusionweb and other required systems to go to "sleep") or `./destroy.sh` (if you want to completely remove vertual machines that run colfusonweb and other required systems).