# Donor Service

The Donor Service is a REST API backend application built with Go and the Echo framework for the BloodConnect platform. It handles the core logic for managing blood requests, finding donor matches, and tracking donations.

## Architecture & Integration

This service operates within a microservices architecture and directly integrates with the [User Service](https://github.com/1ndomaret/user_service).
* **User Service Integration:** The Donor Service communicates with the User Service via HTTP to retrieve donor profiles and search for eligible donors based on blood type and city.
* **Service Authentication:** Internal communication with the User Service is secured using a predefined `SERVICE_TOKEN`.

## Features

* **Blood Request Management:** Users can create, view, and cancel blood requests. Requests include required data such as blood type, required quantity, urgency, needed date, and hospital details.
* **Donor Matching:** The service connects to the User Service to find matching donors. Requesters can invite donors to a blood request, and donors can then accept or decline these invitations.
* **Automated Match Scheduler:** A GoCron background job runs every hour to automatically search for and invite new donor matches for any pending blood requests.
* **Geoapify Integration:** The service integrates with the Geoapify API to fetch hospital locations by city and calculate routing distances and travel times between a donor and a hospital.
* **Donation Lifecycle:** Once a donor accepts an invitation, a pending donation record is automatically created. When the requester confirms the donation is complete, the system increments the fulfilled quantity and automatically marks the blood request as completed once the target quantity is met.

## Tech Stack

* **Language:** Go (Golang 1.26.4).
* **Web Framework:** Echo v5.
* **Database & ORM:** PostgreSQL managed via GORM.
* **Task Scheduling:** GoCron.
* **API Documentation:** Swaggo (Swagger UI).
* **Containerization:** Docker.

## Environment Variables

To run the service locally, create a `secret.env` file in the root directory based on the provided `secret.env.example`. The required variables are:

* `DB_HOST`: The database host address.
* `DB_PORT`: The database port.
* `DB_USER`: The database username.
* `DB_PASSWORD`: The database password.
* `DB_NAME`: The database name.
* `JWT_SECRET`: The secret key used for signing and validating JWT bearer tokens.
* `USER_URL`: The base URL for the User Service.
* `USER_PORT`: The port on which the User Service is running.
* `GEOAPIFY_API_KEY`: API key for Geoapify routing and hospital geocoding.
* `SERVICE_TOKEN`: The authorization token used for service-to-service communication.

## Running the Application

### Using Docker

The project includes a `Dockerfile` that builds the Go binary in an Alpine-based builder image and runs it on a lightweight Alpine container. 

```bash
docker build -t donor_service .
docker run -p 1324:1324 --env-file secret.env donor_service