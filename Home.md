# StrictXML Library
> open-source & cross-plateform. Gives simple tools for c++ developpers to write, read a Xml document.
StrictXml : Strict for simplicity, Xml for data structuration.
## Tag Type 
1. `<  ` `  >` Regular Tag 
1. `</ ` `  >` Closing Tag
1. `<  ` ` />` Selfclosing Tag
1. `<?  ` ` ?>` Script Tag 
1. `<!  ` `  >` Doctype Tag
1. `<!--` `-->` Comment Tag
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
* addXml(xml) **[concerned] TagRegular**
* removeXml(index) **[concerned] TagRegular**
* replaceXml(index, xml) **[concerned] TagRegular**
* getAttributeValueOrElse(attr, other)
* getXmlCount()
* getXml(index)

>  TagRegular TagClosing TagDoc TagScript TagSelfclosing XmlText TagComment
* toString(indent) 
* save(std::ofstream&, indent)

****

## XmlDocument


## Writing Rules
**Anywhere**
>  ` \ ` Makes the next character handled concidered as a regular character
>  `" "` Makes a string section where any charactere can be put in it

**Tag Arguments**
>  `arg="abc"` An argument must be named (conventionnal namming) then glued to an `=` symbol and the glued with a string section `" "`. `arg= "abc"` or `arg ="abc"` are forbidden.

**Conventionnal Namming**
>  `=` `<` `>` symbols are forbidden (except if `\` is used before them)

## XmlParser
### Parser operation
* `XmlParser(const Xml* root)` define the root xml as the absolute ancestor (can't access to siblings)
* `next()` go to the next siblings xml tag, if there is no next return false else true
* `previous()` go to the previous siblings xml tag, if there is no previous return false else true
* `forward(size_t daughter)` go to the daughter of the current xml tag, if there is no forward return false else true
* `backward()` go the parent xml, return false if the current xml is the absolute ancestor else true
* `current()` return the current xml