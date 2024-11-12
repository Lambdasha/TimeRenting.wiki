Welcome to the TimeRenting wiki!

# Time renting platform wiki

## Overview
The Time-Renting Platform is designed to allow individuals to offer and rent their time for services such as babysitting, teaching languages, tutoring, and other freelance activities. The platform facilitates easy, secure transactions between service providers and customers while promoting trust and transparency.
This wiki will serve as a guide for the development, features, and ongoing improvement of the platform.
Unemployment and Underemployment: Many individuals struggle to find traditional employment or may be underemployed. TimeRenting offers an alternative by allowing people to create their own opportunities, tapping into the gig economy and enabling them to earn income based on their availability and skills.

## Why this
Unemployment and Underemployment: Many individuals struggle to find traditional employment or may be underemployed. TimeRenting offers an alternative by allowing people to create their own opportunities, tapping into the gig economy and enabling them to earn income based on their availability and skills.

Work-Life Balance: The increasing pressure to maintain a work-life balance is a significant concern for many. TimeRenting provides a way for people to delegate tasks and responsibilities, allowing them to focus on what matters most—whether it’s spending quality time with family, pursuing hobbies, or taking care of personal well-being.

Accessibility of Services: Many people face barriers in accessing essential services, whether due to geographical location or financial constraints. TimeRenting democratizes access to services by connecting individuals with local providers who can meet their needs at an affordable rate.

Social Isolation: In an age of digital communication, many individuals experience social isolation. By encouraging face-to-face interactions and service exchanges, TimeRenting helps combat loneliness and promotes social engagement within communities.

## Objectives
The primary objectives of the platform are:

Creating Opportunities: Empower individuals to monetize their skills and time in flexible ways.
Facilitating Connections: Enable users to connect with a wide range of skilled service providers.
Securing Transactions: Ensure secure payments and bookings between customers and service providers.
Transparency: Provide a feedback system through which users can rate and review service providers and customers.

## Features

### User Profiles
Both customers and service providers will have profiles that include:
Personal details (optional public)
Skills or services offered
Ratings and reviews
Pricing and availability

### Booking and Scheduling
Real-time scheduling with time slots for appointments.
Reminders and notifications for upcoming bookings.

### Categories of Services
Services are organized into different categories:
Babysitting
Tutoring
Freelance services
Language teaching

### Payment Integration
Secure payment gateways (e.g., ApplePay, PayPal) will be used for handling transactions between customers and service providers.

### Shared Time Economy Platform
The core idea is to create a platform where users trade their time and skills rather than exchanging money. This barter-based system encourages community engagement, fosters trust, and allows people to access services they need even if they lack disposable income.

### Ratings and Reviews
Users can rate and review service providers based on professionalism, timeliness, and service quality. Service providers will also be able to rate customers.

### Communication System
In-platform messaging for communication between customers and providers before booking services.

## Project backlog
### Epic 1: User Authentication
Sign-Up Functionality
Login Functionality
Profile Management
### Epic 2: Time Renting System
Create Service Offerings
Search for Services
Service Booking
Booking Management
### Epic 3: Payment System
Payment Integration
Payment History
### Epic 4: Ratings and Reviews
Service Rating
View Ratings and Reviews
### Epic 5: Messaging System
Messaging Other Users
Inbox Management
### Epic 6: User Dashboard and Home Page
Dashboard Overview
Home Page Feed
### Epic 7: Notification System
Booking Confirmation Notifications
Service Availability Notifications
### Epic 8: Location Services
Service Location


## Technology Stack

### Swift
Overview: Swift is a modern programming language developed by Apple for iOS, macOS, watchOS, and tvOS applications. It is known for its safety, performance, and expressiveness, making it a preferred choice for mobile app development.

Role in the Project: Swift serves as the primary programming language for the TimeRenting app, enabling the implementation of the app's core features, user interface, and business logic. Its strong typing and memory management capabilities help ensure a reliable and efficient application.

### SwiftUI
Overview: SwiftUI is a declarative framework for building user interfaces across all Apple platforms. It allows developers to create intuitive and responsive UIs using less code.

Role in the Project: The TimeRenting app uses SwiftUI to design the user interface, leveraging its powerful components to create a seamless and interactive experience. SwiftUI's ability to dynamically update the UI based on data changes enhances the app's responsiveness and user engagement.

### Combine
Overview: Combine is a framework introduced by Apple for handling asynchronous events and managing data flow. It provides a declarative Swift API for processing values over time.

Role in the Project: Combine is utilized to manage state changes and data flow within the app, particularly in conjunction with the AuthViewModel. It allows for efficient updates to the UI in response to user interactions, such as signing up or logging in.

### Core Data
Overview: Core Data is Apple’s framework for managing an object graph and persisting data. It provides an efficient way to store and retrieve data within iOS applications.

Role in the Project: Core Data can be integrated into TimeRenting for storing user profiles and service listings persistently. This ensures that user data is retained even after the app is closed, providing a more personalized experience when users return to the app.

### NavigationView
Overview: NavigationView is a SwiftUI component that enables the creation of navigation-based interfaces, allowing users to move between different views in a hierarchical manner.

Role in the Project: TimeRenting employs NavigationView to facilitate seamless transitions between different sections of the app, such as the sign-up, login, and profile views. This enhances user experience by providing an intuitive way to navigate through the application.

## Roadmap
### Phase 1: Initial Planning
Research similar platforms.
Define core features and user needs.
### Phase 2: Design
Create wireframes and mockups for the mobile app and website.
Design database schema.
### Phase 3: Development
Set up the back-end and front-end frameworks.
Integrate payment gateways.
Build key features like profiles, booking, and ratings.
### Phase 4: Testing
Conduct internal testing (alpha) and external user testing (beta).
Gather feedback and iterate on the design.
### Phase 5: Launch
Release the platform and initiate marketing strategies.
