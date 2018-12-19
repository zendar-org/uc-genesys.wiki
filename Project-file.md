This file is used to define:
* the identification of the "Build" project
* the names of the files and directories used to compile the generator program and when it's run
* the properties associated to the compilation

The following tags may be used in the Build file.

# project

* Description: this tag is the root of the XML document
* Parent tag: none (root tag)
* Attributes: none
* Value: none
* Sub-tags: [[#identification]], [[#properties]], [[#directories]], [[#files]]

# identification

* Description: this tag embeds the identification properties of the project: its name and code
* Parent tag: [[#project]]
* Attributes: none
* Value: none
* Sub-tags: [[#name]], [[#code]]

# name

* Description: this tag defines the name of the character generator
* Parent tag: [[#identification]]
* Attributes: none
* Value: name of the generator program
* Sub-tags: none

# code

* Description: this tag defines the code of the character generator
* Parent tag: [[#identification]]
* Attributes: none
* Value: code of the generator program. It is a unique short code that it going to be used as a part of filenames. So prefer using alphanumeric characters from ASCII7 character set (0-9 A-Z a-z) and underscore, minus, plus or dot. The code is limited to 7 characters.
* Sub-tags: none

# properties

* Description: this tag is used to embed all settings
* Parent tag: [[#identification]]
* Attributes:
