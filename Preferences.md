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

Use `xml.codeLens.enabled` in order to enable or disable code lens.

Code lens is provided in `.dtd` files to show where elements defined in the DTD are referenced.
For instance, in the following code:

```dtd
<!ELEMENT letter (to, from, title, body)>
<!ELEMENT to (#PCDATA)>
<!ELEMENT from (#PCDATA)>
<!ELEMENT title (#PCDATA)>
<!ELEMENT body (#PCDATA)>
```

There will be a code lens entry after the first line that points from the
definition of the element `to` to where it is used in the definition of the
element `letter`.

Code lens is also provided in `.xsd` files. It shows where top level types
and elements are referenced. For instance, in the following code:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    targetNamespace="http://example.org/my-example"
    xmlns:NS="http://example.org/my-example">
  <xs:element
      name="root-element"
      type="NS:yell" />
  <xs:simpleType name='yell'>
    <xs:restriction base='xs:string'>
      <xs:pattern value='[AZ]+!'></xs:pattern>
    </xs:restriction>
  </xs:simpleType>
</xs:schema>
```

There will be a code lens above the line where the `yell` type is defined
that points to where it is referenced when defining the `root-element` element.

