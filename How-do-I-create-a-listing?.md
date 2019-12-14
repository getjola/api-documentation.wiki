**Parameters:**
1. email
2. sessid
3. description
4. appURL
5. title

> If none of these parameters are provided the API will return `Invalid Credentials`.

**URL:**

`https://jola.gq?email=<email>&sessid=<sessid>&desc=<description>&title=<title>`

**Returns:**
* `good` - if everything worked out fine
* `Invalid Permissions` - if user is not an employer
* `Invalid Credentials` - if person isn't whom the claim to be

