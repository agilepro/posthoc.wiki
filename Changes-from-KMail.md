PostHoc started like with the name "KMail".  In updating to the new name, these changes were made:

* Name in the UI was changed everyplace
* main classes are PostHocServlet and PostHocConfig now
* package name changed to org.workcast.posthoc
* new DataLocation.properties file that ONLY holds the location of the data folder, and it is ONLY read from the WEB-INF folder.   Previously this was in config.txt, but that was confusing.  The new name makes it clear exactly what this file is used to specify.
* configuration is in Config.properties file.   It contains ONLY the server name and port number.  There is a default version of that in the WEB-INF file, but the only version that is used to supply values is in the data folder. 
* log trace statements changed to Post Hoc.
* reads and displays the build number in the server info dialog