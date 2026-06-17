# aether-satiety — Implementation Plan

A recipe harvesting and discovery system with intelligent search-driven collection.

**Stack:**
- **Backend:** Clojure + Ring + Reitit
- **Frontend:** React 18 + JavaScript (importNamespace pattern)
- **Database:** PostgreSQL + JSONB (see [PERSISTENCE_LAYER_RECOMMENDATION.md](PERSISTENCE_LAYER_RECOMMENDATION.md))
- **Auth:** Google OAuth 2.0 for user accounts
- **Services:** Web scraper + search analytics engine

**Architecture Decision:** See [NODE_VS_CLOJURE_ANALYSIS.md](NODE_VS_CLOJURE_ANALYSIS.md) for backend technology comparison.

---

## Phase 1: Core Backend Architecture

### 1.1 Project Structure
```
backend/
├── project.clj                 # Leiningen config
├── src/
│   └── aether_satiety/
│       ├── server.clj         # Main server + routes
│       ├── db.clj             # Document database layer
│       ├── scraper.clj        # Recipe scraping orchestration
│       ├── search.clj         # Search & analytics engine
│       ├── models.clj         # Data schemas
│       └── handlers/
│           ├── recipe_handlers.clj
│           ├── search_handlers.clj
│           └── scraper_handlers.clj
├── resources/
│   ├── public/                # Static frontend assets
│   └── config.edn            # Configuration
└── test/                      # Unit tests
```

### 1.2 Dependencies (project.clj)
```clojure
:dependencies [
  [org.clojure/clojure "1.11.1"]
  [ring/ring-jetty-adapter "1.15.3"]
  [metosin/reitit "0.7.2"]
  [ring/ring-json "0.5.1"]
  [org.clojure/core.async "1.7.701"]
  [org.clojure/data.json "2.5.1"]
  [cheshire "5.12.0"]                  ; JSON serialization
  [com.github.seancorfield/next.jdbc "1.3.898"]  ; PostgreSQL driver
  [com.github.seancorfield/honeysql "2.4.1045"]  ; SQL query builder
  [org.postgresql/postgresql "42.7.2"] ; PostgreSQL JDBC
  [enlive "1.1.6"]                     ; HTML scraping
  [clj-http "3.13.0"]                  ; HTTP client for Google OAuth
  [buddy/buddy-auth "3.0.323"]         ; Authentication helpers
]
```

### 1.3 Server Foundation (server.clj)
- HTTP server on configurable port (e.g., 3000)
- JSON middleware for request/response
- Reitit routes with coercion
- CORS configuration
- Error handling middleware
- Static file serving (frontend)

### 1.4 Database Layer (db.clj)
**Responsibilities:**
- Connection pooling to PostgreSQL via next.jdbc
- Recipe CRUD operations with JSONB data storage
- User account & authentication management
- Search request logging & analytics
- Query building & optimization using HugSQL

**Core Tables:**
- `recipes` — harvested recipes with JSONB metadata, full-text search index, URL deduplication
- `users` — user accounts (google_id, email, created_at), favorites, saved cookbooks
- `user_favorites` — recipe bookmarks for authenticated users
- `cookbooks` — user-created recipe collections (name, description, recipes_ids JSON, order, print_layout)
- `search_requests` — user searches (query, timestamp, user_id, results_count)
- `sources` — scraper configurations (url_pattern, selectors, last_harvested_at, enabled, priority)
- `harvest_tasks` — scheduled/on-demand scraping jobs (source_id, status, timestamp, recipe_count)

See [PERSISTENCE_LAYER_RECOMMENDATION.md](PERSISTENCE_LAYER_RECOMMENDATION.md) for complete schema with indexes and full-text search setup.

### 1.5 Scraper Module (scraper.clj)
**Responsibilities:**
- Fetch & parse configured recipe sites
- Extract recipe data via CSS selectors/XPath
- Deduplicate recipes (by URL hash)
- Queue recipes for database insertion
- Track scraping metrics

**Features:**
- Configurable site definitions (sources collection)
- Async scraping via core.async (batching, rate limiting)
- Retry logic for failed requests
- Search-informed prioritization (focus on high-demand recipes)

### 1.6 Search Analytics (search.clj)
**Responsibilities:**
- Index recipes for full-text search
- Track search queries + results
- Analyze trends (what recipes are users seeking?)
- Recommend scraping targets based on search gaps

**Key Functions:**
- `search-recipes(query, limit)` → matching recipes + analytics event
- `get-trending-searches(days)` → sorted by frequency
- `get-search-gaps()` → queries with low result counts (harvest targets)

---

## Phase 2: API Routes & Handlers

### 2.1 Recipe Endpoints

**`GET /api/recipes/search`**
- Query param: `q` (search string)
- Query param: `limit` (default 20)
- Query param: `filters` (JSON: {ingredient_count_min, ingredient_count_max, cook_time_max, difficulty, cuisines[], methods[], dietary[]})
- Returns: Array of recipes + total count + facet counts
- Side effect: Log search request to analytics + track in search_requests table

**`GET /api/recipes/:id`**
- Returns: Single recipe with full details
- Returns: Source variants (same recipe from other sources)

**`GET /api/recipes/trending`**
- Returns: Most recently harvested recipes
- Param: `count` (default 10)
- Param: `time_range` (24h, 7d, 30d)

### 2.2 Search Analytics Endpoints

**`GET /api/analytics/trending-searches`**
- Query param: `days` (default 7)
- Returns: Most-searched queries

**`GET /api/analytics/search-gaps`**
- Returns: Queries with low result counts
- Used by scraper to prioritize targets

### 2.3 User Account & Authentication Endpoints (NEW)

**`GET /auth/google`**
- Redirects to Google OAuth consent screen

**`GET /auth/google/callback`**
- Handles OAuth callback from Google
- Creates/updates user in database
- Sets session cookie
- Redirects to frontend

**`GET /api/auth/me`**
- Returns: Current authenticated user (or null if anonymous)

**`POST /api/auth/logout`**
- Clears session
- Redirects to homepage

**`POST /api/users/favorites/:recipe_id`**
- Adds recipe to user's favorites (requires auth)
- Returns: Updated favorite count

**`DELETE /api/users/favorites/:recipe_id`**
- Removes recipe from user's favorites (requires auth)

**`GET /api/users/favorites`**
- Returns: Array of user's favorite recipes (requires auth)

**`POST /api/users/cookbooks`**
- Body: `{name, description}`
- Creates new cookbook for user
- Returns: cookbook with id

**`GET /api/users/cookbooks`**
- Returns: Array of user's cookbooks (requires auth)

**`GET /api/users/cookbooks/:cookbook_id`**
- Returns: Full cookbook with ordered recipes

**`PUT /api/users/cookbooks/:cookbook_id`**
- Body: `{name, description, recipe_ids, order, print_layout}`
- Updates cookbook

**`DELETE /api/users/cookbooks/:cookbook_id`**
- Deletes cookbook

### 2.4 Scraper Management Endpoints

**`POST /api/scraper/harvest-now`**
- Body: optional `source_ids` array
- Triggers immediate scraping job
- Returns: `job_id` for monitoring
- Requires admin auth (optional for MVP)

**`GET /api/scraper/status/:job_id`**
- Returns: Job status, progress, recipe count added

**`GET /api/scraper/sources`**
- Returns: Configured scraping sources + last harvest timestamp

**`POST /api/scraper/sources`**
- Body: `{url_pattern, selectors, enabled}`
- Adds new scraping source
- Requires admin auth

---

## Phase 3: Frontend Architecture

### 3.1 Project Structure
```
frontend/
├── index.html               # Main entry point
├── styles.css              # Global styles
├── app.js                  # Root app component (namespace: app.App)
├── components/
│   ├── common/
│   │   ├── Header.js       # (namespace: components.common.Header)
│   │   ├── Footer.js
│   │   └── Navigation.js
│   ├── auth/
│   │   ├── LoginButton.js
│   │   ├── UserMenu.js
│   │   └── UserAccount.js
│   ├── search/
│   │   ├── SearchBar.js    # (namespace: components.search.SearchBar)
│   │   ├── SearchResults.js
│   │   ├── Filters.js      # Faceted filtering (ingredient, cuisine, method, etc.)
│   │   └── AdvancedSearch.js
│   ├── recipe/
│   │   ├── RecipeCard.js
│   │   ├── RecipeDetail.js # Includes scaling, unit conversion, bookmark
│   │   ├── RecipeScaling.js
│   │   └── UnitConverter.js # Ingredient unit conversion dropdown
│   ├── trending/
│   │   └── TrendingRecipes.js
│   ├── user/
│   │   ├── SavedRecipes.js   # Bookmarked recipes per user
│   │   ├── Cookbooks.js      # List of user's cookbooks
│   │   └── CookbookDetail.js # Single cookbook with ordered recipes, print layout
│   └── recipe-sourcing/
│       └── SourceVariants.js # Show same recipe from other sources
├── services/
│   ├── api.js              # HTTP client for all API endpoints
│   ├── storage.js          # Local storage & session helpers
│   ├── auth.js             # Google OAuth flow
│   └── units.js            # Unit conversion utilities (cups, tbsp, ml, etc.)
└── styles/
    ├── components.css
    ├── search.css
    ├── recipe.css
    ├── user.css
    └── cookbooks.css
```

### 3.2 Frontend Dependencies (via CDN in index.html)
```html
<!-- External -->
<script src="https://gizmo-atheneum.github.io/structure/importnamespace/script.js"></script>
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone@7.29.7/babel.min.js"></script>

<!-- Local components -->
<script type="text/babel" src="services/api.js"></script>
<script type="text/babel" src="components/common/Header.js"></script>
<script type="text/babel" src="components/search/SearchBar.js"></script>
<script type="text/babel" src="components/search/SearchResults.js"></script>
<script type="text/babel" src="components/recipe/RecipeCard.js"></script>
<script type="text/babel" src="components/recipe/RecipeDetail.js"></script>
<script type="text/babel" src="components/trending/TrendingRecipes.js"></script>
<script type="text/babel" src="app.js"></script>

<!-- Init -->
<script type="text/babel">
  (function(){
    const App = importNamespace("app.App");
    ReactDOM.createRoot(document.getElementById("app-root")).render(<App/>);
  })()
</script>
```

### 3.3 Key Components

**App.js** (root component)
- Layout: Header (auth status, user menu) + Main content area + Footer
- State: Current view (search/detail/trending/cookbooks)
- Routes: Navigate between recipe discovery, detail, user account, cookbook management
- Auth flow: Redirect to Google OAuth if not authenticated

**Header.js** (updated)
- Google login/logout button
- User profile menu (account, saved recipes, cookbooks)
- Navigation tabs

**SearchBar.js** (enhanced)
- Input field + autocomplete suggestions
- Submit triggers search API call
- Real-time result count display
- Advanced search toggle (ingredient count, cook time, difficulty filters)

**SearchResults.js** (enhanced)
- Grid/list of recipe cards
- Pagination support
- Faceted filtering (by source, difficulty, cook time, ingredients, cuisine, cooking method, etc.)
- Sorting options (relevance, cook time, rating)

**RecipeCard.js**
- Preview: image, title, source, cook time, difficulty
- Star icon for quick-bookmark (logged-in users)
- Click → opens detail view

**RecipeDetail.js** (enhanced)
- Full recipe: ingredients, instructions, nutrition (if available)
- **Recipe scaling buttons** (×½, ×1, ×2, ×3, etc.) that adjust ingredient quantities
- **Inline unit conversion** dropdown on each ingredient (convert cups → tbsp, grams, etc.)
- Share buttons
- Add to favorites (authenticated users persist to account)
- Add to Cookbook dropdown (select from user's existing cookbooks or create new)
- Source variants link (same recipe from other sources)

**TrendingRecipes.js**
- Recent most-searched recipes
- Also shows what's newly harvested
- Filter by time range (24h, 7d, 30d)

**UserAccount.js** (new component)
- Google account info display
- Logout button
- Link to saved recipes
- Link to user's cookbooks

**SavedRecipes.js** (new component)
- All bookmarked recipes for logged-in user
- Grid/list view, sortable, searchable
- Remove from favorites
- Add to cookbooks

**Cookbooks.js** (new component)
- List of user's created cookbooks
- Each cookbook shows: name, description, recipe count, preview thumbnails
- Click to view full cookbook
- Create new cookbook button

**CookbookDetail.js** (new component)
- Full cookbook with ordered recipe list
- Drag-to-reorder recipes
- Set print layout (single column, two column, recipe-per-page)
- Print or export to PDF
- Edit cookbook name/description
- Add/remove recipes
- Share cookbook (generate link)

### 3.4 API Service Layer (services/api.js)
```javascript
const API = importNamespace("services.api.API");
const Auth = importNamespace("services.auth.Auth");
const Units = importNamespace("services.units.Units");

// Recipe Discovery
await API.searchRecipes(query, limit, filters);
await API.getRecipe(id);
await API.getTrendingRecipes(count, timeRange);

// Analytics
await API.getTrendingSearches(days);

// Authentication
const currentUser = await Auth.getCurrentUser();
await Auth.logout();
const googleAuthUrl = Auth.getGoogleAuthUrl();

// User Favorites (requires auth)
await API.addFavorite(recipeId);
await API.removeFavorite(recipeId);
const favorites = await API.getFavorites();

// User Cookbooks (requires auth)
const cookbook = await API.createCookbook({name, description});
const cookbooks = await API.getCookbooks();
const cookbookDetail = await API.getCookbook(cookbookId);
await API.updateCookbook(cookbookId, {name, description, recipe_ids, order, print_layout});
await API.deleteCookbook(cookbookId);

// Unit Conversion utilities (client-side)
const converted = Units.convert({value: 1, from: 'cup', to: 'tablespoon'});
const options = Units.getCommonConversions('cup');
```

---

## Phase 4: Search-Informed Harvesting Loop

### 4.1 Feedback Cycle
1. User searches for recipe (e.g., "vegan breakfast")
2. Search logged to `search_requests` table with user_id (or anonymous session)
3. If results < threshold → added to `search_gaps` materialized view
4. Scraper job periodically checks `search_gaps`
5. Scraper increases priority for sources that serve those high-demand queries
6. After harvest, trending searches are automatically available via view refresh
7. System tracks which queries drive the most scraping activity

### 4.2 Harvest Scheduling
- **Periodic:** Run full harvest every 24h (configurable)
- **On-demand:** Triggered by low search gap results
- **Priority-based:** Sort sources by: (search_demand / last_harvested_age)

### 4.3 Deduplication Strategy
- Hash recipe URL to detect duplicates across sources
- Store source list per recipe (cross-source visibility)
- Merge common recipes into single record with source variants

---

## Phase 5: Deployment & Operations

### 5.1 Build & Deployment
```bash
# Backend
lein clean
lein uberjar
java -jar target/aether-satiety-standalone.jar

# Frontend
# Static files served from backend's resources/public/
```

### 5.2 Configuration
```edn
; config.edn
{:server {:port 3000 :host "0.0.0.0"}
 :db {:dbtype "postgresql"
      :host "localhost"
      :port 5432
      :user "aether"
      :password "***"
      :database "aether_satiety"
      :pool {:minimum-idle 5
             :maximum-pool-size 20}}
 :auth {:google {:client-id "YOUR_CLIENT_ID.apps.googleusercontent.com"
                 :client-secret "YOUR_CLIENT_SECRET"
                 :redirect-uri "http://localhost:3000/auth/google/callback"}}
 :scraper {:batch-size 10
           :rate-limit-ms 500
           :max-retries 3}
 :search {:min-results-threshold 5}}
```

### 5.3 Monitoring
- Scraper job logs (start, end, recipe count, errors)
- Search analytics dashboard (GET `/api/analytics/trending-searches`)
- Database query performance

---

## Implementation Phases Summary

| Phase | Duration | Key Deliverables |
|-------|----------|------------------|
| **1: Backend Core** | Week 1 | PostgreSQL setup, server, DB layer, basic routes |
| **2: Authentication** | 3 days | Google OAuth integration, user tables, session management |
| **3: Scraper Module** | Week 1.5 | Scraper, dedupe, source config, core.async pipelines |
| **4: Search & Analytics** | Week 1 | Full-text search, trending queries, gaps detection, faceted search |
| **5: Frontend - Core** | Week 1.5 | Search UI, recipe browsing, trending display, recipe detail |
| **6: Frontend - User Features** | Week 1 | Recipe scaling, unit conversion, favorites, cookbooks |
| **7: Integration & Testing** | Week 1 | Harvest prioritization, end-to-end testing, auth flow verification |
| **8: Polish & Docs** | 5 days | Error handling, edge cases, README, API docs, deployment guide |

---

## Testing Strategy

- **Backend:** Unit tests for DB, scraper, search logic (clojure.test)
- **Frontend:** Manual testing initially; consider React Testing Library for components
- **Integration:** End-to-end scenarios (search → harvest → new results visible)

---

## Prioritized Feature Additions (Post-MVP)

### Phase 2: Analytics & Discovery (Week 2 after MVP)
- Recipe rating/review system (user-contributed)
- Recommendation engine based on search history + saved recipes
- Dietary filter recommendations based on kitchen inventory
- Email digest of trending recipes in saved categories

### Phase 3: Advanced Search (Week 3-4)
- Kitchen inventory management (persistent ingredient list)
- "What can I cook?" search (recipes using available ingredients)
- Advanced NLP for recipe understanding and ingredient extraction
- Recipe difficulty classification system

### Phase 4: Scale & Polish (Week 5+)
- Nutritional analysis + dietary preference matching
- Multi-language support
- Recipe scaling for batch cooking
- Social features (share cookbooks, follow curated lists)
- Mobile app (React Native or PWA)
- Scheduled backup & disaster recovery

### Post-Launch Optimization
- Search performance tuning (Elasticsearch if needed)
- Recommendation ML model training
- Community recipe contributions
- API for third-party integrations
