# Homework: Docker exercise

## Steps:

1. Download 'url-shortener' from e-learning platform and commit it as 'inital' to own github repo
2. Create the Dockerfile (now Dockerfile.inital) and a .env file containing secrets
3. Build Dockerfile using 'docker build -t url-shortener .'
4. Start Docker Container (Docker Desktop must run for that) 'docker run -d -p 5000:8080 --name url-shortener url-shortener'
5. Create the 'compose.yaml' file and start it through vscode container tools 'docker compose up --build -d'
6. Create a Github Workflow that builds the docker image and published it on github
7. Adjust Dockerfile to make it more efficient and keep old file as 'Dockerfile.initial'


