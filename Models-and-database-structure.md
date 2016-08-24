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
  firstName: String,
  lastName:  String,

  email:    { type: String, unique: true, required: true },
  language: { type: String, default: 'de_DE' },

  creationDate: { type: Date, required: true },

  role: { type: String, default: 'normal' },

  authentication: {
    username: { type: String, unique: true, required: true },
    password: { type: String, required: true }
  },

  color: { type: String, default: 'rgba(150,150,150,1.0)'}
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
| `validPassword ` | checks whether a password matches the users hash    | `password`: the plaintext password to compare |
| `isAdmin `       | checks whether the user has its role set to `admin` | /                                             |


## Invoice

## Tag

## Invitation

## Event