# FastAPI Application

This repository contains a FastAPI application running in a development container.

## Getting Started

To get started with this project, you can use the provided development container.

1.  **Open in Dev Container**: If you have the [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension for VS Code, you can open this repository in a container.
2.  **Run the application**: Once the container is built and you're in the development environment, you can run the application with the following command:
    ```bash
    uvicorn main:app --host 0.0.0.0 --port 8000 --reload
    ```
    *(Note: This assumes your main application file is `main.py` and the FastAPI instance is named `app`.)*

## Technology Stack

*   **Python**: The core programming language for the application.
*   **FastAPI**: A modern, fast (high-performance), web framework for building APIs.
*   **Docker**: Used for containerization and creating a consistent development environment.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.