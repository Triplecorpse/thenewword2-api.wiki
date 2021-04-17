(r) - required field

(h) - comes in headers

***

POST user/login

* login (r): string // nickname or any other valid string to login
* password (r): string // password for current user
* token (r): string // recaptcha token

***

POST user/register

* login (r): string // nickname or any other valid string to login
* email (r): string // user's email
* password (r): string // password for current user
* token (r): string // recaptcha token

***

GET user/validate
_not implemented_

* token (h r): string // JWT token

***

PUT user
_not implemented_

* token (h r): string // JWT token
* login: string // nickname or any other valid string to login
* email: string // user's email
* password: string // password for current user
* token: string // recaptcha token