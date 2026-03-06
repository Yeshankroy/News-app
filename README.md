# 📰 News React App (Dockerized)

A **React-based News Application** that fetches the latest headlines using a news API and displays them with **infinite scrolling**.
The application is containerized using **Docker** and served via **Nginx** for production deployment.

---

# 🚀 Features

* Latest news headlines by **category**
* **Infinite scrolling** for continuous news loading
* Responsive UI built with **React**
* Containerized with **Docker**
* Production-ready static serving via **Nginx**
* Easy deployment using **Docker Compose**

---

# 🛠️ Tech Stack

* React.js
* JavaScript (ES6)
* Bootstrap
* Docker
* Nginx
* REST API

---

# 📂 Project Structure

```
News-React-App
│
├── node_modules/          # Installed dependencies
├── public/                # Static assets (index.html, icons)
├── src/                   # React application source code
│
├── .dockerignore          # Files ignored during Docker build
├── .env                   # Environment variables (API key)
├── .gitignore             # Git ignored files
│
├── Dockerfile             # Multi-stage Docker build
├── docker-compose.yml     # Container orchestration
│
├── package.json           # Project metadata & dependencies
├── package-lock.json      # Dependency lock file
│
├── sampleOutput.json      # Sample API output for testing
│
└── README.md              # Project documentation
```

---

# ⚙️ Installation (Local Development)

Clone the repository:

```
git clone https://github.com/yourusername/news-react-app.git
```

Navigate to the project directory:

```
cd News-React-App
```

Install dependencies:

```
npm install
```

Run the development server:

```
npm start
```

Open in browser:

```
http://localhost:3000
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root:

```
REACT_APP_NEWS_API_KEY=your_api_key_here
```

---

# 🐳 Running with Docker

Build and start the container:

```
docker compose up --build -d
```

Check running containers:

```
docker ps
```

Access the application:

```
http://localhost:8080
```

Or from another machine:

```
http://SERVER-IP:8080
```

Example:

```
http://192.168.44.131:8080
```

---

# 📦 Dockerfile Overview

The application uses a **multi-stage Docker build**:

### Stage 1 – Builder

* Uses Node.js
* Installs dependencies
* Builds React production bundle

### Stage 2 – Production

* Uses Nginx
* Serves optimized React build files

Architecture:

```
React Source Code
        ↓
Docker Build (Node)
        ↓
Production Build
        ↓
Nginx Server
        ↓
Browser
```

---

# ▶️ Docker Compose Configuration

```
version: "3.9"

services:
  news-react-app:
    build: .
    container_name: news-react-app
    ports:
      - "8080:80"
```

---

# 🧪 Testing

Once the container is running, open:

```
http://localhost:8080
```

You should see the latest news headlines loaded from the API with infinite scrolling.

---

# 📌 Future Improvements

* Add backend API proxy for secure API key usage
* Implement CI/CD pipeline
* Deploy to Kubernetes
* Add caching and performance optimization
* Add authentication and user preferences

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Yeshank Roy**
Cloud / DevOps Engineer


---------------------------- To Run Without Docker -------------------------------------


# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `NODE_OPTIONS=--openssl-legacy-provider npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!
 
