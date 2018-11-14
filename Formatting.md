## Formatting

### xml.format.enabled : 

  Set to `false` to disable XML formatting. Defaults to `true`. 
***
### xml.format.splitAttributes :  

  Set to `true` to split node attributes onto multiple lines during formatting. Defaults to `false`.

  ```xml
  <project a="1" b="2" c="3"></project>
  ```
  becomes...
  ```xml
  <project 
      a="1" 
      b="2" 
      c="3"></project>
  ```

***

### xml.format.joinCDATALines :  

  Set to `true` to join lines in CDATA content during formatting. Defaults to `false`.
  ```xml
  <![CDATA[This
  is
  a
  test
  ]]>
  ```
  becomes...
  ```xml
  <![CDATA[This is a test ]]>
  ```
***

### xml.format.joinContentLines : 

  Set to `true` to join lines in node content during formatting. Defaults to `false`.
  ```xml
  <project>
    This
    is
     Content
  </project>
  ```
  becomes...
  ```xml
  <project>This is Content </project>
  ```
***
### xml.format.joinCommentLines : 

  Set to `true` to join lines in comments during formatting. Defaults to `false`.
  ```xml
  <!-- This
  is
  my

  comment -->
  ```
  becomes...
  ```xml
  <!-- This is my comment -->
  ```
 
***
### xml.format.spaceBeforeEmptyCloseTag : 

  Set to `true` to insert a space before the end of self closing tags. \nExample:\n  <tag/> -> <tag />
  ```xml
  <tag/>
  ```
  after format, becomes...
  ```xml
  <tag />
  ```
