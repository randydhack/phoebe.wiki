## AUTHENTICATION

### GET THE CURRENT USER
* Method: "GET"
* URL: "api/auth"

### LOGIN A USER
* Method: "POST"
* URL: "api/auth/login"

### SIGNUP A USER
* Method: "POST"
* URL: "api/auth/signup"

### LOG OUT A USER
* Method: ”DELETE”
* URL: “api/auth/logout”


## Projects

### GET ALL PROJECTS OF A USER

Returns all servers by user ID

* Method: “GET”
* URL: “api/users/projects”

### GET DETAILS OF A PROJECT SPECIFIED BY ITS ID

Returns the details of a project by its ID

* Method: “GET”
* URL: “api/projects/<int:id>”

### CREATE A SERVER

Creates and returns a new project

* Method: “POST”
* URL: “api/projects”

### EDIT A PROJECTS

Updates and returns an existing project

* Method: “PUT”
* URL: “api/projects/<int:id>”

### DELETE A SERVER

Deletes an existing project

* Method: “DELETE”
* URL: “api/projects/<int:id>”