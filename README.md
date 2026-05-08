# PulseSync AI

PulseSync AI is a production-style demo for an **AI Emotion Detection & Mood-Based Music Recommendation System**. It combines a futuristic single-page frontend with a Flask API that returns mock multi-emotion blends, mood messages, activity suggestions, therapy tips, and YouTube music recommendations.

## Highlights

- Premium dark UI with neon gradients, glassmorphism, animated hero visuals, and responsive layout
- Live browser camera and microphone session with real media permissions
- Full 14-emotion confidence display and AI-generated final mood naming
- Real YouTube Data API integration with cached fallback search behavior
- Language-aware YouTube and YouTube Music discovery for English, Hindi, Telugu, Tamil, and Kannada
- Dynamic theme changes based on detected emotion
- Emotion history tracking with `localStorage`
- Mood analytics dashboard with a simple chart
- Emotion-aware AI chatbot responses
- Daily check-in and mood streak tracking
- Dockerized Nginx frontend and Flask backend

## Project Structure

```text
project/
├── .env.example
├── Dockerfile
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── nginx.conf
├── docker/
│   ├── nginx.single.conf
│   └── supervisord.conf
├── backend/
│   ├── app.py
│   └── requirements.txt
├── docker-compose.yml
├── frontend.Dockerfile
├── backend.Dockerfile
└── README.md
```

## Run With Docker

### Single Image

Build the whole project as one image:

```bash
docker build -t pulsesync-ai .
```

Run it:

```bash
docker run --rm -p 8080:8080 --env-file .env pulsesync-ai
```

This image serves the frontend with Nginx on port `8080` and proxies API requests to the Flask app running inside the same container.

Single-image URLs:

- Frontend: [http://localhost:8080](http://localhost:8080)
- API: [http://localhost:8080/predict-emotion?emotion=happy&language=telugu&mode=hybrid&live=1](http://localhost:8080/predict-emotion?emotion=happy&language=telugu&mode=hybrid&live=1)
- Health check: [http://localhost:8080/health](http://localhost:8080/health)

### Docker Compose

1. Copy `.env.example` to `.env`
2. Put your YouTube Data API key in `YOUTUBE_API_KEY`
3. Start the stack

Example `.env`:

```bash
YOUTUBE_API_KEY=your_youtube_data_api_key_here
YOUTUBE_MAX_RESULTS=5
```

From the project root:

```bash
docker-compose up --build
```

You can also use:

```bash
docker compose up --build
```

## Application URLs

- Frontend: [http://localhost:8080](http://localhost:8080)
- Backend API: [http://localhost:5001/predict-emotion?emotion=happy&language=telugu&mode=hybrid&live=1](http://localhost:5001/predict-emotion?emotion=happy&language=telugu&mode=hybrid&live=1)
- Health check: [http://localhost:5001/health](http://localhost:5001/health)

## API Contract

### `GET /predict-emotion?emotion=happy&language=tamil&mode=hybrid&live=1`

Example response:

```json
{
  "emotion": "Happy",
  "language": "tamil",
  "language_label": "Tamil",
  "youtube_source": "youtube_data_api",
  "confidence": {
    "happy": 18,
    "romantic": 14,
    "love": 13,
    "calm": 10,
    "focused": 8,
    "neutral": 7,
    "surprise": 6,
    "sad": 5,
    "fear": 4,
    "angry": 4,
    "excited": 4,
    "stressed": 3,
    "bored": 2,
    "disgust": 2
  },
  "final_mood": "Warm Glow",
  "message": "Live camera + audio mode is active.",
  "playlist_name": "Kollywood Warm Glow Mix",
  "songs": [
    {
      "title": "Real YouTube result title",
      "artist": "Real YouTube channel title",
      "query": "Tamil happy romantic songs music",
      "url": "https://www.youtube.com/watch?v=...",
      "music_url": "https://music.youtube.com/watch?v=...",
      "embed_url": "https://www.youtube.com/embed/..."
    }
  ],
  "activities": ["Call a friend", "Take a walk in open air"],
  "quotes": ["Joy grows faster when you give it somewhere to land."],
  "meditation_tip": "Smile softly, lengthen your exhale, and let the music keep your energy grounded."
}
```

## Local Development

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

### Frontend

Serve the `frontend/` directory with any static file server, or use the Docker flow for the same Nginx setup used in production.

## Notes

- The AI behavior is simulated for demo purposes; no real ML model is loaded.
- When `YOUTUBE_API_KEY` is present, the backend fetches real videos from the YouTube Data API `search.list` endpoint and caches results by mood-language combination.
- If the API key is missing or the request fails, the app falls back to YouTube discovery search cards so the UI still works.
- Camera and microphone access are real browser features used to drive the live demo experience.
- The frontend calls `/predict-emotion` through Nginx, so the browser can talk to the API without CORS issues on port `8080`.
- CORS is also enabled on Flask so direct calls to port `5001` work during testing.
# PulseSync-AI
