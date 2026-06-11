# BetonBon
BetonBon is an intuitive and mobile-friendly time and material registration application developed as a 3rd-semester software engineering project for the construction company HGAPS.


The primary goal of the application is to eliminate the administrative burden of manual data entry by allowing craftsmen to easily register their working hours and used materials on-site. 
It features a seamless REST API integration with the accounting software e-conomic, ensuring that all tracked time and materials are automatically synchronized for billing and project management.

> ⚠️ **Portfolio Note:** This repository is an imported version of the original group project, showcased here as part of my personal professional portfolio.


## ✨ Key Features

#### ⏱️ Stopwatch & Time Tracking
A built-in stopwatch allows users to start, pause, and stop time tracking for specific project activities, ensuring precise registration without manual calculations.


#### 🧱 Material Registration
Craftsmen can easily select and register materials and their prices directly to the relevant project activities.

#### 🔗 e-conomic Integration
The system automatically fetches projects, activities, and employee data from e-conomic, and pushes registered time and material data back into the system.

#### 🔐 Role-based Administration
An admin module where administrators can create, edit, and delete users, as well as map local application users to specific e-conomic employee profiles.

#### 📱 Mobile-First Design
A highly intuitive, mobile-friendly user interface built for craftsmen who need a simple, "dummy-proof" tool in the field.

## 🛠️ Tech Stack & Architecture
This project was built with a strong focus on modern software engineering principles, maintainability, and security:

- **Frontend:** Blazor WebAssembly for a responsive, Progressive Web Application (PWA) experience.
- **Backend:** .NET / C# providing a robust ASP.NET Core REST API.
- **Database:** Relational SQL Database.
- **Architecture:** Clean Architecture (Domain-centric) adhering strictly to SOLID principles.
- **Security:** JWT-based authentication and authorization, secured against the most relevant OWASP Top 10 vulnerabilities.
- **Testing:** Unit and integration testing implemented using xUnit, covering critical domain logic and API endpoints.
- **Deployment:** Containerized using Docker and Docker Compose, deployed to a Virtual Private Server (VPS).

## 📈 Development Process
The application was developed using an agile Scrum methodology over a short, intensive project period.

- **Project Management:** Managed via a hybrid Scrum/Kanban board on GitHub Projects.
- **Requirements:** Structured using User Stories and prioritized using FURPS+ and MoSCoW.
- **Quality Assurance:** Enforced through mandatory Code Reviews (Pull Requests), Continuous Integration, and Usability Testing (Cooperative Evaluation & Exploratory Testing).

## 👥 The Team **(Kodekrigerne)**
Developed by datamatiker students at UCL University College:
- Mikkel Klitgaard
- Linnea Damgaard Jensen
- Mikkel Dahlmann
- Dennis Johnsen
