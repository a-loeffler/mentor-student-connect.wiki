# MENTOR STUDENT CONNECT

## Routes List

### Back-end API Routes

* Users
  * "/api/users" POST - Create new user
  * "/api/users/:id" GET - Get page data for one user (only available if logged in as that user or if a connection exists, for safety precautions)
  * "/api/users/:id" PATCH - Edit user account (ex: change avatar)
  * "/api/users/:id" DELETE - Delete user account

* Mentors
  * "/api/mentors" GET - Get information for all (nearby) mentors

* Organizations
  * "/api/organizations" POST - Create new organization
  * "/api/organizations/:id" GET - Show one organization
  * "/api/organizations/:id" PATCH - Edit organization account (ex: change picture)

* Events
  * "/api/organizations/:id/events" POST - Create new event
  * "/api/organizations/:id/events/:eventId" PATCH - Edit event information (ex: change time)
  * "/api/organizations/:id/events/:eventId" DELETE - Delete event
  * "/api/events" GET - Get information for all (nearby) events
  * "/api/events/:id" GET - Get information for one event

* Connections
  * "/api/users/:id/connections" GET - Get information for all connections that a user has
  * "/api/users/:studentId/connections/:mentorId" POST - Create new connection between two users.
  * "/api/connections/:id" PATCH - Edit information for a connection (i.e. change the status of the connection's approval)

* Messages
  * "/api/users/:id/messages" GET - Get information for all messages involving a user
  * "/api/users/:id/messages/:recipientId" POST - Create a new message to send to another user


### Front-end Routes

* "/"
  * Main landing page of the site
  * Displays general information related to mentorship

* "/users/:id"
  * Individual user page
  * For logged-in users: Displays widgets for mentor map locations, messages, and upcoming nearby events
  * For logged-out users: Redirects to "/" with brief modal about not having access
  * No users can see any information about students, for safety precautions.

* "/mentors/"
  * Displays information about all nearby mentors
  * For logged-in students: Displays a UI for "connecting" to a chosen mentor

* "/mentors/:id"
  * Displays individual mentor page

* "/events"
  * Displays all recent and upcoming local events with links to individual event pages
  * For logged-in organizations: Displays a UI for creating a new event

* "/events/:id"
  * Displays information about a specific event
  * For logged-in organizations who created the event: Displays a UI for editing event information.