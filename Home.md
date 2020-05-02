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