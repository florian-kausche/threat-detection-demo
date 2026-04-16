# Remote Hosting Guide (Docker + Apache)

This project is ready to host as a static website using Docker.

## 1) Put your final HTML in this folder

If the file you want to host is:

`C:\Users\Operator\Downloads\Group 7 - Cyber Security\Group 7 - Cyber Security\threat-detection-demo.html`

copy it into this project as `index.html`:

```powershell
Copy-Item "C:\Users\Operator\Downloads\Group 7 - Cyber Security\Group 7 - Cyber Security\threat-detection-demo.html" ".\index.html" -Force
```

> Any extra assets (CSS, JS, images) should also be inside this folder (or subfolders). The Docker image now copies the whole folder.

## 2) Test locally

```powershell
docker build -t threat-demo .
docker run -d --name threat-demo -p 8080:80 threat-demo
```

Open: http://localhost:8080

Stop/remove when done:

```powershell
docker stop threat-demo
docker rm threat-demo
```

## 3) Host remotely (recommended: Render)

1. Create a GitHub repo and push this folder.
2. Go to https://render.com and sign in.
3. New + -> Web Service -> connect your GitHub repo.
4. Render should detect Docker automatically.
5. Use these settings:
   - Environment: `Docker`
   - Branch: `main`
   - Region: nearest to you
   - Plan: Free (or paid for reliability)
6. Click **Create Web Service**.
7. After deploy, Render gives you a public URL like:
   `https://your-service-name.onrender.com`

## 4) Optional: one-command temporary public link (testing only)

If you only need quick sharing from your PC:

```powershell
docker run -d --name threat-demo -p 8080:80 threat-demo
cloudflared tunnel --url http://localhost:8080
```

This gives a temporary public URL while your machine is on.
