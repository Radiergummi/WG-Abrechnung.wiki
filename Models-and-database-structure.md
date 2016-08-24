# Index
1.  [User](#user)
2.  [User model structure](#user-model-structure)
3.  [User model fields](#user-model-fields)
4.  [User model methods](#user-model-methods)
5.  [Invoice](#invoice)
6.  [Invoice model structure](#invoice-model-structure)
7.  [Invoice model fields](#invoice-model-fields)
8.  [Invoice model methods](#invoice-model-methods)
9.  [Tag](#invoice)
10. [Tag model structure](#tag-model-structure)
11. [Tag model fields](#tag-model-fields)
12. [Tag model methods](#tag-model-methods)
13. [Invitation](#invoice)
14. [Invitation model structure](#invitation-model-structure)
15. [Invitation model fields](#invitation-model-fields)
16. [Invitation model methods](#invitation-model-methods)
17. [Event](#invoice)
18. [Event model structure](#event-model-structure)
19. [Event model fields](#event-model-fields)
20. [Event model methods](#event-model-methods)

All individual Mongoose models are described below.

## User
A *user* represents a physical person. It posesses authentication credentials for logging into flatm8 as well as a user role and data used to connect users to invoices.

### User model structure

````javascript
var userSchema = mongoose.Schema({
  firstName:      String,
  lastName:       String,
  email:          { type: String, unique: true, required: true },
  language:       { type: String, default: 'de_DE' },
  creationDate:   { type: Date, required: true },
  role:           { type: String, default: 'normal' },
  authentication: {
    username:     { type: String, unique: true, required: true },
    password:     { type: String, required: true }
  },
  color:          { type: String, default: 'rgba(150,150,150,1.0)'}
});
````

### User model fields

| field name                | description                                                 | default value           |
|---------------------------|-------------------------------------------------------------|:-----------------------:|
| `firstName`               | the users first name                                        | /                       |
| `lastName`                | the users last name                                         | /                       |
| `email`                   | the users email address                                     | /                       |
| `language`                | the users individual language preference                    | [default from config]   |
| `creationDate`            | the users creation date                                     | /                       |
| `role`                    | the user role - either admin or normal                      | `normal`                |
| `authentication.username` | the login name                                              | /                       |
| `authentication.password` | the login password hash                                     | /                       |
| `color`                   | the user color (used mainly for the statistics graph color) | `rgba(150,150,150,1.0)` |

### User model methods

| method name      | description                                         | parameters                                    |
|------------------|-----------------------------------------------------|-----------------------------------------------|
| `validPassword`  | checks whether a password matches the users hash    | `password`: the plaintext password to compare |
| `isAdmin `       | checks whether the user has its role set to `admin` | /                                             |


## Invoice
the *invoice* model represents an invoice or a receipt with a sum. It can be created with a date only (so the sum can be added later in case the user is in a hurry), but will always reference the user it has been created by. Invoices also carry an array of references to tags, if the user entered any. Images, on the other hand, are named as `/images/invoices/{user._id}/{invoice._id}.jpg`, so they are not linked to the database at all.

### Invoice model structure

````javascript
var invoiceSchema = new mongoose.Schema({
  user:         { type: ObjectId, ref: 'user', required: true },
  creationDate: { type: Date, required: true },
  sum:          {
    type: Number, get: function (sum) {
      return sum / 100;
    }
  },
  tags:         [
    { type: ObjectId, ref: 'tag' }
  ]
});
````

### Invoice model fields

| field name     | description                                                           | default value |
|----------------|-----------------------------------------------------------------------|:-------------:|
| `user`         | a reference to the user document who created this invoice             | /             |
| `creationDate` | the date this invoices has been created                               | /             |
| `sum`          | the sum of this invoice for calculation. custom getter devides by 100 | /             |
| `tags`         | an array of references to tag documents for this invoice              | /             |

### Invoice model methods

| method name        | description                                                                  | parameters |
|--------------------|------------------------------------------------------------------------------|------------|
| `getHTMLInputDate` | retrieves the creation date in a usable form for HTML5 date input elements   | /          |
| `getFormattedDate` | retrives a human-readable date representation                                | /          |


## Tag
The *tag* model represents a content description tag for invoices. Thereby, users can individually categorize their invoices with custom tags without being restricted in predefined or centrally managed categories. Tags are stored with an associated color, so as soon as users enter an already known tag, it will appear in its own, unique color.

### Tag model structure

````javascript
var tagSchema = mongoose.Schema({
  name:  { type: String, required: true, unique: true },
  color: { type: String, required: true }
});
````

### Tag model fields

| field name | description                             | default value |
|------------|-----------------------------------------|:-------------:|
| `name`     | the tag inscription name                | /             |
| `color`    | the tag color for easier identification | /             |

### Tag model methods
None.


## Invitation
the *invitation* model represents an invitation to register with the current instance of flatm8, sent to an email address. It was necessary to create a database collection for invitations since the token and its associated date have to be stored somewhere persistently.

### Invitation model structure

````javascript
var invitationSchema = mongoose.Schema({
  token:   { type: String, required: true },
  expires: { type: Date, required: true },
  sentTo:  { type: String, required: true }
});
````

### Invitation model fields

| field name | description                                     | default value |
|------------|-------------------------------------------------|:-------------:|
| `token`    | the unique token used to identify an invitation | /             |
| `expires`  | the date the invitation expires (now + 3 days)  | /             |
| `sentTo`   | the email address the invitation was issued to  | /             |

### Invitation model methods
None.


## Event
the *event* model represents a global notification, like a user-login or a database modification. These events can be viewed by admin users and allow for unbiased tracking of data changes or attack prevention. Events are not fully implemented yet (08/2016).

### Event model structure

````javascript
var eventSchema = mongoose.Schema({
  name:   { type: String, required: true },
  origin: { type: String, default: 'system' },
  level:  { type: String, default: 'info' },
  date:   { type: Date, required: true },
  data:   Object
});
````

### Event model fields

| field name | description                                                            | default value |
|------------|------------------------------------------------------------------------|:-------------:|
| `name`     | the event short name (full description in translations)                | /             |
| `origin`   | the event origin or actuator. will be a user, an IP or just the system | 'system'      |
| `level`    | the event severity level (debug, info, warning, error, critical)       | 'info'        |
| `date`     | the date the event happened                                            | /             |
| `data`     | additional arbitrary data. optional.                                   | /             |

### Event model methods
None.
