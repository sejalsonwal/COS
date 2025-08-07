# HowlStrol Platform - Entity Relationship Diagram

```mermaid
erDiagram
    %% Core User Entities
    USERS {
        string user_id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        string phone_number
        string profile_picture
        datetime date_created
        boolean is_active
        enum user_type "PetOwner, ServiceProvider, Admin"
    }

    PET_OWNERS {
        string owner_id PK, FK
        decimal total_spent
        integer total_bookings
        datetime last_booking_date
    }

    SERVICE_PROVIDERS {
        string provider_id PK, FK
        string business_name
        text bio
        integer experience_years
        decimal hourly_rate
        decimal rating
        integer total_reviews
        integer total_bookings
        boolean is_verified
        datetime verification_date
        string bank_account_number
        string bank_routing_number
        boolean background_check_passed
    }

    ADMINS {
        string admin_id PK, FK
        enum role "SUPER_ADMIN, CONTENT_MODERATOR, CUSTOMER_SUPPORT, ANALYTICS_MANAGER"
        json permissions
        datetime last_login
    }

    %% Pet Related Entities
    PETS {
        string pet_id PK
        string owner_id FK
        string name
        string species
        string breed
        integer age
        decimal weight
        enum gender "Male, Female, Unknown"
        text special_needs
        text medical_history
        json photos
        datetime created_at
        datetime updated_at
    }

    VACCINATIONS {
        string vaccination_id PK
        string pet_id FK
        string vaccine_name
        date date_administered
        date expiry_date
        string veterinarian
        string clinic_name
        text notes
    }

    %% Address Entity
    ADDRESSES {
        string address_id PK
        string user_id FK
        string street_address
        string city
        string state
        string zip_code
        string country
        decimal latitude
        decimal longitude
        boolean is_primary
        enum address_type "HOME, WORK, OTHER"
    }

    %% Service Related Entities
    SERVICE_TYPES {
        string service_type_id PK
        string name
        text description
        decimal base_price
        enum category "DOG_WALKING, PET_TRAINING, PET_SITTING, GROOMING, VETERINARY"
        integer duration_minutes
        boolean is_active
    }

    PROVIDER_SERVICES {
        string provider_service_id PK
        string provider_id FK
        string service_type_id FK
        decimal custom_price
        text service_description
        boolean is_available
    }

    SCHEDULES {
        string schedule_id PK
        string provider_id FK
        enum day_of_week "MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY"
        time start_time
        time end_time
        boolean is_available
        date effective_date
        date end_date
    }

    %% Booking Related Entities
    BOOKINGS {
        string booking_id PK
        string owner_id FK
        string provider_id FK
        string service_type_id FK
        datetime scheduled_datetime
        integer duration_minutes
        decimal total_amount
        enum status "PENDING, CONFIRMED, IN_PROGRESS, COMPLETED, CANCELLED, REFUNDED"
        text special_instructions
        string address_id FK
        datetime created_at
        datetime updated_at
        datetime completed_at
        text cancellation_reason
    }

    BOOKING_PETS {
        string booking_pet_id PK
        string booking_id FK
        string pet_id FK
    }

    REVIEWS {
        string review_id PK
        string booking_id FK
        string reviewer_id FK
        string reviewee_id FK
        integer rating
        text comment
        json photos
        datetime created_at
        boolean is_moderated
        string moderated_by FK
        datetime moderated_at
        text moderation_notes
    }

    %% Payment Related Entities
    PAYMENT_METHODS {
        string payment_method_id PK
        string owner_id FK
        enum type "CREDIT_CARD, DEBIT_CARD, PAYPAL, BANK_TRANSFER"
        string card_last_four
        string card_brand
        date expiry_date
        boolean is_default
        datetime created_at
        boolean is_active
    }

    PAYMENTS {
        string payment_id PK
        string booking_id FK
        string order_id FK
        string payment_method_id FK
        decimal amount
        enum status "PENDING, COMPLETED, FAILED, REFUNDED"
        string transaction_id
        text gateway_response
        datetime processed_at
        decimal platform_fee
        decimal provider_payout
    }

    %% Marketplace Entities
    MARKETPLACE_CATEGORIES {
        string category_id PK
        string name
        text description
        string parent_category_id FK
        boolean is_active
        integer sort_order
    }

    MARKETPLACE_ITEMS {
        string item_id PK
        string seller_id FK
        string category_id FK
        string name
        text description
        decimal price
        integer stock_quantity
        json images
        decimal weight
        text dimensions
        boolean is_active
        datetime created_at
        datetime updated_at
        integer view_count
        decimal rating
        integer review_count
    }

    ORDERS {
        string order_id PK
        string buyer_id FK
        decimal subtotal
        decimal tax_amount
        decimal shipping_cost
        decimal total_amount
        enum status "PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED, REFUNDED"
        string shipping_address_id FK
        datetime order_date
        datetime shipped_date
        datetime delivered_date
        string tracking_number
        text notes
    }

    ORDER_ITEMS {
        string order_item_id PK
        string order_id FK
        string item_id FK
        integer quantity
        decimal unit_price
        decimal subtotal
    }

    %% Communication Entities
    NOTIFICATIONS {
        string notification_id PK
        string user_id FK
        string title
        text message
        enum type "BOOKING_CONFIRMED, PAYMENT_RECEIVED, REVIEW_RECEIVED, SYSTEM_ALERT"
        boolean is_read
        datetime sent_at
        datetime read_at
        json metadata
    }

    MESSAGES {
        string message_id PK
        string sender_id FK
        string recipient_id FK
        string booking_id FK
        text content
        enum type "TEXT, IMAGE, SYSTEM"
        datetime sent_at
        boolean is_read
        datetime read_at
    }

    %% System Entities
    REPORTS {
        string report_id PK
        string reporter_id FK
        string reported_user_id FK
        string booking_id FK
        enum type "INAPPROPRIATE_BEHAVIOR, SERVICE_QUALITY, SAFETY_CONCERN, OTHER"
        text description
        enum status "PENDING, UNDER_REVIEW, RESOLVED, DISMISSED"
        string assigned_admin_id FK
        datetime created_at
        datetime resolved_at
        text resolution_notes
    }

    SYSTEM_SETTINGS {
        string setting_id PK
        string setting_key UK
        text setting_value
        text description
        datetime updated_at
        string updated_by FK
    }

    %% Relationships
    USERS ||--o{ PET_OWNERS : "is a"
    USERS ||--o{ SERVICE_PROVIDERS : "is a"
    USERS ||--o{ ADMINS : "is a"
    
    USERS ||--o{ ADDRESSES : "has"
    PET_OWNERS ||--o{ PETS : "owns"
    PETS ||--o{ VACCINATIONS : "has"
    
    SERVICE_PROVIDERS ||--o{ PROVIDER_SERVICES : "offers"
    SERVICE_TYPES ||--o{ PROVIDER_SERVICES : "defined by"
    SERVICE_PROVIDERS ||--o{ SCHEDULES : "has"
    
    PET_OWNERS ||--o{ BOOKINGS : "creates"
    SERVICE_PROVIDERS ||--o{ BOOKINGS : "accepts"
    SERVICE_TYPES ||--o{ BOOKINGS : "uses"
    ADDRESSES ||--o{ BOOKINGS : "location"
    BOOKINGS ||--o{ BOOKING_PETS : "involves"
    PETS ||--o{ BOOKING_PETS : "included in"
    
    BOOKINGS ||--o| REVIEWS : "generates"
    USERS ||--o{ REVIEWS : "writes"
    USERS ||--o{ REVIEWS : "receives"
    ADMINS ||--o{ REVIEWS : "moderates"
    
    PET_OWNERS ||--o{ PAYMENT_METHODS : "has"
    BOOKINGS ||--o{ PAYMENTS : "triggers"
    ORDERS ||--o{ PAYMENTS : "triggers"
    PAYMENT_METHODS ||--o{ PAYMENTS : "uses"
    
    MARKETPLACE_CATEGORIES ||--o{ MARKETPLACE_CATEGORIES : "parent of"
    MARKETPLACE_CATEGORIES ||--o{ MARKETPLACE_ITEMS : "categorizes"
    USERS ||--o{ MARKETPLACE_ITEMS : "sells"
    
    PET_OWNERS ||--o{ ORDERS : "places"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    MARKETPLACE_ITEMS ||--o{ ORDER_ITEMS : "included in"
    ADDRESSES ||--o{ ORDERS : "ships to"
    
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ MESSAGES : "sends"
    USERS ||--o{ MESSAGES : "receives"
    BOOKINGS ||--o{ MESSAGES : "related to"
    
    USERS ||--o{ REPORTS : "creates"
    USERS ||--o{ REPORTS : "reported"
    BOOKINGS ||--o{ REPORTS : "subject of"
    ADMINS ||--o{ REPORTS : "handles"
    
    ADMINS ||--o{ SYSTEM_SETTINGS : "updates"