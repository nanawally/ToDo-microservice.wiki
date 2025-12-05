# ToDo Microservie

A microservice that lets the user read, create, update and delete Tasks that are collected in their ToDo homepage. The user can also move their Tasks to a trashcan, without deleting the task.

Built with **Spring Boot**, **PostgreSQL**, and **Flyway** for database migrations.

## TaskController

### **GET** `/v2/tasks/`

Fetch all uncompleted Tasks.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

### GET `/v2/tasks/all`
Fetch all Tasks.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates whether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

### GET `/v2/tasks/{name}`

Fetches single Task by name.

#### Request
| Parameter | Type | Description | Required |
|---------|----------|-------------|-------------|
| `name` | String | Name of Task to fetch | Yes |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested name does not exist |
| `400 Bad Request` | Validation failed | Invalid input parameters |

### GET `/v2/tasks/search/name/{name}`

Fetches list of Tasks where parts of the name match the parameter.

#### Request
| Parameter | Type | Description | Required |
|---------|----------|-------------|-------------|
| `name` | String | Name of Task to fetch | Yes |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested name does not exist |
| `400 Bad Request` | Validation failed | Invalid input parameters |

### GET `/v2/tasks/id/{id}`

Fetches single Task by ID.

#### Request
| Parameter | Type | Description | Required |
|---------|----------|-------------|-------------|
| `id` | UUID | Id of Task to fetch | Yes |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested ID does not exist |
| `400 Bad Request` | Validation failed | Invalid input parameters |

### GET `/v2/tasks/tag/{tags}`

Fetches List of Tasks containing {tags} matching parameter.

#### Request
| Parameter | Type | Description | Required |
|---------|----------|-------------|-------------|
| `tags` | String | Name of Tag to fetch Tasks by | Yes |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `400 Bad Request` | Validation failed | Invalid input parameters |

### GET `/v2/tasks/sort/priority`

Fetches List of Tasks sorted from High to Low based on priority.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

### GET `/v2/tasks/sort/no-priority`

Fetches List of Tasks with no priority.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

### POST `/v2/tasks/new`

Creates new Task object and saves to database.

#### Request

| Field  | Type | Description |
|--------------|------------|------------|
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (201 CREATED)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `400 Bad Request` | Validation failed | Invalid input parameters |

### PATCH `/v2/tasks/update/{id}`

Updates one or more field in a Task and saves to database.

#### Request

Request body contains only updatable fields. ID comes from path.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested ID does not exist |
| `400 Bad Request` | Validation failed | Invalid input parameters |

### PATCH `/v2/tasks/complete/{id}`

Updates field `completed` to true.

#### Request

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID of task to complete |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested ID does not exist | 

### PUT `/v2/tasks/trash/{id}`

Moves the object from TaskRepository to DeletedTaskRepository, by deleting the instance in table `tasks` and creating it in table `deleted_tasks`.

#### Request

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Id of Task to move |

#### Response (200 OK)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested ID does not exist |

### PUT `/v2/tasks/trash/completed`

Moves all Tasks with `complete = true` from TaskRepository to DeletedTaskRepository, by deleting the instances in table `tasks` and creating it in table `deleted_tasks`.

#### Response (200 OK)

---

## DeletedTaskController

### **GET** `/v2/trashcan/`

Fetch all Tasks in table `deleted_tasks`.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

#### Response (204 NO CONTENT)

### GET `/v2/trashcan/tag/{tags}`

Fetches List of Tasks containing {tags} matching parameter.

#### Request
| Parameter | Type | Description | Required |
|---------|----------|-------------|-------------|
| `tags` | String | Name of Tag to fetch Tasks by | Yes |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Unique ID |
| `userId` | `UUID` | Set by fetching userId from CurrentUser |
| `name` | `String` | Task name |
| `description` | `String` | Task description |
| `completed` | `boolean` | Indicates wether the Task is completed |
| `tags` | `List<Tag>` | List of tags |
| `priority` | `Enum` | Stored as VARCHAR in database, Values: LOW, MEDIUM, HIGH |

### PUT `/v2/trashcan/restore/{id}`

Moves the object from DeletedTaskRepository to TaskRepository, by deleting the instance in table `deleted_tasks` and creating it in table `tasks`.

#### Request

| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Id of Task to move |

#### Response (200 OK)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Task not found | The requested ID does not exist |

### DELETE `/v2/trashcan/delete/{id}`

Deletes a Task by ID.

#### Request
| Field  | Type | Description |
|--------------|------------|------------|
| `Id` | `UUID` | Id of Task to delete |

#### Response (204 NO CONTENT)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Message not found | The requested ID does not exist |
| `400 Bad Request` | Validation failed | Invalid input parameters |

### DELETE `/v2/trashcan/delete/all`

Deletes all Tasks in table.

#### Response (204 NO CONTENT)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Message not found | No tasks found |

---

## Database Tables

#### `tasks`
| Column | Type | Constraints|
|---------|----------|-------------|
| id | UUID | Primary key |
| user_id | UUID | Not null |
| name | VARCHAR(255) | - |
| description | TEXT | - |
| completed | BOOLEAN | Default false, not null |
| priority | VARCHAR(50) | - |

#### `deleted_tasks`
| Column | Type | Constraints|
|---------|----------|-------------|
| id | UUID | Primary key |
| user_id | UUID | Not null |
| name | VARCHAR(255) | - |
| description | TEXT | - |
| completed | BOOLEAN | Default false, not null |
| priority | VARCHAR(50) | - |


#### `task_tags`
| Column | Type | Constraints|
|---------|----------|-------------|
| id | UUID | Primary key, default to `gen_random_uuid()` |
| task_id | UUID | FK -> `tasks(id)`, nullable, ON DELETE CASCADE |
| deleted_task_id | UUID | FK -> `deleted_tasks(id)`, nullable, ON DELETE CASCADE |
| tag | VARCHAR(255) | Not null |
| task_type | VARCHAR(20) | Not null, CHECK constraints (`ACTIVE` or `DELETED`) |




