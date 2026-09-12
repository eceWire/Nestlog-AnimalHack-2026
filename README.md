# NestLog 🐾

> A complete care dashboard for people and pets.

NestLog is a care management app designed to keep important care information, schedules, reminders, and records in one place. It supports multiple types of care profiles, from babies and toddlers to seniors, adults needing care, and pets.

## Features

### Multiple Care Profiles

Create separate profiles for the people and pets you care for.

Each profile can store information such as:

* Name
* Type
* Breed
* Age
* Weight
* Vet or care provider
* Contact information
* Allergies
* Notes
* Tags
* Important events

You can switch between profiles without losing track of each person's or pet's information.

### Scheduling & Calendar

Keep track of important routines and upcoming events with built in scheduling.

NestLog supports:

* Feeding
* Sleeping
* Naps
* Walks
* Baths
* Appointments
* Vaccinations
* Grooming
* Custom events

The calendar view makes it easier to see what's happening throughout the day.

### Reminders & Notifications

NestLog can send browser notifications for scheduled care tasks.

This makes it easier to remember:

* Feeding times
* Care reminders
* Walks
* Appointments
* Other scheduled tasks

Notifications use the browser's built in Notification API.

### Detailed Care Tracking

NestLog lets you keep detailed records for each profile.

Depending on the profile, you can track:

* Feeding
* Diapers
* Sleep
* Weight
* Vitals
* Mood
* Seizures
* Incidents
* Vaccines
* Grooming
* Wounds
* Bowel movements
* Milestones
* Custom notes

### Nearby Places

NestLog includes a live map for finding useful places nearby.

You can search for:

* Hospitals
* Pharmacies
* Veterinary clinics
* Dog parks
* Special needs centers
* Other useful locations

The map uses browser location services to find nearby resources.

### Emergency Mode 🚨

Emergency Mode provides quick access to nearby resources that may be useful during an emergency.

It can help locate:

* Hospitals
* Pharmacies
* Veterinary clinics
* Special needs centers

NestLog can also calculate routes and display distance, estimated travel time, and driving directions.

### PIN Protection

NestLog includes optional 4 digit PIN protection.

The PIN is stored locally in the browser.

### Dark Mode

NestLog includes a dark mode for a more comfortable interface in darker environments.

Your theme preference is saved locally.

### Care Reports

NestLog can generate printable care reports containing information from a profile.

Reports can include:

* Profile information
* Care records
* Schedules
* Events
* Other logged information

## Built With

* HTML5
* CSS3
* JavaScript
* Leaflet
* OpenStreetMap
* Nominatim
* OSRM
* Browser Geolocation API
* Web Notifications API
* LocalStorage

## How the Map Works

NestLog uses Leaflet to display the interactive map.

Nearby locations are searched using OpenStreetMap and Nominatim, while routing is handled through OSRM.

The app can:

1. Get the user's location through the browser
2. Search for nearby resources
3. Sort locations by distance
4. Display them on the map
5. Calculate a driving route
6. Show distance and estimated travel time

## Privacy

NestLog is designed around keeping the core application data on the user's device.

Settings such as:

* PIN configuration
* Dark mode preference
* Application state

are stored locally using `localStorage`.

Location is only used when the user uses features that require nearby places or routing.

## Why I Built NestLog

Taking care of someone can mean keeping track of a huge amount of information.

Schedules, appointments, feeding, sleep, health records, walks, grooming, and other important details can quickly become difficult to manage.

I wanted to build one dashboard that could handle all of that without forcing users to keep everything in different apps, notebooks, or calendars.

I also wanted NestLog to work for more than just one type of person. Caregiving can involve babies, children, seniors, adults, or pets, so NestLog was designed around flexible profiles instead of a single use case.

## Future Ideas

* Cloud synchronization
* Multiple caregiver accounts
* Shared profiles
* More customizable reminders
* More detailed analytics
* Additional emergency tools
* Mobile app support
* More integrations with health and care services


Then open the project in your browser.

NestLog is primarily a client side web application, so it can be run without setting up a complicated backend.

## License

This project is available for personal and educational use for Animalhack 2026
