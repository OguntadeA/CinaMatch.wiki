# Purpose

Detail the structure of the Firestore database used in the app.

# Database Diagram

<img width="727" alt="image" src="https://github.com/user-attachments/assets/832eb992-5cbf-41dc-93fa-645de784ee6c" />

# Collections and Documents

**Purpose**: Description of each collection and the structure of its documents.

# Firestore Database Structure

## Users Collection
**Purpose:** Stores user account information, profiles, and survey feedback.

**Document Structure:**
```
{
  "created_time": Timestamp,
  "email": String,
  "uid": String,
  "login_count": Number,
  "did_survey": Boolean,
  "nps_score": Number
}
```

- **created_time**: The timestamp when the user account was created
- **email**: The user's email address used for authentication
- **uid**: Unique identifier for the user
- **login_count**: Number of times the user has logged into the application
- **did_survey**: Boolean indicating whether the user has completed the feedback survey
- **nps_score**: Net Promoter Score provided by the user (scale of 0-10)

## User_Feedback Collection
**Purpose:** Captures detailed user feedback and satisfaction metrics beyond what's stored in the user profile.

**Document Structure:**
```
{
  "category": String,
  "nps_score": Number,
  "satisfaction": Number,
  "timestamp": Timestamp,
  "user_id": String
}
```

- **category**: Feedback category classification (e.g., "promoter")
- **nps_score**: Net Promoter Score rating (duplicated from the users collection for analytics purposes)
- **satisfaction**: User satisfaction rating (scale of 1-5)
- **timestamp**: The date and time when the feedback was submitted
- **user_id**: Reference to the corresponding user in the users collection

## Watchlist Collection
**Purpose:** Stores movies/content that users have added to their watchlists.

**Document Structure:**
```
{
  "name": String,
  "user_id": Reference,
  "description": String,
  "movies": Array [
    {
      "description": String,
      "id": Number,
      "imagePath": String,
      "mediaType": String,
      "title": String
    }
  ]
}
```

- **name**: Name of the watchlist
- **user_id**: Reference to the user who owns this watchlist (/users/[id])
- **description**: Optional description of the watchlist
- **movies**: Array of saved movie objects in the watchlist
  - **description**: Synopsis or plot summary of the movie
  - **id**: Unique identifier for the movie
  - **imagePath**: URL to movie poster or thumbnail image
  - **mediaType**: Type of content (e.g., "movie", "tv")
  - **title**: Title of the movie or show (not shown in diagram but implied)

## User_Search Collection
**Purpose:** Logs user search activities.

**Document Structure:**
```
{
  "search": String,
  "timestamp": Timestamp
}
```

- **search**: The text query entered by the user
- **timestamp**: The date and time when the search was performed

## User_Activity Collection
**Purpose:** Tracks user session information and app usage.

**Document Structure:**
```
{
  "session_duration": Number,
  "session_end": Timestamp,
  "session_start": Timestamp,
  "user_id": String
}
```

- **session_duration**: Length of the user session in minutes
- **session_end**: Date and time when the session ended
- **session_start**: Date and time when the session began
- **user_id**: Reference to the user whose activity is being tracked

## Search_Time Collection
**Purpose:** Analytics for search activity metrics.

**Document Structure:**
```
{
  "num_search": Number,
  "search_len": Number,
  "user_id": String
}
```

- **num_search**: Number of searches performed by the user
- **search_len**: Character length of the search query
- **user_id**: Reference to the user who performed the search

## Account_Creation Collection
**Purpose:** Tracks the account creation process and source.

**Document Structure:**
```
{
  "created_at": Timestamp,
  "duration": Number,
  "source": String,
  "user_id": String
}
```

- **created_at**: Date and time when the account was created
- **duration**: Time taken to complete the account creation process (in seconds)
- **source**: Origin or method of account creation (e.g., "gmail")
- **user_id**: Reference to the newly created user account


# Fields and Data Types

## users

| Field            | Data Type  | Notes                           |
|------------------|------------|---------------------------------|
| created_time     | timestamp  | User creation time              |
| email            | string     | User email address              |
| login_count      | number     | How many times user has logged in |
| uid              | string     | Unique user ID                  |
| did_survey       | boolean    | Whether user completed a survey |
| nps_score        | number     | Net Promoter Score from the user |

## user_feedback

| Field            | Data Type  | Notes                       |
|------------------|------------|-----------------------------|
| category         | string     | Feedback category           |
| nps_score        | number     | NPS related to feedback     |
| satisfaction     | number     | Satisfaction rating         |
| timestamp        | timestamp  | Feedback timestamp          |
| user_id          | string     | Reference to user           |

## watchlist

| Field            | Data Type  | Notes                                  |
|------------------|------------|----------------------------------------|
| name             | string     | Watchlist name                        |
| user_id          | reference  | Linked to `/users/[id]`               |
| description      | string     | Watchlist description                 |
| movies           | array      | Array of movie objects                |

## user_search

| Field            | Data Type  | Notes              |
|------------------|------------|--------------------|
| search           | string     | Search query text  |
| timestamp        | timestamp  | Time of search     |

## user_activity

| Field            | Data Type  | Notes                      |
|------------------|------------|----------------------------|
| session_duration | number     | Session length in seconds  |
| session_end      | timestamp  | Session end time           |
| session_start    | timestamp  | Session start time         |
| user_id          | string     | Linked user ID             |

## search_time

| Field            | Data Type  | Notes                      |
|------------------|------------|----------------------------|
| num_search       | number     | Number of searches         |
| search_len       | number     | Total search time length   |
| user_id          | string     | Linked user ID             |

## account_creation

| Field            | Data Type  | Notes                                   |
|------------------|------------|----------------------------------------|
| created_at       | timestamp  | Account creation time                 |
| duration         | number     | Account creation process duration     |
| source           | string     | Source of account creation (e.g., web, mobile) |
| user_id          | string     | Linked user ID                        |

---

# JSON Schema

This section displays the JSON schema of the documents within the Firestore Database following the 305Soft standard JSON schema format.

## users
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Users",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "created_time": {
      "description": "The time when the user account was created",
      "type": "string",
      "format": "date-time"
    },
    "email": {
      "description": "The email address of the user",
      "type": "string",
      "format": "email"
    },
    "login_count": {
      "description": "The number of times the user has logged in",
      "type": "integer"
    },
    "uid": {
      "description": "The unique identifier of the user",
      "type": "string"
    },
    "did_survey": {
      "description": "Flag indicating if the user completed the survey",
      "type": "boolean"
    },
    "nps_score": {
      "description": "Net Promoter Score given by the user",
      "type": "integer"
    }
  },
  "required": ["created_time", "email", "uid"]
}
```

---

## user_feedback
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User Feedback",
  "description": "Schema for user feedback documents in Firestore",
  "type": "object",
  "properties": {
    "category": {
      "description": "Category of feedback provided",
      "type": "string"
    },
    "nps_score": {
      "description": "Net Promoter Score associated with this feedback",
      "type": "integer"
    },
    "satisfaction": {
      "description": "Satisfaction score provided in feedback",
      "type": "integer"
    },
    "timestamp": {
      "description": "Timestamp when the feedback was submitted",
      "type": "string",
      "format": "date-time"
    },
    "user_id": {
      "description": "Reference to the user who provided feedback",
      "type": "string"
    }
  },
  "required": ["category", "timestamp", "user_id"]
}
```

---

## watchlist
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Watchlist",
  "description": "Schema for watchlist documents in Firestore",
  "type": "object",
  "properties": {
    "name": {
      "description": "Name of the watchlist",
      "type": "string"
    },
    "user_id": {
      "description": "Reference to the user who owns the watchlist",
      "type": "string"
    },
    "description": {
      "description": "Description of the watchlist",
      "type": "string"
    },
    "movies": {
      "description": "List of movies in the watchlist",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "description": {
            "description": "Description of the movie",
            "type": "string"
          },
          "id": {
            "description": "Movie ID",
            "type": "integer"
          },
          "imagePath": {
            "description": "Path to the movie image",
            "type": "string"
          },
          "mediaType": {
            "description": "Type of media (e.g., movie, TV show)",
            "type": "string"
          },
          "title": {
            "description": "Title of the movie",
            "type": "string"
          }
        },
        "required": ["id", "title"]
      }
    }
  },
  "required": ["name", "user_id", "movies"]
}
```

---

## user_search
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User Search",
  "description": "Schema for user search documents in Firestore",
  "type": "object",
  "properties": {
    "search": {
      "description": "Search term entered by the user",
      "type": "string"
    },
    "timestamp": {
      "description": "Timestamp of when the search was performed",
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["search", "timestamp"]
}
```

---

## user_activity
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User Activity",
  "description": "Schema for user activity documents in Firestore",
  "type": "object",
  "properties": {
    "session_duration": {
      "description": "Duration of the user session in seconds",
      "type": "integer"
    },
    "session_end": {
      "description": "Timestamp when the session ended",
      "type": "string",
      "format": "date-time"
    },
    "session_start": {
      "description": "Timestamp when the session started",
      "type": "string",
      "format": "date-time"
    },
    "user_id": {
      "description": "Reference to the user",
      "type": "string"
    }
  },
  "required": ["session_duration", "session_start", "session_end", "user_id"]
}
```

---

## search_time
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Search Time",
  "description": "Schema for search time statistics documents in Firestore",
  "type": "object",
  "properties": {
    "num_search": {
      "description": "Number of searches performed",
      "type": "integer"
    },
    "search_len": {
      "description": "Average length of search sessions in seconds",
      "type": "integer"
    },
    "user_id": {
      "description": "Reference to the user",
      "type": "string"
    }
  },
  "required": ["num_search", "search_len", "user_id"]
}
```

---

## account_creation
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Account Creation",
  "description": "Schema for tracking how accounts were created",
  "type": "object",
  "properties": {
    "created_at": {
      "description": "Timestamp of when the account was created",
      "type": "string",
      "format": "date-time"
    },
    "duration": {
      "description": "Duration between site visit and account creation in seconds",
      "type": "integer"
    },
    "source": {
      "description": "Source from where the user signed up (e.g., web, mobile)",
      "type": "string"
    },
    "user_id": {
      "description": "Reference to the user",
      "type": "string"
    }
  },
  "required": ["created_at", "duration", "source", "user_id"]
}
```