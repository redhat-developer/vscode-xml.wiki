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

  Please see [XMLValidation#xml-file-association](XMLValidation#xml-file-association) for more information.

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

## Catalogs

  Can be accessed through `xml.catalogs`.

  Catalogs describe a mapping between external entity references and locally cached equivalents.

  The format should include local files and look like:

  ```json
  "catalogs": [
    "catalog.xml",
    "catalog2.xml"
  ]
  ```
## Grammar

  Can be accessed through: `xml.problems.noGrammar`

  When there are issues with grammar constraints like (Catalogs or Associations not properly configured)
  you can set message severity of the message the client will receive.

  Options:

*  ignore
*  hint **(default)**
*  info
*  warning
*  error

## Server Cache Path

Set custom path for cached schemas (eg: XSD).
The path must be absolute, and works with the '~' shortcut for the home directory.

eg: `~/cache/.lemminxCache`

The default path is: `~/.lemminx`.

## Formatting

See the [Formatting page](Formatting).

## Code Lens

Use `xml.codeLens.enabled` in order to enable or disable code lens. Please see [Code Lens page](./CodeLens) for more information.
