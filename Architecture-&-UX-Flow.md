## B. Architecture

### **Purpose**
This section details the architecture of the CinaMatch app, including its frontend structure (FlutterFlow UI and components), backend integrations (Firebase and TMDB API), and how these systems interact to deliver movie/TV recommendations and user watchlist functionality.

---

### 🖼️ Architecture Diagram

Below is a visual storyboard from FlutterFlow showing the complete app architecture and navigation between frontend components:

> ![CinaMatch Architecture - Part 1](![(/assets/Screenshot%202025-05-05%20at%2010.00.09%E2%80%AFPM.png)])
> *Storyboard of core login, dashboard, watchlist, and movie detail flows.*

> ![CinaMatch Architecture - Part 2](../assets/Screenshot%202025-05-05%20at%2010.00.19%E2%80%AFPM.png)
> *Storyboard including AI recommendation logic, streaming info, and dynamic modals.*

> ![CinaMatch Architecture - Part 3](../assets/Screenshot%202025-05-05%20at%2010.00.24%E2%80%AFPM.png)
> *Final portion of app structure showing feedback forms and additional modals.*

---

### ⚙️ Frontend Architecture

The frontend is built using **FlutterFlow**, a no-code/low-code visual builder on top of **Flutter**. Key components include:

- **Pages:**
  - `LoginPage`, `DashboardPage`, `SearchPage`, `WatchlistPage`, `MovieDetailsPage`, `AIRecommendationPage`, etc.
- **UI Features:**
  - Navigation using FlutterFlow’s visual flow
  - Dynamic parameters for pages like `watchlistId` and `movieId`
  - Bottom Sheets for popups like “Add to Watchlist”, “Delete Confirmation”, etc.
- **Animations and Themes:**
  - Consistent red/dark theme
  - Transition animations between screen interactions

---

### 🧠 Backend Architecture

The app is integrated with the following backend services:

- **Firebase Firestore:**
  - Stores user data, watchlists, movie references, and feedback
- **Firebase Authentication:**
  - Email/password authentication and secure login flow
- **Firebase Dynamic Links:**
  - For sharing watchlists with unique URLs
- **The Movie Database (TMDB) API:**
  - Pulls metadata for movies and shows, including images, titles, genres, ratings, and streaming platforms
- **OpenAI (optional/future):**
  - Used in the “Ask Poppy” AI prompt flow for personalized mood-based recommendations

---

## C. UX Flow

### **Purpose**
This section describes how users interact with the app — from authentication and browsing content to creating watchlists and getting AI-powered recommendations.

---

### 🧾 Wireframes

The following screenshots from FlutterFlow Storyboard mode represent wireframe-equivalent visualizations of the app’s design and layout:

> ![Wireframe 1](../assets/Screenshot%202025-05-05%20at%2010.00.09%E2%80%AFPM.png)  
> *Login → Dashboard → Search → Watchlist → Movie Details*

> ![Wireframe 2](../assets/Screenshot%202025-05-05%20at%2010.00.19%E2%80%AFPM.png)  
> *AI Recommendation Flow, Watchlist Sharing, Popups*

> ![Wireframe 3](../assets/Screenshot%202025-05-05%20at%2010.00.24%E2%80%AFPM.png)  
> *User feedback, delete watchlist, create watchlist*

---

### 🔄 App Screen Flow

Below is a summarized flow of user interactions:

1. **Login/Register**
   - Authenticates user → redirects to Dashboard

2. **Dashboard**
   - View watchlists and trending movies
   - Navigate to search, recommendations, or a specific watchlist

3. **Search**
   - Search for content by keyword and type
   - Tap a result to view details

4. **Watchlist**
   - View list of saved movies/shows
   - Add/remove items
   - Share watchlist via unique URL

5. **Movie/TV Details**
   - View full metadata
   - Add to watchlist
   - View where to stream

6. **AI Recommendations**
   - User enters mood/genre prompt
   - Optionally include watchlist
   - AI generates a tailored suggestion

7. **Create/Delete Watchlists**
   - Add new lists or remove old ones with confirmation

8. **Feedback Form**
   - Rate app satisfaction (NPS)
   - Stored in Firestore

---

Let me know if you'd like this exported into separate markdown files (`ARCHITECTURE.md`, `UX_FLOW.md`) or formatted as GitHub Wiki pages!
