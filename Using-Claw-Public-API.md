## Line Rating Forecast API Documentation

This guide explains how to use the Line Rating Forecast API to retrieve forecasted line ratings and weather data. 

The documentation is designed to provide useful examples for a user who is familiar with Python and who wants to create a simple integration to explore the API, for professional use, we recommend to generate integration from the Open API spec (details at the end of the guide)

## Overview

The API offers four main endpoints:

- **Lines**: List all power lines, optionally filtered by status.
- **Line Rating Forecasts**: Get forecasted ratings for a specific power line up to 10 days ahead.
- **Weather Sites**: List all available sites with their details.
- **Weather Forecasts**: Retrieve weather forecasts for specific sites.

You’ll need an **ID Token** for authentication. Contact GridRaven to obtain one.

## Base URLs

- Test: `https://dev-claw.gridraven.com/api/public`
- Production: `https://claw.gridraven.com/api/public`

## Authentication

Uses Google json auth key. Example in Python:

```python
from google.oauth2 import service_account
from google.auth.transport.requests import AuthorizedSession

# Key from variable
creds = service_account.IDTokenCredentials.from_service_account_info(
						AUTH_KEY, target_audience=CLAW_URL)

# or Key from file
creds = service_account.IDTokenCredentials.from_service_account_file(
            AUTH_KEY_FULL_PATH, target_audience=CLAW_URL)

# Create an authorized session that automatically handles token refresh
# This object should be re-used
session = AuthorizedSession(creds)

```

## Endpoints

### 1. Get All Lines

**Endpoint**: `/lines`

**Method**: GET

**Description**: Lists all lines, optionally filtered by status.

**Parameters**:

- `status` (optional, query): Filter by line status (`active`, `inactive`, `draft`).

**Example Request**:

```python
url = "https://claw.gridraven.com/api/public/lines?status=active"

response = session.get(url)

if response.status_code == 200:
    print(response.json())
else:
    print(f"Error: {response.json()['message']}")

```

**Example Response**:

```json
{
  "status_code": 200,
  "lines": [
    {
      "id": "eb8647ac-0aec-42c5-b1f5-0fc39fc864a9",
      "external_id": "L007",
      "name": "Line from A to B",
      "status": "active"
    }
  ]
}

```

### Error Handling

Errors return a JSON object with:

- `status_code`: HTTP status (e.g., 400, 404).
- `code`: Machine-readable error code (e.g., "NOT_FOUND").
- `message`: Human-readable error message.

**Example Error**:

```json
{
  "status_code": 404,
  "code": "NOT_FOUND",
  "message": "Line '12345ABC' not found"
}

```

### 2. Get Line Rating Forecast

**Endpoint**: `/lines/{line_id}/rating-forecasts`

**Method**: GET

**Description**: Retrieves the latest forecast for a specific power line, including dynamic line ratings (DLR), ambient adjusted ratings (AAR), and seasonal ratings (SR).

**Parameters**:

- `line_id` (required, in path): The ID of the line (e.g., "eb8647ac-0aec-42c5-b1f5-0fc39fc864a9").

**Example Request**:

```python
line_id = "eb8647ac-0aec-42c5-b1f5-0fc39fc864a9"
url = f"https://claw.gridraven.com/api/public/lines/{line_id}/rating-forecasts"

response = session.get(url)

if response.status_code == 200:
    print(response.json())
else:
    print(f"Error: {response.json()['message']}")

```

**Example Response**:

```json
{
  "status_code": 200,
  "line_id": "eb8647ac-0aec-42c5-b1f5-0fc39fc864a9",
  "line_name": "Main Transmission Line",
  "created_at": "2023-10-23T13:43:21Z",
  "reference_time": "2023-10-23T13:00:00Z",
  "scheme": "V1",
  "results": [
    {
      "valid_start": "2023-10-23T13:00:00Z",
      "valid_end": "2023-10-23T14:00:00Z",
      "step": 0,
      "duration": "PT1H",
      "ratings": {
        "mean_dlr": 150.1,
        "dlr": {"50": 150.1, "75": 200.2, "90": 250.2},
        "aar": 140.2,
        "sr": 100.1
      }
    }
  ]
}

```

**Errors**:

- `404`: Line not found.

### 3. Get All Weather Sites

**Endpoint**: `/sites`

**Method**: GET

**Description**: Lists all sites with their IDs, latitude, longitude, and status.

**Example Request**:

```python
url = "https://claw.gridraven.com/api/public/sites"

response = session.get(url)

if response.status_code == 200:
    print(response.json())
else:
    print(f"Error: {response.json()['message']}")

```

**Example Response**:

```json
{
  "status_code": 200,
  "items": [
    {
      "id": "-20.12345_-40.12345",
      "lat": -20.12345,
      "lon": -40.12345,
      "status": "active"
    }
  ]
}

```

### 4. Get Weather Forecasts

**Endpoint**: `/weather-forecasts`

**Method**: GET

**Description**: Retrieves weather forecasts for specific sites, including wind speed, direction, temperature, and solar irradiance. Requires at least one query parameter (`site_ids` or `all`).

**Parameters**:

- `site_ids` (optional, query): Comma-separated site IDs (e.g., "-20.12345_-40.12345,-21.12345_-41.12345").
- `all` (optional, query): Set to `true` to include all sites.
- `page` (optional, query): Page number (default: 1).
- `page_size` (optional, query): Items per page (default: 1000).

**Example Request**:

```python
url = "https://claw.gridraven.com/api/public/weather-forecasts?site_ids=-20.12345_-40.12345"

response = session.get(url)

if response.status_code == 200:
    print(response.json())
else:
    print(f"Error: {response.json()['message']}")

```

**Example Response**:

```json
{
  "status_code": 200,
  "page": 1,
  "pageSize": 1000,
  "totalItems": 1,
  "totalPages": 1,
  "items": [
    {
      "site_id": "-20.12345_-40.12345",
      "created_at": "2023-10-23T13:43:21Z",
      "reference_time": "2023-10-23T13:00:00Z",
      "scheme": "V1",
      "results": [
        {
          "valid_start": "2023-10-23T13:00:00Z",
          "valid_end": "2023-10-23T14:00:00Z",
          "step": 0,
          "duration": "PT1H",
          "ratings": {
            "wind_speed": 4.4,
            "wind_direction": 180.3,
            "temperature": 10.3,
            "solar_irradiance": 22.2,
            "confidence_intervals": {
              "50": {
                "l_wind_speed": 3.3,
                "u_wind_speed": 9.9,
                "l_wind_direction": 180.3,
                "r_wind_direction": 270.6
              }
            }
          }
        }
      ]
    }
  ]
}

```

**Errors**:

- `400`: Missing required query parameters.

## Tips for Beginners

- **Install Modules**: Run `pip install google-auth google-auth-oauthlib`.
- **Check Responses**: Always check `response.status_code` to handle errors.
- **Contact GridRaven**: Reach out for your ID Token to authenticate requests.

This API is straightforward to use with Python and provides valuable data for managing power lines and sites. Start with the example code above and explore the endpoints!

## Minimal Weather API Example

```python
# To install needed modules use:
# python -m pip install google-auth google-auth-oauthlib --user

from google.oauth2 import service_account
from google.auth.transport.requests import AuthorizedSession
import json

AUTH_KEY_PATH = r"claw-api.json"
CLAW_URL = "https://claw.gridraven.com"

creds = service_account.IDTokenCredentials.from_service_account_file(
            AUTH_KEY_PATH, target_audience=CLAW_URL)

session = AuthorizedSession(creds)

# Get list of available Sites
all_sites = session.get(f"{CLAW_URL}/api/public/sites").json()["items"]

# Single Site
site_id = all_sites[0]["id"]

# All Sites
#site_id = ",".join([site["id"] for site in all_sites]) # Comment this line in to get all sites

forecast = session.get(f"{CLAW_URL}/api/public/weather-forecasts?site_ids={site_id}")

if forecast.status_code == 200:
    print(json.dumps(forecast.json(), indent=4))
else:
    print(f"Error: {forecast.json()['detail']}")
```

## Full Example

This implementation can be used as follows

```python
# Get all Lines example
line_data = get_all_lines()

# Get Line Rating example
line_id = "L001"                                             # Single ID as string
line_id = ["L001", "L002"]                                   # Or list of ID-s
line_id = line_data.query("status == 'active'").id.to_list() # Or all "active" Lines
line_id = line_data.id.to_list()                             # Or all Lines

rates = get_line_rating(line_id)#, period_start="2025-05-13T10:00Z", period_end="2025-05-13T12:00Z")
print(rates[["line_external_id", "start", "end", 'ratings.dlr.50']])

# Get all Weather Sites
all_sites = get_all_weather_sites()

# Get Weather Forecast example
site_id = "ID1"                   # Single ID as string
site_id = ["ID1", "ID2", "ID3"]   # Or list of ID-s
site_id = all_sites.id.to_list()  # Or all available sites
forecast_data = get_weather_forecast(site_id)
```

Install needed python modules

```bash
python -m pip install pandas google-auth google-auth-oauthlib --user

# python -m pip: to make sure that correct python verions gets the modules
# --user: to not disturb system python modules, the modules will be installed per user
```

For it to work you need this code. Set Claw key and url below.

```python
import pandas
from google.oauth2 import service_account
from google.auth.transport.requests import AuthorizedSession
import json
import base64
import logging

logger = logging.getLogger(__name__)

CLAW_KEY = "use json_token_to_base64() to convert json token to base64 string and repalce this text with the generated key"
CLAW_URL = "https://claw.gridraven.com/api/public"

if CLAW_KEY:
    auth_key = json.loads(base64.b64decode(CLAW_KEY).decode("utf-8"))
    creds = service_account.IDTokenCredentials.from_service_account_info(auth_key, target_audience=CLAW_URL)

    # Create an authorized session that automatically handles token refresh
    session = AuthorizedSession(creds)

# Used to generate base64 token for CLAW_KEY
def json_token_to_base64():
    from pandas.io import clipboard
    json_token = clipboard.clipboard_get()
    base64_encoded = base64.b64encode(json_token.encode('utf-8')).decode('utf-8')
    clipboard.clipboard_set(base64_encoded)
    print(base64_encoded)

def get_all_lines():
  
    url = f"{CLAW_URL}/api/public/lines"

    response = session.get(url=url)

    if response.ok:
        return pandas.DataFrame(response.json()["lines"])
    else:
        return None

def get_line_rating(line_id_list, period_start=None, period_end=None):
  

    # If input is string, assume single line and convert to list
    if isinstance(line_id_list, str):
        line_id_list = [line_id_list]

    # Convert inputs to datetime if provided
    if period_start:
        period_start = pandas.to_datetime(period_start)
    if period_end:
        period_end = pandas.to_datetime(period_end)

    line_data_list = []

    for line_id in line_id_list:

        url = f"{CLAW_URL}/api/public/lines/{line_id}/rating-forecasts"
        response = session.get(url=url)

        if response.ok:
            raw_data = response.json()
            logger.debug(raw_data)

            data = pandas.json_normalize(raw_data["results"])
            data["line_id"] = raw_data["line_id"]
            data["line_name"] = raw_data["line_name"]
            data["line_external_id"] = raw_data["line_external_id"]
            data["created_at"] = raw_data["created_at"]

            line_data_list.append(data)

        else:
            logger.warning(f"Could not get rating for line: {line_id}")

    if not line_data_list:
        logger.error("No line data available")
        return None

    rates = pandas.concat(line_data_list, ignore_index=True)

    # Calculate end time
    rates["start"] = pandas.to_datetime(rates["valid_start"])
    rates["end"] = pandas.to_datetime(rates["valid_end"])

    # All periods that start after or at given time
    if period_start and not period_end:
        rates = rates[(rates['start'] >= period_start)]

    # All periods that end before given or at given time
    if period_end and not period_end:
        rates = rates[(rates['end'] <= period_end)]

    # All periods that overlap with given start and end
    if period_start and period_end:
        rates = rates[
            (rates['start'] < period_end) &  # Period starts before query ends
            (rates['end'] > period_start) # Period ends after query starts
            ]

    return rates

def get_all_weather_sites():
   
    url = f"{CLAW_URL}/api/public/sites"

    response = session.get(url=url)

    if response.ok:
        return pandas.DataFrame(response.json()["items"])
    else:
        return None

def get_weather_forecast(site_id_list:None|list|str=None):
   

    url = f"{CLAW_URL}/api/public/weather-forecasts"

    if isinstance(site_id_list, str):
        site_id_list = [site_id_list]

    if site_id_list:
        site_id_string = ",".join(site_id_list)

    current_page = 1
    total_pages = 1

    items_list = []

    while current_page <= total_pages:

        parameters = {}

        if site_id_list:
            parameters["site_ids"] = site_id_string
        else:
            parameters["page"] = current_page
            parameters["page_size"] = 100
            parameters["all"] = "true"

        logger.debug(f"Making query {parameters} to {url}")
        raw_data = session.get(url, params=parameters).json()

        current_page = int(raw_data["page"])
        total_pages = int(raw_data["totalPages"])

        if items := raw_data.get("items"):
            items_list.extend(items)

        current_page += 1

    logger.debug(f"Converting {len(items_list)} Items to dataframe")
    results_list = []

    for item in items_list:
        if results := item.get("results"):
            results_data = pandas.json_normalize(results)
            results_data["site_id"] = item.get("site_id")
            results_data["created_at"] = item.get("created_at")
            results_data["reference_time"] = item.get("reference_time")

            results_list.append(results_data)

    if results_list:
        data = pandas.concat(results_list)
        logger.debug(f"Converted {len(items_list)} Items to {len(data)} Results")
        return data

    else:
        logger.debug(f"No results for {site_id_list}")
        return None

if __name__ == "__main__":

    logging.basicConfig(level=logging.DEBUG, format="%(asctime)s.%(msecs)03d [%(levelname)s] %(name)s: %(message)s", datefmt="%Y-%m-%dT%H:%M:%S")
		
		# Get all Lines example
		line_data = get_all_lines()
		
		# Get Line Rating example
		line_id = "L001"                                             # Single ID as string
		line_id = ["L001", "L002"]                                   # Or list of ID-s
		line_id = line_data.query("status == 'active'").id.to_list() # Or all "active" Lines
		line_id = line_data.id.to_list()                             # Or all Lines
		
		rates = get_line_rating(line_id)#, period_start="2025-05-13T10:00Z", period_end="2025-05-13T12:00Z")
		print(rates[["line_external_id", "start", "end", 'ratings.dlr.50']])
		
		# Get all Weather Sites
		all_sites = get_all_weather_sites()
		
		# Get Weather Forecast example
		site_id = "ID1"                   # Single ID as string
		site_id = ["ID1", "ID2", "ID3"]   # Or list of ID-s
		site_id = all_sites.id.to_list()  # Or all available sites
		forecast_data = get_weather_forecast(site_id)

```

## OpenAPI Specification

[gridraven-public-api.yaml](Using%20Public%20API%2025455105210680039d58d0992dad7768/gridraven-public-api.yaml)

The OpenAPI Specifications provide a formal standard for describing HTTP APIs, allowing clients to inspect the endpoints and generate API clients using tools.

### Inspecting OpenAPI Endpoints using Swagger

The public api endpoints have an OpenAPI spec which can be used to inspect the endpoints using a Swagger editor: [https://editor.swagger.io/](https://editor.swagger.io/)

### Generating Python client from OpenAPI

Instead of writing your own client code with `requests` package, you can use `openapi-generator-cli` to generate the client library. This also creates the response domain objects in Python.

[uv](https://docs.astral.sh/uv/getting-started/installation/) is required in order for this script to work.

```jsx
#!/bin/bash
GEN_VERSION=7.10.0

# Generate Python client
PYTHON_CLIENT_DIR="claw_client"
rm -rf $PYTHON_CLIENT_DIR
mkdir -p $PYTHON_CLIENT_DIR

uvx openapi-generator-cli@"$GEN_VERSION" generate \
  -i ./gridraven-public-api.yaml \
  -g python \
  --global-property apis,supportingFiles,models,apiTests=false,modelTests=false \
  --additional-properties=packageName=claw_client,basePath=/api/public \
  -o $PYTHON_CLIENT_DIR
```
