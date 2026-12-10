# Homework: Docker exercise + Vulnerabilities & SBOM

## Steps:

1. Download 'url-shortener' from e-learning platform and commit it as 'inital' to own github repo
2. Create the Dockerfile (now Dockerfile.inital) and a .env file containing secrets
3. Build Dockerfile using 'docker build -t url-shortener .'
4. Start Docker Container (Docker Desktop must run for that) 'docker run -d -p 5000:8080 --name url-shortener url-shortener'
5. Create the 'compose.yaml' file and start it through vscode container tools 'docker compose up --build -d'
6. Create a GitHub workflow that builds the image and publishes it to GitHub
   Container Registry.
7. Improve the Dockerfile and keep the original as `Dockerfile.inital`.
8. Add the [Trivy GitHub Action](https://github.com/aquasecurity/trivy-action)
   between build and publish to scan OS and library vulnerabilities.
   `HIGH` or `CRITICAL` findings fail the workflow; pull requests are scanned
   but not published.
9. Update the runtime image's OS packages during the build so available
   security fixes, such as the reported `libc` updates, are included before
   Trivy scans the image.
10. Generate an SPDX SBOM from the built image with Trivy.
11. After pushing the image, use `actions/attest` to create a signed GitHub
    SBOM attestation bound to the image's registry digest. Pull requests are
    scanned and produce an SBOM, but are not pushed or attested.


