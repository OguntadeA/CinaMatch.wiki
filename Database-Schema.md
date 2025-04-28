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