# CinaMatch Backend Services

## Purpose
The backend services of **CinaMatch** support the main features of the app by:

- Handling user accounts  
- Storing user activity  
- Delivering smart movie and TV show recommendations  

Key integrations include:

- **Firebase** for authentication, data storage, and analytics  
- **The Movie Database (TMDB)** for real movie info  
- **Google AI tools** to suggest personalized content  

These services ensure smooth performance, secure data, and a tailored user experience.


## Authentication

- **Service Used**: Firebase Authentication  
- **Method**: Email/Password  

### Usage:
- Users register and sign in using email/password.  
- Each user is assigned a unique `uid` stored in the Firestore `users` collection.  
- Automated test flows handle:
  - Weak passwords  
  - Duplicate emails  
  - Login failures


## Cloud Functions

### 1. `findCategoryBasedOnNPS`
- **Purpose**: Categorizes users based on Net Promoter Score (NPS)  
- **Input**: `npsScore (double)`  
- **Output**: `'promoter'`, `'passive'`, or `'detractor'`  
- **Logic**:
  - 9–10 → `promoter`  
  - 7–8 → `passive`  
  - 0–6 → `detractor`  
  - Other → `'Invalid Score'`  

### 2. `findJsonEmpty`
- **Purpose**: Checks if a JSON object or list is empty  
- **Input**: `json (Map or List)`  
- **Output**: `true`, `false`, or `null`  
- **Logic**:
  - Empty → `true`  
  - Non-empty → `false`  
  - Unsupported type → `null`  

### 3. `popularityChecker`
- **Purpose**: Determines if a popularity score is significant  
- **Input**: `stringPopularity (String?)`  
- **Output**: `true` if value > 0.1, else `false`  
- **Logic**:
  - Converts to `double`  
  - > 0.1 → `true`  
  - Else → `false`  

### 4. `searchDuration`
- **Purpose**: Checks if a user's session lasted longer than 5 seconds  
- **Input**: `sessionstart`, `sessionend (DateTime?)`  
- **Output**: `true`, `false`, or `null`  
- **Logic**:
  - Missing times → `null`  
  - Difference > 5s → `true`  
  - Else → `false`  

### 5. `shareURL`
- **Purpose**: Generates a shareable watchlist link  
- **Input**: `shareHex (String?)`  
- **Output**: Full URL  
- **Logic**:  https://cina-match-5x88o5.flutterflow.app/watchlist/{shareHex} 

### 6. `urlConcatinator`
- **Purpose**: Creates full TMDB image URL or returns a fallback  
- **Input**: `backdropPath (String?)`  
- **Output**: Image URL  
- **Logic**:
- If exists → `https://image.tmdb.org/t/p/w500{backdropPath}`  
- Else → `'https://picsum.photos/seed/374/600'`  


## Database Security

- **Service Used**: Firebase Firestore  
- **Data Tracked**:
- Login count  
- Session timestamps  
- Survey completion  
- Email and UID  

### Security Goals:
- Only the authenticated user can access their data  
- No data access for unauthenticated users  
- Session and watchlist data remains private  


## Metrics / Analytics

- **Services Used**: Firebase Analytics & Firestore  
- **Custom Tracked Fields**:
- `login_count`  
- `session_start`, `session_end`, and `session_duration`  
- `did_survey`  

These metrics help evaluate user engagement and inform decisions for A/B testing and app improvement.


## A/B Testing

### Test: Login Page Visual Engagement

- **Variant A**: Background color fades between tan `#D2B48C` and grey `#B0BEC5` every 5s  
- **Variant B**: Static background (control)  

### Audience:
- New users → Variant B  
- Existing users → Variant A  

### Metrics Tracked:
- Login attempts and successes  
- Time on login page  
- Drop-off before login  
- 7-day and 14-day retention  
- Interaction during color changes  

### Goal:
To test whether subtle visual animations improve login completion and retention.


## Remote Configuration

- **Service Used**: Firebase Remote Config  
- **Example Parameter**: `login_bg = 57636c`  

### Use Case:
- Dynamically update login background color  
- Supports A/B testing and visual experiments  

### Benefits:
- UI changes without app updates  
- Real-time testing  
- Personalized experiences per user group  


## Other Services

### Share URL Feature
- **Function Used**: `shareURL`  
- **Output**: https://cina-match-5x88o5.flutterflow.app/watchlist/{shareHex}

### Purpose:
- Lets users share curated watchlists  
- Encourages community and external engagement  

### How It Works:
- A unique hex ID is generated  
- Passed to the function to create a shareable link  