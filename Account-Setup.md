## Account & Docker Setup

## 1. Account Setup
- Submitted an issue and set up my **Student Wiki Page** in the repo.
- Started my course journal on my repo wiki.

## 2. Docker Setup
### Steps for setting up the Docker:
### 1. Install Docker from [Docker website](https://www.docker.com) & verify its installation by running:
```
docker --version
```

### 2. Login using the following:
```
docker login -u <username>
```
(Note: The command 'docker login' did not work for me initially.)

### 3. Pull the Base Image
Pull the image by running:
```
docker pull risserlin/bcb420-base-image:winter2024
```

## 3. Create a New Docker Image & Container

### 1. Create & Edit a Dockerfile
In the '/docker-proj' directory, create a Dockerfile with:
```
cd docker-proj
touch Dockerfile
```
Modify the content in 'Dockerfile':
```
nano Dockerfile
```
Then:
```
FROM risserlin/bcb420-base-image:winter2025
RUN R -e "install.packages(c('BiocManager'), repos='http://cran.us.r-project.org')" && \
    R -e "BiocManager::install(c('DESeq2', 'pheatmap', 'enrichplot'))"
```

### 2. Build a New Image
```
docker build -t new-image-bcb420:latest-arm64 .
```

### 3. List Docker Images
Check available images:
```
docker images
```
Then I got:
```
REPOSITORY                    TAG                IMAGE ID       CREATED              SIZE
new-image-bcb420              latest-arm64       3d567209c891   About a minute ago   8.1GB
risserlin/bcb420-base-image   latest             cb5f184853b5   11 days ago          7.9GB
risserlin/bcb420-base-image   winter2024-arm64   91bb275f54e1   12 months ago        7.16GB
risserlin/bcb420-base-image   winter2024         71216c718247   12 months ago        7.39GB
```

### 4. Run the Container
Start the container from pulled image:
```
docker run -e PASSWORD=<password> \
-v "$(pwd)":/home/rstudio/projects \
-p 8787:8787 \
risserlin/bcb420-base-image:winter2024-arm64
```

### 6. Verify Running Containers
Check if the container is running with:
```
docker ps
```
(shows active containers)

When the container is running successfully, I see:
```
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] 01_set_env: executing... 
skipping /var/run/s6/container_environment/HOME
skipping /var/run/s6/container_environment/PASSWORD
skipping /var/run/s6/container_environment/RSTUDIO_VERSION
[cont-init.d] 01_set_env: exited 0.
[cont-init.d] 02_userconf: executing... 
[cont-init.d] 02_userconf: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
```

### 7. Access RStudio
Once the container is running, open [http://localhost:8787/](http://localhost:8787/) in web browser.
- **Username**: rstudio
- **Password**: <password>

### 8. Write Codes & Execute them in RStudio
<img width="487" alt="Screenshot 2025-01-11 at 5 35 09 PM" src="https://github.com/user-attachments/assets/22d885e1-9477-4e0f-b836-682c1c3fd3e4" />

<img width="374" alt="Screenshot 2025-01-11 at 5 35 21 PM" src="https://github.com/user-attachments/assets/bc130da3-7f0e-4d8b-8f37-1b1b62a9dd0a" />
