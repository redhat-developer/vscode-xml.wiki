## File Associations

  Can be accessed through `xml.fileAssociations`.

  Provides ability to associate a schema with a file pattern.
  
  Example: 
  ```json
  [
    {
     "systemId": "path/to/file.xsd", 
     "pattern": "file1.xml"
    },
    {
     "systemId": "http://www.w3.org/2001/XMLSchema.xsd",  
     "pattern": "**/*.xsd"
    }
  ]
  ```  

##  Server VM Arguments 

  Can be accessed through `xml.server.vmargs`.

  Setting up proxy:
 
  A proxy can be defined in the following way if there is a system proxy:

  ```
  -Djava.net.useSystemProxies=true -Dhttp.proxyUser=<user> -Dhttp.proxyPassword=<password>
  ```

   or if there is not a system proxy:

  ```
  -Dhttp.proxyHost=<proxy_host> -Dhttp.proxyPort=<proxy_port> -Dhttp.proxyUser=<user>
  -Dhttp.proxyPassword= <password> -Dhttps.proxyHost=<proxy_host> -Dhttps.proxyPort=<proxy_port> 
  ```
  
## Schema Caching

  Schemas defined in XML Documents are cached locally for speed improvements.

  They are stored in `~/.lsp4xml/`.