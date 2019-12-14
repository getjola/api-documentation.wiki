# How do you create or delete a Session ID for a user?
A session id is a parameter needed for requests sent to the API that send back sensitive information. Instead of storing the password in localStorage we can keep the sessionID.

**Parameters Needed**
1. email
2. password

> If none of these parameters are provided the API will return `Invalid Credentials`

**URL:**
`https://jola.gq/sessid?email=<email>&password=<password>`

You should replace <email> with the user email and <password> with the users password.

> Please make sure that session ID are deleted before creating a new one for that user. This can by sending a request to `https://jola.gq/deletesessid?sessid=<sessid>`. Make sure that you are a replacing <sessid> with the sessid that you want to invalidate.