# Webtop Docker Environment

This project provides a convenient way to set up and run a full Linux desktop environment (Ubuntu with XFCE) accessible directly from your web browser. It's built using Docker and Docker Compose, making it easy to deploy and manage.
The enviroment based on this [Docker Hub link](https://hub.docker.com/r/linuxserver/webtop/tags).

## Description

This setup leverages the `linuxserver/webtop` Docker image to provide a pre-configured Ubuntu XFCE desktop. It is designed for use cases such as:

*   **Development Environment:** A consistent and isolated environment for coding and running applications.
*   **Remote Access:** Accessing a Linux desktop from any machine with a web browser.
*   **Testing:** Quickly spinning up a Linux environment for testing software.

The configuration ensures persistent storage for your data and settings via Docker volumes.

## Features

*   **Ubuntu XFCE Desktop:** A lightweight and user-friendly desktop environment.
*   **Web Browser Access:** Access your Linux desktop via `http://localhost:3000`.
*   **Persistent Storage:** User data and configurations are saved using Docker volumes.
*   **Customizable Ports:** Easily adjust port mappings in `docker-compose.yml`.
*   **Standard Environment Variables:** Configurable `PUID`, `PGID`, and `TZ`.

## Prerequisites

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## Setup and Installation

1.  **Clone the repository** (or save the `docker-compose.yml` file to a directory).
2.  **Navigate to the project directory** in your terminal:
    ```bash
    cd /path/to/your/project
    ```
3.  **Start the container:**
    ```bash
    docker-compose up -d
    ```

## Usage

Once the container is running, access your Ubuntu XFCE desktop by opening your web browser and navigating to:

`http://localhost:3000`

You may need to adjust the port number if you modified the `docker-compose.yml` file.

## Configuration

The `docker-compose.yml` file allows for customization:

*   **Ports:** Modify the `ports` section to change the host port mapping (e.g., `"3000:3000"`).
*   **Volumes:** The `webtop_data` volume persists data in `/config` within the container.
*   **Environment Variables:**
    *   `PUID`: User ID for file permissions.
    *   `PGID`: Group ID for file permissions.
    *   `TZ`: Timezone for the container.

## Stopping the Environment

To stop the running container, execute:

```bash
docker-compose down
```

This command will stop and remove the containers, networks, and default volumes defined in the `docker-compose.yml`. If you wish to keep the volumes, use `docker-compose stop`.
