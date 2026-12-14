# Social Media Checker API

[![RapidAPI Badge](https://img.shields.io/badge/Available%20on-RapidAPI-black?style=for-the-badge&logo=rapidapi)](https://rapidapi.com/osint-org-osint-org-default/api/social-media-scanner1)

A multi-platform API for verifying social media account existence by username, email, or phone number across Facebook, Instagram, X (Twitter), Snapchat, and Google.

## Getting Started

Subscribe to the API through [RapidAPI](https://rapidapi.com/osint-org-osint-org-default/api/social-media-scanner1) and set your credentials as environment variables. Do not commit API keys.

```bash
export RAPIDAPI_KEY="YOUR_RAPIDAPI_KEY"
export RAPIDAPI_HOST="social-media-scanner1.p.rapidapi.com"
```

The API base URL is:

```text
https://social-media-scanner1.p.rapidapi.com
```

## API Endpoints

### Single Account Check

```text
POST /check
```

```bash
curl --request POST \
  --url "https://${RAPIDAPI_HOST}/check" \
  --header "X-RapidAPI-Host: ${RAPIDAPI_HOST}" \
  --header "X-RapidAPI-Key: ${RAPIDAPI_KEY}" \
  --header "Content-Type: application/json" \
  --data '{
    "input": "test@example.com",
    "programs": ["facebook", "x", "google"]
  }'
```

### Bulk Account Check

```text
POST /check_bulk
```

```bash
curl --request POST \
  --url "https://${RAPIDAPI_HOST}/check_bulk" \
  --header "X-RapidAPI-Host: ${RAPIDAPI_HOST}" \
  --header "X-RapidAPI-Key: ${RAPIDAPI_KEY}" \
  --header "Content-Type: application/json" \
  --data '{
    "input": ["test@example.com", "username123", "+19295551234"],
    "programs": ["instagram", "snapchat"]
  }'
```

## Python Example

```python
import os

import requests

url = f"https://{os.environ['RAPIDAPI_HOST']}/check_bulk"
payload = {
    "input": ["test@example.com", "username123", "+19295551234"],
    "programs": ["instagram", "snapchat"],
}
headers = {
    "X-RapidAPI-Key": os.environ["RAPIDAPI_KEY"],
    "X-RapidAPI-Host": os.environ["RAPIDAPI_HOST"],
    "Content-Type": "application/json",
}

response = requests.post(url, json=payload, headers=headers, timeout=30)
response.raise_for_status()
print(response.json())
```

## Response Format

### Single Check

```json
{
  "facebook": {"live": true},
  "x": {"live": true},
  "google": {"live": false}
}
```

### Bulk Check

```json
[
  {
    "identifier": "test@example.com",
    "results": {
      "facebook": {"live": true},
      "snapchat": {"live": true},
      "instagram": {"live": true}
    }
  }
]
```

## Requirements

- Minimum input length: 3 characters.
- Bulk requests are limited to 10 items per call.
- Valid input types are email addresses, usernames, and phone numbers.
- Platform values are case-sensitive: `facebook`, `instagram`, `snapchat`, `x`, and `google`.
- Omit `programs` to check all supported platforms.

## Pricing

Flexible plans are available through [RapidAPI](https://rapidapi.com/osint-org-osint-org-default/api/social-media-scanner1/pricing).

## Support

For technical issues or enterprise inquiries, email <info@osinttrace.com>.

## Legal Compliance

This API is intended for legitimate use cases only. Users are responsible for complying with platform terms and applicable privacy laws such as GDPR and CCPA, and for obtaining proper consent before processing personal data.

This project is not affiliated with or endorsed by any social media platform.
