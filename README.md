# CampusEco – Smart Campus Logistics

CampusEco is a web-based package management and sustainable delivery system designed for Minnesota State University, Mankato. It connects hub operators, eco-transit drivers, and campus recipients through a shared platform for managing packages from check-in to delivery.

**Course:** CIS 483/583 – Web Applications and User Interface Design  
**Semester:** Fall 2026  
**Status:** Phase 3 – Full-stack implementation

## Contributors

- Sayid Kaba
- Dorine Tracy
- Kiran Sapkota
- Priyanka Chaudhary
  
## Features

| Portal | Functionality |
| --- | --- |
| Hub Operator | Register incoming packages, prioritize deliveries, view package records and monitor progress. |
| Eco-Transit Driver | View and claim delivery assignments, update transit milestones and report vehicle battery status. |
| Recipient | Track packages, view delivery status and transit history, manage delivery preferences and confirm receipt. |

The application also supports account registration, login, role-based dashboards, session management and logout.

## Development Phases

- **Phase 1:** Static page layouts, navigation and responsive user interfaces.
- **Phase 2:** Interactive frontend functionality and browser-based data storage using localStorage.
- **Phase 3:** PHP APIs, MariaDB persistence, session-based authentication, AJAX/JSON communication, AngularJS data binding and optional Node.js telemetry.

Phase 3 replaces the browser-only storage approach with a shared backend so that package information can be accessed across the different portals.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| HTML5 and CSS3 | Page structure, styling and responsive layouts |
| JavaScript and jQuery | User interactions and dynamic dashboard functionality |
| AngularJS | Data binding for the selected package's delivery status in the recipient dashboard |
| AJAX and JSON | Asynchronous requests and data exchange |
| PHP | Backend APIs, authentication and database operations |
| MariaDB / SQL | Persistent storage for users, packages, vehicles and delivery records |
| Node.js | Optional vehicle telemetry service |
| XAMPP | Local Apache and MariaDB development environment |
| Git and GitHub | Version control and team collaboration |

## System Architecture

```mermaid
flowchart TD
    O[Operator Portal] --> F[JavaScript / jQuery]
    D[Driver Portal] --> F
    R[Recipient Portal] --> F
    R --- A[AngularJS status binding]
    F <-->|HTTP / JSON| P[PHP APIs]
    P <-->|SQL| M[(MariaDB)]
```

The frontend sends asynchronous requests to PHP endpoints. The backend processes requests, performs database operations and returns JSON responses. AngularJS is used specifically for delivery-status binding on the recipient dashboard; the remaining frontend functionality primarily uses JavaScript and jQuery.

## Phase 3 Project Structure

```text
Phase3/
├── index.html
├── login.html
├── operator.html
├── driver.html
├── recipient.html
├── css/
├── js/
│   ├── api.js
│   └── phase3/
│       ├── login.js
│       ├── operator.js
│       ├── driver.js
│       └── recipient.js
├── api/
│   ├── auth.php
│   ├── packages.php
│   ├── vehicles.php
│   └── preferences.php
├── server/
│   ├── bootstrap.php
│   ├── config.php
│   └── telemetry.js
├── database/
│   └── schema.sql
├── package.json
└── TEAM_SETUP_AND_TESTING.md
```

## Backend APIs

| Endpoint | Responsibility |
| --- | --- |
| `api/auth.php` | Registration, login, session handling and logout |
| `api/packages.php` | Package retrieval, check-in, assignment, status updates and delivery confirmation |
| `api/vehicles.php` | Vehicle information and battery reporting |
| `api/preferences.php` | Recipient delivery preferences |

## Database

The application uses a MariaDB database named `campuseco`.

| Table | Purpose |
| --- | --- |
| `users` | User accounts and roles |
| `packages` | Package records and delivery status |
| `vehicles` | Delivery vehicle information |
| `transit_events` | Package movement and delivery milestones |
| `delivery_preferences` | Recipient delivery preferences |



## Testing the Application

1. Register or log in with the appropriate role.
2. Check in a package from the operator dashboard.
3. Claim the package and update its delivery progress from the driver dashboard.
4. Verify that the recipient can view the updated package information.
5. Test delivery preferences and receipt confirmation.
6. Verify that records persist in MariaDB after refreshing or signing out.



## Project Scope

CampusEco was developed as an academic project to demonstrate frontend development, backend integration, database management and role-based workflows. It is a campus logistics prototype, not a deployed production delivery service.
