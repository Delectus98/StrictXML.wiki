# StrictXML Library
> open-source & cross-plateform
## Tag Type 
1. `<  >` Regular Tag 
1. `</ >` Closing Tag
1. `< />` Selfclosing Tag
1. `<??>` Script Tag 
1. `<! >` Doctype Tag
1. `<!-->` Comment Tag
1. `abcd` Textual Content
1. `ErrorTag` 

## Tag Functions
_Tags that are not concerned by a function throws an XmlException_
* getName() **[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getText() **[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getName() **[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getText() **[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* setName(const std::string&)
* removeAttribute(const std::string& attr)
* setAttribute(const std::string& attr, const std::string& value)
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


## Rules
* ` \ ` Makes the next character handled concidered as a regular character
* `" "` Makes a string section where any charactere can be put in it
* `arg="abc"`

## XmlParser
### Parser operation
