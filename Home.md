# StrictXML Library
> open-source & cross-plateform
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
* getName() **[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getText() **[concerned] TagDoc TagScript XmlText TagComment**
* setName(const std::string&) **[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* removeAttribute(const std::string& attr) **[concerned] TagRegular TagSelfclosing**
* setAttribute(const std::string& attr, const std::string& value) **[concerned] TagRegular TagSelfclosing**
* setText(const std::string& value)
* addXml(std::unique_ptr<Xml> xml)
* removeXml(size_t index)
* replaceXml(size_t index, std::unique_ptr<Xml> xml)
* getName()
* isAttribute(const std::string& name)
* getAttributeValueOrElse(const std::string& attr, const std::string& other)
* getText()
* getXmlCount()
* getXml(size_t index)
* toString(const std::string& indent)
* save(std::ofstream&, const std::string& indent)

****

## XmlDocument


## Writing Rules
**Anywhere**
>  ` \ ` Makes the next character handled concidered as a regular character
>  `" "` Makes a string section where any charactere can be put in it

**Tag Arguments**
>  `arg="abc"` An argument must be named (conventionnal namming) then glued to an `=` symbol and the glued with a string section `" "`

**Conventionnal Namming**
>  `=` `<` `>` symbols are forbidden (except if `\` is used before them

## XmlParser
### Parser operation
* `XmlParser(const Xml* root)` define the root xml as the absolute ancestor (can't access to siblings)
* `next()` go to the next siblings xml tag, if there is no next return false else true
* `previous()` go to the previous siblings xml tag, if there is no previous return false else true
* `forward(size_t daughter)` go to the daughter of the current xml tag, if there is no forward return false else true
* `backward()` go the parent xml, return false if the current xml is the absolute ancestor else true
* `current()` return the current xml