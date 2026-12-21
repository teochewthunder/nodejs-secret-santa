# nodejs-secret-santa (TBA)

- npm install --save express
- npm install --save express-handlebars
- npm install --save nodemailer

## Routes
`GET: /`
Index page which captures the number of santas needed. Minimum of 3 is enforced.

`GET: /santas/:no_of_santas`
Validation page for dana entry, for the specified number of santas in `no_of_santas`. Name and Email textboxes are duplicated for every santa.

`POST: /process/`
Form processing page that sends emails to these Santas. Server-side functionality iterates through all email addresses and sends email using an `await` async operation.

## Client-side functions
- `gotoStart()`: Simple redirect to `index` route.
- `gotoSantas()`: Simple redirect to `santas` route
- `gotoEmail()`: Perform validation by calling `validate()`. Submit form only when there are no errors.
- `populate(id)`: Change displayed email for assignee accordingly when email for Santa is changed.
- `isLocked()`: Checks that at least one field is set to read-only, and assumes all are read-only if so, returning `true`. Returns `false` otherwise.
- `validate()`: Check that all name and email textboxes confirm to validation rules. Also check that emails are not duplicated. Any errors detected at an element will have that element styled using the `error` CSS class.
- `reassign()`:
  - Warn user that from this point on, all values are fixed.
  - Create a temporary array of all existing index values of Santas, `assignmentIndex`.
  - Create a temporary array to hold new values, `assignedSantas`.
  - Randomly populate `assignedSantas` from `assignmentIndex`, saving both email and original index.
  - In effect, `assignedSantas` is the original list of Santas but resorted randomly.
  - Each Santa in the new list has the next Santa randomly assigned as its assignee, and the last Santa is the Santa for the first Santa. This ensures that everyone is assigned to exactly one Santa.
