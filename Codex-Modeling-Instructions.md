# Modeling a Codex #

Modeling a codex is one of our fundamental infrastructure tasks. It is absolutely vital to the project because it encodes important information about what a codex contains and where it is.

## What is in a Codex Model? ##

A Codex Model is a simple file of five values separated by comma (.csv). Each row is designated by a 'return' space. If any values contain a comma, the whole value should be wrapped in "quotation marks" to preserve the integrity of the file. These are the five values in a Codex Model:
	- Folio: this is the unique URN for a folio object. See your project ReadMe for the correct URN format
	- Sequence: the numerical order in which a page appears in a codex (1, 2, 3 ...)
	- RV: whether a side is a 'recto' or 'verso'
	- Label: a description of the object, this should be nearly the same for every entry except for the page number
	- Default Image: this is the unique URN for the image. See your project ReadMe for the correct URN format

## How To Edit the Codex Model ##

One of the advantages of using github is that you can edit directly in a web browser. The csv file for your Codex Model should be located in the 'collections' folder in your repository. When you want to edit, click the pencil icon at the top right corner. Make any changes you want to the document, then scroll down and commit your changes. Github even lets you enter in a commit message, which is a nice way to keep track of your progress.