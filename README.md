# Google Colab Local Runtime with GPU & Google Drive Access

Run a containerized Google Colab local runtime with GPU support, and access Google Drive from notebooks using PyDrive2.

## Prerequisites

- **Docker** — [Install Docker Desktop](https://docs.docker.com/get-started/introduction/get-docker-desktop/) (Windows/macOS) or [Docker Engine on Linux](https://docs.docker.com/engine/install/)
- **Docker Compose** — Bundled with Docker Desktop; for Linux standalone install see [Docker Compose install guide](https://docs.docker.com/compose/install/)
- **NVIDIA GPU + drivers** — Required for GPU support; Docker will use CPU only if omitted
- **Google account** with Google Drive API enabled

---

## Repository Structure

```
.
├── client_secrets.json   # OAuth 2.0 credentials (do NOT commit to git)
├── compose.yml           # Docker Compose configuration
└── README.md
```

---

## Step 1: Get `client_secrets.json`

You need an OAuth 2.0 Client ID of type **Desktop app** to authenticate with Google Drive.

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select an existing one)
3. Navigate to **APIs & Services → Library** and enable the **Google Drive API**
4. Go to **APIs & Services → OAuth consent screen**
   - Choose **External**, fill in app name and your email, save
   - Under **Test users**, add your Google account
5. Go to **APIs & Services → Credentials**
   - Click **Create Credentials → OAuth client ID**
   - Choose **Desktop app** as the application type
   - Click **Create**, then **Download JSON**
6. Rename the downloaded file to `client_secrets.json` and place it in the repo root

> The file should contain `"installed": { ... }` at the top level — not `"web"`.

---

## Step 2: Configure Docker Compose

The `compose.yml` exposes two ports:
- `9000` → Colab runtime UI
- `9001` → OAuth callback for Google Drive authentication

```yaml
services:
  colab-gpu:
    image: asia-docker.pkg.dev/colab-images/public/runtime
    restart: unless-stopped
    ports:
      - "0.0.0.0:9000:8080"   # Colab runtime
      - "0.0.0.0:9001:9001"   # OAuth callback
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

---

## Step 3: Start the Runtime

```bash
# Start the container
docker compose up -d

# View logs to get the connection URL
docker compose logs -f
```

Look for a line in the logs like:
```
http://localhost:9000/?token=...
```

Open [Google Colab](https://colab.research.google.com/), click the **dropdown arrow** next to **Connect**, choose **Connect to a local runtime**, and paste the URL.

### Useful Commands

```bash
# Stop the container
docker compose down

# Restart after compose.yml changes (applies new port mappings)
docker compose down && docker compose up -d

# View running containers
docker ps

# Open a shell inside the container
docker compose exec colab-gpu bash
```

---

## Step 4: Authenticate with Google Drive in a Notebook

### First-time Authentication

Run this in a Colab cell:

```python
from pydrive2.auth import GoogleAuth
from pydrive2.drive import GoogleDrive

gauth = GoogleAuth()
gauth.LocalWebserverAuth(
    port_numbers=[9001],   # Must match the port exposed in compose.yml
    launch_browser=False,  # Container has no browser
    bind_addr="0.0.0.0"   # Bind to all interfaces so Docker can forward the request
)

drive = GoogleDrive(gauth)
print("Authenticated successfully!")
```

When prompted, open the printed URL in your **host machine's browser**, approve access, and the cell will complete automatically.

### Save Credentials (avoid re-authenticating every session)

```python
gauth.SaveCredentialsFile("/content/mycreds.txt")
```

### Load Saved Credentials on Subsequent Runs

```python
from pydrive2.auth import GoogleAuth
from pydrive2.drive import GoogleDrive

gauth = GoogleAuth()
gauth.LoadCredentialsFile("/content/mycreds.txt")

if gauth.credentials is None:
    gauth.LocalWebserverAuth(
        port_numbers=[9001],
        launch_browser=False,
        bind_addr="0.0.0.0"
    )
elif gauth.access_token_expired:
    gauth.Refresh()
else:
    gauth.Authorize()

gauth.SaveCredentialsFile("/content/mycreds.txt")
drive = GoogleDrive(gauth)
```

---

## Step 5: Upload & Download Files

### List Files in a Folder

```python
# List files in root
file_list = drive.ListFile({"q": "'root' in parents and trashed=false"}).GetList()
for f in file_list:
    print(f["title"], "—", f["id"])
```

### Upload a File

```python
file = drive.CreateFile({"title": "my_file.csv"})
file.SetContentFile("/content/my_file.csv")  # Local path inside the container
file.Upload()
print(f"Uploaded: {file['title']} (id: {file['id']})")
```

### Upload to a Specific Folder

```python
FOLDER_ID = "your_folder_id_here"  # Get from the folder's Google Drive URL

file = drive.CreateFile({
    "title": "my_file.csv",
    "parents": [{"id": FOLDER_ID}]
})
file.SetContentFile("/content/my_file.csv")
file.Upload()
```

### Download a File by ID

```python
FILE_ID = "your_file_id_here"

file = drive.CreateFile({"id": FILE_ID})
file.GetContentFile("/content/downloaded_file.csv")  # Save path inside container
print("Downloaded:", file["title"])
```

### Download by Searching Filename

```python
results = drive.ListFile({"q": "title='my_file.csv' and trashed=false"}).GetList()
if results:
    results[0].GetContentFile("/content/my_file.csv")
    print("Downloaded:", results[0]["title"])
```

---

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `MessageError: credential propagation was unsuccessful` | Using `google.colab.auth` which requires hosted runtime | Use PyDrive2 with `LocalWebserverAuth()` as shown above |
| `Error 400: redirect_uri_mismatch` | OAuth client type is not Desktop app | Recreate credentials as **Desktop app** in GCP Console |
| `AuthenticationError: Failed to start local web server` | Port 9001 not mapped or container not recreated | Run `docker compose down && docker compose up -d` |
| Connection reset on `http://localhost:9001` | PyDrive2 binding to `127.0.0.1` only | Pass `bind_addr="0.0.0.0"` to `LocalWebserverAuth()` |

---

## References
- [Google Colab - Local runtimes](https://research.google.com/colaboratory/local-runtimes.html)
- [PyDrive2 - Quickstart](https://docs.iterative.ai/PyDrive2/quickstart/)
- [Google Colab notebook - External data: Local Files, Drive, Sheets, and Cloud Storage](https://colab.research.google.com/notebooks/io.ipynb)
