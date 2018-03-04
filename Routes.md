# Frontend Routes
## Auth
* `/login`
* `/signup`
* `/join`
## Projects
* `/projects` projects
* `/projects/:project_id` show a project
* `/projects/:project_id/edit` edit a project
* `/projects/:project_id/new` new project
## Messages
* `projects/:project_id/message_boards/` show messages
* `projects/:project_id/messages/:message_id` show message
* `projects/:project_id/messages/:message_id/edit` edit message
* `projects/:project_id/messages/new` new message
## To-do's
* `projects/:project_id/todolists/` show todolists
* `projects/:project_id/todolists/new` new todolist
* `projects/:project_id/todolists/:todo_list_id/edit` edit todolists
* `projects/:project_id/todolists/:todo_list_id` show todolist
* `projects/:project_id/todos/new` new todo
* `projects/:project_id/todos/:todo_id` show todo
* `projects/:project_id/todos/:todo_id/edit` edit todo
## Schedule
* `projects/:project_id/schedule` show schedule
* `projects/:project_id/events/:event_id` show event
* `projects/:project_id/events/:event_id/edit` edit event
* `projects/:project_id/events/new` new event
## Docs and Files
* `projects/:project_id/files/:folder_id` show folder
* `projects/:project_id/files/:folder_id/edit` edit folder
* `projects/:project_id/files/new` new folder
* `projects/:project_id/documents/:document_id` show document
* `projects/:project_id/documents/:document_id/edit` edit document
* `projects/:project_id/documents/new` new document
* `projects/:project_id/uploads/:file_id` show file
* `projects/:project_id/uploads/:file_id/edit` edit file
* `projects/:project_id/uploads/:file_id/new` new file
* `projects/:project_id/google_documents/:google_document_id` show google doc
* `projects/:project_id/google_documents/:google_document_id/edit` edit google doc
* `projects/:project_id/google_documents/new` new google doc
## Campfire
* `projects/:project_id/campfire` show campfire



# Backend Routes
## Auth
* `POST /api/session/`
* `DELETE /api/session/`
## Users
* `POST /api/users/`
## Projects
* `GET    /api/projects`
* `POST   /api/projects`
* `PATCH  /api/projects/:id`
* `PUT    /api/projects/:id`
* `DELETE /api/projects/:id`
## Messages
* `GET    /api/messages`
* `POST   /api/messages`
* `GET    /api/messages/:id`
* `PATCH  /api/messages/:id`
* `PUT    /api/messages/:id`
* `DELETE /api/messages/:id`
## To-do's
* `GET    /api/todolists`
* `POST   /api/todolists`
* `GET    /api/todolists/:id`
* `PATCH  /api/todolists/:id`
* `PUT    /api/todolists/:id`
* `DELETE /api/todolists/:id`
* `POST   /api/todos`
* `GET    /api/todos/:id`
* `PATCH  /api/todos/:id`
* `PUT    /api/todos/:id`
* `DELETE /api/todos/:id`
## Schedule
* `GET    /api/schedules`
* `POST   /api/events`
* `GET    /api/events/:id`
* `PATCH  /api/events/:id`
* `PUT    /api/events/:id`
* `DELETE /api/events/:id`
## Docs and Files
* `GET    /api/folders`
* `POST   /api/folders`
* `GET    /api/folders/:id`
* `PATCH  /api/folders/:id`
* `PUT    /api/folders/:id`
* `DELETE /api/folders/:id`
* `GET    /api/documents`
* `POST   /api/documents`
* `GET    /api/documents/:id`
* `PATCH  /api/documents/:id`
* `PUT    /api/documents/:id`
* `DELETE /api/documents/:id`
* `GET    /api/uploads`
* `POST   /api/uploads`
* `GET    /api/uploads/:id`
* `PATCH  /api/uploads/:id`
* `PUT    /api/uploads/:id`
* `DELETE /api/uploads/:id`
* `GET    /api/google_docs`
* `POST   /api/google_docs`
* `GET    /api/google_docs/:id`
* `PATCH  /api/google_docs/:id`
* `PUT    /api/google_docs/:id`
* `DELETE /api/google_docs/:id`
## Comments
* `POST   /api/comments`
* `GET    /api/comments/:id/edit`
* `GET    /api/comments/:id`
* `PATCH  /api/comments/:id`
* `PUT    /api/comments/:id`
* `DELETE /api/comments/:id`
## Campfire
* `POST   /api/chat_messages`
* `GET    /api/campfire/:id`
* `POST   /api/users`
* `PATCH  /api/users/:id`
* `PUT    /api/users/:id`
* `DELETE /api/users/:id`