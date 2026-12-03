# Plan-Smart – KI-gestützter Tagesassistent

Teamprojekt (Fachprojekt, TU Dortmund, WS 2025/26). Eine Web-App (PWA), die den Tag morgens plant und abends reflektiert. Ein **lokales LLM über Ollama** erstellt den Morgenplan aus Wetter, Stimmung und bisherigen Einträgen und schlägt Journal-Themen vor.

## Funktionen
- Registrierung/Login mit **JWT** (Access + Refresh Token)
- **Morgenplan** (`/morning/plan`): KI-Vorschlag auf Basis von Wetter (OpenWeatherMap) und Mustern aus der Historie
- **Abend-Reflexion** und **Journal** (CRUD, Stimmungs-Tracking, KI-Vorschläge)
- **Pattern-Service**: erkennt Muster in Stimmung/Einträgen für eine einfache Vorhersage
- **Scheduler**: erzeugt Morgenpläne und bereitet Abenddaten zeitgesteuert vor
- Verlauf und Einstellungen (Stadt, Benachrichtigungen)

## Architektur
```mermaid
flowchart LR
    U[Nutzer:in<br/>Browser / PWA] --> FE[Angular-Frontend<br/>Auth-Guard + JWT-Interceptor]
    FE -- REST / JSON + JWT --> API[Flask REST-API<br/>Blueprints]
    API --> SVC[Services<br/>AI · Weather · Pattern · Scheduler]
    API --> DB[(SQLite<br/>SQLAlchemy)]
    SVC --> LLM[Ollama<br/>gemma3:4b lokal]
    SVC --> W[OpenWeatherMap API]
    SVC --> DB
```

**Schichten im Backend**
- `routes/` – Blueprints: auth, morning, evening, today, journal, history, settings, scheduler
- `services/` – Geschäftslogik: KI-Prompts, Wetter, Mustererkennung, zeitgesteuerte Abläufe
- `models/` – SQLAlchemy-Modelle

**Datenmodell**
```mermaid
erDiagram
    USERS ||--|| USER_SETTINGS : hat
    USERS ||--o{ MORNING_SESSIONS : plant
    USERS ||--o{ EVENING_PROMPTS : reflektiert
    USERS ||--o{ JOURNAL_ENTRIES : schreibt
    TOKEN_BLOCKLIST
```

## Starten
```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # Schlüssel eintragen
ollama pull gemma3:4b
python run.py

# Frontend
cd frontend
npm install
ng serve
```

## Mein Beitrag (Tarek)
Schwerpunkt **Datenbank**:
- Datenbankschema und SQLAlchemy-Modelle (SQLite), CRUD-Operationen
- Datenmigrationen (z. B. `migrate_moods.py`)
- Außerdem: Vorhersagefunktion fertiggestellt, Frontend-Fixes, finaler Merge (PR #3)

## Team
Oleh Sobol · Cleo Djousse · Sultan Suleyman · Tarek Alsaleh
