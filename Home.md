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
* getName()
**[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getText()
**[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getName()
**[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* getText()
**[concerned] TagRegular TagClosing TagDoc TagScript TagSelfclosing**
* setName(const std::string& value) = 0;
*removeAttribute(const std::string& attr) = 0;
*setAttribute(const std::string& attr, const std::string& value) = 0;
* setText(const std::string& value) = 0;
* addXml(std::unique_ptr<Xml> xml) = 0;
* removeXml(size_t index) = 0;
*  replaceXml(size_t index, std::unique_ptr<Xml> xml) = 0;
*    virtual const std::string& getName() const = 0
*    virtual bool isAttribute(const std::string& name) const = 0;
*    virtual const std::string& getAttributeValueOrElse(const std::string& attr, const std::string& other) const = 0;
*    virtual const std::string& getText() const = 0;
*    virtual size_t getXmlCount() const = 0;
*    virtual const Xml* getXml(size_t index) const = 0;
*    virtual Xml* getXml(size_t index) = 0;
*    virtual std::string toString(const std::string& indent) const = 0;
*    virtual bool save(std::ofstream& stream, const std::string& indent) const = 0;


****

## XmlDocument


## Rules
* ` \ ` Makes the next character handled concidered as a regular character
* `" "` Makes a string section where any charactere can be put in it
* `arg="abc"`

## XmlParser
### Parser operation
