# TikTok Captcha Solver API Documentation

## Overview
Analysis of the tiktok-captcha-solver library (https://github.com/gbiz123/tiktok-captcha-solver)

This library uses the **SadCaptcha API** (https://www.sadcaptcha.com/api/v1) to solve TikTok and Douyin captchas. It supports 4 different captcha types: Rotate, Puzzle, Shapes, and Icon.

## API Endpoints

Base URL: `https://www.sadcaptcha.com/api/v1/`

Authentication: API key passed as query parameter `?licenseKey=YOUR_API_KEY`

### 1. Rotate Captcha

**Endpoint**: `POST https://www.sadcaptcha.com/api/v1/rotate?licenseKey={API_KEY}`

**Request Payload**:
```json
{
  "outerImageB64": "base64_encoded_outer_image",
  "innerImageB64": "base64_encoded_inner_image"
}
```

**Response Payload**:
```json
{
  "angle": 180
}
```

**Response Fields**:
- `angle` (integer): The rotation angle in degrees (0-360)

---

### 2. Puzzle Captcha

**Endpoint**: `POST https://www.sadcaptcha.com/api/v1/puzzle?licenseKey={API_KEY}`

**Request Payload**:
```json
{
  "puzzleImageB64": "base64_encoded_puzzle_image",
  "pieceImageB64": "base64_encoded_piece_image"
}
```

**Response Payload**:
```json
{
  "slideXProportion": 0.75
}
```

**Response Fields**:
- `slideXProportion` (float): The proportional X position to slide the puzzle piece (0.0-1.0)

---

### 3. Shapes Captcha

**Endpoint**: `POST https://www.sadcaptcha.com/api/v1/shapes?licenseKey={API_KEY}`

**Request Payload**:
```json
{
  "imageB64": "base64_encoded_shapes_image"
}
```

**Response Payload**:
```json
{
  "pointOneProportionX": 0.25,
  "pointOneProportionY": 0.50,
  "pointTwoProportionX": 0.75,
  "pointTwoProportionY": 0.50
}
```

**Response Fields**:
- `pointOneProportionX` (float): X coordinate of first point (0.0-1.0)
- `pointOneProportionY` (float): Y coordinate of first point (0.0-1.0)
- `pointTwoProportionX` (float): X coordinate of second point (0.0-1.0)
- `pointTwoProportionY` (float): Y coordinate of second point (0.0-1.0)

---

### 4. Icon Captcha

**Endpoint**: `POST https://www.sadcaptcha.com/api/v1/icon?licenseKey={API_KEY}`

**Request Payload**:
```json
{
  "challenge": "Which of these objects has a brim?",
  "imageB64": "base64_encoded_icon_image"
}
```

**Response Payload**:
```json
{
  "proportionalPoints": [
    {
      "proportionX": 0.33,
      "proportionY": 0.25
    },
    {
      "proportionX": 0.66,
      "proportionY": 0.75
    }
  ]
}
```

**Response Fields**:
- `proportionalPoints` (array): Array of point objects to click
  - `proportionX` (float): X coordinate (0.0-1.0)
  - `proportionY` (float): Y coordinate (0.0-1.0)

---

## Key Implementation Details

1. **Authentication**: API key is passed via query parameter in the URL
2. **HTTP Method**: All requests use POST
3. **Content-Type**: `application/json`
4. **Image Format**: All images must be base64-encoded strings
5. **Coordinates**: All position values are **proportional** (0.0 to 1.0), not absolute pixels
6. **Library Used**: Python `requests` library for HTTP calls

## Python Client Usage Example

```python
from tiktok_captcha_solver import ApiClient

api_key = "YOUR_API_KEY_HERE"
client = ApiClient(api_key)

# Rotate Captcha
res = client.rotate("base64_outer_image", "base64_inner_image")
print(res.angle)  # Returns: 180 (example)

# Puzzle Captcha
res = client.puzzle("base64_puzzle_image", "base64_piece_image")
print(res.slide_x_proportion)  # Returns: 0.75 (example)

# Shapes Captcha
res = client.shapes("base64_shapes_image")
print(res.point_one_proportion_x, res.point_one_proportion_y)
print(res.point_two_proportion_x, res.point_two_proportion_y)

# Icon Captcha
res = client.icon("Which object has a brim?", "base64_icon_image")
for point in res.proportional_points:
    print(point.proportion_x, point.proportion_y)
```

## Direct API Usage (without Python client)

```python
import requests
import base64

API_KEY = "YOUR_API_KEY_HERE"
BASE_URL = "https://www.sadcaptcha.com/api/v1"

# Example: Puzzle Captcha
with open('puzzle.png', 'rb') as f:
    puzzle = base64.b64encode(f.read()).decode()
with open('piece.png', 'rb') as f:
    piece = base64.b64encode(f.read()).decode()

data = {
    'puzzleImageB64': puzzle,
    'pieceImageB64': piece
}

response = requests.post(
    f'{BASE_URL}/puzzle?licenseKey={API_KEY}',
    json=data
)

result = response.json()
slide_x_proportion = result.get('slideXProportion')
```

## Source Code References

- API Client Implementation: `src/tiktok_captcha_solver/api.py`
- Response Models: `src/tiktok_captcha_solver/models.py`
- Test Examples: `src/tiktok_captcha_solver/tests/test_api.py`

## Analysis Date

Generated: 2025-12-15
Repository: https://github.com/gbiz123/tiktok-captcha-solver
