# Login Workflow
* User clicks on the OAuth icon
* OAuth returns a token, name and email
* name and email are stored in the Flask session
* email is used to retrieve access information (organizations, boxes, experiments and trials)