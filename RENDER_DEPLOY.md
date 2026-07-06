# Render Deployment

## 1. Push the project to GitHub

Render deploys this app from your GitHub repository.

## 2. Create a new Web Service in Render

- Open Render
- Click `New +`
- Choose `Web Service`
- Connect your GitHub repository

If Render detects `render.yaml`, it can use that configuration automatically.

## 3. Environment variables

Add these variables in Render:

- `MONGODB_URI`: your MongoDB Atlas connection string
- `MONGODB_DB`: `portfolio`

Do not add `PORT` manually. Render provides it automatically.

## 4. Build and start settings

These are already configured:

- Build command: `npm install`
- Start command: `npm start`

## 5. What this app does on Render

- Serves your static portfolio from `index.html`
- Runs the Node/Express backend from `server.js`
- Stores contact form submissions in MongoDB
- Exposes a health check at `/api/health`

## 6. After deployment

Test these URLs:

- `/`
- `/api/health`

Then submit the contact form and confirm the message is saved in MongoDB Atlas.

## Docker

Build the image:

```bash
docker build -t portfolio-dushyanth .
```

Run the container:

```bash
docker run -p 3000:3000 --env-file .env portfolio-dushyanth
```
