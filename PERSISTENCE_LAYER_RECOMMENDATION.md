# Persistence Layer Recommendation for Aether-Satiety

## Executive Summary

Based on the AllRecipes.com analysis and the aether-satiety implementation plan, I recommend a **hybrid persistence architecture**:

1. **Primary Store:** PostgreSQL with JSONB for flexible recipe schemas
2. **Search Engine:** Elasticsearch for full-text search and analytics
3. **Cache Layer:** Redis for session data and rate limiting
4. **Optional:** DuckDB for embedded analytics

This approach balances Clojure idioms, operational simplicity, complex data requirements, and search-driven discovery needs.

---

## Analysis: Project Requirements

### Data Model Complexity

From the AllRecipes analysis, recipes require:
- **Multi-dimensional tagging:** 10+ categorization dimensions (ingredient, cuisine, cooking method, occasion, dietary, time, effort, seasonal, special features, difficulty)
- **Rich metadata:** ratings, reviews, nutrition facts, time breakdowns, user-generated tweaks
- **Relationships:** related recipes, source variants, cross-cuisine mappings
- **Dynamic content:** user reviews, helpful counts, trending data

The implementation plan specifies:
- `recipes` collection with source URL, ingredients, instructions, metadata
- `search_requests` for analytics and trend detection
- `sources` for scraper configuration
- `harvest_tasks` for job tracking

### Query Patterns

1. **Search-heavy:** Full-text search on recipe titles, descriptions, ingredients
2. **Analytics:** Trending searches, search gaps, query frequency analysis
3. **Multi-faceted filtering:** By ingredient, cuisine, cooking method, time, difficulty
4. **Relationship queries:** Related recipes, same-source recipes
5. **Write-heavy:** Continuous scraping and recipe insertion
6. **Read-heavy:** Recipe discovery, search queries

---

## Option Analysis

### Option 1: MongoDB (Original Plan Suggestion)

**Pros:**
- ✅ Document-oriented, natural fit for flexible recipe schema
- ✅ Built-in horizontal scaling
- ✅ Good support for nested data structures
- ✅ BSON format handles complex types

**Cons:**
- ❌ Full-text search is limited compared to dedicated search engines
- ❌ Analytics queries require complex aggregation pipelines
- ❌ Less mature support in Clojure ecosystem
- ❌ Operational complexity for analytics workloads
- ❌ No native ACID transactions (though available in newer versions)

**Clojure Drivers:** monger, monglide (somewhat dated)

**Verdict:** ⚠️ **Not recommended** — Full-text search and analytics are critical requirements that MongoDB handles poorly.

---

### Option 2: PostgreSQL + Jsonb

**Pros:**
- ✅ Excellent full-text search (tsvector, GIN indexes)
- ✅ JSONB columns provide flexibility like MongoDB without sacrificing query power
- ✅ Strong consistency and ACID compliance
- ✅ Mature Clojure support (next.jdbc, HugSQL, Korma)
- ✅ Great for complex analytics queries (window functions, CTEs)
- ✅ Excellent faceted search support via nested JSON queries
- ✅ Single-system simplicity (no separate search engine initially)
- ✅ Outstanding performance at medium scale

**Cons:**
- ⚠️ Requires schema design upfront (mitigated by JSONB flexibility)
- ⚠️ Very large deployments may need read replicas
- ⚠️ Full-text search has limits at massive scale (handled by Elasticsearch later)

**Clojure Drivers:** next.jdbc (recommended), HugSQL, honeysql

**Verdict:** ✅ **Highly recommended as primary store** — Best fit for Clojure, handles search and analytics natively, scales to millions of recipes.

---

### Option 3: Elasticsearch (Search Focus)

**Pros:**
- ✅ Industry-standard for full-text search and analytics
- ✅ Excellent for trend analysis and faceted navigation
- ✅ Real-time aggregations for trending searches
- ✅ Built-in scoring and relevance tuning

**Cons:**
- ❌ Not a primary data store (needs source of truth elsewhere)
- ❌ Operational complexity (cluster management, memory requirements)
- ❌ Adds infrastructure cost and complexity
- ❌ Overkill for phase 1-2 of aether-satiety

**Clojure Libraries:** clojurewerkz/elastisch

**Verdict:** ✅ **Recommended as secondary store** — Use after PostgreSQL reaches search performance limits (~1M recipes), not for MVP.

---

### Option 4: Datomic

**Pros:**
- ✅ Clojure-native database with excellent Clojure integration
- ✅ Time-travel queries (helpful for audit trails)
- ✅ Datalog queries are powerful
- ✅ Flexible schema via EDN

**Cons:**
- ❌ Expensive licensing (Cloud or Pro editions)
- ❌ Steep learning curve
- ❌ Full-text search requires additional plugins
- ❌ Analytics workloads require custom code
- ❌ Overkill for this project's requirements

**Verdict:** ❌ **Not recommended** — Cost and complexity outweigh benefits for this use case.

---

### Option 5: SQLite/DuckDB (Embedded)

**Pros:**
- ✅ Zero operational overhead
- ✅ Good for single-machine deployments
- ✅ DuckDB excels at analytics

**Cons:**
- ❌ Not suitable for multi-user concurrent access
- ❌ No horizontal scaling
- ❌ Limited full-text search capabilities
- ❌ Scraping could lock database

**Verdict:** ❌ **Not recommended** — Concurrency and scalability concerns for a harvesting system.

---

## Recommended Architecture

### Tier 1: PostgreSQL + JSONB (Primary Store)

**Why PostgreSQL:**
1. Clojure has excellent JDBC support (next.jdbc)
2. JSONB columns allow flexible recipe schema storage
3. Native full-text search via tsvector + GIN indexes
4. Powerful analytics via SQL (window functions, CTEs, aggregations)
5. Strong consistency for critical data
6. Proven at scale (millions of rows)
7. Simple operational model

**Schema Design:**

```sql
-- Core recipes table with JSONB for flexible attributes
CREATE TABLE recipes (
  id BIGSERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  source_url TEXT UNIQUE NOT NULL,
  source_id BIGINT NOT NULL REFERENCES sources(id),
  
  -- Full-text search index
  search_vector TSVECTOR,
  
  -- Flexible schema via JSONB
  data JSONB NOT NULL, -- {
    -- ingredients: [{quantity, unit, name, note?}],
    -- directions: [{stepNumber, instruction}],
    -- metadata: {servings, prepTime, cookTime, additionalTime, totalTime, yield},
    -- ratings: {averageRating, totalRatings, distribution},
    -- tags: [{type, value}],
    -- nutrition: {calories, fat, carbs, protein, ...},
    -- reviews: [{username, date, rating, content, tweaks, helpful_count}],
    -- images: {thumbnail, hero, gallery[]},
    -- editorialNote?, features[]
  -- },
  
  url_hash CHAR(64) UNIQUE NOT NULL, -- SHA256(source_url) for dedup
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  last_harvested_at TIMESTAMP,
  
  -- Denormalized frequent queries for performance
  primary_ingredient TEXT,
  primary_cuisine TEXT,
  cook_time_mins INT
);

-- Full-text search index
CREATE INDEX idx_recipes_search ON recipes USING GIN(search_vector);

-- Composite indexes for common queries
CREATE INDEX idx_recipes_source ON recipes(source_id, created_at DESC);
CREATE INDEX idx_recipes_ingredient ON recipes((data->'tags') @> '[{"type":"ingredient"}]');
CREATE INDEX idx_recipes_cooking_method ON recipes((data->'tags') @> '[{"type":"method"}]');

-- Search requests for analytics
CREATE TABLE search_requests (
  id BIGSERIAL PRIMARY KEY,
  query TEXT NOT NULL,
  results_count INT,
  user_id TEXT,
  session_id TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Indexes for analytics queries
CREATE INDEX idx_search_requests_query ON search_requests(query, created_at DESC);
CREATE INDEX idx_search_requests_created ON search_requests(created_at DESC);

-- Harvest tasks tracking
CREATE TABLE harvest_tasks (
  id BIGSERIAL PRIMARY KEY,
  source_id BIGINT NOT NULL REFERENCES sources(id),
  status VARCHAR(20) NOT NULL, -- 'pending', 'running', 'completed', 'failed'
  recipes_added INT DEFAULT 0,
  recipes_updated INT DEFAULT 0,
  error_message TEXT,
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Scraper sources configuration
CREATE TABLE sources (
  id BIGSERIAL PRIMARY KEY,
  url_pattern TEXT NOT NULL UNIQUE,
  selectors JSONB NOT NULL, -- CSS selectors config
  enabled BOOLEAN DEFAULT TRUE,
  priority INT DEFAULT 1,
  last_harvested_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Analytics view for trending searches
CREATE MATERIALIZED VIEW trending_searches_7d AS
  SELECT 
    query,
    COUNT(*) as search_count,
    COUNT(DISTINCT user_id) as unique_users,
    AVG(results_count) as avg_results
  FROM search_requests
  WHERE created_at > NOW() - INTERVAL '7 days'
  GROUP BY query
  ORDER BY search_count DESC;

-- Identify search gaps (queries with low result counts)
CREATE MATERIALIZED VIEW search_gaps AS
  SELECT 
    query,
    COUNT(*) as search_count,
    AVG(results_count) as avg_results,
    MIN(results_count) as min_results
  FROM search_requests
  WHERE results_count < 5
  GROUP BY query
  HAVING COUNT(*) > 2
  ORDER BY search_count DESC;
```

---

### Tier 2: Redis (Cache & Session Layer)

**Purpose:**
- Session management for frontend
- Rate limiting for scraper
- Caching hot searches
- Pub/sub for harvest job notifications

**Clojure Drivers:** carmine (excellent Clojure Redis client)

**Usage Examples:**
```clojure
(redis/set redis-conn "search:trending" trending-data {:ex 3600})
(redis/incr redis-conn (str "rate-limit:" ip))
(redis/lpush redis-conn "harvest-queue" job-id)
```

**Not needed for MVP** but recommended for production.

---

### Tier 3: Elasticsearch (Future Search Scaling)

**When to add:** After PostgreSQL search reaches performance limits (~1M recipes or >500ms query times)

**Purpose:**
- Distributed full-text search
- Advanced faceting and aggregations
- Real-time analytics
- Recommendation engine foundation

**Integration:**
- Index new recipes to Elasticsearch when they're inserted
- Use Elasticsearch for search queries when active
- Fall back to PostgreSQL for complex recipes/multi-source queries
- Maintain PostgreSQL as source of truth

---

## Clojure Integration: Recommended Libraries

### Primary Database Access

```clojure
; project.clj dependencies
[com.github.seancorfield/next.jdbc "1.3.898"]  ; SQL client (recommended over clojure.java.jdbc)
[com.github.seancorfield/honeysql "2.4.1045"]  ; SQL query builder
[org.postgresql/postgresql "42.7.2"]           ; PostgreSQL driver

; Usage example
(ns aether-satiety.db
  (:require [next.jdbc :as jdbc]
            [next.jdbc.sql :as sql]
            [honeysql.core :as sql]
            [honeysql-postgres.format :refer [format]]
            [cheshire.core :as json]))

(def db-spec 
  {:dbtype "postgresql"
   :host "localhost"
   :port 5432
   :user "aether"
   :password "***"
   :database "aether_satiety"})

(def ds (jdbc/get-datasource db-spec))

; Search recipes by full-text query
(defn search-recipes [query limit]
  (sql/query ds
    ["SELECT id, title, data, ts_rank(search_vector, query) as rank
      FROM recipes, plainto_tsquery(?) query
      WHERE search_vector @@ query
      ORDER BY rank DESC
      LIMIT ?" query limit]))

; Insert recipe with JSONB data
(defn insert-recipe [title url source-id recipe-data]
  (sql/insert! ds :recipes
    {:title title
     :source_url url
     :source_id source-id
     :data (sql/call :cast (json/generate-string recipe-data) :jsonb)
     :url_hash (sha256 url)
     :search_vector (sql/call :to_tsvector (str title " " (:description recipe-data)))}))

; Get trending searches
(defn trending-searches [days]
  (sql/query ds
    [(str "SELECT query, search_count, avg_results 
           FROM trending_searches_" days "d
           WHERE created_at > NOW() - INTERVAL '" days " days'
           ORDER BY search_count DESC LIMIT 20")]))
```

### Search & Analytics

```clojure
[org.clojure/java.jdbc "0.7.12"]  ; For raw SQL when needed
[clojure.jdbc/clojure.jdbc-c3p0 "0.3.3"]  ; Connection pooling

; Connection pool configuration
(def pool
  (let [spec (assoc db-spec :subprotocol "postgresql" :subname "//localhost/aether_satiety")]
    (class-path-initialization/initialize
      (connection-pool/make-datasource-spec spec))))
```

### Redis Integration (for caching)

```clojure
[com.taoensso/carmine "3.4.1"]

(ns aether-satiety.cache
  (:require [taoensso.carmine :as redis]))

(def redis-conn {:pool {} :spec {:host "localhost" :port 6379}})

(defn cache-search-result [query results ttl-seconds]
  (redis/wcar redis-conn
    (redis/set (str "search:" query) (json/generate-string results) :ex ttl-seconds)))
```

### Elasticsearch Integration (future)

```clojure
[clojurewerkz/elastisch "3.0.1"]

(ns aether-satiety.search-engine
  (:require [clojurewerkz.elastisch.rest :as esr]
            [clojurewerkz.elastisch.rest.document :as esd]))

(def es-conn (esr/connect "http://localhost:9200"))

(defn index-recipe [recipe-id recipe-data]
  (esd/put es-conn "recipes" "recipe" recipe-id recipe-data))
```

---

## Migration Path & Phasing

### Phase 1-2 (MVP): PostgreSQL Only
- Implement all routes against PostgreSQL
- Use next.jdbc + honeysql for queries
- No Redis initially (optional)
- `search_requests` analytics via PostgreSQL queries

**Performance expectations:**
- 10k recipes: <50ms searches
- 100k recipes: <100ms searches  
- 1M recipes: ~200-500ms searches (needs optimization)

### Phase 3 (Growth): Add Redis Cache
- Cache hot searches (top 100 queries)
- Implement rate limiting for scraper
- Session management for frontend

### Phase 4+ (Scale): Add Elasticsearch
- Mirror recipes to ES index on insertion
- Route search queries to ES for speed
- Implement aggregations for faceted navigation
- Keep PostgreSQL as source of truth

---

## Operational Considerations

### Connection Management

```clojure
; Connection pooling configuration
{:db {:uri "jdbc:postgresql://localhost/aether_satiety"
      :user "aether"
      :password "***"
      :pool {:minimum-idle 5
             :maximum-pool-size 20
             :max-lifetime 1800000}}}  ; 30 minutes
```

### Backup & Recovery

PostgreSQL backup strategy:
```bash
# Daily full backup
pg_dump -h localhost -U aether aether_satiety > backup-$(date +%Y%m%d).sql

# Or use WAL archiving for continuous backup
```

### Monitoring

Key metrics to track:
- Query execution time (p95, p99)
- Full-text search index size
- Search requests throughput
- Harvest task success/failure rate
- Database connection pool utilization

---

## Cost & Complexity Analysis

| Layer | Setup Complexity | Operational Cost | When Needed |
|-------|------------------|------------------|------------|
| PostgreSQL | Low | $10-50/month (managed) | Immediate (MVP) |
| Redis | Low | $5-20/month | After MVP |
| Elasticsearch | Medium | $50-200/month | At 1M+ recipes |
| Datomic | High | $100-300/month | Not recommended |
| MongoDB Cloud | Low | $57+/month | Alternative to PostgreSQL |

---

## Final Recommendation

### **Go with PostgreSQL + JSONB as primary store**

**Reasoning:**
1. **Clojure Excellence:** next.jdbc is modern, well-maintained, and idiomatic
2. **Flexibility:** JSONB provides schema flexibility of MongoDB with SQL power
3. **Search:** Native full-text search without external dependencies
4. **Analytics:** SQL analytics (trending, gaps) far superior to document queries
5. **Simplicity:** Single system to operationalize vs. MongoDB + Elasticsearch stack
6. **Cost:** Lowest TCO for MVP phase
7. **Scalability:** Works well through 10M recipes without additional complexity
8. **Data Integrity:** Strong ACID guarantees for reliable scraping
9. **Future-proof:** Can add Redis cache and Elasticsearch later without rearchitecting

### Phase Timeline:
1. **Week 1-2:** PostgreSQL + next.jdbc (database layer & handlers)
2. **Week 3:** Search, analytics, and trending queries
3. **Week 4+:** Add Redis caching if needed
4. **Post-MVP:** Elasticsearch if search becomes bottleneck

---

## Migration Path from MongoDB (if already started)

If you've already begun with MongoDB, the migration is straightforward:

```clojure
; Export MongoDB docs as JSON
; Import to PostgreSQL with:
(sql/insert! ds :recipes
  {:data (sql/cast recipe-json :jsonb)
   :search_vector (generate-search-vector recipe-json)
   ...})
```

No data loss, relatively simple ETL process.
