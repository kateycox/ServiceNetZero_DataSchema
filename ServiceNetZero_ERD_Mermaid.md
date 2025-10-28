# ServiceNetZero Database Schema - Entity Relationship Diagram (Mermaid)

This ERD uses Mermaid syntax and can be visualized in:
- GitHub (renders automatically)
- VS Code (with Mermaid extension)
- Obsidian, Notion, GitLab
- Mermaid Live Editor: https://mermaid.live/

---

## Complete Entity Relationship Diagram

```mermaid
erDiagram
    %% =====================================================
    %% CORE REFERENCE DATA
    %% =====================================================
    
    locations ||--o{ documents : "has"
    locations ||--o{ user_locations : "assigned_to"
    locations ||--o{ normalized_procurement : "purchases_at"
    locations ||--o{ waste_events : "generates"
    locations ||--o{ utility_consumption : "consumes"
    locations ||--o{ anomaly_detections : "monitored_at"
    locations ||--o{ insights : "analyzed_for"
    locations ||--o{ review_queue : "needs_review_at"
    locations ||--o{ goals : "sets_goals_at"
    
    locations {
        uuid id PK
        varchar name
        varchar location_type
        varchar city
        varchar state
        varchar country
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
    
    users ||--o{ user_locations : "assigned_to"
    users ||--o{ document_classifications : "reviews"
    users ||--o{ extraction_results : "reviews"
    users ||--o{ normalized_line_items : "reviews"
    users ||--o{ anomaly_detections : "acknowledges"
    users ||--o{ review_queue : "assigned_to"
    users ||--o{ user_corrections : "makes"
    users ||--o{ goals : "creates"
    
    users {
        uuid id PK
        varchar email UK
        varchar full_name
        varchar role
        boolean email_notifications_enabled
        boolean is_active
        timestamp created_at
    }
    
    vendors ||--o{ document_classifications : "identified_as"
    vendors ||--o{ vendor_item_mappings : "sells"
    vendors ||--o{ normalized_procurement : "supplied_by"
    vendors ||--o{ utility_consumption : "billed_by"
    
    vendors {
        uuid id PK
        varchar name
        varchar vendor_type
        text[] email_domains
        text[] keywords
        boolean has_ocr_template
        boolean is_active
        timestamp created_at
    }
    
    ingredient_categories ||--o{ master_ingredients : "contains"
    ingredient_categories ||--o{ ingredient_categories : "parent_of"
    
    ingredient_categories {
        uuid id PK
        varchar name UK
        uuid parent_category_id FK
        decimal default_carbon_factor
        timestamp created_at
    }
    
    %% =====================================================
    %% DOCUMENT PROCESSING PIPELINE (Agents 1 & 2)
    %% =====================================================
    
    documents ||--|| document_classifications : "classified_as"
    documents ||--|| extraction_results : "extracted_to"
    documents ||--o{ line_items : "contains"
    documents ||--o{ normalized_line_items : "normalized_from"
    
    documents {
        uuid id PK
        uuid location_id FK
        varchar source_type
        varchar source_email
        varchar file_path
        bigint file_size_bytes
        varchar file_mime_type
        varchar processing_status
        timestamp received_at
        timestamp created_at
    }
    
    document_classifications {
        uuid id PK
        uuid document_id FK
        varchar document_type
        uuid vendor_id FK
        decimal document_type_confidence
        decimal vendor_confidence
        varchar classification_method
        boolean requires_review
        uuid reviewed_by FK
        timestamp reviewed_at
        timestamp created_at
    }
    
    extraction_results ||--o{ line_items : "extracted"
    
    extraction_results {
        uuid id PK
        uuid document_id FK
        varchar invoice_number
        date invoice_date
        decimal subtotal
        decimal tax_amount
        decimal total_amount
        jsonb field_confidence
        varchar ocr_engine
        boolean math_validation_passed
        boolean requires_review
        uuid reviewed_by FK
        timestamp created_at
    }
    
    line_items ||--|| normalized_line_items : "normalized_to"
    
    line_items {
        uuid id PK
        uuid extraction_result_id FK
        uuid document_id FK
        int line_number
        varchar vendor_item_code
        text description
        decimal quantity
        varchar unit_of_measure
        decimal unit_price
        decimal line_total
        timestamp created_at
    }
    
    %% =====================================================
    %% INGREDIENT NORMALIZATION (Agent 3)
    %% =====================================================
    
    master_ingredients ||--o{ vendor_item_mappings : "maps_to"
    master_ingredients ||--o{ normalized_line_items : "standardized_as"
    master_ingredients ||--o{ normalized_procurement : "aggregated_as"
    master_ingredients ||--o{ waste_events : "wasted"
    
    master_ingredients {
        uuid id PK
        varchar name UK
        uuid category_id FK
        varchar subcategory
        varchar base_unit
        decimal carbon_factor
        text search_text
        text[] aliases
        boolean is_active
        timestamp created_at
    }
    
    vendor_item_mappings {
        uuid id PK
        uuid vendor_id FK
        varchar vendor_item_code
        text vendor_description
        uuid master_ingredient_id FK
        decimal confidence
        varchar match_method
        boolean confirmed_by_user
        uuid confirmed_by FK
        int confirmation_count
        decimal conversion_factor
        timestamp created_at
    }
    
    normalized_line_items {
        uuid id PK
        uuid line_item_id FK
        uuid document_id FK
        uuid location_id FK
        uuid vendor_id FK
        uuid master_ingredient_id FK
        decimal normalized_quantity
        varchar normalized_unit
        decimal unit_price_per_normalized_unit
        decimal match_confidence
        boolean requires_review
        uuid reviewed_by FK
        timestamp created_at
    }
    
    normalized_procurement {
        uuid id PK
        uuid location_id FK
        date date
        uuid master_ingredient_id FK
        uuid vendor_id FK
        decimal total_quantity_lbs
        decimal total_cost
        decimal avg_price_per_lb
        int document_count
        timestamp created_at
    }
    
    %% =====================================================
    %% DATA STREAMS
    %% =====================================================
    
    waste_events {
        uuid id PK
        uuid location_id FK
        date waste_date
        uuid master_ingredient_id FK
        decimal quantity_lbs
        varchar waste_reason
        varchar shift
        uuid logged_by FK
        varchar source_system
        timestamp created_at
    }
    
    utility_consumption {
        uuid id PK
        uuid location_id FK
        date consumption_date
        varchar utility_type
        decimal consumption_value
        varchar consumption_unit
        decimal total_cost
        uuid vendor_id FK
        uuid document_id FK
        timestamp created_at
    }
    
    %% =====================================================
    %% INTELLIGENCE LAYER (Agents 4 & 5)
    %% =====================================================
    
    baselines ||--o{ anomaly_detections : "used_for"
    
    baselines {
        uuid id PK
        uuid location_id FK
        varchar metric_name
        date baseline_date
        int window_days
        decimal mean_value
        decimal std_dev
        decimal min_value
        decimal max_value
        int data_point_count
        timestamp created_at
    }
    
    anomaly_detections {
        uuid id PK
        uuid location_id FK
        varchar metric_name
        date anomaly_date
        decimal actual_value
        decimal expected_value
        decimal z_score
        varchar severity
        uuid baseline_id FK
        text alert_message
        boolean requires_acknowledgment
        uuid acknowledged_by FK
        timestamp created_at
    }
    
    insights {
        uuid id PK
        uuid location_id FK
        varchar insight_type
        date date_range_start
        date date_range_end
        jsonb analysis_data
        varchar primary_metric_name
        decimal potential_annual_savings
        text insight_message
        text[] suggested_actions
        varchar priority
        boolean requires_action_plan
        varchar user_feedback
        timestamp created_at
    }
    
    goals {
        uuid id PK
        uuid location_id FK
        varchar goal_name
        varchar metric_name
        decimal baseline_value
        decimal target_value
        date start_date
        date target_date
        varchar status
        decimal progress_percentage
        uuid created_by FK
        timestamp created_at
    }
    
    %% =====================================================
    %% HUMAN OVERSIGHT (Agent 6)
    %% =====================================================
    
    review_queue {
        uuid id PK
        uuid location_id FK
        varchar review_type
        varchar source_agent
        uuid source_record_id
        int priority_score
        int urgency
        int impact
        int ease
        text summary
        uuid assigned_to FK
        varchar status
        uuid completed_by FK
        timestamp deadline
        timestamp created_at
    }
    
    user_corrections {
        uuid id PK
        uuid review_queue_id FK
        uuid location_id FK
        varchar source_agent
        varchar correction_type
        jsonb original_suggestion
        jsonb user_correction
        uuid corrected_by FK
        uuid vendor_id FK
        uuid document_id FK
        timestamp created_at
    }
    
    agent_performance_metrics {
        uuid id PK
        uuid location_id FK
        varchar agent_name
        date metric_date
        int total_items_processed
        int auto_processed_items
        int items_requiring_review
        decimal accuracy_percentage
        decimal automation_rate
        int avg_processing_time_ms
        timestamp created_at
    }
    
    agent_configurations {
        uuid id PK
        uuid location_id FK
        varchar agent_name
        jsonb config_parameters
        int version
        boolean is_active
        uuid updated_by FK
        timestamp created_at
    }
    
    %% =====================================================
    %% SYSTEM INFRASTRUCTURE
    %% =====================================================
    
    notification_log {
        uuid id PK
        uuid user_id FK
        uuid location_id FK
        varchar notification_type
        varchar priority
        text message
        boolean email_sent
        boolean sms_sent
        varchar source_record_type
        uuid source_record_id
        timestamp opened_at
        timestamp created_at
    }
    
    system_event_log {
        uuid id PK
        varchar event_type
        varchar severity
        text event_message
        jsonb event_data
        varchar agent_name
        uuid user_id FK
        uuid location_id FK
        int processing_time_ms
        timestamp created_at
    }
```

---

## Simplified View: Core Data Flow

```mermaid
graph TB
    subgraph "Document Intake"
        A[Email/Upload] --> B[documents]
        B --> C[document_classifications]
    end
    
    subgraph "OCR Extraction"
        C --> D[extraction_results]
        D --> E[line_items]
    end
    
    subgraph "Normalization"
        E --> F[normalized_line_items]
        G[master_ingredients] --> F
        H[vendor_item_mappings] --> F
    end
    
    subgraph "Aggregation"
        F --> I[normalized_procurement]
        J[waste_events] --> K[Data Analysis]
        I --> K
        L[utility_consumption] --> K
    end
    
    subgraph "Intelligence"
        K --> M[baselines]
        M --> N[anomaly_detections]
        K --> O[insights]
    end
    
    subgraph "Human Oversight"
        N --> P[review_queue]
        O --> P
        F --> P
        P --> Q[user_corrections]
        Q --> H
    end
    
    style A fill:#e1f5ff
    style G fill:#fff4e1
    style K fill:#e8f5e9
    style P fill:#fce4ec
```

---

## Agent-Specific Table Relationships

### Agent 1: Document Intake
```mermaid
graph LR
    A[documents] --> B[document_classifications]
    C[vendors] --> B
    D[users] --> B
    B --> E[review_queue]
```

### Agent 2: OCR Extraction
```mermaid
graph LR
    A[documents] --> B[extraction_results]
    B --> C[line_items]
    D[users] --> B
    B --> E[review_queue]
```

### Agent 3: Ingredient Normalization
```mermaid
graph LR
    A[line_items] --> B[normalized_line_items]
    C[master_ingredients] --> B
    D[vendor_item_mappings] --> B
    E[vendors] --> D
    C --> D
    F[user_corrections] --> D
    B --> G[review_queue]
```

### Agent 4: Anomaly Detection
```mermaid
graph LR
    A[normalized_procurement] --> B[baselines]
    C[waste_events] --> B
    D[utility_consumption] --> B
    B --> E[anomaly_detections]
    E --> F[review_queue]
    G[users] --> E
```

### Agent 5: Insight Generation
```mermaid
graph LR
    A[normalized_procurement] --> B[insights]
    C[waste_events] --> B
    D[baselines] --> B
    E[goals] --> B
    B --> F[review_queue]
```

### Agent 6: Human Oversight Coordinator
```mermaid
graph LR
    A[review_queue] --> B[user_corrections]
    C[users] --> A
    C --> B
    B --> D[vendor_item_mappings]
    B --> E[agent_configurations]
    F[agent_performance_metrics] --> E
```

---

## Key Relationships Summary

### One-to-Many Relationships (||--o{)
- `locations` → `documents` (one location has many documents)
- `documents` → `line_items` (one document has many line items)
- `master_ingredients` → `normalized_line_items` (one ingredient appears in many line items)
- `vendors` → `vendor_item_mappings` (one vendor has many item codes)
- `locations` → `anomaly_detections` (one location has many anomalies detected)

### One-to-One Relationships (||--||)
- `documents` → `document_classifications` (one document has one classification)
- `documents` → `extraction_results` (one document has one extraction result)
- `line_items` → `normalized_line_items` (one line item maps to one normalized item)

### Many-to-Many Relationships (through junction tables)
- `users` ←→ `locations` (through `user_locations`)
- Users can access multiple locations, locations have multiple users

### Self-Referencing Relationships
- `ingredient_categories` → `ingredient_categories` (parent-child hierarchy)

---

## Cardinality Legend

- `||--o{` : One-to-Many (one record on left, many on right)
- `||--||` : One-to-One (exactly one on each side)
- `}o--o{` : Many-to-Many (many on both sides)

---

## How to View This Diagram

### Option 1: GitHub (Easiest)
1. Save this file as `ERD.md`
2. Upload to GitHub repository
3. View on GitHub - Mermaid renders automatically ✨

### Option 2: VS Code
1. Install "Markdown Preview Mermaid Support" extension
2. Open this file in VS Code
3. Press `Ctrl+Shift+V` (or `Cmd+Shift+V` on Mac) to preview

### Option 3: Mermaid Live Editor (Online)
1. Go to https://mermaid.live/
2. Copy the Mermaid code (everything between ```mermaid and ```)
3. Paste into the editor
4. Edit and export as PNG/SVG

### Option 4: Obsidian, Notion, GitLab
- All support Mermaid natively
- Just paste the code blocks

---

## Table Categories

### 🔵 Core Reference (5 tables)
- `locations`, `vendors`, `users`, `user_locations`, `ingredient_categories`

### 🟢 Document Processing (5 tables)
- `documents`, `document_classifications`, `extraction_results`, `line_items`, `normalized_line_items`

### 🟡 Normalization (3 tables)
- `master_ingredients`, `vendor_item_mappings`, `normalized_procurement`

### 🟠 Data Streams (3 tables)
- `waste_events`, `utility_consumption`

### 🔴 Intelligence (4 tables)
- `baselines`, `anomaly_detections`, `insights`, `goals`

### 🟣 Human Oversight (4 tables)
- `review_queue`, `user_corrections`, `agent_performance_metrics`, `agent_configurations`

### ⚪ System (2 tables)
- `notification_log`, `system_event_log`

**Total: 30 tables**

---

## Database Statistics

- **Total Tables**: 30
- **Total Columns**: ~400+
- **Primary Keys**: 30 (all UUID)
- **Foreign Keys**: ~60
- **Indexes**: ~80
- **Triggers**: 20+ (auto-update timestamps)
- **Functions**: 2 (update_updated_at, update_search_text)
- **Constraints**: CHECK, UNIQUE, NOT NULL throughout

---

## Notes

1. All tables use UUID as primary keys for:
   - Global uniqueness (multi-tenant safe)
   - No sequence contention
   - Opaque identifiers (security)

2. All tables have audit trails:
   - `created_at` (when record created)
   - `updated_at` (automatically updated via trigger)
   - Many have `deleted_at` (soft deletes)

3. JSON columns (JSONB) for flexibility:
   - `field_confidence` - OCR confidence per field
   - `analysis_data` - Insight-specific metrics
   - `config_parameters` - Agent configuration
   - `event_data` - System event details

4. Performance optimization:
   - Indexes on all foreign keys
   - Indexes on frequently queried fields (status, date, confidence)
   - Full-text search indexes (GIN) for ingredient matching
   - Partial indexes (WHERE clauses) to reduce size

5. Data integrity:
   - Foreign keys with CASCADE/SET NULL based on semantics
   - CHECK constraints for enums (status, severity, type)
   - UNIQUE constraints for business rules
   - NOT NULL for required fields
