# NYU DevOps Project - Products Service

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python](https://img.shields.io/badge/Language-Python-blue.svg)](https://python.org/)
[![codecov](https://codecov.io/gh/CSCI-GA-2820-FA26-003/products/graph/badge.svg?branch=master)](https://codecov.io/gh/CSCI-GA-2820-FA26-003/products)
[![CI](https://github.com/CSCI-GA-2820-FA26-003/products/actions/workflows/ci.yml/badge.svg)](https://github.com/CSCI-GA-2820-FA26-003/products/actions/workflows/ci.yml)

## Overview

The Products service is a RESTful microservice for an eCommerce application. It manages the items a customer can buy, and supports Create, Read, Update, Delete, and List (CRUD + L) operations. All responses, including errors, are returned as JSON.

## Setup

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/) with the **Dev Containers** extension

### Running the service locally
1. Clone the repository:
```bash
   git clone https://github.com/CSCI-GA-2820-FA26-003/products.git
   cd products
   code .
```
2. When VS Code opens, click **Reopen in Container**. This starts the app and a PostgreSQL database.
3. Create the database tables:
```bash
   flask db-create
```
4. Start the service:
```bash
   honcho start
```
5. Open http://localhost:8080 in your browser.

## Running Tests

Run the linter (PEP8 checks):
```bash
make lint
```

Run the unit tests with coverage (minimum 95%):
```bash
make test
```

## Running the Admin UI and BDD Tests

### Start the Admin UI

1. Open the project in VS Code and select **Reopen in Container**.
2. Wait for the DevContainer to finish setting up.
3. Create the database tables if needed:

   ```bash
   flask db-create
   ```

4. Start the service:

   ```bash
   honcho start
   ```

5. Open http://localhost:8080 in your browser.

### Run the BDD Tests

The BDD tests are in the `features/` directory. They use Behave and Selenium.

Keep the service running and open another terminal in the DevContainer.

Run:

```bash
behave
```

Chrome and a compatible browser driver must be available. The command should be verified in the DevContainer.

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `BASE_URL` | `http://localhost:8080` | Application URL |
| `DRIVER` | `chrome` | Browser for testing |
| `WAIT_SECONDS` | `30` | Selenium wait time in seconds |

The dependencies are listed in `Pipfile`. The project uses Selenium version `4.16.0`.


## API Endpoints

| Method | URL | Description | Success Code | Error Codes |
|--------|-----|-------------|--------------|-------------|
| GET | `/` | Returns service name, version, and list URL | 200 OK | — |
| POST | `/products` | Creates a new product | 201 Created | 400 Bad Request, 415 Unsupported Media Type |
| GET | `/products` | Lists all products | 200 OK | — |
| GET | `/products/{id}` | Reads a single product | 200 OK | 404 Not Found |
| PUT | `/products/{id}` | Updates an existing product | 200 OK | 400 Bad Request, 404 Not Found, 415 Unsupported Media Type |
| DELETE | `/products/{id}` | Deletes a product | 204 No Content | 404 Not Found |
| PUT | `/products/{id}/purchase` | Purchases one unit, decrementing stock by 1 | 200 OK | 404 Not Found, 409 Conflict |

### Example: Create a product
Request:
```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Blue Shirt", "description": "Cotton t-shirt", "category": "Clothing", "price": "19.99", "stock": 10}'
```
Response (`201 Created`, with a `Location` header pointing to the new product):
```json
{
  "id": 1,
  "name": "Blue Shirt",
  "description": "Cotton t-shirt",
  "category": "Clothing",
  "price": "19.99",
  "stock": 10,
  "image_url": null,
  "created_at": "2026-10-19T12:00:00",
  "updated_at": "2026-10-19T12:00:00"
}
```

## Product Model

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | Integer | Auto | Assigned by the database |
| name | String (63) | Yes | Cannot be empty |
| description | String (256) | No | |
| category | String (63) | No | |
| price | Decimal (Numeric) | No | Stored as Numeric, not Float; cannot be negative |
| stock | Integer | No | Cannot be negative |
| image_url | String (512) | No | |
| created_at | DateTime | Auto | Set when the product is created |
| updated_at | DateTime | Auto | Updated on every change |

## Project Structure

```text
service/                - service Python package
├── __init__.py         - package initializer
├── config.py           - configuration parameters
├── models.py           - Product model
├── routes.py           - REST API routes
└── common/             - common code (error handlers, logging, status codes)

tests/                  - test cases package
├── factories.py        - factory for generating fake products
├── test_models.py      - test suite for the Product model
└── test_routes.py      - test suite for the REST API routes
```
## Continuous Delivery Webhook

The team cluster owner manages the OpenShift deployment and GitHub webhook.
Repository admin access is required to configure the webhook.

### Configure the Webhook

1. Ensure the pipeline, tasks, shared PVC, and Tekton trigger resources are
   installed in the target OpenShift namespace.
2. Find the Route pointing to the EventListener service `el-cd-listener`:

   ```bash
   oc get routes -n <namespace>
   ```

3. Copy the EventListener Route URL, including its HTTP or HTTPS scheme.
   Use this as the webhook Payload URL. This is separate from the Products
   application Route used by BDD tests.
4. In the GitHub repository, open **Settings → Webhooks → Add webhook**.
5. Set **Payload URL** to the EventListener Route URL and **Content type**
   to `application/json`.
6. Set the webhook secret to match the secret used by the EventListener's
   GitHub interceptor. Keep the secret value out of the repository.
7. Select **Just the push event** and enable **Active**.
8. Ensure the Tekton trigger filters pushes to `refs/heads/master`.
   GitHub's push-event selection alone does not filter branches.

### Verify the Webhook

Merge a pull request into `master` to generate a push event.

- In GitHub **Settings → Webhooks → Recent Deliveries**, open the matching
  push delivery and record its response status and body.
- In OpenShift **Pipelines → PipelineRuns**, confirm that the event created
  a new run for the corresponding commit.
- Confirm that clone, lint, test, build, deploy, and BDD all succeed.
- Attach the delivery response and PipelineRun screenshots to issue #84.

### Sandbox Recovery

The Developer Sandbox may idle the EventListener or PostgreSQL pods.
If delivery or pipeline execution fails, the cluster owner should restore
the affected workloads and confirm they are ready. Then use **Redeliver**
on the failed GitHub delivery and check the new PipelineRun.

## License

Copyright (c) 2016, 2026 [John Rofrano](https://www.linkedin.com/in/JohnRofrano/). All rights reserved.

Licensed under the Apache License. See [LICENSE](LICENSE)

This repository is part of the New York University (NYU) masters class: **CSCI-GA.2820-001 DevOps and Agile Methodologies** created and taught by [John Rofrano](https://cs.nyu.edu/~rofrano/), Adjunct Instructor, NYU Courant Institute, Graduate Division, Computer Science, and NYU Stern School of Business.
