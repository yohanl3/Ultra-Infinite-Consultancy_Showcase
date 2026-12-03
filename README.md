# Ultra Infinite Consultancy

**A React website with a Java/Spring Boot backend for presenting consultancy services and handling business enquiries.**

This project formed part of my software engineering internship at **Ultra Infinite Consultancy, June 2025 - June 2026**. Working with another developer, I contributed to responsive frontend interfaces and prototypes, REST API development, frontend-backend integration, debugging, testing and validation.

## Implemented functionality

- **Company website:** homepage and company information pages, shared navigation, client-side routing and a dedicated not-found page.
- **Service catalogue:** a React service-card interface that retrieves catalogue data from the Spring Boot backend.
- **Business enquiries:** a contact form with required-field checks, submission state, success feedback and connection-error handling.
- **Backend validation and persistence:** validated request DTOs, consistent validation/not-found responses, and Spring Data JPA repositories for service and enquiry data in MySQL.
- **Email integration:** Spring Mail notification logic connected to the enquiry-handling workflow.
- **Responsive presentation:** CSS layouts and breakpoints, interactive cards, reusable interface components and scroll-to-top navigation.

## Technology stack

| Area | Verified technologies |
| --- | --- |
| Frontend | React, JavaScript, React Router, CSS, Fetch API |
| Interface libraries | React Icons, AOS |
| Backend | Java 21, Spring Boot, Spring Web, Jakarta Bean Validation |
| Persistence | Spring Data JPA, MySQL Connector/J, MySQL configuration |
| Email | Spring Mail, JavaMailSender, SMTP integration |
| Development tooling | Create React App / Webpack, Maven, Git, GitHub |

## Architecture

![High-level Ultra Infinite Consultancy architecture](architecture/overview.svg)

The React frontend exchanges JSON with the Spring Boot REST API. Backend responsibilities are separated across controllers, services and repositories, with DTOs defining request and response boundaries. Spring Data JPA provides the MySQL persistence layer; the enquiry workflow also invokes an email notification service.

The diagram describes the reviewed implementation. It omits deployment addresses, database structures, credentials and confidential business logic.

## My engineering contributions

- Developed and refined React/JavaScript interfaces and responsive website prototypes.
- Contributed to Spring Boot REST APIs, validation, persistence and enquiry handling.
- Integrated frontend requests with backend responses and user-facing feedback.
- Investigated defects and contributed to debugging, testing and validation.
- Collaborated with another developer through a shared Git/GitHub workflow.

These contributions reflect my role within collaborative company work; they do not imply sole authorship or ownership of the website, backend or company materials.

## Verification and testing evidence

During preparation of this showcase, the existing frontend compiled successfully in development mode with **no compilation errors or warnings**. Browser checks confirmed homepage, company-information and contact navigation, and rejection of an empty enquiry before submission. Desktop and mobile layouts were inspected at 1440 x 900 and 390 x 844; the mobile homepage and contact page showed no horizontal overflow.

Backend source review verified the API layers, validation annotations, JPA repositories and email notification integration. A JUnit/Spring Boot application-context test is present. No backend test run, live database transaction or SMTP delivery was performed during this review, and no automated test-pass count is claimed.

The local service backend was unavailable during capture, so the service catalogue was not presented with fabricated data. Its integration is documented from source; the selected screenshots show genuine frontend screens.

## Application screenshots

Captured from the existing application without changing its interface or content. The contact form is empty and contains no real enquiry data.

| Homepage | Company information |
| :---: | :---: |
| ![Homepage](screenshots/homepage.png) | ![Company information](screenshots/about.png) |

| Contact interface | Mobile homepage |
| :---: | :---: |
| ![Empty contact form](screenshots/contact.png) | <img src="screenshots/responsive.png" alt="Responsive mobile homepage" width="260"> |

## Ownership and publication

This is a documentation and visual portfolio showcase. Application source code, configuration, credentials, database exports and private enquiry data are excluded.

The website design, company name and reproduced interface content remain subject to company ownership and applicable third-party rights. This showcase grants no rights to reuse those materials. Company permission and relevant visual attribution must be confirmed before public publication.

Interface icons visible in the screenshots are from **Font Awesome Free**, by Fonticons, Inc., used through React Icons. Font Awesome Free SVG/JavaScript icons are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see the [Font Awesome Free license](https://fontawesome.com/license/free). The icons appear within unretouched application captures; no standalone icon files are included.
