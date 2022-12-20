# What SnappyMail is and what not
SnappyMail is a web-based email client you can use to access your mails on an IMAP server and send mails using an SMTP server. You can also filter your mails using SIEVE rules (for example an automatic vacation responder) if the mail server you use supports this. \
As you can see SnappyMail relies on mail servers to work - it does not bring an own IMAP / SMTP server with it nor will it be able to cache your mails.

If you experience **slow performance** inside of SnappyMail keep in mind that SnappyMail only interacts with the servers you defined inside the "Domain" configuration. Specially on large mailboxes the speed of the IMAP server is important and if it uses good indexes. \
As you can see very often performance problems lay on the server side but you can fine tune SnappyMail with various settings to disable specific capabilities that cause slowdowns on some servers or set limits for the number of mails that gets fetched. We will see this options in the following menus.

SnappyMail **does not store your login credentials to use it for automation** and also does not have **scheduled processes** running on the server. This means you can't for example schedule to send mails on a specific time. SnappyMail will also not fetch automatically your mails from the IMAP servers when you're not logged in.

# Structure of the data directory
TBD: description of folders and files inside the data directory of SnappyMail.

# The SnappyMail Admin Panel
## How to access the Admin Panel
After installing SnappyMail you can use the URL `https://example.com/?admin` to access the Admin Panel of SnappyMail.

## Menu "General"
## Menu "Domains"
## Menu "Login"
## Menu "Branding"
## Menu "Contacts"
## Menu "Security"
## Menu "Extensions"
## Menu "Config"
## Menu "About"