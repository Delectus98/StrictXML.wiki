# StrictXML Library (CppXml)
> open-source & cross-plateform. Gives simple tools for c++ developpers to write, read a Xml document.
StrictXml : Strict for simplicity and for pickyness, Xml for data structuration.
## Tag Type 
1. `<  ` . `  >` Regular Tag 
1. `</ ` . `  >` Closing Tag
1. `<  ` . ` />` Selfclosing Tag
1. `<?  ` . ` ?>` Script Tag 
1. `<!  ` . `  >` Doctype Tag
1. `<!--` . `-->` Comment Tag
1. `abcd` Textual Content
1. `ErrorTag` 

## Tag Functions
_Tags that are not concerned by a function throws an XmlException_
>  TagRegular TagClosing TagDoc TagScript TagSelfclosing
* getName() 
* setName(name)
>  TagDoc TagScript XmlText TagComment
* getText()
* setText(value)
>  TagRegular TagSelfclosing
* removeAttribute(attr)
* setAttribute(attr, cvalue) 
* isAttribute(name)

>  TagRegular
* addXml(xml)
* removeXml(index)
* replaceXml(index, xml)
* getAttributeValueOrElse(attr, other)
* getXmlCount()
* getXml(index)

>  TagRegular TagClosing TagDoc TagScript TagSelfclosing XmlText TagComment
* toString(indent) 
* save(std::ofstream&, indent)

****

## XmlDocument
### Ill formed document cases
1. Opening Regular Tag but do not close it with Closing Tag
1. Writing a specific tag type without glued tag type identifier to the chevrons
1. Writing a tag argument without value
1. Not writing a tag argument inside a Regular Tag or Selfclosing Tag
1. Writing a tag argument assignation with spaces between argument name or argument value or `=` symbol
1. Use special char at wrong place without `\`
1. Writing a closing tag whereas there is no regular tag with the same name
1. Writing tags inside tag head


## Writing Rules
**Anywhere**
>  ` \ ` Makes the next character handled concidered as a regular character (Removes the next character's semantic). Replace '&' operator from html. Can't be use for naming tag and for naming arguments.

>  `" "` Makes a string section where any character can be put in it except if `\` is used (how to put `\` between quotes : `"\\"` -> `"\"`). The backslash surpasses the quotation marks on the semantic conflict.

**Tag Arguments**
>  `arg="abc"` An argument must be named (conventionnal namming) then glued to an `=` symbol and the glued with a string section `" "`. `arg= "abc"` or `arg ="abc"` are forbidden.

**Conventionnal Namming**
>  `"` `=` `<` `>` `/` ` ` symbols are forbidden (except if `\` is used before them even if it's not advised).

**Conventionnal Attribute Namming (Attributes Name, Tag Name)**
*  name (conventionnal namming)
*  `=`
* `"` value `"` (where value can't contains `"` except if `\` is place before)

**Conventionnal StrictXml Document Text**
>  `"` `<` `>` symbols are forbidden (except if `\` is used before them even if it's not advised) for XmlText


## XmlParser
### Parser operation
* `XmlParser(const Xml* root)` define the root xml as the absolute ancestor (can't access to siblings)
* `next()` go to the next siblings xml tag, if there is no next return false else true
* `previous()` go to the previous siblings xml tag, if there is no previous return false else true
* `forward(size_t daughter)` go to the daughter of the current xml tag, if there is no forward return false else true
* `backward()` go the parent xml, return false if the current xml is the absolute ancestor else true
* `current()` return the current xml