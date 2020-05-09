Welcome to the church-api wiki!

It serves GraphQL endpoints for the following structures:

# Events

## Data model

| Field         | Type           | Example                      |
| ------------- | -------------- | ---------------------------- |
| ID            | Number         |                              |
| Title *       | String         | For Her                      |
| Subtitle      | String         |                              |
| Description   | String         |                              |
| Address       | String         | n/a                          |
| Speaker       | String         |                              |
| Start Date *  | timestamp      |                              |
| End Date      | timestamp      |                              |
| Image URL     | String         |                              |
| Published     | Boolean        |                              |
| Form ID       | Number         | Reference to form            |

# Forms

## Data model

| Field         | Type           | Example                         |
| ------------- | -------------- | ------------------------------- |
| ID            | Number         |                                 |
| Name          | String         |                                 |
| Description   | String         | Meta information about the form |
| Configuration | JSON.          |                                 |
| Event ID      | Number         |                                 |
| Group ID      | Number         |                                 |

## API endpoint

## Form configuration

Inspired by [schemaform.io](http://schemaform.io)

### Schema to form type

| Schema             |   Form type  |
|:-------------------|:------------:|
| "type": "string"   |   text       |
| "type": "number"   |   number     |
| "type": "boolean"  |   checkbox   |
| "type": "object"   |   fieldset   |
| "type": "string" and a "enum" | select |
| "type": "array" and a "enum" in array type | checkboxes |
| "type": "array" | array |

### Form configuration

```javascript
{
  "title": "Form title",
  "properties": {
    "name": {
      "title": "Name",
      "type": "string"
    },
    "email": {
      "title": "Email",
      "type": "string",
      "pattern": "^\\S+@\\S+$",
      "description": "We will send you updates."
    },
    "comment": {
      "title": "Comment",
      "type": "string",
      "maxLength": 20,
      "validationMessage": "What's up?"
    }
    "phone": {
      "title" : "Phone",
      "type": "number"
    },
    "privacy": {
      "title" : "I read and understood the Privacy Agreement"
      "type": "boolean"
    }
  },
  "required": [
    "name",
    "email",
    "phone",
    "privacy"
  ]
}
```

# Members

## Data model

| Field         | Type           | Example                      |
| ------------- | -------------- | ---------------------------- |
| ID *          | Number         |                              |
| E-Mail *      | String         |                              |
| Salutation *  | String         | Mr or Mrs                    |
| First Name *  | String         |                              |
| Last Name *   | String         |                              |
| Phone1        | String         | n/a                          |
| Phone2        | String         |                              |
| Created on *  | timestamp      |                              |

# Attendees

## Data model

| Field         | Type           | Example                      |
| ------------- | -------------- | ---------------------------- |
| Member ID *   | Number         |                              |
| Event ID *    | Number         |                              |
| Form answer * | JSON.          |                              |

## API endpoint

# Groups

## Data model

| Field         | Type           | Example                            |
| ------------- | -------------- | ---------------------------------- |
| ID *          |                |                                    |
| Title *       | String         |                                    |
| Subtitle      | String         |                                    |
| Description   | String         |                                    |
| Address       | String         |                                    |
| Published     | Boolean        |                                    |
| Image URL     | String         |                                    |
| Form ID *     |                |                                    |

## API endpoint

# Notifications

## Data model

## API endpoint