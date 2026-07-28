# API Documentation

## Overview
Comprehensive API reference for the Inference Service — a single service behind the API Gateway exposing every language-AI task: NMT, ASR, TTS, NER, OCR, transliteration, language & audio-language detection, speaker & language diarization, and an OpenAI-compatible LLM chat API.

> **Note:** `serviceId` in the examples is a placeholder. Real values are the **published service IDs** from the platform's service catalog — fetch them from `GET /api/v1/services` on the platform-core service. Only published services can be used for inference.

## Base URLs
All API calls go through the API Gateway. ASR, TTS, and NMT are task types served by one Inference Service behind the gateway. Endpoint paths are identical on local and hosted deployments; only the host changes (the gateway config differs: nginx locally, APISIX on infra).

- **API Gateway** (use this): `http://localhost:8080` (local) / `https://YOUR-GATEWAY-HOST` (hosted)
- **Inference Service**: `http://localhost:8090` (direct access, local dev only; serves ASR, TTS, NMT and other tasks)

## Authentication
**API Key Authentication**: All endpoints require API key in Authorization header.

**Header Format**:
```
Authorization: Bearer YOUR_API_KEY
```

**Rate Limits**:
- 60 requests per minute per API key
- 1000 requests per hour per API key
- 10000 requests per day per API key

## ASR Service API

### POST /api/v1/asr/inference
**Description**: Convert speech to text (batch inference)

**Request Body**:
```json
{
  "audio": [
    {"audioContent": "base64_encoded_audio_data"}
  ],
  "config": {
    "language": {"sourceLanguage": "en"},
    "serviceId": "<published-service-id>",
    "audioFormat": "wav",
    "samplingRate": 16000
  }
}
```

**Response** (200 OK):
```json
{
  "output": [
    {"source": "Hello, this is a test transcription."}
  ]
}
```

**Error Responses**:
- 401: Invalid or missing API key
- 422: Invalid audio format or configuration
- 429: Rate limit exceeded
- 503: Service unavailable

#### GET /api/v1/asr/models
**Description**: List available ASR models

**Response** (200 OK):
```json
{
  "models": [
    {
      "model_id": "<model-id>",
      "languages": ["en"],
      "description": "English ASR model"
    }
  ]
}
```

#### WebSocket /socket.io/asr
**Description**: Real-time speech-to-text streaming

**Connection Parameters**:
- `serviceId`: ASR model identifier (required)
- `language`: Language code (required)
- `samplingRate`: Audio sample rate in Hz (required)
- `apiKey`: API key for authentication (optional)

**Events**:
- Client → Server: `start`, `data`, `disconnect`
- Server → Client: `ready`, `response`, `error`, `terminate`

**Example** (Python):
```python
import socketio
sio = socketio.Client()
sio.connect('https://YOUR-GATEWAY-HOST/socket.io/asr?serviceId=<published-service-id>&language=en&samplingRate=16000&apiKey=YOUR_API_KEY')
sio.emit('start')
sio.emit('data', {'audioData': audio_bytes, 'isSpeaking': True, 'disconnectStream': False})
```

## TTS Service API

### POST /api/v1/tts/inference
**Description**: Convert text to speech (batch inference)

**Request Body**:
```json
{
  "input": [
    {"source": "Hello world"}
  ],
  "config": {
    "language": {"sourceLanguage": "en"},
    "serviceId": "<published-service-id>",
    "gender": "female",
    "audioFormat": "wav",
    "samplingRate": 22050
  }
}
```

**Response** (200 OK):
```json
{
  "audio": [
    {"audioContent": "base64_encoded_audio_data"}
  ],
  "config": {
    "audioFormat": "wav",
    "samplingRate": 22050,
    "audioDuration": 3.5
  }
}
```

#### GET /api/v1/tts/voices
**Description**: List available TTS voices

**Query Parameters**:
- `language`: Filter by language code (optional)
- `gender`: Filter by gender (male/female) (optional)

**Response** (200 OK):
```json
{
  "voices": [
    {
      "voice_id": "<voice-id>",
      "name": "Dravidian Female Voice",
      "gender": "female",
      "languages": ["kn", "ml", "ta", "te"],
      "model_id": "<model-id>"
    }
  ],
  "total": 6,
  "filtered": 2
}
```

#### WebSocket /socket.io/tts
**Description**: Real-time text-to-speech streaming

**Connection Parameters**:
- `serviceId`: TTS model identifier (required)
- `voice_id`: Voice identifier (required)
- `language`: Language code (required)
- `gender`: Voice gender (required)
- `audioFormat`: Output format (optional, default: wav)
- `apiKey`: API key for authentication (optional)

**Events**:
- Client → Server: `start`, `data`, `disconnect`
- Server → Client: `ready`, `response`, `error`, `terminate`

## NMT Service API

### POST /api/v1/nmt/inference
**Description**: Translate text between languages (batch inference, max 90 texts)

**Request Body**:
```json
{
  "input": [
    {"source": "Hello world"}
  ],
  "config": {
    "language": {
      "sourceLanguage": "en",
      "targetLanguage": "hi"
    },
    "serviceId": "<published-service-id>"
  }
}
```

**Response** (200 OK):
```json
{
  "output": [
    {
      "source": "Hello world",
      "target": "नमस्ते दुनिया"
    }
  ]
}
```

#### GET /api/v1/nmt/models
**Description**: List available NMT models and language pairs

**Response** (200 OK):
```json
{
  "models": [
    {
      "model_id": "<model-id>",
      "language_pairs": [
        {"source": "en", "target": "hi"},
        {"source": "hi", "target": "en"}
      ],
      "description": "IndicTrans2 model supporting all Indian languages"
    }
  ]
}
```

## LLM Service API (OpenAI-compatible)

The LLM endpoints follow the **OpenAI API spec**. Unlike the ASR/TTS/NMT tasks — which take a `serviceId` inside `config` — LLM requests carry the **`model`** field, and that value **is** the service identifier (the published service name/ID registered in the service catalog). There is no separate `serviceId` for LLM.

The Inference Service resolves the upstream backend from the `model` value, replaces it with the real upstream model name before forwarding, and enforces tier entitlement (via the `X-Tier-ID` supplied by the gateway) against the service's assigned tiers.

### POST /api/v1/chat/completions
**Description**: OpenAI-compatible chat completions.

**Request Body**:
```json
{
  "model": "<published-service-id>",
  "messages": [
    {"role": "user", "content": "Hello!"}
  ],
  "stream": false
}
```

**Response** (200 OK): the upstream OpenAI-compatible response, passed through unchanged, e.g.:
```json
{
  "choices": [
    {"message": {"role": "assistant", "content": "Hello! How can I help?"}}
  ],
  "model": "<upstream-model-name>",
  "usage": {"prompt_tokens": 9, "completion_tokens": 12, "total_tokens": 21}
}
```

> Billing uses `usage.total_tokens` for LLM (input + output); the `model` value resolves the service for pay-per-use metering.

**Error Responses**:
- 401: Invalid or missing API key
- 403: Service not available for your tier/quota
- 404: `model` (service) not found or not published
- 502/503: Upstream LLM unavailable

### POST /api/v1/audio/transcriptions
**Description**: OpenAI-compatible speech-to-text (transcription in the same language as the audio). `multipart/form-data`.

**Form Fields**:
- `file`: audio file — flac/mp3/mp4/mpeg/mpga/m4a/ogg/wav/webm, max 25 MB (required)
- `model`: the published service identifier (required)
- `language`: ISO-639-1 source language code (optional)
- `prompt`: text to guide the model's style (optional)
- `response_format`: one of `json`, `text`, `srt`, `verbose_json`, `vtt` — default `json` (optional)
- `temperature`: sampling temperature 0.0–1.0 (optional)

**Response** (200 OK): OpenAI-shape body, passed through unchanged (JSON, or plain text when `response_format=text`).

### POST /api/v1/audio/translations
**Description**: OpenAI-compatible audio → English translation. `multipart/form-data`. Same fields as `/audio/transcriptions` except there is no `language` field (output is always English).

## Other Inference Tasks (NER, OCR, Transliteration, Detection, Diarization)

Beyond ASR, TTS, NMT, and LLM, the Inference Service exposes the **same request envelope** for every
remaining task type. All non-LLM tasks share one shape — an input array (keyed by modality) plus a
`config` carrying `serviceId` — and return `{ "output": [ ... ] }`. Call the unified
`POST /api/v1/inference` with `task_type`, or the per-task alias `POST /api/v1/{task}/inference`.
The current task list is served by `GET /api/v1/inference/tasks`, and the authoritative
request/response schema for each lives in Swagger (`/inference/docs`).

| Task | Alias endpoint | `task_type` | Input key | Notable output |
|---|---|---|---|---|
| NER | `/api/v1/ner/inference` | `NER` | `input[].source` (text) | `output[].nerPrediction` |
| OCR | `/api/v1/ocr/inference` | `OCR` | `image[].imageContent` (base64) | `output[].source` (extracted text) |
| Transliteration | `/api/v1/transliteration/inference` | `TRANSLITERATION` | `input[].source` (text) | `output[].target` |
| Language Detection | `/api/v1/language-detection/inference` | `LANGUAGE_DETECTION` | `input[].source` (text) | detected language per item |
| Audio Language Detection | `/api/v1/audio-lang-detection/inference` | `AUDIO_LANGUAGE_DETECTION` | `audio[].audioContent` (base64) | detected language per clip |
| Speaker Diarization | `/api/v1/speaker-diarization/inference` | `SPEAKER_DIARIZATION` | `audio[].audioContent` (base64) | speaker-segmented turns |
| Language Diarization | `/api/v1/language-diarization/inference` | `LANGUAGE_DIARIZATION` | `audio[].audioContent` (base64) | language-segmented turns |

**Example (NER):**
```json
POST /api/v1/ner/inference
{
  "input": [{"source": "Barack Obama visited Delhi."}],
  "config": {
    "serviceId": "<published-service-id>",
    "language": {"sourceLanguage": "en"}
  }
}
```

Text tasks use `input[].source`; image tasks (OCR) use `image[].imageContent`; audio tasks use
`audio[].audioContent` — otherwise the envelope (`config.serviceId`, `config.language`) is identical
to the ASR/TTS/NMT examples above.

## Interactive API Documentation

The platform is three FastAPI services, each auto-serving a live OpenAPI 3.x spec and interactive
docs at runtime (no static spec files to maintain): **Swagger UI** at `/docs`, **ReDoc** at
`/redoc`. On a hosted deployment these are exposed through the gateway under a per-service prefix;
locally each service serves them directly on its own port.

| Service | Swagger UI — Hosted | Swagger UI — Local |
|---|---|---|
| Auth | https://YOUR-GATEWAY-HOST/auth/docs | http://localhost:8081/docs |
| Platform Core | https://YOUR-GATEWAY-HOST/platform-core/docs | http://localhost:8095/docs |
| Inference | https://YOUR-GATEWAY-HOST/inference/docs | http://localhost:8090/docs |

ReDoc is available at the same URLs with `/redoc` in place of `/docs`.

## OpenAPI Specifications

Raw OpenAPI 3.x JSON per service:

| Service | Spec — Hosted | Spec — Local |
|---|---|---|
| Auth | https://YOUR-GATEWAY-HOST/auth/openapi.json | http://localhost:8081/openapi.json |
| Platform Core | https://YOUR-GATEWAY-HOST/platform-core/openapi.json | http://localhost:8095/openapi.json |
| Inference | https://YOUR-GATEWAY-HOST/inference/openapi.json | http://localhost:8090/openapi.json |

All inference tasks (NMT, ASR, TTS, NER, OCR, transliteration, language/audio-language detection,
speaker/language diarization) live under the **Inference** service: unified `POST /api/v1/inference`
(routed by `task_type`) with per-task aliases (e.g. `/api/v1/nmt/inference`), LLM chat at
`POST /api/v1/chat/completions`, and the live task list at `GET /api/v1/inference/tasks`.

## Error Response Format

All services return consistent error responses:
```json
{
  "detail": {
    "message": "Error description",
    "code": "ERROR_CODE",
    "timestamp": 1234567890.123
  }
}
```

**Common Error Codes**:
- `AUTHENTICATION_ERROR` (401): Invalid or missing API key
- `AUTHORIZATION_ERROR` (403): Insufficient permissions
- `RATE_LIMIT_EXCEEDED` (429): Too many requests
- `VALIDATION_ERROR` (422): Invalid request payload
- `INTERNAL_ERROR` (500): Server error

## Supported Languages

Language support is **per model/service** — each registered service declares the languages it
handles (its `languages` field), so there is no single set supported by *every* service. What the
platform **registry accepts** is defined by `SupportedLanguagesEnum`: English plus Indic languages
(the ULCA code list), with `mixed`/`unknown`; any non-Indic code (fr, de, zh, …) is rejected at
model create/update (AI4IDS-2478).

Scheduled (8th Schedule) languages accepted: Assamese (as), Bengali (bn), Bodo (brx), Dogri (doi),
Gujarati (gu), Hindi (hi), Kannada (kn), Kashmiri (ks), Konkani (kok), Maithili (mai),
Malayalam (ml), Manipuri (mni), Marathi (mr), Nepali (ne), Odia (or), Punjabi (pa), Sanskrit (sa),
Santali (sat), Sindhi (sd), Tamil (ta), Telugu (te), Urdu (ur) — plus **English (en)** and further
Indic languages (e.g. Bhojpuri, Awadhi, Magahi, Marwari, Tulu, Khasi, Garo, Mizo).

For exactly which languages a given service supports, check that service's `languages` field in the
service catalog.
