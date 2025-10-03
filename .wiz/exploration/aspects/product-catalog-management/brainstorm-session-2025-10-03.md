# Product Catalog Management - Brainstorm Session
**Date:** 2025-10-03
**Focus:** Building and maintaining a comprehensive, searchable product database

---

## Key Decisions

### Store Partnership Strategy
- **2 selected partners only** to start
  - Store A: Oda or Meny (grocery - food, household items, cleaning, pet products, baby products)
  - Store B: Sunkost or Helsekost (supplements - creatine, protein powder, multivitamins, etc.)
- **Rationale:** Easier logistics/delivery coordination + reduced complexity for users
- **Product overlap:** Minimal to none - complementary product ranges

### Catalog Aggregation
- **Simple unified catalog** - no cross-store product matching needed
- Stores have distinct product domains, no overlap concerns
- Products stored in our own database with normalized schema
- Weekly syncs from both store APIs

### Product Taxonomy & Categorization
- **Category browsing + search** functionality
- **Curated catalog:** 10-30 products per category
- Store-aware categorization (grocery vs supplements)

### Search Experience
**Scenario 1: Exact search** ("Head & Shoulders 400ml")
- Show exact matches first, then similar products

**Scenario 2: Broad search** ("shampoo")
- Show popular/recommended products first
- Include filters (brand, size, price)

**Scenario 3: Supplement search** ("protein")
- Automatically filter to Store B (supplement store)
- Show relevant subcategories (whey, plant-based, etc.)

### Product Variants
- **Treat each variant as a separate product** (flavors, scents, sizes all distinct)
- **No stock concerns** - stores guarantee availability
- **Multi-pack optimization:** System can use multi-packs if they fit the customer's desired batch size

### Data Freshness
- **Weekly syncs** for both pricing and catalog updates
- Sync priorities:
  1. Price accuracy
  2. New product launches
  3. Product information updates (descriptions, images, packaging)

### Product Metadata
**Keep it lean and high-level:**
- Product ID (from store API)
- Name
- Brand
- Price
- Category
- Image URL
- Store association (A or B)
- Unit size/quantity (400ml, 500g, 30 capsules)
- Unit type (volume, weight, count)

**Not included:** Detailed nutritional info, full ingredient lists, allergen data

### Store API Normalization
- **Build API adapters** for each store (Oda/Meny and Sunkost/Helsekost)
- Transform external API formats into unified product schema
- Store normalized data in our database
- Discard raw API responses after transformation

### Product Lifecycle Management
**Fully automated approach:**

1. **Product reformulation/rebranding:**
   - Automatically migrate users to new product version
   - Example: "Head & Shoulders Classic" → "Head & Shoulders Classic Clean"

2. **Discontinued products:**
   - Automatically suggest similar alternatives
   - Seamless transition for users

3. **Price changes:**
   - Update prices silently (even significant increases)
   - No user notifications for price fluctuations

---

## Technical Implications

### Database Schema Needs
- Unified product table with store reference
- Product variant handling (each variant = distinct product)
- Category/taxonomy structure
- Search indexing for fast queries
- Product replacement/migration mapping

### API Integration Requirements
- Adapters for 2 store APIs (Oda/Meny + Sunkost/Helsekost)
- Weekly sync scheduler
- Product matching logic for reformulations
- Alternative suggestion algorithm for discontinued items

### Search & Discovery Features
- Full-text search with fuzzy matching
- Category browsing navigation
- Smart filtering (store-specific, category-specific)
- Popular/recommended product ranking
- Auto-routing supplement searches to Store B

---

## Next Steps
- [ ] Research Oda/Meny API documentation and access requirements
- [ ] Research Sunkost/Helsekost API documentation and access requirements
- [ ] Define unified product schema for database
- [ ] Design API adapter architecture
- [ ] Plan search algorithm implementation (ranking, fuzzy matching)
- [ ] Design category taxonomy structure
- [ ] Define product replacement/alternative matching logic

---

## Dependencies
- **store-partnership-integration:** Need confirmed API partnerships with selected stores
- **tracking-intelligence-engine:** Product metadata must support usage rate calculations
- **user-experience:** Search UI, category browsing, product selection interface

---

## Open Questions
- Which specific store will we choose? (Oda vs Meny, Sunkost vs Helsekost)
- What defines "similar alternatives" for discontinued products? (same category? same brand? same price range?)
- How do we initially populate the "popular/recommended" rankings?
- Do we need rate limiting considerations for store API calls?
