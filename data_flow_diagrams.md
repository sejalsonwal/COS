# HowlStrol Platform - Data Flow Diagrams (DFD)

## Level 0 DFD - System Context Diagram

```mermaid
flowchart TD
    %% External Entities
    PO[Pet Owner]
    SP[Service Provider]
    AD[Admin]
    PS[Payment Gateway]
    NS[Notification Service]
    SS[Shipping Service]
    
    %% Main System
    HS[HowlStrol Platform]
    
    %% Data Flows
    PO -->|User Registration, Booking Requests, Orders| HS
    HS -->|Service Confirmations, Notifications| PO
    
    SP -->|Registration, Service Updates, Availability| HS
    HS -->|Booking Assignments, Payment Notifications| SP
    
    AD -->|User Management, System Configuration| HS
    HS -->|Reports, Analytics, User Data| AD
    
    HS -->|Payment Processing| PS
    PS -->|Payment Confirmations| HS
    
    HS -->|Notification Requests| NS
    NS -->|Delivery Confirmations| HS
    
    HS -->|Shipping Requests| SS
    SS -->|Tracking Information| HS
```

## Level 1 DFD - Pet Owner Processes

```mermaid
flowchart TD
    %% External Entities
    PO[Pet Owner]
    PS[Payment Service]
    NS[Notification Service]
    
    %% Processes
    P1[1.0<br/>User Authentication]
    P2[2.0<br/>Service Booking]
    P3[3.0<br/>Pet Management]
    P4[4.0<br/>Payment Processing]
    P5[5.0<br/>Marketplace Shopping]
    P6[6.0<br/>Review & Rating]
    
    %% Data Stores
    DS1[(D1: Users)]
    DS2[(D2: Bookings)]
    DS3[(D3: Pets)]
    DS4[(D4: Payments)]
    DS5[(D5: Orders)]
    DS6[(D6: Reviews)]
    DS7[(D7: Service Providers)]
    DS8[(D8: Marketplace Items)]
    
    %% Pet Owner Flows
    PO -->|Login Credentials| P1
    P1 -->|Authentication Status| PO
    P1 <-->|User Data| DS1
    
    PO -->|Service Request| P2
    P2 -->|Booking Confirmation| PO
    P2 <-->|Booking Data| DS2
    P2 <-->|Provider Info| DS7
    
    PO -->|Pet Information| P3
    P3 -->|Pet Profile Updates| PO
    P3 <-->|Pet Data| DS3
    
    PO -->|Payment Info| P4
    P4 -->|Payment Status| PO
    P4 <-->|Payment Records| DS4
    P4 -->|Payment Request| PS
    PS -->|Payment Result| P4
    
    PO -->|Product Orders| P5
    P5 -->|Order Confirmation| PO
    P5 <-->|Order Data| DS5
    P5 <-->|Product Info| DS8
    
    PO -->|Review Data| P6
    P6 -->|Review Confirmation| PO
    P6 <-->|Review Records| DS6
    
    %% Notification flows
    P2 -->|Booking Notifications| NS
    P4 -->|Payment Notifications| NS
    P5 -->|Order Notifications| NS
    NS -->|Delivery Status| PO
```

## Level 1 DFD - Service Provider Processes

```mermaid
flowchart TD
    %% External Entities
    SP[Service Provider]
    PS[Payment Service]
    NS[Notification Service]
    VS[Verification Service]
    
    %% Processes
    P1[1.0<br/>Provider Registration]
    P2[2.0<br/>Service Management]
    P3[3.0<br/>Booking Management]
    P4[4.0<br/>Schedule Management]
    P5[5.0<br/>Payment & Earnings]
    P6[6.0<br/>Profile Management]
    
    %% Data Stores
    DS1[(D1: Service Providers)]
    DS2[(D2: Services)]
    DS3[(D3: Bookings)]
    DS4[(D4: Schedules)]
    DS5[(D5: Payments)]
    DS6[(D6: Reviews)]
    DS7[(D7: Earnings)]
    
    %% Service Provider Flows
    SP -->|Registration Data| P1
    P1 -->|Registration Status| SP
    P1 <-->|Provider Data| DS1
    P1 -->|Verification Request| VS
    VS -->|Verification Result| P1
    
    SP -->|Service Details| P2
    P2 -->|Service Updates| SP
    P2 <-->|Service Data| DS2
    
    SP -->|Booking Actions| P3
    P3 -->|Booking Updates| SP
    P3 <-->|Booking Data| DS3
    P3 <-->|Review Data| DS6
    
    SP -->|Availability Data| P4
    P4 -->|Schedule Confirmation| SP
    P4 <-->|Schedule Data| DS4
    
    SP -->|Payout Requests| P5
    P5 -->|Payment Status| SP
    P5 <-->|Payment Records| DS5
    P5 <-->|Earnings Data| DS7
    P5 -->|Payout Request| PS
    PS -->|Payout Confirmation| P5
    
    SP -->|Profile Updates| P6
    P6 -->|Profile Status| SP
    P6 <-->|Provider Data| DS1
    
    %% Notification flows
    P3 -->|Booking Notifications| NS
    P5 -->|Payment Notifications| NS
    NS -->|Delivery Status| SP
```

## Level 1 DFD - Admin Processes

```mermaid
flowchart TD
    %% External Entities
    AD[Admin]
    NS[Notification Service]
    RS[Reporting Service]
    
    %% Processes
    P1[1.0<br/>User Management]
    P2[2.0<br/>Provider Verification]
    P3[3.0<br/>Content Moderation]
    P4[4.0<br/>Analytics & Reporting]
    P5[5.0<br/>System Configuration]
    P6[6.0<br/>Dispute Resolution]
    
    %% Data Stores
    DS1[(D1: Users)]
    DS2[(D2: Service Providers)]
    DS3[(D3: Reviews)]
    DS4[(D4: Reports)]
    DS5[(D5: System Settings)]
    DS6[(D6: Analytics Data)]
    DS7[(D7: Bookings)]
    DS8[(D8: Payments)]
    
    %% Admin Flows
    AD -->|User Actions| P1
    P1 -->|User Status| AD
    P1 <-->|User Data| DS1
    
    AD -->|Verification Decisions| P2
    P2 -->|Verification Status| AD
    P2 <-->|Provider Data| DS2
    
    AD -->|Moderation Actions| P3
    P3 -->|Moderation Results| AD
    P3 <-->|Review Data| DS3
    P3 <-->|Report Data| DS4
    
    AD -->|Report Requests| P4
    P4 -->|Generated Reports| AD
    P4 <-->|Analytics Data| DS6
    P4 <-->|Booking Data| DS7
    P4 <-->|Payment Data| DS8
    P4 -->|Report Generation| RS
    RS -->|Report Data| P4
    
    AD -->|Configuration Changes| P5
    P5 -->|Configuration Status| AD
    P5 <-->|Settings Data| DS5
    
    AD -->|Dispute Actions| P6
    P6 -->|Resolution Status| AD
    P6 <-->|Report Data| DS4
    P6 <-->|User Data| DS1
    
    %% Notification flows
    P1 -->|User Notifications| NS
    P2 -->|Verification Notifications| NS
    P3 -->|Moderation Notifications| NS
    P6 -->|Resolution Notifications| NS
    NS -->|Delivery Status| AD
```

## Level 2 DFD - Booking Management Process (Detailed)

```mermaid
flowchart TD
    %% External Entities
    PO[Pet Owner]
    SP[Service Provider]
    PS[Payment Service]
    NS[Notification Service]
    
    %% Sub-processes
    P21[2.1<br/>Search Providers]
    P22[2.2<br/>Create Booking]
    P23[2.3<br/>Process Payment]
    P24[2.4<br/>Confirm Booking]
    P25[2.5<br/>Manage Booking Status]
    
    %% Data Stores
    DS1[(D1: Service Providers)]
    DS2[(D2: Bookings)]
    DS3[(D3: Payments)]
    DS4[(D4: Pets)]
    DS5[(D5: Schedules)]
    DS6[(D6: Notifications)]
    
    %% Detailed Booking Flow
    PO -->|Search Criteria| P21
    P21 <-->|Provider Data| DS1
    P21 <-->|Schedule Data| DS5
    P21 -->|Available Providers| PO
    
    PO -->|Booking Request| P22
    P22 <-->|Pet Data| DS4
    P22 <-->|Booking Data| DS2
    P22 -->|Booking Created| P23
    
    P23 -->|Payment Request| PS
    PS -->|Payment Result| P23
    P23 <-->|Payment Data| DS3
    P23 -->|Payment Status| P24
    
    P24 <-->|Booking Data| DS2
    P24 -->|Booking Notification| NS
    P24 -->|Confirmation| PO
    P24 -->|Provider Notification| SP
    
    SP -->|Status Updates| P25
    P25 <-->|Booking Data| DS2
    P25 -->|Status Notifications| NS
    P25 -->|Updates| PO
    
    NS <-->|Notification Log| DS6
```

## Level 2 DFD - Marketplace Process (Detailed)

```mermaid
flowchart TD
    %% External Entities
    PO[Pet Owner]
    PS[Payment Service]
    SS[Shipping Service]
    NS[Notification Service]
    
    %% Sub-processes
    P51[5.1<br/>Browse Products]
    P52[5.2<br/>Manage Cart]
    P53[5.3<br/>Process Order]
    P54[5.4<br/>Handle Payment]
    P55[5.5<br/>Manage Shipping]
    
    %% Data Stores
    DS1[(D1: Products)]
    DS2[(D2: Categories)]
    DS3[(D3: Cart)]
    DS4[(D4: Orders)]
    DS5[(D5: Payments)]
    DS6[(D6: Shipping)]
    
    %% Detailed Marketplace Flow
    PO -->|Browse Request| P51
    P51 <-->|Product Data| DS1
    P51 <-->|Category Data| DS2
    P51 -->|Product Listings| PO
    
    PO -->|Add/Remove Items| P52
    P52 <-->|Cart Data| DS3
    P52 -->|Cart Updates| PO
    
    PO -->|Checkout Request| P53
    P53 <-->|Cart Data| DS3
    P53 <-->|Order Data| DS4
    P53 -->|Order Created| P54
    
    P54 -->|Payment Request| PS
    PS -->|Payment Result| P54
    P54 <-->|Payment Data| DS5
    P54 -->|Payment Confirmed| P55
    
    P55 -->|Shipping Request| SS
    SS -->|Tracking Info| P55
    P55 <-->|Shipping Data| DS6
    P55 -->|Shipping Updates| NS
    
    NS -->|Order Notifications| PO
```

## Level 2 DFD - Admin Analytics Process (Detailed)

```mermaid
flowchart TD
    %% External Entities
    AD[Admin]
    RS[Reporting Service]
    
    %% Sub-processes
    P41[4.1<br/>Data Collection]
    P42[4.2<br/>Data Analysis]
    P43[4.3<br/>Report Generation]
    P44[4.4<br/>Dashboard Updates]
    P45[4.5<br/>Performance Metrics]
    
    %% Data Stores
    DS1[(D1: Raw Data)]
    DS2[(D2: Processed Data)]
    DS3[(D3: Reports)]
    DS4[(D4: Metrics)]
    DS5[(D5: User Activity)]
    DS6[(D6: Financial Data)]
    DS7[(D7: System Logs)]
    
    %% Detailed Analytics Flow
    P41 <-->|User Data| DS5
    P41 <-->|Financial Data| DS6
    P41 <-->|System Data| DS7
    P41 -->|Raw Data| DS1
    
    P42 <-->|Raw Data| DS1
    P42 -->|Processed Data| DS2
    P42 -->|Analysis Results| P43
    
    AD -->|Report Request| P43
    P43 <-->|Processed Data| DS2
    P43 -->|Report Generation| RS
    RS -->|Generated Report| P43
    P43 <-->|Report Data| DS3
    P43 -->|Report| AD
    
    P44 <-->|Processed Data| DS2
    P44 <-->|Metrics Data| DS4
    P44 -->|Dashboard Data| AD
    
    P45 <-->|System Data| DS7
    P45 <-->|Metrics Data| DS4
    P45 -->|Performance Reports| AD
```