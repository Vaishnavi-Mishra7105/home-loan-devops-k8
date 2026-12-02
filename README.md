# Home Loan EMI Calculator – Docker & Kubernetes Deployment

## 1. About My Project

I worked on a Home Loan EMI Calculator project to understand how a real application works and how we can deploy it using Docker and Kubernetes.

This application helps users calculate their monthly home loan EMI by entering their loan amount, interest rate, and loan tenure.

The application has three main parts:

- Frontend – React.js
- Backend – Node.js and Express
- Database – MySQL

I created separate Docker images for the frontend, backend, and database. After creating the images, I uploaded them to Docker Hub and used those images in my Kubernetes deployment files.

I also created Kubernetes Deployments and Services to run and connect all three components.

This project gave me practical experience with Docker image creation, Kubernetes deployment, and communication between application components.


## 2. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend application |
| Express.js | API development |
| MySQL | Database |
| Docker | Creating container images |
| Docker Hub | Storing Docker images |
| Kubernetes | Container orchestration |
| Nginx | Hosting frontend application |
| YAML | Kubernetes configuration |
| Git & GitHub | Project version control |



## 3. Application Features

The application provides the following features:

- Enter email address and contact number.
- Enter home loan amount.
- Enter annual interest rate.
- Select loan tenure in years.
- Calculate monthly EMI.
- Save loan calculation details in MySQL.
- View recent EMI calculation records.

## 4. Project Architecture

I divided the application into three parts.

### Frontend

- Developed using React.js.
- Uses Nginx to serve the frontend application.
- Created a separate Docker image.
- Deployed on Kubernetes.
- Exposed using NodePort Service.

### Backend

- Developed using Node.js and Express.
- Handles EMI calculation requests.
- Connects with the MySQL database.
- Created a separate Docker image.
- Deployed using Kubernetes.
- Uses ClusterIP Service for internal communication.

### Database

- MySQL is used to store loan calculation records.
- Created a custom Docker image using MySQL and an initialization SQL file.
- Deployed on Kubernetes.
- Uses ClusterIP Service for internal communication.



## 5. Docker Images

I created three separate Docker images for this application.

| Application | Docker Image |
|---|---|
| Frontend | `vasihnavidevopswork/front-loan:v1` |
| Backend | `vasihnavidevopswork/back-loan:v1` |
| MySQL | `vasihnavidevopswork/sql-loan:v1` |

Docker Hub: https://hub.docker.com/u/vasihnavidevopswork

These images are used in the Kubernetes YAML configuration files.



## 6. Kubernetes Resources

I used the following Kubernetes resources in this project.

### Namespace

Created a separate namespace named `myloan` to manage all application resources in one place.

### Deployments

Created three Deployments:

- frontend
- backend
- mysql

Each Deployment manages its respective application container.

### Services

Created three Services:

Service         Type            Purpose 

Frontend        NodePort        External application access 
Backend         ClusterIP       Internal communication 
MySQL           ClusterIP       Internal database access 

The frontend application is exposed using NodePort 32090.

The backend and MySQL services are accessible internally within the Kubernetes cluster.



## 7. Project Folder Structure


home-loan-emi-kubernetes/
│
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   ├── nginx.conf
│   ├── package.json
│   └── src/
│
├── backend/
│   ├── Dockerfile
│   ├── server.js
│   ├── db.js
│   ├── package.json
│   └── sql/
│       └── schema.sql
│
├── mysql/
│   ├── Dockerfile
│   └── init.sql
│
├── k8-1/
│   ├── ns.yaml
│   ├── frontend.yaml
│   ├── backend.yaml
│   └── sql.yaml
│
├── screenshots/
│
└── README.md




## 8. Docker Image Creation

First, I created separate Docker images for all three components.

### Build Frontend Image


docker build -t vasihnavidevopswork/front-loan:v1 ./frontend


### Build Backend Image


docker build -t vasihnavidevopswork/back-loan:v1 ./backend


### Build MySQL Image


docker build -t vasihnavidevopswork/sql-loan:v1 ./mysql


### Check Docker Images


docker images


### Push Images to Docker Hub


docker login

docker push vasihnavidevopswork/front-loan:v1

docker push vasihnavidevopswork/back-loan:v1

docker push vasihnavidevopswork/sql-loan:v1




## 9. Kubernetes Deployment

After creating and uploading the Docker images, I used Kubernetes YAML files to deploy the application.

### Step 1: Create Namespace


kubectl apply -f k8-1/ns.yaml


### Step 2: Deploy MySQL


kubectl apply -f k8-1/sql.yaml


### Step 3: Deploy Backend


kubectl apply -f k8-1/backend.yaml


### Step 4: Deploy Frontend


kubectl apply -f k8-1/frontend.yaml


### Step 5: Check Running Pods


kubectl get pods -n myloan


### Step 6: Check Deployments


kubectl get deployments -n myloan


### Step 7: Check Services


kubectl get services -n myloan




## 10. Access the Application

The frontend is exposed using Kubernetes NodePort Service.

NodePort configured in this project:


32090


Open the following URL in your browser:


http://NODE-IP:32090

i am using Docker Desktop for that so need port-forwarder 

kubectl port-forward svc/frontend -n myloan 8090:80

so we can access it 127.0.0.1:8090
![Final Deployment ](screenshot/final-dep.png)

 



## 11. What I Learned

While working on this project, I learned:

- How to create Docker images using Dockerfiles.
- How to work with multiple application containers.
- How to upload Docker images to Docker Hub.
- How to create Kubernetes Deployments.
- How to create and use Kubernetes Services.
- How to create a separate Kubernetes Namespace.
- How NodePort and ClusterIP Services work.
- How frontend and backend applications communicate.
- How a backend application connects to a MySQL database.
- How to deploy a web application using Kubernetes YAML files.


## 12. Challenges I Worked On

During this project, I worked on understanding:

- How to connect the frontend with the backend.
- How to connect the backend with MySQL.
- How to create separate Docker images.
- How to configure Kubernetes Services.
- How to expose the frontend outside the Kubernetes cluster.
- How to check Pods and Services during deployment.

Working on these tasks helped me improve my practical understanding of Docker and Kubernetes.



## 13. Future Improvements

I would like to improve this project by adding:

- Kubernetes Persistent Volumes and Persistent Volume Claims.
- Kubernetes Secrets for database credentials.
- Multiple replicas for application availability.
- Ingress Controller.
- Health checks and readiness probes.
- Horizontal Pod Autoscaling.
- Jenkins CI/CD pipeline.



## 14. Project Summary

This project was a good learning experience for me.

I learned how to take a web application, create separate Docker images for its components, and deploy them on Kubernetes.

I also understood how different application components communicate with each other using Kubernetes Services.

I will continue improving this project as I learn more about Docker, Kubernetes, and DevOps.

**Project:** Home Loan EMI Calculator

**Frontend:** React.js + Nginx

**Backend:** Node.js + Express

**Database:** MySQL

**Containerization:** Docker

**Container Orchestration:** Kubernetes

**Docker Hub Username:** vasihnavidevopswork