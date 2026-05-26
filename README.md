# Effective Mobile - DevOps Technical Assessment

This repository contains a production-ready, minimal infrastructure deployment utilizing Docker Compose and Nginx as a reverse proxy.

## Architecture Schema
* [ User ] -> (HTTP Port 80) -> [ Nginx Proxy Container ]
* [ Nginx Proxy Container ] -> (Internal Docker Network Port 8080) -> [ Python Backend Container ]

## Technologies Implemented
* **Docker & Docker Compose**
* **Nginx** (Official Alpine Image)
* **Python 3.11** (Slim base image)

## Security Best Practices Applied (Bonus Requirements)
* **Non-Root Execution:** The Python backend container runs under the unprivileged `nobody` user.
* **Network Isolation:** The backend service does not publish any port to the host. It is completely hidden and only accessible through an internal isolated Docker bridge network.
* **Information Disclosure:** Nginx `server_tokens` are turned off to prevent version leak.
* **Environment Variables:** Port configurations are dynamically decoupled using a `.env` file.
* **Dynamic DNS Resolution:** Nginx utilizes Docker's internal DNS resolver (`127.0.0.11`) to prevent start-up crashes if the backend takes a few seconds to boot.

## How to Run the Project

1. **Clone the repository:**
```bash
git clone <your-repo-url>
cd effective-test
