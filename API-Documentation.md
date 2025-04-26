# F. API Documentation

## Purpose
This section documents the external Web APIs (The Movie Database - TMDB) and cloud functions used by the app. It includes the endpoints, request methods, data formats, and authentication requirements.

---

## API Endpoints

### Trending All Media

**Endpoint:** `GET https://api.themoviedb.org/3/trending/all/week`

**Description:** Fetches trending movies and TV shows over the past week.

**Query Parameters:**
- None

---

### Movie Details

**Endpoint:** `GET https://api.themoviedb.org/3/movie/[movie_id]?language=en-US`

**Description:** Fetches detailed information about a specific movie.

**Query Parameters:**
- `movie_id` (path parameter, required): The ID of the movie.

---

### TV Series Details

**Endpoint:** `GET https://api.themoviedb.org/3/tv/[series_id]?language=en-US`

**Description:** Fetches detailed information about a specific TV show.

**Query Parameters:**
- `series_id` (path parameter, required): The ID of the TV series.

---

### Movie Watch Providers

**Endpoint:** `GET https://api.themoviedb.org/3/movie/[movie_id]/watch/providers`

**Description:** Fetches available watch providers for a movie.

**Query Parameters:**
- `movie_id` (path parameter, required): The ID of the movie.

---

### TV Series Watch Providers

**Endpoint:** `GET https://api.themoviedb.org/3/tv/[series_id]/watch/providers`

**Description:** Fetches available watch providers for a TV show.

**Query Parameters:**
- `series_id` (path parameter, required): The ID of the TV series.

---

### Multi Search

**Endpoint:** `GET https://api.themoviedb.org/3/search/multi?query=[search]&include_adult=false&language=en-US&page=1`

**Description:** Searches across movies, TV shows, and people.

**Query Parameters:**
- `search` (query parameter, required): Search keyword.

---

### Movie Search

**Endpoint:** `GET https://api.themoviedb.org/3/search/movie?query=[movie_name]&include_adult=false&language=en-US&primary_release_year=[release_year]&page=1`

**Description:** Searches for movies by name and optional release year.

**Query Parameters:**
- `movie_name` (query parameter, required): Movie name.
- `release_year` (query parameter, optional): Filter by release year.

---

### TV Search

**Endpoint:** `GET https://api.themoviedb.org/3/search/tv?query=[tv_name]&first_air_date_year=[release_year]&include_adult=false&language=en-US&page=1`

**Description:** Searches for TV shows by name and optional first air date year.

**Query Parameters:**
- `tv_name` (query parameter, required): TV show name.
- `release_year` (query parameter, optional): Filter by first air date year.

---

## Request and Response Formats

### Headers (for all API requests)
```json
{
  "Authorization": "Bearer [API KEY]",
  "Accept": "application/json"
}
```

### Example JSON Response Schema (Trending)
```json
{
  "page": 1,
  "results": [
    {
      "id": 12345,
      "media_type": "movie",
      "title": "Movie Title",
      "overview": "Short description...",
      "release_date": "2024-01-01",
      "poster_path": "/path/to/poster.jpg",
      "vote_average": 7.5
    }
  ],
  "total_pages": 100,
  "total_results": 2000
}
```

---

## Authentication

- **Method:** OAuth 2.0 Bearer Token (Static Token)
- **Header:** `Authorization: Bearer [Access Token]`
- **Token Management:**  
  The API token is hard-coded for this app and must be securely stored in a serverless function or secure backend environment. The token should **never** be exposed publicly in frontend code.

---