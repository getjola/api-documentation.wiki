# How do you create a Session ID for a user?
A session id is a parameter needed for requests sent to the API that send back sensitive information. Instead of storing the password in localStorage we can keep the sessionID.

**Parameters Needed**
1. email
2. password

> If none of these parameters are provided the API will return `Invalid Credentials`

**URL:**
`https://jola.gq/sessid?email=<email>&password=<password>`

You should replace <email> with the user email and <password> with the users password.