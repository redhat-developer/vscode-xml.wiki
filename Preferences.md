xml.server.vmargs: 
  Setting up proxy
 
  A proxy can be defined in the following way:

  ```
  -Djava.net.useSystemProxies=true -Dhttp.proxyUser=<user> -Dhttp.proxyPassword=<password>
  ```

  if there is a system proxy or

  ```
  -Dhttp.proxyHost=<proxy_host> -Dhttp.proxyPort=<proxy_port> -Dhttp.proxyUser=<user>
  -Dhttp.proxyPassword= <password> -Dhttps.proxyHost=<proxy_host> -Dhttps.proxyPort=<proxy_port> 
  ```
  