# Gotenberg Integration

This wiki explains what **Gotenberg** is, why we use it, and how it is integrated into our projects. It is written to help new developers or engineers understand the service quickly, even if they have never worked with Gotenberg before.

---

## What is Gotenberg?

[Gotenberg](https://gotenberg.dev/) is an **open-source service for generating PDFs**.
It provides a simple **REST API** that can take documents like HTML, Markdown, or Office files and convert them into PDF.

Think of it as a **utility service** for your app: whenever the app needs a PDF, it sends a request to Gotenberg, and Gotenberg responds with the generated PDF.

---

## Why are we using Gotenberg?

- Many business apps need **PDF outputs** (invoices, reports, menus, etc).
- Gotenberg handles this consistently across **all environments.**
- It saves time compared to writing and maintaining our own PDF generation logic.
- Developers can test the same workflow locally, in preview, and in production.

---

## How is Gotenberg integrated into our app?

We run Gotenberg **alongside the app** in all environments:

- **Local development** → Gotenberg runs in Docker using `docker-compose.dev.yml`
- **Preview (PR deployments)** → A shared Gotenberg instance is used for all **preview deployments**
- **Production** → A **dedicated Gotenberg instance** is deployed for the live app

The app can call Gotenberg over **HTTP/HTTPS** just like any other service.

For example:
- Local → `http://localhost:3001`
- Preview → `https://gotenberg-preview.domain.com`
- Production → `https://gotenberg.domain.com`

---

## Local Development
To run Gotenberg locally alongside your app, here’s a minimal `docker-compose.dev.yml` example:

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - gotenberg

  gotenberg:
    image: gotenberg/gotenberg:8
    ports:
      - "3001:3000"

```
In this setup:

- App runs on `http://localhost:3000`
- Gotenberg runs on `http://localhost:3001`
- The app can reach Gotenberg internally via the hostname `gotenberg`

Now, run the services with:
```bash
docker compose -f docker-compose.dev.yml up --build
```
--- 

## Preview Deployment
Preview deployments are created automatically via GitHub Actions when a Pull Request is opened.

- A shared Gotenberg service is hosted and reused across all preview apps.
- Each preview environment is accessible via a unique URL (generated per PR).
- The app connects to the shared Gotenberg Preview service over HTTPS.

Example:
- App Preview → `https://<github_sha>.preview.domain.com`
- Gotenberg Preview → `https://gotenberg-preview.domain.com`

You don’t need to start anything manually — simply push a PR and the workflow will:

- Build the app.
- Deploy it to the preview environment.
- Link it to the shared Gotenberg Preview service.

## Production Deployment
Production deployments are also handled by GitHub Actions workflows, triggered when code is merged into the `main` branch.

- A dedicated Gotenberg instance is provisioned for production workloads.
- The production app communicates only with this dedicated instance.
- Both app and Gotenberg are hosted on DigitalOcean.
Example:
- App url → `https://domain.com`
- Gotenberg URL - `https://gotenberg.domain.com`

**Deployment steps:**

- Merge to main.
- Workflow builds and deploys the app.
- The app is connected to the dedicated production Gotenberg service.

## Testing Gotenberg
**1. Health Check**
`curl -I http://localhost:3001/health`

- Local → `http://localhost:3001/health`
- Preview → `https://gotenberg-preview.domain.com/health`
- Production → `https://gotenberg.domain.com/health`

✅ A **200 OK** response means the service is healthy.

**2. Generate a Test PDF**
Create a simple HTML file (`index.html`):
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Gotenberg Test</title>
  </head>
  <body>
    <h1>Hello from Gotenberg!</h1>
    <p>This PDF was generated using Gotenberg.</p>
  </body>
</html>
```
Convert it into a PDF:
```bash
curl --request POST http://localhost:3001/forms/chromium/convert/html \
  --form files=@index.html \
  --output output.pdf
```
- Replace http://localhost:3001 with the correct host for your environment
- This will create output.pdf in your current directory
- Open the file to confirm PDF generation worked

## Common Troubleshooting issues
- **Docker not running** → Local Gotenberg won’t start
- **Port conflict** → Change mapping in `docker-compose.dev.yml` if `3001` is in use
- **Health check fails** → Confirm the correct URL is used per environment
- **PDF not generated** → Validate HTML file and ensure request is correct

Check logs if needed:
```bash
docker logs <gotenberg_container_id>
```

## References
[Official Gotenberg Docs](https://gotenberg.dev/)


Related: [Node React Template Wiki](https://github.com/jalantechnologies/node-react-template/wiki)