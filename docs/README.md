# API Documentation

## About the Project

This project is a simple demonstration of a Python-based API using Flask. The application is served using a combination of Nginx and uWSGI, providing a robust and scalable solution for web applications.

### Components

*   **Flask API**: The core of the application is a Flask API with two simple endpoints: `/hello` and `/wassup`.
*   **Nginx**: Nginx is used as a reverse proxy to handle incoming HTTP requests and forward them to the uWSGI server. The configuration can be found in the `myproject` file.
*   **uWSGI**: uWSGI is an application server that runs the Flask application. The configuration for uWSGI is located in the `app.ini` file.

## Getting Started

To get a local copy up and running follow these simple example steps.

### Prerequisites

* Python 3
* pip

### Installation

1. Clone the repo
   ```sh
   git clone <repo_url>
   ```
2. Install PIP packages
   ```sh
   pip install -r requirements.txt
   ```
3. Run the application
    ```sh
    python3 app.py
    ```

## API Reference

The API is described using the OpenAPI specification. You can find the full specification in the `api.yaml` file.

### Endpoints

#### `GET /hello`

*   **Summary**: Get a greeting
*   **Responses**:
    *   `200`: Successful response
        *   **Content**: `application/json`
        *   **Schema**:
            ```json
            {
              "type": "object",
              "properties": {
                "text": {
                  "type": "string",
                  "example": "Hello World"
                }
              }
            }
            ```

#### `GET /wassup`

*   **Summary**: Get another greeting
*   **Responses**:
    *   `200`: Successful response
        *   **Content**: `application/json`
        *   **Schema**:
            ```json
            {
              "type": "object",
              "properties": {
                "text": {
                  "type": "string",
                  "example": "Wassup"
                }
              }
            }
            ```

## Configuration

The application is configured using the `app.ini` file. This file contains the configuration for the uWSGI server.

### uWSGI Configuration

The `[uwsgi]` section of the `app.ini` file contains the following options:

*   `protocol`: The protocol to use for the uWSGI server.
*   `module`: The Python module to load.
*   `callable`: The variable in the module that is the application.
*   `master`: Enable the master process.
*   `processes`: The number of worker processes to spawn.
*   `socket`: The socket to bind to.
*   `chmod-socket`: The permissions to set on the socket.
*   `vacuum`: Remove the socket when the server is shut down.
*   `die-on-term`: Shut down the server when the master process is terminated.
*   `plugins`: The plugins to load.

## Deployment

The application is designed to be deployed using Docker and Google Cloud Build.

### Docker

The `Dockerfile` in the root of the repository is used to build a Docker image for the application. The Dockerfile sets up an Ubuntu environment, installs Nginx, uWSGI, and the Python dependencies, and then starts the Nginx and uWSGI services.

To build the Docker image locally, run the following command:

```sh
docker build -t api-demo .
```

### Google Cloud Build

The `cloudbuild.yaml` file contains the configuration for Google Cloud Build. This file defines a build process that:

1.  Builds the Docker image.
2.  Pushes the Docker image to the Google Container Registry.

### Architecture

The application is designed to run on Google Cloud Platform. The architecture consists of the following components:

*   **GitLab**: The source code is hosted on GitLab.
*   **Cloud Build**: Cloud Build is used for continuous integration and deployment. It automatically builds the Docker image and pushes it to the Container Registry when changes are pushed to the GitLab repository.
*   **Container Registry**: The Docker image is stored in the Google Container Registry.
*   **Cloud Run**: The application is deployed to Cloud Run, which is a fully managed serverless platform for containerized applications.
*   **Apigee**: Apigee is used as an API gateway to manage, secure, and monitor the API.
*   **Firestore**: Firestore is a NoSQL document database for storing and syncing data.

The architecture diagram can be found in the `architecture.excalidraw` file.
