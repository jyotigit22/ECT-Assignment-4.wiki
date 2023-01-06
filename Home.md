#  **XML**

## Title - XML, the benefits of using XML, and how to use XML.

## Purpose Statement - This article's main purpose is to explain XML, the two benefits of using XML, and how XML can be used.


## What is XML

XML(eXtensible [Markup Language](https://www.britannica.com/technology/markup-language)) is one type of Markup Language that is designed to store, transmit and construct arbitrary data. It has a defined set of rules which is used for encoding data in a format that is both human and [machine-readable](https://opendatahandbook.org/glossary/en/terms/machine-readable/).

XML is used for distributing data over the internet. 

Using XML file format, two disparate systems can exchange information.

Information that an XML file contains -
* sender's information
* receiver's information
* heading.
* body(message)  _(defines XML)_

## Two benefits of using XML

### Benefits of using XML over HTML
XML and [HTML](https://www.javatpoint.com/what-is-html) both are markup languages but both are different and have different functions. Here, HTML is designed to display the data, mainly pointing to how data is presented where as XML is designed to carry data, mainly pointing to what data is. 
HTML tags are predefined whereas, in XML, there are no predefined tags. The author needs to define the tags.

E.g- Example of HTML 

`<body>`

`<h1>My name</h1>`

`<li>Jyoti</li>`

`<li>Female</li>`

`</body>`

Example of XML

`<Myname>`

`<name>Jyoti</name>`

`<gender>Female</gender>`

`</Myname>`

### XML simplifies tasks
Different computers contain different data in incompatible formats, which makes exchanging data a time-consuming task, especially for web developers (in the case where data needs to be transported from a system to an upgrade system). This process requires conversion of the huge amounts of data to an upgraded version, which may result in data loss. 

In the case of XML, data is stored in a text format which provides a software and hardware-independent process of storing, sharing, or transporting the data.

Using XML file format, it is also possible to expand or upgrade the data to a new operating system, application, or browser without any data loss.

XML file formats are understood by all kinds of reading machines like computers, voice machines people, etc. This makes data sharing and transporting more compatible. _(importance of using XML file format)_

## XML-How to use

XML is used to separate data from presentation. It has no information about how the data has to be displayed instead it carries the information about what data needs to be displayed.

XML file formats are also used for web development.

XML files can be read by a few Javascript codes which help in updating data on any HTML page.

XML coding format

`<?xml version="1.0" encoding="UTF-8"?>`

`<parent>`

`<child>`

`<grandchild>-------</grandchild>`

`</child>`

`</parent>`

E.g-

`<?xml version="1.0" encoding="UTF-8">`

`<jobdescription>`

`<job profile="teaching">`

`<title lang="en">Mathematics</title>`

`<school>Vibgyor</school>`

`<year>2011</year>`

`</job>`

`<job profile="educating">`

`<title lang="en">Science</title>`

`<school>Delhi Public School</school>`

`<year>2014</year>`

`</job>`

`<job profile="teaching">`

`<title lang="en">English Language</title>`

`<school>Okaridge International School</school>`

`<year>2018</year>`

`</job>`

`</jobdescription>`

### Conclusion

XML files are machine-readable. It helps in sharing and transporting data across the internet. For software developers, it is required to have a good knowledge and understanding of XML. It is extensible and self-descriptive.