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




## Technology Stack

### Frontend: Swift and SwiftUI

* Swift provides the foundation for app logic and functionality, enabling developers to write clean, efficient, and safe code. Its type safety and performance optimizations make it suitable for both simple and complex applications.
* SwiftUI allows for a declarative approach to UI design, where developers can define the interface in a more intuitive way. This framework uses a reactive programming model, enabling the UI to automatically update in response to changes in data.

### State Management
* Combine Framework: The Combine framework is employed for state management, allowing for the handling of asynchronous events and the management of data flows between UI components.

### Data Persistence

* Core Data: For data persistence, the app utilizes Core Data, Apple's framework for managing local data storage and offline capabilities.
* Local Data Storage: Core Data provides a robust way to store user data locally on the device, which is essential for applications that require offline access to data.
* Tracking User Transactions: The app employs Core Data to manage and track user transactions, including time credits earned and spent, service records, and user profiles.
* Time-Credit Balances: Core Data also helps in maintaining the user's time-credit balances, ensuring that users can easily view and manage their credits for various services.

### Navigation

* NavigationView: The app uses NavigationView to manage seamless user navigation and UI transitions across different screens.
* Seamless Navigation: NavigationView provides a built-in navigation structure that allows users to move between different views and screens within the app effortlessly.
* UI Transitions: NavigationView handles transitions and back navigation, ensuring that users can easily return to previous screens.
* Hierarchical Navigation: The navigation structure supports hierarchical navigation patterns, which are common in many applications.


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
