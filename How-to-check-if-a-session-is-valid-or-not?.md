# How do you check if a session is valid or not?
> If you don't know what session id are or how to make one, read _https://github.com/getjola/api-documentation/wiki/How-to-create-or-delete-a-session-id-for-a-user._

The API has a handy-dandy URL that allows you to see if a session id is valid or not. 

**Parameters Needed:**
1. email
2. password

> If none of these parameters are provided the API will return `Invalid Credentials`

**URL:**
`https://jola.gq/checksession?email=<email>&password=<password>`.
You should replace <email> with the user email and <password> with the users password.
