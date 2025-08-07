# HowlStrol Platform - Class Diagram

```mermaid
classDiagram
    %% Core User Classes
    class User {
        -userId: String
        -email: String
        -password: String
        -firstName: String
        -lastName: String
        -phoneNumber: String
        -address: Address
        -profilePicture: String
        -dateCreated: DateTime
        -isActive: Boolean
        +register()
        +login()
        +updateProfile()
        +resetPassword()
        +deactivateAccount()
    }

    class PetOwner {
        -ownerId: String
        -pets: List<Pet>
        -paymentMethods: List<PaymentMethod>
        -bookingHistory: List<Booking>
        -favoriteProviders: List<ServiceProvider>
        +addPet()
        +removePet()
        +bookService()
        +cancelBooking()
        +rateProvider()
        +addPaymentMethod()
        +viewBookingHistory()
    }

    class ServiceProvider {
        -providerId: String
        -businessName: String
        -serviceTypes: List<ServiceType>
        -certifications: List<String>
        -experience: Integer
        -hourlyRate: Decimal
        -availability: Schedule
        -rating: Decimal
        -totalBookings: Integer
        -isVerified: Boolean
        -bankDetails: BankAccount
        +registerAsProvider()
        +updateServices()
        +setAvailability()
        +acceptBooking()
        +rejectBooking()
        +completeService()
        +updateRates()
        +viewEarnings()
    }

    class Admin {
        -adminId: String
        -role: AdminRole
        -permissions: List<Permission>
        +approveProvider()
        +suspendUser()
        +manageReports()
        +viewAnalytics()
        +moderateReviews()
        +manageMarketplace()
    }

    %% Pet Related Classes
    class Pet {
        -petId: String
        -name: String
        -species: String
        -breed: String
        -age: Integer
        -weight: Decimal
        -specialNeeds: String
        -vaccinations: List<Vaccination>
        -medicalHistory: String
        -photos: List<String>
        +updateInfo()
        +addVaccination()
        +updateMedicalHistory()
    }

    class Vaccination {
        -vaccinationId: String
        -vaccineName: String
        -dateAdministered: Date
        -expiryDate: Date
        -veterinarian: String
    }

    %% Booking and Service Classes
    class Booking {
        -bookingId: String
        -petOwner: PetOwner
        -serviceProvider: ServiceProvider
        -pets: List<Pet>
        -serviceType: ServiceType
        -scheduledDateTime: DateTime
        -duration: Integer
        -totalAmount: Decimal
        -status: BookingStatus
        -specialInstructions: String
        -location: Address
        -createdAt: DateTime
        +confirmBooking()
        +cancelBooking()
        +reschedule()
        +completeService()
        +processPayment()
    }

    class ServiceType {
        -serviceTypeId: String
        -name: String
        -description: String
        -basePrice: Decimal
        -category: ServiceCategory
        +updatePricing()
    }

    class Review {
        -reviewId: String
        -booking: Booking
        -rating: Integer
        -comment: String
        -photos: List<String>
        -dateCreated: DateTime
        -isModerated: Boolean
        +submitReview()
        +moderateReview()
    }

    %% Marketplace Classes
    class MarketplaceItem {
        -itemId: String
        -name: String
        -description: String
        -price: Decimal
        -category: ItemCategory
        -images: List<String>
        -stock: Integer
        -seller: Seller
        -isActive: Boolean
        +updateStock()
        +updatePrice()
        +deactivate()
    }

    class Order {
        -orderId: String
        -buyer: PetOwner
        -items: List<OrderItem>
        -totalAmount: Decimal
        -shippingAddress: Address
        -status: OrderStatus
        -orderDate: DateTime
        -deliveryDate: DateTime
        +addItem()
        +removeItem()
        +processPayment()
        +shipOrder()
        +cancelOrder()
    }

    class OrderItem {
        -orderItemId: String
        -item: MarketplaceItem
        -quantity: Integer
        -unitPrice: Decimal
        -subtotal: Decimal
    }

    %% Payment Classes
    class Payment {
        -paymentId: String
        -booking: Booking
        -order: Order
        -amount: Decimal
        -paymentMethod: PaymentMethod
        -status: PaymentStatus
        -transactionId: String
        -processedAt: DateTime
        +processPayment()
        +refund()
        +verifyTransaction()
    }

    class PaymentMethod {
        -paymentMethodId: String
        -type: PaymentType
        -cardNumber: String
        -expiryDate: String
        -isDefault: Boolean
        +validate()
        +encrypt()
    }

    %% Supporting Classes
    class Address {
        -addressId: String
        -street: String
        -city: String
        -state: String
        -zipCode: String
        -country: String
        -latitude: Decimal
        -longitude: Decimal
        +validateAddress()
        +calculateDistance()
    }

    class Schedule {
        -scheduleId: String
        -dayOfWeek: String
        -startTime: Time
        -endTime: Time
        -isAvailable: Boolean
        +updateAvailability()
        +checkConflict()
    }

    class Notification {
        -notificationId: String
        -recipient: User
        -title: String
        -message: String
        -type: NotificationType
        -isRead: Boolean
        -sentAt: DateTime
        +send()
        +markAsRead()
    }

    %% Enums
    class BookingStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        IN_PROGRESS
        COMPLETED
        CANCELLED
        REFUNDED
    }

    class ServiceCategory {
        <<enumeration>>
        DOG_WALKING
        PET_TRAINING
        PET_SITTING
        GROOMING
        VETERINARY
    }

    class PaymentStatus {
        <<enumeration>>
        PENDING
        COMPLETED
        FAILED
        REFUNDED
    }

    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        SHIPPED
        DELIVERED
        CANCELLED
    }

    class AdminRole {
        <<enumeration>>
        SUPER_ADMIN
        CONTENT_MODERATOR
        CUSTOMER_SUPPORT
        ANALYTICS_MANAGER
    }

    %% Relationships
    User <|-- PetOwner
    User <|-- ServiceProvider
    User <|-- Admin

    PetOwner ||--o{ Pet : owns
    Pet ||--o{ Vaccination : has
    
    PetOwner ||--o{ Booking : creates
    ServiceProvider ||--o{ Booking : accepts
    Booking }o--|| ServiceType : uses
    Booking ||--o| Review : generates
    
    PetOwner ||--o{ Order : places
    Order ||--o{ OrderItem : contains
    OrderItem }o--|| MarketplaceItem : references
    
    Booking ||--o| Payment : triggers
    Order ||--o| Payment : triggers
    Payment }o--|| PaymentMethod : uses
    PetOwner ||--o{ PaymentMethod : has
    
    ServiceProvider ||--o{ Schedule : has
    User ||--o{ Address : has
    User ||--o{ Notification : receives
    
    Booking ||--o{ Pet : involves
    ServiceProvider ||--o{ ServiceType : offers