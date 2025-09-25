## **Gotenberg Integration Setup**

This guide explains how to integrate [Gotenberg](https://gotenberg.dev/), an open-source PDF service, into projects based on our **Node + React Template**.

## **What is Gotenberg?**

**Gotenberg** is a self-hosted service that converts HTML and other document formats into PDFs via a simple REST API.
We use it in our applications for features like:

- Exporting reports

- Rendering application data into PDFs

Instead of writing PDF logic directly in our apps, we send requests to the Gotenberg service, which handles the conversion and returns the PDF file.

## **Why Gotenberg?**

- Converts HTML, Markdown, and Office documents into PDFs via a simple REST API.

- Provides consistency across **all environments**.

- Keeps document generation logic outside the app → lighter, cleaner, and scalable.

## **Integration Steps**

**1. Deploy Gotenberg Service**

- **What:** Deploy a Gotenberg instance for each environment (e.g., preview, staging, production).

- **Why:** Gotenberg runs as a containerized service, so each environment needs its own instance to isolate workloads and avoid conflicts.