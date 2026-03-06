# 📰 News React App – Full DevOps CI/CD Pipeline

This project demonstrates a **complete DevOps pipeline** for deploying a React application using modern DevOps tools and Kubernetes.

The application fetches news using an external API and is deployed through an automated CI/CD pipeline.

---

# 🚀 Project Architecture

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/68e3dd1e-d1bb-4e2a-99f9-4e59cf9f9723" />


# 🛠️ Tech Stack

* **Frontend:** React.js
* **Containerization:** Docker
* **CI Pipeline:** GitHub Actions
* **Image Registry:** Docker Hub
* **CD (GitOps):** ArgoCD
* **Container Orchestration:** Kubernetes
* **Ingress:** NGINX Ingress Controller
* **Load Balancer:** MetalLB
* **Monitoring:** Prometheus
* **Visualization:** Grafana

---

# 📂 Project Structure

```
News-React-App
│
├── .github/workflows
│   └── ci.yml              # GitHub Actions CI pipeline
│
├── k8s
│   ├── deployment.yaml     # Kubernetes deployment
│   ├── service.yaml        # Kubernetes service
│   └── ingress.yaml        # NGINX ingress configuration
│
├── src                     # React application source code
├── public                  # Static files
│
├── Dockerfile              # Multi-stage Docker build
├── docker-compose.yml      # Local container setup
│
├── package.json
├── package-lock.json
│
└── README.md
```

---

# ⚙️ CI/CD Pipeline

The CI/CD pipeline automatically builds and deploys the application.

### CI (GitHub Actions)

When code is pushed to GitHub:

1. Checkout repository
2. Build Docker image
3. Push image to Docker Hub
<img width="1912" height="834" alt="image" src="https://github.com/user-attachments/assets/9159ecd2-b8d7-4755-b0dc-755384bab4bb" />


Workflow file:

```
.github/workflows/ci.yml
```

---

### CD (ArgoCD)

ArgoCD monitors the Git repository and deploys the application automatically to Kubernetes.

```
kubectl apply -f argocd-app.yaml
```

---

# 🐳 Docker Build

Build image locally:

```
docker build -t yeshank/news-react-app .
```

Run container:

```
docker run -p 8080:80 yeshank/news-react-app
```

---

# ☸️ Kubernetes Deployment

Apply Kubernetes manifests:

```
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
```

Check resources:

```
kubectl get pods
kubectl get svc
kubectl get ingress
```

---

# 🌐 Ingress + MetalLB

Ingress exposes the application through a domain.

Example domain:

```
http://news.local
```

MetalLB provides LoadBalancer support for bare-metal clusters.

---

# 📊 Monitoring Stack

Monitoring is implemented using Prometheus and Grafana.

Install using Helm:

```
helm install monitoring prometheus-community/kube-prometheus-stack
```

Access Grafana:

```
kubectl port-forward svc/monitoring-grafana 3000:80
```

Login:

```
username: admin
password: <retrieved from kubernetes secret>
```

---

# 🔍 Observability

Metrics collected include:

* Pod CPU usage
* Memory consumption
* Kubernetes cluster health
* Container performance

Visualized through Grafana dashboards.

---

# 🎯 Key DevOps Concepts Demonstrated

* CI/CD automation
* GitOps deployment
* Kubernetes networking
* Container orchestration
* Infrastructure monitoring
* Production-style DevOps architecture

---

# 👨‍💻 Author

**Yeshank Roy**

Cloud / DevOps Engineer
Passionate about Kubernetes, DevOps Automation, and Cloud Infrastructure.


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
 
