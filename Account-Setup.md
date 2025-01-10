## Account & Docker Setup

## 1. Account Setup
- Submitted an issue and set up my **Student Wiki Page** in the repo.
- Started my course journal on my repo wiki.

## 2. Docker Setup
### Steps for setting up the Docker:
### 1. Install Docker from Docker website & verify its installation by running:
```
docker --version
```

### 2. Login using the following (since the command 'docker login' did not work for me):
```
docker login -u <username>
```

### 3. Run Docker container
Pull the image by running:
```
docker pull risserlin/bcb420-base-image:winter2024
```

Start the container by running:
```
docker run -it risserlin/bcb420-base-image:winter2024
```