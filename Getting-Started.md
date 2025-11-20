
This document lists all **third-party tools, libraries, SDKs, and APIs** directly relied upon by this project. These are grouped into **Front-End** and **Back-End** dependencies.

---

## Front-End (Apple iOS)

The front-end is implemented in **Swift** for iOS, leveraging the following Apple frameworks:

* **[[SwiftUI](https://developer.apple.com/xcode/swiftui/)](https://developer.apple.com/xcode/swiftui/)** – UI framework for building declarative iOS interfaces.
* **[[PhotoKit](https://developer.apple.com/documentation/photokit/)](https://developer.apple.com/documentation/photokit/)** – Framework for accessing and managing photo and video assets.
* **[[File System](https://developer.apple.com/documentation/foundation/filemanager/)](https://developer.apple.com/documentation/foundation/filemanager/)** – Provides APIs for file and directory management.
* **[[CoreLocation](https://developer.apple.com/documentation/corelocation/)](https://developer.apple.com/documentation/corelocation/)** – Framework for obtaining geographic location and heading information.

---

## Back-End

### Dependencies
The backend depends on the following third party libraries/softwares:

1. [FastAPI](https://fastapi.tiangolo.com/) - Python web framework for building APIs

2. [UVICorn](https://uvicorn.dev/) - An ASGI web server implementation, which serves our FastAPI application

3. [MySQL](https://www.mysql.com/) - Our structured storage of choice

4. [MiniIO](https://github.com/minio/minio) - Our blob storage of choice


### Running the backend

You must have the following installed: Homebrew, Docker, and Poetry (a python package manager).

After ensuring you have the above software installed, run the following steps:

1. Launch a local MySQL instance to run the database. To do this, open Docker Desktop so your docker Daemon is running. Then, run the following command from the root of the repository.

> `docker-compose up -d`

You should now have a local MySQL instance running. 

2. Set up your python packages. This ensures your Python has all the packages necessary to run the API Server. From the root of the repository, run the following commands

> `poetry install`

> `poetry env activate`

If you would like to see which python libraries are being used in this project, please check the pyproject.toml folder for the most up to date information.

3. Now, that your python packages are set up, you should be able to run the FastAPI application to serve the backend. Run the following command from the root of the repository:

> `PYTHONPATH=src poetry run uvicorn api.server:app --reload --host 127.0.0.1 --port 8000`

You should now see that the backend is accessible at **http://127.0.0.1:8000/**

---

### SDKs & Libraries

* **[[YOLOv8 SDK](https://docs.ultralytics.com/)](https://docs.ultralytics.com/)** – Computer Vision library for image recognition and object detection.
* **[[LangChain](https://www.langchain.com/)](https://www.langchain.com/)** – Framework for developing applications powered by large language models, used here for Agentic AI functions.

---

### APIs & External Services

* **[[Claude API](https://docs.anthropic.com/claude/docs/intro-to-claude)](https://docs.anthropic.com/claude/docs/intro-to-claude)** – Large language model API endpoint from Anthropic.
* **[[OpenWeather API](https://openweathermap.org/api)](https://openweathermap.org/api)** – API for fetching weather data.
* **[[Amazon S3](https://docs.aws.amazon.com/s3/)](https://docs.aws.amazon.com/s3/)** – Cloud storage for image blob data and structured data.
* **[[Amazon RDS](https://aws.amazon.com/rds/)](https://aws.amazon.com/rds/)** – Fully managed relational database service that supports multiple engines such as **PostgreSQL, MySQL, MariaDB, Oracle, and SQL Server**.

---

## Notes

* All data exchange between APIs uses **JSON** (structured data) and image blob data where relevant.
* Backend handler manages routing between front-end, CV program, agentic AI, database, S3, and external APIs.