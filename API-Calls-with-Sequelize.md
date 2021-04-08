The database gets updated through Sequelize API calls that are defined in index.js. Among these are several POST and GET requests that can be fetched to pull information from the database or insert into it.

Many of the functions used in index.js are also defined within the Database folder. For example, a POST request to `/signup` uses `db_tools.user.create_user()`, which is defined in Database/user_tools.

Making a request depends on what server is hosting the API. Currently this is being done locally through node.js, so an example fetch request may look like:
```
fetch('http://localhost:8000/signup', {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify(signupCredentials)
})
```
Provide each post request with a body with details as specified below. For example, the above request may have a body that looks like:
```
signupCredentials = {
    firstname: "Ex",
    lastname: "Alendar",
    email: "exalendar@rpi.edu",
    password: "exalendar123"
}
```

# POST
### `/signup`
Signs a user up with the provided details.

Parameters:
* firstname: New user's first name
* lastname: New user's last name
* inputEmail: New user's email
* password: New user's password

Returns:
* signup: true if signup was successful

### `/login`
Attempts to log a user in with the provided login details.

Parameters:
* inputEmail: User's email
* password: User's password

Returns:
* verified: true if login was successful

### `/get_events`
Returns an array of events that the given userid has.

Parameters:
* userid: User's id

Returns:
* result: array of events

### `/add_events`
Attempts to add an event to the database with the provided details.

Parameters:
* classid: The id of the class the event belongs to
* eventid: The event's unique id (TODO: This should be generated instead of provided)
* eventtype: The event type (exam, homework, etc.)
* eventtitle: The event's title as provided by the user
* eventdescription: The event's description as provided by the user
* eventdate: The date AND time of when the event occurs

### `/update_event`
Attempts to update an event in the database with the provided details. Any of these parameters can be null, and would therefore be kept the same as the original entry.

Parameters:
* eventid: The event's unique id
* eventtype: The new event type (exam, homework, etc.)
* eventtitle: The event's new title as provided by the user
* eventdescription: The event's new description as provided by the user
* eventdate: The new date AND time of when the event occurs

### `/delete_event`
Attempts to delete an event in the database with the provided eventid.

Parameters:
* eventid: The event's unique id

# GET
Currently all get requests are sending files (.html pages) which aren't being used as of now.