This file is used to define:
* the identification of the "Build" project
* the names of the files and directories used to compile the generator program and when it's run
* the properties associated to the compilation

The following tags may be used in the Build file.

# <a name="project"></a> project

* Description: this tag is the root of the XML document
* Parent tag: none (root tag)
* Attributes: none
* Value: none
* Sub-tags: [[#identification]], [[#properties]], [[#directories]], [[#files]]

# <a name="identification"></a> identification

* Description: this tag embeds the identification properties of the project: its name and code
* Parent tag: [#project](#project)
* Attributes: none
* Value: none
* Sub-tags: [#name](#name), [#code](#code)

# <a name="name"></a> name

* Description: this tag defines the name of the character generator
* Parent tag: [#identification](#identification)
* Attributes: none
* Value: name of the generator program
* Sub-tags: none

# <a name="code"></a> code

* Description: this tag defines the code of the character generator
* Parent tag: [#identification](#identification)
* Attributes: none
* Value: code of the generator program. It is a unique short code that it going to be used as a part of filenames. So prefer using alphanumeric characters from ASCII7 character set (0-9 A-Z a-z) and underscore, minus, plus or dot. The code is limited to 7 characters.
* Sub-tags: none

# <a name="properties"></a> properties

* Description: this tag is used to embed all settings
* Parent tag: [#project](#project)
* Attributes:
