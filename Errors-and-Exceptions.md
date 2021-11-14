Any method of ImapClient or Pop3Client can thrown an exception.

The most common cases are when the email server responses with an error to a request sent. Such responses would be thrown as '''Exception''' (or a specific '''ImapClientException'''. '''Pop3Client''' doesn't have a specific exception class).
