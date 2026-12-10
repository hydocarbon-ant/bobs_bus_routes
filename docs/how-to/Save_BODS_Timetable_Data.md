# How to save BODS timetable data with the API

## What you need

- VS Code
- Python
- Access to Azure Key Vault
- A BODS dataset ID
- The project package environment

The project will retrieve timetable data through the BODS API. It will not copy or save data by opening the BODS web page or clicking a browser download.

The BODS dataset endpoint is:

```text
https://data.bus-data.dft.gov.uk/api/v1/dataset/[DATASET_ID]/?api_key=[API_KEY]
```

The API reference is [BODS API Reference](https://data.bus-data.dft.gov.uk/guidance/requirements/?section=apireference).

## 1. Store the API key in Azure Key Vault

Do not put the real API key in source code, notebooks, environment files, terminal history, screenshots, or Git.

Store the key as a secret in Azure Key Vault:

- Vault name: the approved project key vault
- Secret name: `BODS-API-KEY`

The Azure identity running the Python download must be allowed to read this secret.

## 2. Install the Python packages

Install the packages in the project Python environment:

```console
python -m pip install requests azure-identity azure-keyvault-secrets
```

## 3. Retrieve the key and download the dataset

Use `DefaultAzureCredential` to sign in with an Azure identity already approved for the project.

```python
from datetime import datetime, timezone
import json
from pathlib import Path

import requests
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient


KEY_VAULT_URL = "https://YOUR_KEY_VAULT_NAME.vault.azure.net/"
SECRET_NAME = "BODS-API-KEY"
DATASET_ID = "YOUR_DATASET_ID"

credential = DefaultAzureCredential()
secret_client = SecretClient(
    vault_url=KEY_VAULT_URL,
    credential=credential,
)

api_key = secret_client.get_secret(SECRET_NAME).value

download_url = (
    f"https://data.bus-data.dft.gov.uk/api/v1/dataset/{DATASET_ID}/"
)
download_time = datetime.now(timezone.utc)
date_stamp = download_time.strftime("%Y-%m-%d")
landing_folder = Path("data/raw/bods")
landing_folder.mkdir(parents=True, exist_ok=True)

response = requests.get(
    download_url,
    params={"api_key": api_key},
    timeout=60,
)
response.raise_for_status()

json_data = response.json()
download_path = landing_folder / (
    f"dataset-{DATASET_ID}-{date_stamp}.json"
)
download_path.write_text(
    json.dumps(json_data, indent=2, ensure_ascii=False),
    encoding="utf-8",
)

api_key = None
credential.close()
```

The key is read from Key Vault, sent only to the BODS dataset endpoint as the `api_key` parameter, and then cleared from the Python variable.

Do not log the full BODS URL because it contains the API key.

## 4. Confirm the downloaded JSON

Load the saved file as JSON and confirm that it contains data:

```python
import json
from pathlib import Path


download_path = Path(
    "data/raw/bods/dataset-YOUR_DATASET_ID-2026-12-10.json"
)

json_data = json.loads(download_path.read_text(encoding="utf-8"))
if json_data is None:
    raise RuntimeError("The BODS JSON download contains no data.")
```

Do not save the response as text before parsing it. Use `response.json()` to confirm that the response is JSON, then write it in readable format with `json.dumps()`. Do not save or parse an HTML sign-in or error page as timetable data.

## 5. Record the download details

For each API download, save:

- the dataset ID
- the BODS dataset endpoint
- the download date and time
- the file size
- the SHA-256 fingerprint
- the downloaded file name

The dataset endpoint in the run record must omit the `api_key` value.

Create a SHA-256 fingerprint in Python:

```python
import hashlib
from pathlib import Path


download_path = Path(
    "data/raw/bods/dataset-YOUR_DATASET_ID-2026-12-10.json"
)

sha256 = hashlib.sha256()
with download_path.open("rb") as download_file:
    for block in iter(lambda: download_file.read(1024 * 1024), b""):
        sha256.update(block)

print(f"File: {download_path.name}")
print(f"Size: {download_path.stat().st_size} bytes")
print(f"SHA-256: {sha256.hexdigest()}")
```

## 6. Check the downloaded data

Before keeping or processing a download:

- confirm the file is not empty
- confirm the file is valid JSON
- confirm the JSON contains Devon Stagecoach timetable data
- record the dataset ID and SHA-256 fingerprint

Do not overwrite an earlier API download. Keep dated copies so we know which timetable data was used.
