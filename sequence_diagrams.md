# HowlStrol Platform - Sequence Diagrams

## 1. Pet Owner Booking Service Workflow

```mermaid
sequenceDiagram
    participant PO as Pet Owner
    participant UI as Mobile App
    participant API as Backend API
    participant DB as Database
    participant PS as Payment Service
    participant NS as Notification Service
    participant SP as Service Provider

    PO->>UI: Open app and login
    UI->>API: Authenticate user
    API->>DB: Validate credentials
    DB-->>API: User authenticated
    API-->>UI: Login success
    
    PO->>UI: Search for service providers
    UI->>API: GET /providers?service=dog_walking&location=area
    API->>DB: Query available providers
    DB-->>API: Return provider list
    API-->>UI: Display providers with ratings
    
    PO->>UI: Select provider and service
    UI->>API: GET /provider/{id}/availability
    API->>DB: Get provider schedule
    DB-->>API: Available time slots
    API-->>UI: Show available slots
    
    PO->>UI: Select time slot and pets
    UI->>API: POST /bookings (create booking)
    API->>DB: Create pending booking
    DB-->>API: Booking created
    
    API->>PS: Process payment
    PS-->>API: Payment confirmed
    API->>DB: Update booking status to confirmed
    
    API->>NS: Send booking notification
    NS->>SP: Notify service provider
    NS->>PO: Send confirmation to pet owner
    
    API-->>UI: Booking confirmed
    UI-->>PO: Show booking confirmation
    
    Note over SP: Service provider accepts booking
    SP->>API: PUT /bookings/{id}/accept
    API->>DB: Update booking status
    API->>NS: Send acceptance notification
    NS->>PO: Notify pet owner
```

## 2. Service Provider Registration and Service Management

```mermaid
sequenceDiagram
    participant SP as Service Provider
    participant UI as Provider App
    participant API as Backend API
    participant DB as Database
    participant VS as Verification Service
    participant NS as Notification Service
    participant A as Admin

    SP->>UI: Register as service provider
    UI->>API: POST /providers/register
    API->>DB: Create provider profile (pending)
    DB-->>API: Profile created
    
    API->>VS: Initiate background check
    VS-->>API: Background check submitted
    API-->>UI: Registration submitted for review
    
    Note over A: Admin reviews application
    A->>API: GET /admin/pending-providers
    API->>DB: Fetch pending providers
    DB-->>API: Return pending list
    
    A->>API: PUT /admin/providers/{id}/approve
    API->>DB: Update provider status to verified
    API->>NS: Send approval notification
    NS->>SP: Notify provider approval
    
    SP->>UI: Login and setup services
    UI->>API: GET /service-types
    API->>DB: Fetch available service types
    DB-->>API: Return service types
    
    SP->>UI: Configure services and pricing
    UI->>API: POST /providers/{id}/services
    API->>DB: Save provider services
    DB-->>API: Services configured
    
    SP->>UI: Set availability schedule
    UI->>API: POST /providers/{id}/schedule
    API->>DB: Save schedule
    DB-->>API: Schedule saved
    API-->>UI: Profile setup complete
```

## 3. Admin User Management and Platform Oversight

```mermaid
sequenceDiagram
    participant A as Admin
    participant UI as Admin Dashboard
    participant API as Backend API
    participant DB as Database
    participant NS as Notification Service
    participant U as User/Provider

    A->>UI: Login to admin dashboard
    UI->>API: Authenticate admin
    API->>DB: Validate admin credentials
    DB-->>API: Admin authenticated
    
    A->>UI: View pending provider applications
    UI->>API: GET /admin/pending-providers
    API->>DB: Query pending providers
    DB-->>API: Return pending list with documents
    API-->>UI: Display applications
    
    A->>UI: Review provider application
    UI->>API: GET /admin/providers/{id}/details
    API->>DB: Get provider details and documents
    DB-->>API: Return complete profile
    
    A->>UI: Approve/Reject provider
    alt Approve Provider
        UI->>API: PUT /admin/providers/{id}/approve
        API->>DB: Update provider status to verified
        API->>NS: Send approval notification
        NS->>U: Notify provider of approval
    else Reject Provider
        UI->>API: PUT /admin/providers/{id}/reject
        API->>DB: Update provider status to rejected
        API->>NS: Send rejection notification with reason
        NS->>U: Notify provider of rejection
    end
    
    A->>UI: Monitor reported users
    UI->>API: GET /admin/reports
    API->>DB: Fetch user reports
    DB-->>API: Return reports with details
    
    A->>UI: Investigate report
    UI->>API: GET /admin/reports/{id}/details
    API->>DB: Get report details and user history
    DB-->>API: Return investigation data
    
    A->>UI: Take action on report
    alt Suspend User
        UI->>API: PUT /admin/users/{id}/suspend
        API->>DB: Update user status to suspended
        API->>NS: Send suspension notification
        NS->>U: Notify user of suspension
    else Dismiss Report
        UI->>API: PUT /admin/reports/{id}/dismiss
        API->>DB: Update report status to dismissed
    end
```

## 4. Service Provider Accepting and Completing Booking

```mermaid
sequenceDiagram
    participant SP as Service Provider
    participant UI as Provider App
    participant API as Backend API
    participant DB as Database
    participant NS as Notification Service
    participant PO as Pet Owner
    participant PS as Payment Service

    SP->>UI: Check new booking notifications
    UI->>API: GET /providers/{id}/bookings?status=pending
    API->>DB: Query pending bookings
    DB-->>API: Return pending bookings
    API-->>UI: Display booking requests
    
    SP->>UI: View booking details
    UI->>API: GET /bookings/{id}/details
    API->>DB: Get booking and pet information
    DB-->>API: Return booking details
    API-->>UI: Show booking info and pet details
    
    SP->>UI: Accept booking
    UI->>API: PUT /bookings/{id}/accept
    API->>DB: Update booking status to confirmed
    DB-->>API: Booking confirmed
    
    API->>NS: Send acceptance notification
    NS->>PO: Notify pet owner of acceptance
    API-->>UI: Booking accepted successfully
    
    Note over SP: Service day arrives
    SP->>UI: Start service
    UI->>API: PUT /bookings/{id}/start
    API->>DB: Update booking status to in_progress
    API->>NS: Send service started notification
    NS->>PO: Notify pet owner service started
    
    Note over SP: Service completed
    SP->>UI: Complete service and add notes
    UI->>API: PUT /bookings/{id}/complete
    API->>DB: Update booking status to completed
    
    API->>PS: Process provider payout
    PS-->>API: Payout processed
    API->>DB: Record payout transaction
    
    API->>NS: Send completion notification
    NS->>PO: Notify pet owner and request review
    API-->>UI: Service marked as completed
```

## 5. Pet Owner Marketplace Shopping Workflow

```mermaid
sequenceDiagram
    participant PO as Pet Owner
    participant UI as Mobile App
    participant API as Backend API
    participant DB as Database
    participant PS as Payment Service
    participant SS as Shipping Service
    participant NS as Notification Service

    PO->>UI: Browse marketplace
    UI->>API: GET /marketplace/categories
    API->>DB: Fetch product categories
    DB-->>API: Return categories
    API-->>UI: Display categories
    
    PO->>UI: Search for products
    UI->>API: GET /marketplace/products?category=food&search=dog
    API->>DB: Query products
    DB-->>API: Return matching products
    API-->>UI: Display products with images and prices
    
    PO->>UI: Add items to cart
    UI->>API: POST /cart/items
    API->>DB: Add items to user's cart
    DB-->>API: Cart updated
    
    PO->>UI: Proceed to checkout
    UI->>API: GET /cart
    API->>DB: Get cart contents and calculate totals
    DB-->>API: Return cart with totals
    API-->>UI: Show checkout summary
    
    PO->>UI: Select shipping address and payment
    UI->>API: POST /orders (create order)
    API->>DB: Create order record
    DB-->>API: Order created
    
    API->>PS: Process payment
    PS-->>API: Payment confirmed
    API->>DB: Update order status to confirmed
    
    API->>SS: Create shipping label
    SS-->>API: Shipping label created
    API->>DB: Update order with tracking info
    
    API->>NS: Send order confirmation
    NS->>PO: Send confirmation email with tracking
    
    API-->>UI: Order placed successfully
    UI-->>PO: Show order confirmation
```

## 6. Admin Analytics and Platform Management

```mermaid
sequenceDiagram
    participant A as Admin
    participant UI as Admin Dashboard
    participant API as Backend API
    participant DB as Database
    participant AS as Analytics Service
    participant RS as Reporting Service

    A->>UI: Access analytics dashboard
    UI->>API: GET /admin/analytics/overview
    API->>AS: Request platform metrics
    AS->>DB: Query aggregated data
    DB-->>AS: Return metrics data
    AS-->>API: Compiled analytics
    API-->>UI: Display KPIs and charts
    
    A->>UI: Generate detailed report
    UI->>API: POST /admin/reports/generate
    API->>RS: Create report request
    RS->>DB: Query detailed data
    DB-->>RS: Return raw data
    RS-->>API: Report generated
    API-->>UI: Report ready for download
    
    A->>UI: Manage system settings
    UI->>API: GET /admin/settings
    API->>DB: Fetch current settings
    DB-->>API: Return settings
    API-->>UI: Display settings form
    
    A->>UI: Update platform fees
    UI->>API: PUT /admin/settings/platform-fees
    API->>DB: Update fee structure
    DB-->>API: Settings updated
    API-->>UI: Settings saved successfully
```