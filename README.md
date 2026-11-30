<h1 align="center">Mosque Services · خدمات المساجد</h1>
<p align="center"><b>Service-request app: legal, engineering, medical, cleaning, financing and more, with rewards for users</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/BLoC-0175C2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Google%20Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
</p>

> 🔒 **Showcase only.** This is a client project built at Smart Lead Tech, so the source code is private. The app has not been released on the stores yet. The images below are the Figma design screens that I implemented in Flutter.

## About

Mosque Services lets users in Saudi Arabia request services from verified providers: legal services, engineering offices, medical services, cleaning, housekeeping, financing, contracting and language courses. Users set their location on the map, send a request with details and attachments, follow it until it is done, and collect points and gifts. The app works with an admin dashboard that manages providers and requests.

**My role:** I built the Flutter mobile app, from the Figma design to a finished, working app connected to the backend API.

## Screens

<p align="center">
  <img src="screenshots/01-onboarding.jpg" width="640" alt="Onboarding screens" />
</p>
<p align="center">
  <img src="screenshots/02-needs-interests-location.jpg" width="640" alt="Choosing needs and interests, and setting the location" />
</p>
<p align="center">
  <img src="screenshots/03-home-location.jpg" width="320" alt="Home and map location" />
  <img src="screenshots/04-services-request-form.jpg" width="320" alt="Service request form and all services" />
</p>
<p align="center">
  <img src="screenshots/05-my-requests.jpg" width="320" alt="My requests: ended and empty state" />
  <img src="screenshots/06-gifts-rewards.jpg" width="360" alt="Gifts, points and reward codes" />
</p>

## Features

- **Onboarding** in Arabic and English
- **Personalization:** pick your needs and interests so the app suggests the right services
- **Location:** set your city and district on Google Maps, with place search and current GPS location
- **Home:** suggested services, all service categories, search for a service or a business
- **Service request form:** title, details, city, district, attachments and extra notes
- **Custom requests:** ask for a service that is not listed yet
- **My requests:** all, current and ended requests, with clear empty states
- **Gifts and points:** collect points, see current and previous gifts, open a gift to get its reward code, and activate it
- **Phone sign-in with OTP verification**
- **Push notifications** through Firebase
- **Arabic and English** with RTL support

## Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart |
| State management | flutter_bloc |
| Networking | Dio, REST API, dartz (Either) for error handling |
| Maps and location | google_maps_flutter, Google Places, geolocator |
| Media | image_picker, file_picker |
| Notifications | Firebase Cloud Messaging |
| UI | flutter_screenutil, responsive layouts, Arabic RTL |

---

<p align="center">Built by <a href="https://github.com/senosigomaa">Senosi Gomaa</a> · <a href="https://senosigomaa.site/">Portfolio</a></p>
