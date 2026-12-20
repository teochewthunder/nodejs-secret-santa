# nodejs-secret-santa (TBA)

- npm install --save express
- npm install --save express-handlebars
- npm install --save nodemailer

## Routes
`GET: /`
Index page which captures the number of santas needed. Minimum of 3 is enforced.

`GET: /santas/:no_of_santas`
Validation page for dana entry, for the specified number of santas in `no_of_santas`.

`POST: /process/`
Form processing page that sends emails to these Santas.

## Client-side functions
- `gotoStart()`:
- `gotoSantas()`:
- `gotoEmail()`:
- `populate(id)`:
- `isLocked()`:
- `validate()`:
- `reassign()`:
