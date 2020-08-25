vscode-xml provides the capability to report XML syntax error when the XML is broken:

But you can validate too your XML with a grammar (XSD, DTD). To do that you must associate your XML with a grammar. Once you did that, you benefit with:

 * XML validation based on the grammar.
 * XML completion based on the grammar.
 * XML hover based on the grammar to show documentation.

To associate your XML with a grammar you can use several strategies:

 * xsi:noNamespaceLocation for XSD
 * xsi:schemaLocation for XSD
 * DOCTYPE for DTD
 * [xml-model](https://www.w3.org/TR/xml-model/) processing instruction for XSD, DTD
 * XML catalog for XSD, DTD
 * XML file association for XSD (DTD is not supported for the moment, see [issue 184](https://github.com/redhat-developer/vscode-xml/issues/184))