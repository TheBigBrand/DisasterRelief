# 🌍 DisasterRelief


## 📝 Project Overview
Natural and man-made disasters are an ongoing problem of the current world.
People are left on their own often without supplies or medical help.
Our project and API aim to resolve this issue by providing methods for
sending out support vehicles and monitoring the progress of the disaster's relief.

---

## ⚙️ Tech Stack & Prerequisites
To run this application locally, ensure your machine meets the constraints outlined below:

*   **Language & Runtime:** Java
*   **Web Framework:** Spring Boot
*   **Database:** PostgreSQL
*   **Production Dependencies:**
    *   `spring-boot-starter-data-jpa` - Communication with the database.
    *   `spring-boot-starter-webmvc` - Managing endpoints.

---

## 🚀 Installation & Setup
Follow these precise steps to provision your local development environment:

1. **Clone** the remote repository from GitHub:
   ```bash
   git clone https://github.com/TheBigBrand/DisasterRelief
   cd DisasterRelief
   ```

2. **Configure** your environment variables by copying the template file:
   ```bash
   cp .env.example .env
   ```
   *(Open the newly created `.env` file and insert your local database credentials).*


3. **Start** the application (through an IDE).

---

## 📖 API Reference Guide

All request payloads and response bodies must strictly communicate via valid JSON.

| HTTP Method | URL Path                       | Required JSON Payload Keys                                                                                                               | Expected Status  | Description / Purpose                                             |
|:------------|:-------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------|:----------------:|:------------------------------------------------------------------|
| `GET`       | `/api/incidents`               | None                                                                                                                                     |     `200 OK`     | Retrieves a list of all reported incidents.                       |
| `GET`       | `/api/incidents/{id}`          | None                                                                                                                                     |     `200 OK`     | Retrieves details of a specific incident by ID.                   |
| `POST`      | `/api/incidents`               | `{"location": "string", "description": "string"}` *(optional: `"requiredSupplyType": "string"`, `"requiredSuppliesQuantity": "number"`)* |  `201 Created`   | Reports a new incident (defaults `status` to `REPORTED`).         |
| `PUT`       | `/api/incidents/{id}`          | `{"location": "string", "description": "string"}` *(optional: `"requiredSupplyType": "string"`, `"requiredSuppliesQuantity": "number"`)* |     `200 OK`     | Updates an existing incident record.                              |
| `PUT`       | `/api/incidents/dispatch/{id}` | `{"vehicleId": "number"}`                                                                                                                |     `200 OK`     | Dispatches a vehicle to the incident specified by `{id}`.         |
| `DELETE`    | `/api/incidents/{id}`          | None                                                                                                                                     | `204 No Content` | Removes an incident record from the database.                     |
| `GET`       | `/api/supplies`                | None                                                                                                                                     |     `200 OK`     | Retrieves a list of all supply items.                             |
| `GET`       | `/api/supplies/available`      | None                                                                                                                                     |     `200 OK`     | Retrieves a list of all currently available supplies.             |
| `GET`       | `/api/supplies/{id}`           | None                                                                                                                                     |     `200 OK`     | Retrieves details of a specific supply item by ID.                |
| `POST`      | `/api/supplies`                | `{"name": "string", "quantity": "number", "unit": "string"}`                                                                             |  `201 Created`   | Adds a new supply item to the inventory (`name` must be unique).  |
| `PUT`       | `/api/supplies/{id}`           | `{"name": "string", "quantity": "number", "unit": "string"}`                                                                             |     `200 OK`     | Updates details of an existing supply item.                       |
| `DELETE`    | `/api/supplies/{id}`           | None                                                                                                                                     | `204 No Content` | Removes a supply item from the inventory.                         |
| `GET`       | `/api/vehicles`                | None                                                                                                                                     |     `200 OK`     | Retrieves a list of all registered vehicles.                      |
| `GET`       | `/api/vehicles/{id}`           | None                                                                                                                                     |     `200 OK`     | Retrieves details of a specific vehicle by ID.                    |
| `POST`      | `/api/vehicles`                | `{"callSign": "string", "status": "AVAILABLE, DISPATCHED, or MAINTENANCE"}` *(optional: `"assignedIncident": {"id": "number"}`)*         |  `201 Created`   | Registers a new vehicle in the fleet (`callSign` must be unique). |
| `PUT`       | `/api/vehicles/{id}`           | `{"callSign": "string", "status": "AVAILABLE, DISPATCHED, or MAINTENANCE"}` *(optional: `"assignedIncident": {"id": "number"}`)*         |     `200 OK`     | Updates details of an existing vehicle.                           |
| `DELETE`    | `/api/vehicles/{id}`           | None                                                                                                                                     | `204 No Content` | Removes a vehicle from the fleet.                                 |

### 🛑 Standard Error Handling Response

For the purpose of error handling we use a global exception handler, which returns a cohesive error message
rather than a standard `HTTP 500` error. As for data validation, we use a validator which prevents malformed data
from being passed into the system.

---

## External review of the code:

After a deep analysis of your code,
our team of independent experts have not found any major problems with your code base.
However, we have some questions about the `AddOrUpdateSupply` function. Since you already have the
`Update` function right below it, what was the reason for naming it `AddOrUpdateSupply`, instead of
simply naming it `AddSupply`?

Another minor infringement is that your team is using `@DATA` annotation in your DTO whilst the
`Record` Java Type is a more modern and safer practice, as it increases safety and reduces the
possibility of errors.

