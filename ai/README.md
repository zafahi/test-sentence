# AI — LUMEN backend services

Satu folder untuk menjalankan **dua service** sekaligus:

| Service | Folder | Port | Fungsi |
|---------|--------|------|--------|
| **Chat** | `chat/` | 5001 | Asisten Groq (`/api/chat`, `/api/check-semantic`) |
| **Grammar** | `grammar/` | 5002 | Grammar & writing score TensorFlow (`/check-grammar`) |

## Setup (sekali)

```bash
cd ai
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r grammar/requirements.txt
pip install -r chat/requirements.txt
```

Chat butuh `.env` di `chat/`:

```env
GROQ_API_KEY=your_key_here
```

Grammar butuh model terlatih (sekali):

```bash
cd grammar
python -m src.train
cd ..
```

Dataset tim DS: taruh CSV di `grammar/data/cola/` dan `grammar/data/jfleg/` (lihat `grammar/data/README.md`).

## Jalankan keduanya

```bash
cd ai
chmod +x start.sh
./start.sh
```

Atau manual di dua terminal:

```bash
# Terminal 1 — grammar
cd ai/grammar && uvicorn api.main:app --host 0.0.0.0 --port 5002

# Terminal 2 — chat
cd ai/chat && python app.py
```

## Frontend

- Help chat → `http://localhost:5001`
- Lesson grammar → `http://localhost:5002` (opsional: `VITE_GRAMMAR_API_URL` di `.env` root)
