# Scenarios

# if using multi framework or multi programing languages
# ======================================================
# agromonev/
# ├── docker-compose.yml
# ├── src/
# │   ├── ApiGateway/       # .NET 10 API Gateway (YARP/Ocelot)
# │   ├── FarmerService/    # PHP 8.3 / Laravel
# │   ├── SurveyService/    # .NET 10 Web API
# │   └── WebAdmin/         # React JS (Vite/CRA)


# if using one language and service as module , it should be look like 
# ====================================================================
# agromonev-net/
# ├── Agromonev.sln                # File Solusi Utama (Payung Besar)
# ├── src/
# │   ├── SharedKernel/            # Proyek Class Library (Opsional: untuk menampung DTO/Helper bersama)
# │   │   └── SharedKernel.csproj
# │   ├── ApiGateway/              # Proyek Web API (Pintu Masuk)
# │   │   └── ApiGateway.csproj
# │   ├── FarmerService/           # Proyek Web API (Modul Petani - Backend PHP atau .NET)
# │   │   └── FarmerService.csproj
# │   └── SurveyService/           # Proyek Web API (Modul Survey - .NET 10)
# │       └── SurveyService.csproj

# KUBE
#                         [ Browser Pengguna (React App) ]
#                                        │
#                                        ▼ (Menembak ke http://agromonev.local)
#                         ┌──────────────────────────────┐
#                         │   Kubernetes Ingress         │ (Berperan sebagai API Gateway)
#                         └───────┬──────────────┬───────┘
#                                 │              │
#            /api/farmers         │              │ /api/surveys
#                                 ▼              ▼
#                         ┌──────────────┐┌──────────────┐
#                         │ K8s Service  ││ K8s Service  │
#                         │(farmer-svc)  ││ (survey-svc) │
#                         └───────┬──────┘└───────┬──────┘
#                                 │              │
#                                 ▼              ▼
#                         ┌──────────────┐┌──────────────┐
#                         │ Pod Laravel  ││ Pod Laravel  │
#                         │(Farmer API)  ││ (Survey API) │
#                         └──────────────┘└──────────────┘

# build Project to image
docker build -t agromonev/react-frontend:v1 -f /Users/fauzgabriel/development/K8s/src/Web-Admin/Dockerfile .

# Naikkan modul survey menjadi 5 komputer kecil (Pod) secara instan
kubectl scale deployment survey-deploy --replicas=5

# Cek hasilnya, Anda akan melihat Pod survey bertambah, sedangkan petani tetap aman
kubectl get pods

# untuk auto scaling
# siapkan pengaturan .hpa
# 1. Jalankan aplikasinya terlebih dahulu
kubectl apply -f survey-deployment.yaml

# 2. Jalankan sistem autoscaling-nya
kubectl apply -f hpa.yaml

# 3. Pantau status performa HPA secara real-time
kubectl get hpa --watch


# API Gateway (ingress.yaml)

# Example to build & push automaticly to Farmer Service (PHP)
docker buildx build --platform linux/amd64,linux/arm64 -t username_anda/farmer-service:latest --push ./src/FarmerService

# build Locally
docker compose up --build -d