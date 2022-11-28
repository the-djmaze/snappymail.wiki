# General overview about SnappyMail
## History of SnappyMail

SnappyMail is a fork of the [RainLoop Webmail Project](https://github.com/RainLoop/rainloop-webmail). RainLoop was initially  written by Timur Usenko who worked at the company AfterLogic and who wrote the MailSo library. In RainLoop and SnappyMail MailSo is used to handle the main part of the IMAP communication.
The SnappyMail fork was initiated by the-djmaze because RainLoop does not seemed to be maintained regularly and had multiple security issues. SnappyMail therefore contains the code of Rainloop, but has been modified a lot to bring it to a next level.

# The SnappyMail Extensions System (Plugins)
## General information

Plugins extend the functionality of SnappyMail. Administrators of a SnappyMail installation can activate extensions by entering in the Admin Panel of SnappyMail -> menu "Extensions" and checking the checkbox "Enable extensions". \
On the same menu you can find a list of plugins available for installation. This list points to the official [plugin repository of SnappyMail](https://github.com/the-djmaze/snappymail/tree/master/plugins). \
The source code of installed extensions is placed on your webserver inside the SnappyMail folder under `_data_/_default_/plugins/`. Therefore you can also install "non official" extensions or plugins in development by coping their code into a subfolder of this folder - keep in mind to set the correct access rights on this new files.

## How SnappyMail initializes the plugins
