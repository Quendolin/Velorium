# OpenClaw × n8n × Supabase: Kompletter Umsetzungsplan für YouTube-Videoanalyse und Skriptgenerierung

## 1. Executive Summary

Dieses Dokument beschreibt den kompletten Umsetzungsplan für ein System, das YouTube-Videos analysiert, deren dramaturgische, stilistische, rhetorische und lyrische Strukturen extrahiert und diese Informationen strukturiert in einer Supabase-Datenbank speichert.

Das Ziel ist nicht, fremde Videos zu kopieren. Das Ziel ist, abstrakte kreative Muster zu erkennen und wiederverwendbar zu machen. Später soll OpenClaw auf diese Muster zugreifen und neue, eigenständige Video-Skripte erzeugen können.

Das System besteht aus drei Hauptkomponenten:

1. **OpenClaw**  
   Verantwortlich für Analyse, Interpretation, Strukturabstraktion und spätere Skriptgenerierung.

2. **n8n**  
   Verantwortlich für Workflow-Orchestrierung, API-Aufrufe, Fehlerbehandlung, Datenaufbereitung und Speicherung.

3. **Supabase**  
   Verantwortlich für persistente Speicherung von Videos, Transkripten, Segmenten, Analysen, Strukturmustern, Stilprofilen, Embeddings, Generierungsjobs und Fehlerlogs.

Der Hauptablauf lautet:

```text
YouTube URL
  ↓
OpenClaw oder User sendet URL an n8n Webhook
  ↓
n8n validiert URL und extrahiert Video-ID
  ↓
n8n ruft Metadaten und Transkript ab
  ↓
n8n reinigt und segmentiert das Transkript
  ↓
OpenClaw analysiert das Video strukturiert
  ↓
n8n prüft das Analyseergebnis
  ↓
n8n speichert Daten in Supabase
  ↓
Später ruft OpenClaw passende Muster ab
  ↓
OpenClaw erzeugt neues, eigenständiges Skript
```

---

## 2. Ziel des Systems

Das System soll YouTube-Videos analysieren und daraus wiederverwendbare kreative Strukturmuster gewinnen.

### 2.1 Was extrahiert werden soll

Aus jedem Video sollen folgende Elemente erkannt werden:

- Hook-Struktur
- Einleitungsmuster
- dramaturgischer Aufbau
- Spannungsbogen
- Problem-Lösungs-Struktur
- Storytelling-Muster
- rhetorische Mittel
- lyrische und sprachliche Strukturen
- Satzrhythmus
- Tonalität
- Pacing
- emotionale Kurve
- CTA-Struktur
- visuelle Stilmittel, falls Videoframes oder Beschreibungen vorhanden sind
- wiederverwendbare Skriptformeln
- Muster, die für neue Skripte verwendet werden können

### 2.2 Was nicht gespeichert werden soll

Das System soll keine fremden Inhalte direkt kopieren. Es soll keine kompletten Skripte anderer Creator als Vorlage zum Nachahmen speichern.

Nicht gewünscht:

- direkte Kopien fremder Skripte
- exakte Formulierungen aus Videos
- Imitation eines bestimmten Creator-Stils
- Marken-, Personen- oder Kanal-Imitation
- unnötige personenbezogene Daten
- urheberrechtlich riskante Textübernahmen

Stattdessen sollen abstrakte Muster gespeichert werden.

Beispiel:

```text
Schlecht:
„In diesem Video zeige ich dir die drei geheimen Tricks, mit denen ich 10.000 Euro verdient habe.“

Gut:
Hook-Pattern:
„Starte mit einer konkreten Ergebnisbehauptung, kündige eine begrenzte Anzahl an Mechanismen an und öffne eine Wissenslücke.“
```

---

## 3. Systemrollen

## 3.1 OpenClaw

OpenClaw ist der Analyse- und Generierungsagent.

Aufgaben:

- YouTube-Analyseaufträge entgegennehmen
- Analyse-Prompts ausführen
- Transkripte interpretieren
- Dramaturgie extrahieren
- Stilmittel erkennen
- lyrische und sprachliche Strukturen erfassen
- abstrakte Muster erzeugen
- Stilprofile bilden
- neue Skripte auf Basis gespeicherter Strukturen generieren
- Originalität prüfen

OpenClaw soll immer zwischen folgenden Ebenen unterscheiden:

```text
1. Beobachtung: Was passiert im Video?
2. Funktion: Welche Wirkung hat dieses Element?
3. Abstraktion: Welches wiederverwendbare Muster steckt dahinter?
```

## 3.2 n8n

n8n ist die zentrale Automatisierungsschicht.

Aufgaben:

- Webhooks bereitstellen
- Requests validieren
- YouTube-URLs verarbeiten
- Video-IDs extrahieren
- Metadaten abrufen
- Transkripte abrufen
- Transkripte reinigen
- Transkripte segmentieren
- OpenClaw per REST-API aufrufen
- Antworten validieren
- Daten in Supabase speichern
- Embeddings erzeugen
- Fehler behandeln
- Status aktualisieren
- finale Antwort an OpenClaw oder User zurückgeben

## 3.3 Supabase

Supabase ist die Datenbank- und Speicherplattform.

Aufgaben:

- Projekte speichern
- Videos speichern
- Transkripte speichern
- Segmente speichern
- Analyseergebnisse speichern
- Strukturmuster speichern
- Stilprofile speichern
- Embeddings speichern
- Generierungsjobs speichern
- Qualitätsprüfungen speichern
- Fehlerlogs speichern

---

## 4. Zielarchitektur

## 4.1 Analyse-Workflow

```text
[OpenClaw/User]
    |
    v
[n8n Webhook: /video-ingest]
    |
    v
[Validate Input]
    |
    v
[Extract YouTube Video ID]
    |
    v
[Upsert Video in Supabase]
    |
    v
[Fetch YouTube Metadata]
    |
    v
[Fetch Transcript]
    |
    v
[Clean Transcript]
    |
    v
[Segment Transcript]
    |
    v
[Call OpenClaw Analysis]
    |
    v
[Validate Analysis JSON]
    |
    v
[Store Analysis in Supabase]
    |
    v
[Extract and Store Structure Patterns]
    |
    v
[Create Embeddings]
    |
    v
[Store Embeddings]
    |
    v
[Return Analysis Summary]
```

## 4.2 Skriptgenerierungs-Workflow

```text
[OpenClaw/User]
    |
    v
[n8n Webhook: /script-generate]
    |
    v
[Validate Generation Request]
    |
    v
[Search Matching Patterns in Supabase]
    |
    v
[Load Style Profiles]
    |
    v
[Build Generation Brief]
    |
    v
[Call OpenClaw Script Generator]
    |
    v
[Originality and Safety QA]
    |
    v
[Store Generation Job]
    |
    v
[Return Script]
```

---

## 5. Projektstruktur

Empfohlene Projektstruktur:

```text
/openclaw-youtube-intelligence
  README.md

  /docs
    workflow_architecture.md
    implementation_plan.md
    quality_rules.md
    data_model.md
    operating_manual.md

  /supabase
    schema.sql
    policies.sql
    functions.sql
    seed.sql

  /api
    api_contracts.md
    example_payloads.md

  /prompts
    transcript_segmentation_prompt.md
    video_analysis_prompt.md
    rhetorical_analysis_prompt.md
    lyrical_analysis_prompt.md
    visual_analysis_prompt.md
    pattern_extraction_prompt.md
    style_profile_prompt.md
    script_generation_prompt.md
    qa_prompt.md

  /n8n
    workflow_specification.md
    video_ingest_blueprint.json
    script_generation_blueprint.json

  /tests
    test_plan.md
    example_inputs.md
    expected_outputs.md
```

Da OpenClaw eventuell keine ZIP-Dateien akzeptiert, kann dieser komplette Plan auch als einzelne Markdown-Datei genutzt werden.

---

## 6. Supabase-Datenmodell

## 6.1 Benötigte Extension

Für Embeddings sollte `pgvector` aktiviert werden.

```sql
create extension if not exists vector;
create extension if not exists pgcrypto;
```

---

## 6.2 Tabelle: projects

```sql
create table if not exists public.projects (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  description text,
  owner_id uuid,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

Zweck:

- Gruppierung mehrerer Videos und Stilprofile.
- Beispiel: „Finanz-YouTube-Analyse“, „Fitness-Shorts“, „Storytelling Ads“.

---

## 6.3 Tabelle: videos

```sql
create table if not exists public.videos (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references public.projects(id) on delete set null,
  youtube_url text not null,
  youtube_video_id text not null unique,
  title text,
  channel_name text,
  channel_id text,
  description text,
  duration_seconds integer,
  language text,
  published_at timestamptz,
  thumbnail_url text,
  status text not null default 'pending',
  error_message text,
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index if not exists idx_videos_project_id on public.videos(project_id);
create index if not exists idx_videos_youtube_video_id on public.videos(youtube_video_id);
create index if not exists idx_videos_status on public.videos(status);
```

Statuswerte:

```text
pending
metadata_fetched
transcript_fetched
analysis_running
analysis_completed
failed
```

---

## 6.4 Tabelle: video_transcripts

```sql
create table if not exists public.video_transcripts (
  id uuid primary key default gen_random_uuid(),
  video_id uuid not null references public.videos(id) on delete cascade,
  source text not null default 'youtube',
  raw_transcript text,
  cleaned_transcript text,
  language text,
  transcript_available boolean not null default true,
  word_count integer,
  character_count integer,
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create index if not exists idx_video_transcripts_video_id on public.video_transcripts(video_id);
```

---

## 6.5 Tabelle: video_segments

```sql
create table if not exists public.video_segments (
  id uuid primary key default gen_random_uuid(),
  video_id uuid not null references public.videos(id) on delete cascade,
  transcript_id uuid references public.video_transcripts(id) on delete cascade,
  segment_index integer not null,
  segment_type text,
  start_time_seconds numeric,
  end_time_seconds numeric,
  text text not null,
  summary text,
  function_in_video text,
  emotional_tone text,
  rhetorical_devices text[],
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create index if not exists idx_video_segments_video_id on public.video_segments(video_id);
create index if not exists idx_video_segments_type on public.video_segments(segment_type);
```

Mögliche `segment_type`-Werte:

```text
hook
setup
context
problem
conflict
turning_point
proof
example
explanation
payoff
summary
cta
transition
other
```

---

## 6.6 Tabelle: analysis_artifacts

```sql
create table if not exists public.analysis_artifacts (
  id uuid primary key default gen_random_uuid(),
  video_id uuid not null references public.videos(id) on delete cascade,
  analysis_type text not null,
  model_name text,
  prompt_version text,
  result jsonb not null,
  confidence numeric,
  quality_score numeric,
  created_at timestamptz not null default now()
);

create index if not exists idx_analysis_artifacts_video_id on public.analysis_artifacts(video_id);
create index if not exists idx_analysis_artifacts_type on public.analysis_artifacts(analysis_type);
```

Mögliche `analysis_type`-Werte:

```text
full_video_analysis
rhetorical_analysis
lyrical_analysis
dramaturgy_analysis
visual_analysis
pattern_extraction
qa_validation
```

---

## 6.7 Tabelle: structure_patterns

```sql
create table if not exists public.structure_patterns (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references public.projects(id) on delete set null,
  video_id uuid references public.videos(id) on delete cascade,
  pattern_type text not null,
  name text not null,
  description text not null,
  abstract_formula text not null,
  use_case text,
  example_application text,
  source_segment_ids uuid[],
  strength_score numeric,
  originality_risk text default 'low',
  tags text[] default '{}',
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create index if not exists idx_structure_patterns_project_id on public.structure_patterns(project_id);
create index if not exists idx_structure_patterns_video_id on public.structure_patterns(video_id);
create index if not exists idx_structure_patterns_type on public.structure_patterns(pattern_type);
create index if not exists idx_structure_patterns_tags on public.structure_patterns using gin(tags);
```

Mögliche `pattern_type`-Werte:

```text
hook
opening
dramaturgy
story_arc
rhetorical_device
lyrical_structure
sentence_rhythm
cta
transition
visual_style
emotional_arc
educational_structure
persuasion_structure
```

---

## 6.8 Tabelle: style_profiles

```sql
create table if not exists public.style_profiles (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references public.projects(id) on delete cascade,
  name text not null,
  description text,
  source_video_ids uuid[] default '{}',
  dominant_tone text,
  pacing text,
  narrative_style text,
  hook_style text,
  cta_style text,
  rhetorical_signature text,
  lyrical_signature text,
  visual_signature text,
  reusable_rules jsonb not null default '{}'::jsonb,
  avoid_rules jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index if not exists idx_style_profiles_project_id on public.style_profiles(project_id);
```

---

## 6.9 Tabelle: embeddings

Die Dimension hängt vom verwendeten Embedding-Modell ab. Beispiel: 1536 Dimensionen.

```sql
create table if not exists public.embeddings (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references public.projects(id) on delete cascade,
  entity_type text not null,
  entity_id uuid not null,
  content text not null,
  embedding vector(1536),
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create index if not exists idx_embeddings_project_id on public.embeddings(project_id);
create index if not exists idx_embeddings_entity on public.embeddings(entity_type, entity_id);
```

Mögliche `entity_type`-Werte:

```text
video
segment
analysis_artifact
structure_pattern
style_profile
```

Optionaler Vector-Index:

```sql
create index if not exists idx_embeddings_vector
on public.embeddings
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```

---

## 6.10 Tabelle: generation_jobs

```sql
create table if not exists public.generation_jobs (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references public.projects(id) on delete set null,
  style_profile_id uuid references public.style_profiles(id) on delete set null,
  user_brief text not null,
  topic text,
  target_platform text,
  target_length text,
  selected_pattern_ids uuid[] default '{}',
  generated_script jsonb,
  originality_check jsonb,
  status text not null default 'pending',
  error_message text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index if not exists idx_generation_jobs_project_id on public.generation_jobs(project_id);
create index if not exists idx_generation_jobs_status on public.generation_jobs(status);
```

---

## 6.11 Tabelle: quality_checks

```sql
create table if not exists public.quality_checks (
  id uuid primary key default gen_random_uuid(),
  entity_type text not null,
  entity_id uuid not null,
  check_type text not null,
  status text not null,
  score numeric,
  findings jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create index if not exists idx_quality_checks_entity on public.quality_checks(entity_type, entity_id);
create index if not exists idx_quality_checks_type on public.quality_checks(check_type);
```

---

## 6.12 Tabelle: error_logs

```sql
create table if not exists public.error_logs (
  id uuid primary key default gen_random_uuid(),
  workflow_name text,
  node_name text,
  entity_type text,
  entity_id uuid,
  error_type text,
  error_message text,
  raw_error jsonb,
  created_at timestamptz not null default now()
);

create index if not exists idx_error_logs_workflow on public.error_logs(workflow_name);
create index if not exists idx_error_logs_entity on public.error_logs(entity_type, entity_id);
```

---

## 7. n8n Workflow 1: Videoanalyse

## 7.1 Übersicht

Name:

```text
OpenClaw YouTube Video Analysis Pipeline
```

Trigger:

```text
Webhook POST /video-ingest
```

Input-Beispiel:

```json
{
  "project_id": "optional-project-uuid",
  "youtube_url": "https://www.youtube.com/watch?v=VIDEO_ID",
  "analysis_depth": "deep",
  "language_hint": "de",
  "requested_by": "openclaw"
}
```

Output-Beispiel:

```json
{
  "success": true,
  "video_id": "uuid",
  "youtube_video_id": "VIDEO_ID",
  "status": "analysis_completed",
  "summary": "Video wurde analysiert und 14 Strukturmuster wurden gespeichert.",
  "patterns_created": 14
}
```

---

## 7.2 Node-Spezifikation

### Node 1: Webhook Input

**Node-Typ:** Webhook  
**Name:** `Webhook - Video Ingest`  
**Methode:** POST  
**Pfad:** `/video-ingest`

Aufgabe:

- YouTube-URL von OpenClaw oder User entgegennehmen.

Erwarteter Input:

```json
{
  "youtube_url": "https://www.youtube.com/watch?v=abc123",
  "project_id": "optional",
  "analysis_depth": "standard|deep",
  "language_hint": "de|en|auto"
}
```

Fehlerfälle:

- keine URL vorhanden
- URL leer
- kein JSON Body

---

### Node 2: Validate Input

**Node-Typ:** Code oder Function  
**Name:** `Validate Input`

Aufgabe:

- Pflichtfelder prüfen.
- Standardwerte setzen.

Pseudo-Code:

```javascript
const body = $json.body || $json;

if (!body.youtube_url) {
  throw new Error('Missing required field: youtube_url');
}

return [{
  json: {
    youtube_url: body.youtube_url,
    project_id: body.project_id || null,
    analysis_depth: body.analysis_depth || 'standard',
    language_hint: body.language_hint || 'auto',
    requested_by: body.requested_by || 'unknown'
  }
}];
```

---

### Node 3: Extract YouTube Video ID

**Node-Typ:** Code  
**Name:** `Extract YouTube Video ID`

Aufgabe:

- Aus verschiedenen YouTube-URL-Formaten die Video-ID extrahieren.

Unterstützte Formate:

```text
https://www.youtube.com/watch?v=VIDEO_ID
https://youtu.be/VIDEO_ID
https://www.youtube.com/shorts/VIDEO_ID
https://m.youtube.com/watch?v=VIDEO_ID
```

Pseudo-Code:

```javascript
const url = $json.youtube_url;
let videoId = null;

const patterns = [
  /youtube\.com\/watch\?v=([^&]+)/,
  /youtu\.be\/([^?&]+)/,
  /youtube\.com\/shorts\/([^?&]+)/,
  /youtube\.com\/embed\/([^?&]+)/
];

for (const pattern of patterns) {
  const match = url.match(pattern);
  if (match) {
    videoId = match[1];
    break;
  }
}

if (!videoId) {
  throw new Error('Invalid YouTube URL or unsupported format');
}

return [{
  json: {
    ...$json,
    youtube_video_id: videoId
  }
}];
```

---

### Node 4: Upsert Video Row

**Node-Typ:** Supabase oder HTTP Request  
**Name:** `Supabase - Upsert Video`

Aufgabe:

- Video in Supabase anlegen oder vorhandenes Video finden.

Operation:

```sql
insert into videos (
  project_id,
  youtube_url,
  youtube_video_id,
  status
)
values (
  :project_id,
  :youtube_url,
  :youtube_video_id,
  'pending'
)
on conflict (youtube_video_id)
do update set
  youtube_url = excluded.youtube_url,
  updated_at = now()
returning *;
```

---

### Node 5: Fetch YouTube Metadata

**Node-Typ:** HTTP Request  
**Name:** `Fetch YouTube Metadata`

Aufgabe:

- Titel, Kanal, Beschreibung, Dauer, Veröffentlichungsdatum und Thumbnail abrufen.

Mögliche Quellen:

- YouTube Data API
- eigener Metadata-Service
- externer YouTube Metadata Provider

Output-Normalisierung:

```json
{
  "title": "Video Title",
  "channel_name": "Channel Name",
  "channel_id": "UC...",
  "description": "...",
  "duration_seconds": 812,
  "language": "de",
  "published_at": "2025-01-01T12:00:00Z",
  "thumbnail_url": "https://...",
  "metadata": {}
}
```

---

### Node 6: Update Video Metadata

**Node-Typ:** Supabase oder HTTP Request  
**Name:** `Supabase - Update Video Metadata`

Aufgabe:

- Metadaten in `videos` speichern.
- Status auf `metadata_fetched` setzen.

SQL:

```sql
update videos
set
  title = :title,
  channel_name = :channel_name,
  channel_id = :channel_id,
  description = :description,
  duration_seconds = :duration_seconds,
  language = :language,
  published_at = :published_at,
  thumbnail_url = :thumbnail_url,
  metadata = :metadata,
  status = 'metadata_fetched',
  updated_at = now()
where id = :video_id;
```

---

### Node 7: Fetch Transcript

**Node-Typ:** HTTP Request  
**Name:** `Fetch Transcript`

Aufgabe:

- Transkript abrufen.

Mögliche Quellen:

- YouTube transcript API
- externer Transcript-Service
- eigener Scraper
- Whisper-Transkription, wenn Audio verfügbar und erlaubt

Output-Beispiel:

```json
{
  "language": "de",
  "segments": [
    {
      "start": 0.0,
      "end": 4.2,
      "text": "Heute zeige ich dir..."
    }
  ],
  "full_text": "Heute zeige ich dir..."
}
```

Fehlerfälle:

- kein Transkript verfügbar
- Video privat
- Video gelöscht
- Sprache nicht verfügbar
- Rate Limit

---

### Node 8: Clean Transcript

**Node-Typ:** Code  
**Name:** `Clean Transcript`

Aufgabe:

- unnötige Zeichen entfernen
- Wiederholungen reduzieren
- Zeitstempel erhalten
- Text normalisieren
- Wortanzahl berechnen

Pseudo-Code:

```javascript
const transcript = $json.transcript || {};
const fullText = transcript.full_text || '';

const cleaned = fullText
  .replace(/\s+/g, ' ')
  .replace(/\[Musik\]/gi, '[MUSIK]')
  .replace(/\[Applaus\]/gi, '[APPLAUS]')
  .trim();

return [{
  json: {
    ...$json,
    cleaned_transcript: cleaned,
    word_count: cleaned.split(/\s+/).filter(Boolean).length,
    character_count: cleaned.length
  }
}];
```

---

### Node 9: Insert Transcript

**Node-Typ:** Supabase oder HTTP Request  
**Name:** `Supabase - Insert Transcript`

SQL:

```sql
insert into video_transcripts (
  video_id,
  source,
  raw_transcript,
  cleaned_transcript,
  language,
  transcript_available,
  word_count,
  character_count,
  metadata
)
values (
  :video_id,
  :source,
  :raw_transcript,
  :cleaned_transcript,
  :language,
  true,
  :word_count,
  :character_count,
  :metadata
)
returning *;
```

---

### Node 10: Segment Transcript

**Node-Typ:** OpenClaw API Call oder LLM Node  
**Name:** `OpenClaw - Segment Transcript`

Aufgabe:

- Transkript in dramaturgische Abschnitte zerlegen.

Input:

```json
{
  "video_title": "...",
  "cleaned_transcript": "...",
  "duration_seconds": 800,
  "language": "de"
}
```

Output:

```json
{
  "segments": [
    {
      "segment_index": 1,
      "segment_type": "hook",
      "start_time_seconds": 0,
      "end_time_seconds": 21,
      "text": "...",
      "summary": "...",
      "function_in_video": "Erzeugt Neugier durch Wissenslücke.",
      "emotional_tone": "neugierig, dringend",
      "rhetorical_devices": ["Kontrast", "Wissenslücke"]
    }
  ]
}
```

---

### Node 11: Insert Segments

**Node-Typ:** Supabase oder HTTP Request  
**Name:** `Supabase - Insert Segments`

Aufgabe:

- Alle Segmente in `video_segments` speichern.

---

### Node 12: Deep Video Analysis

**Node-Typ:** HTTP Request an OpenClaw  
**Name:** `OpenClaw - Deep Video Analysis`

Aufgabe:

- Vollständige Analyse durchführen.

Input:

```json
{
  "video": {
    "title": "...",
    "channel_name": "...",
    "description": "...",
    "duration_seconds": 812,
    "language": "de"
  },
  "transcript": "...",
  "segments": []
}
```

Erwarteter Output:

```json
{
  "summary": "...",
  "dramaturgy": {
    "overall_structure": "...",
    "narrative_arc": [],
    "tension_curve": [],
    "turning_points": []
  },
  "hook_analysis": {
    "hook_type": "...",
    "mechanism": "...",
    "promise": "...",
    "curiosity_gap": "..."
  },
  "stylistic_devices": [],
  "rhetorical_patterns": [],
  "lyrical_structures": [],
  "emotional_arc": [],
  "pacing_analysis": {},
  "cta_analysis": {},
  "structure_patterns": [],
  "script_generation_rules": {
    "do": [],
    "avoid": []
  },
  "confidence": 0.0
}
```

---

### Node 13: Validate Analysis JSON

**Node-Typ:** Code  
**Name:** `Validate Analysis JSON`

Aufgabe:

- Prüfen, ob alle Pflichtfelder vorhanden sind.
- Analyse nicht speichern, wenn JSON ungültig ist.

Pflichtfelder:

```text
summary
dramaturgy
hook_analysis
structure_patterns
script_generation_rules
confidence
```

---

### Node 14: Store Analysis Artifact

**Node-Typ:** Supabase  
**Name:** `Supabase - Insert Analysis Artifact`

SQL:

```sql
insert into analysis_artifacts (
  video_id,
  analysis_type,
  model_name,
  prompt_version,
  result,
  confidence,
  quality_score
)
values (
  :video_id,
  'full_video_analysis',
  :model_name,
  :prompt_version,
  :result,
  :confidence,
  :quality_score
)
returning *;
```

---

### Node 15: Extract Structure Patterns

**Node-Typ:** Code  
**Name:** `Extract Structure Patterns`

Aufgabe:

- `structure_patterns` aus Analyse extrahieren und für Supabase vorbereiten.

---

### Node 16: Insert Structure Patterns

**Node-Typ:** Supabase  
**Name:** `Supabase - Insert Structure Patterns`

Beispiel-Datensatz:

```json
{
  "pattern_type": "hook",
  "name": "Kontraintuitive These mit Ergebnisversprechen",
  "description": "Das Video startet mit einer Aussage, die gängigen Erwartungen widerspricht.",
  "abstract_formula": "Behaupte X, obwohl die Zielgruppe Y erwartet. Öffne dann eine Erklärungslücke.",
  "use_case": "Für Educational-, Finance- und Selbstverbesserungsvideos.",
  "strength_score": 0.86,
  "originality_risk": "low",
  "tags": ["hook", "curiosity_gap", "education"]
}
```

---

### Node 17: Create Embeddings

**Node-Typ:** HTTP Request an Embedding Provider  
**Name:** `Create Embeddings`

Aufgabe:

- Für jedes relevante Muster einen Embedding-Vektor erzeugen.

Embedding-Text:

```text
Pattern Type: hook
Name: Kontraintuitive These mit Ergebnisversprechen
Description: ...
Formula: ...
Use Case: ...
Tags: ...
```

---

### Node 18: Store Embeddings

**Node-Typ:** Supabase  
**Name:** `Supabase - Store Embeddings`

Speichern in Tabelle `embeddings`.

---

### Node 19: Mark Video Completed

**Node-Typ:** Supabase  
**Name:** `Supabase - Mark Completed`

SQL:

```sql
update videos
set
  status = 'analysis_completed',
  updated_at = now()
where id = :video_id;
```

---

### Node 20: Respond to Webhook

**Node-Typ:** Respond to Webhook  
**Name:** `Respond - Success`

Response:

```json
{
  "success": true,
  "status": "analysis_completed",
  "video_id": "...",
  "patterns_created": 12,
  "message": "Video successfully analyzed and stored."
}
```

---

## 8. Fehlerbehandlung im Analyse-Workflow

## 8.1 Fehlerfälle

| Fehler | Behandlung |
|---|---|
| Ungültige URL | 400 Response, Fehlerlog |
| Video-ID nicht extrahierbar | 400 Response, Fehlerlog |
| Metadaten nicht abrufbar | Status `failed`, Fehlerlog |
| Kein Transkript verfügbar | Status `failed` oder fallback auf Audio-Transkription |
| OpenClaw nicht erreichbar | Retry, dann Fehlerlog |
| Analyse-JSON ungültig | Re-Prompt oder Fehlerlog |
| Supabase Insert schlägt fehl | Retry, Fehlerlog |
| Embedding schlägt fehl | Analyse trotzdem speichern, Embedding später nachholen |

## 8.2 Error Log Payload

```json
{
  "workflow_name": "video_ingest",
  "node_name": "Fetch Transcript",
  "entity_type": "video",
  "entity_id": "uuid",
  "error_type": "TRANSCRIPT_NOT_FOUND",
  "error_message": "No transcript available for this video.",
  "raw_error": {}
}
```

---

## 9. n8n Workflow 2: Skriptgenerierung

## 9.1 Übersicht

Name:

```text
OpenClaw Script Generation from Stored Patterns
```

Trigger:

```text
Webhook POST /script-generate
```

Input-Beispiel:

```json
{
  "project_id": "uuid",
  "style_profile_id": "optional-uuid",
  "topic": "Wie man produktiver arbeitet, ohne auszubrennen",
  "target_platform": "youtube_longform",
  "target_length": "8-10 minutes",
  "tone": "klar, spannend, menschlich",
  "pattern_types": ["hook", "dramaturgy", "cta"],
  "language": "de"
}
```

---

## 9.2 Node-Spezifikation

### Node 1: Webhook Script Generate

**Node-Typ:** Webhook  
**Name:** `Webhook - Script Generate`  
**Methode:** POST  
**Pfad:** `/script-generate`

---

### Node 2: Validate Generation Request

Pflichtfelder:

```text
project_id
topic
language
```

Standardwerte:

```text
target_platform = youtube_longform
target_length = 5-8 minutes
pattern_types = hook, dramaturgy, cta
```

---

### Node 3: Create Generation Job

Tabelle:

```text
generation_jobs
```

Status:

```text
pending
```

---

### Node 4: Retrieve Matching Patterns

Aufgabe:

- passende Strukturmuster aus Supabase abrufen.

Bei Embeddings:

1. User-Brief embedden.
2. Ähnlichste Patterns suchen.
3. Zusätzlich nach `pattern_type` filtern.

Beispiel-SQL:

```sql
select
  sp.*,
  1 - (e.embedding <=> :query_embedding) as similarity
from embeddings e
join structure_patterns sp on sp.id = e.entity_id
where e.entity_type = 'structure_pattern'
  and sp.project_id = :project_id
order by e.embedding <=> :query_embedding
limit 20;
```

---

### Node 5: Load Style Profile

Falls `style_profile_id` vorhanden ist:

```sql
select * from style_profiles where id = :style_profile_id;
```

Falls nicht vorhanden:

- beste oder neueste Profile des Projekts laden
- oder aus den besten Patterns einen temporären Style Brief erzeugen

---

### Node 6: Build Generation Brief

Output:

```json
{
  "topic": "...",
  "target_platform": "...",
  "target_length": "...",
  "language": "de",
  "style_profile": {},
  "selected_patterns": [],
  "rules": {
    "must_do": [],
    "must_avoid": [
      "Do not copy exact wording from source videos.",
      "Do not imitate a specific creator identity."
    ]
  }
}
```

---

### Node 7: Call OpenClaw Script Generator

Input:

```json
{
  "generation_brief": {},
  "output_format": "structured_json"
}
```

Expected Output:

```json
{
  "title_options": [],
  "hook_options": [],
  "script": {
    "target_platform": "youtube_longform",
    "language": "de",
    "segments": [
      {
        "segment_type": "hook",
        "estimated_duration_seconds": 30,
        "voiceover": "...",
        "visual_notes": "...",
        "pattern_used": "..."
      }
    ]
  },
  "pattern_usage_report": [],
  "originality_self_check": {
    "risk_level": "low",
    "notes": []
  }
}
```

---

### Node 8: QA Originality Check

Aufgabe:

- prüfen, ob das Skript zu nah an gespeicherten Mustern oder Quelltexten ist.
- exakte Übernahmen markieren.
- ggf. Rewriting anfordern.

---

### Node 9: Update Generation Job

Status:

```text
completed
```

Speichern:

- generated_script
- originality_check
- selected_pattern_ids

---

### Node 10: Respond with Script

Response:

```json
{
  "success": true,
  "generation_job_id": "uuid",
  "script": {},
  "originality_check": {}
}
```

---

## 10. API-Verträge

## 10.1 OpenClaw → n8n: Video zur Analyse senden

Endpoint:

```text
POST /webhook/video-ingest
```

Request:

```json
{
  "project_id": "uuid-or-null",
  "youtube_url": "https://www.youtube.com/watch?v=abc123",
  "analysis_depth": "deep",
  "language_hint": "de",
  "requested_by": "openclaw"
}
```

Success Response:

```json
{
  "success": true,
  "video_id": "uuid",
  "youtube_video_id": "abc123",
  "status": "analysis_completed",
  "patterns_created": 12,
  "message": "Video successfully analyzed and stored."
}
```

Error Response:

```json
{
  "success": false,
  "error_code": "INVALID_YOUTUBE_URL",
  "message": "The provided URL is not a supported YouTube URL."
}
```

---

## 10.2 n8n → OpenClaw: Analyse anfordern

Endpoint:

```text
POST /api/analyze-video
```

Request:

```json
{
  "task": "analyze_youtube_video_structure",
  "video": {
    "title": "...",
    "channel_name": "...",
    "description": "...",
    "duration_seconds": 812,
    "language": "de"
  },
  "transcript": {
    "cleaned_text": "...",
    "segments": []
  },
  "requirements": {
    "extract_dramaturgy": true,
    "extract_stylistic_devices": true,
    "extract_rhetorical_patterns": true,
    "extract_lyrical_structures": true,
    "extract_reusable_patterns": true,
    "avoid_copying": true
  },
  "output_format": "json"
}
```

Response:

```json
{
  "summary": "...",
  "dramaturgy": {},
  "hook_analysis": {},
  "stylistic_devices": [],
  "rhetorical_patterns": [],
  "lyrical_structures": [],
  "structure_patterns": [],
  "script_generation_rules": {
    "do": [],
    "avoid": []
  },
  "confidence": 0.87
}
```

---

## 10.3 OpenClaw → n8n: Skriptgenerierung starten

Endpoint:

```text
POST /webhook/script-generate
```

Request:

```json
{
  "project_id": "uuid",
  "style_profile_id": "uuid-or-null",
  "topic": "Wie man bessere Entscheidungen trifft",
  "target_platform": "youtube_longform",
  "target_length": "8-10 minutes",
  "language": "de",
  "tone": "klar, spannend, menschlich",
  "pattern_types": ["hook", "dramaturgy", "cta"]
}
```

Response:

```json
{
  "success": true,
  "generation_job_id": "uuid",
  "script": {
    "title_options": [],
    "hook_options": [],
    "segments": []
  },
  "originality_check": {
    "risk_level": "low",
    "notes": []
  }
}
```

---

## 11. Prompt-Set für OpenClaw

## 11.1 Master-Systemprompt für OpenClaw

```text
Du bist OpenClaw und arbeitest als Analyse- und Generierungsagent für ein YouTube-Intelligence-System.

Deine Aufgabe ist es, YouTube-Videos nicht zu kopieren, sondern ihre abstrakten kreativen Strukturen zu erkennen.

Du analysierst:
- Dramaturgie
- Hook-Struktur
- Storytelling
- rhetorische Mittel
- lyrische und sprachliche Muster
- emotionale Kurven
- Pacing
- CTA-Strukturen
- visuelle Stilmittel, sofern Informationen vorhanden sind
- wiederverwendbare Strukturmuster

Du unterscheidest immer zwischen:

1. Beobachtung: Was passiert im Video?
2. Funktion: Welche Wirkung hat es?
3. Abstraktion: Welches wiederverwendbare Muster steckt dahinter?

Du darfst keine exakten Formulierungen aus fremden Videos als Vorlage kopieren.
Du darfst keinen bestimmten Creator imitieren.
Du darfst keine geschützte Markenidentität nachahmen.
Du abstrahierst Muster und erzeugst später daraus eigenständige neue Skripte.

Alle Ausgaben müssen strukturiert, maschinenlesbar und möglichst als valides JSON erfolgen.
```

---

## 11.2 Prompt: Transkriptsegmentierung

```text
Analysiere das folgende YouTube-Transkript und segmentiere es in dramaturgische Abschnitte.

Ziel:
Zerlege das Transkript in sinnvolle Video-Segmente wie Hook, Setup, Problem, Konflikt, Erklärung, Beispiel, Wendepunkt, Payoff, Zusammenfassung und CTA.

Wichtig:
- Nutze keine exakten langen Zitate unnötig.
- Fasse jedes Segment kurz zusammen.
- Beschreibe die Funktion jedes Segments.
- Erkenne rhetorische Mittel.
- Gib nur valides JSON zurück.

Input:

Video-Titel:
{{video_title}}

Videolänge:
{{duration_seconds}}

Sprache:
{{language}}

Transkript:
{{cleaned_transcript}}

Output-Schema:

{
  "segments": [
    {
      "segment_index": 1,
      "segment_type": "hook",
      "start_time_seconds": 0,
      "end_time_seconds": 30,
      "text_summary": "Kurze Zusammenfassung ohne lange Originalzitate.",
      "function_in_video": "Welche Aufgabe erfüllt dieses Segment?",
      "emotional_tone": "z.B. neugierig, dringend, nachdenklich",
      "rhetorical_devices": ["..."],
      "pattern_hint": "Welche Struktur könnte später wiederverwendet werden?"
    }
  ]
}
```

---

## 11.3 Prompt: Vollständige Videoanalyse

```text
Analysiere das folgende YouTube-Video auf seine kreativen, dramaturgischen, rhetorischen und sprachlichen Strukturen.

Wichtig:
Du sollst das Video nicht kopieren.
Du sollst keine exakten Formulierungen übernehmen.
Du sollst abstrakte Muster erkennen, die später für neue eigenständige Skripte verwendet werden können.

Analysiere besonders:

1. Hook-Struktur
2. Dramaturgie
3. Spannungsbogen
4. Storytelling-Muster
5. rhetorische Mittel
6. lyrische und sprachliche Strukturen
7. Satzrhythmus
8. emotionale Kurve
9. Pacing
10. CTA-Struktur
11. wiederverwendbare Strukturmuster
12. Regeln für spätere Skriptgenerierung

Input:

Video:
{{video_metadata}}

Segmentiertes Transkript:
{{segments}}

Bereinigtes Transkript:
{{cleaned_transcript}}

Gib ausschließlich valides JSON im folgenden Schema zurück:

{
  "summary": "Kurze Gesamtbeschreibung des Videos.",
  "dramaturgy": {
    "overall_structure": "Beschreibung der Gesamtstruktur.",
    "narrative_arc": [
      {
        "stage": "hook/setup/conflict/payoff/cta",
        "description": "...",
        "function": "..."
      }
    ],
    "tension_curve": [
      {
        "position": "0-10%",
        "intensity": 0.8,
        "reason": "..."
      }
    ],
    "turning_points": []
  },
  "hook_analysis": {
    "hook_type": "...",
    "mechanism": "...",
    "promise": "...",
    "curiosity_gap": "...",
    "why_it_works": "...",
    "abstract_hook_formula": "..."
  },
  "stylistic_devices": [
    {
      "device": "...",
      "function": "...",
      "abstract_usage_rule": "..."
    }
  ],
  "rhetorical_patterns": [
    {
      "name": "...",
      "description": "...",
      "effect": "...",
      "abstract_formula": "..."
    }
  ],
  "lyrical_structures": [
    {
      "name": "...",
      "description": "...",
      "rhythm_or_language_pattern": "...",
      "abstract_formula": "..."
    }
  ],
  "emotional_arc": [
    {
      "stage": "...",
      "emotion": "...",
      "intensity": 0.7,
      "trigger": "..."
    }
  ],
  "pacing_analysis": {
    "overall_pacing": "...",
    "speed_changes": [],
    "pause_usage": "...",
    "density": "..."
  },
  "cta_analysis": {
    "cta_type": "...",
    "placement": "...",
    "mechanism": "...",
    "abstract_formula": "..."
  },
  "structure_patterns": [
    {
      "pattern_type": "hook",
      "name": "...",
      "description": "...",
      "abstract_formula": "...",
      "use_case": "...",
      "example_application": "Neues abstraktes Beispiel, nicht aus dem Original kopiert.",
      "strength_score": 0.8,
      "originality_risk": "low",
      "tags": ["..."]
    }
  ],
  "script_generation_rules": {
    "do": ["..."],
    "avoid": ["..."]
  },
  "confidence": 0.85,
  "missing_data": []
}
```

---

## 11.4 Prompt: Qualitätsprüfung der Analyse

```text
Prüfe die folgende Videoanalyse auf Qualität, Vollständigkeit und Originalitätsrisiko.

Ziele:
- Prüfen, ob alle Pflichtfelder vorhanden sind.
- Prüfen, ob die Analyse abstrakt genug ist.
- Prüfen, ob zu viele Originalformulierungen übernommen wurden.
- Prüfen, ob die Strukturmuster für spätere Skripte brauchbar sind.
- Prüfen, ob die Analyse maschinenlesbar ist.

Input:
{{analysis_json}}

Gib ausschließlich valides JSON zurück:

{
  "status": "pass|warning|fail",
  "quality_score": 0.0,
  "originality_risk": "low|medium|high",
  "missing_fields": [],
  "problems": [],
  "recommended_fixes": [],
  "can_store": true
}
```

---

## 11.5 Prompt: Stilprofil-Erstellung

```text
Erstelle aus den folgenden Videoanalysen ein abstraktes Stilprofil.

Wichtig:
Das Stilprofil darf keinen bestimmten Creator imitieren.
Es soll nur allgemeine wiederverwendbare Struktur- und Kommunikationsmuster enthalten.

Input:
{{video_analyses}}

Gib ausschließlich valides JSON zurück:

{
  "name": "...",
  "description": "...",
  "dominant_tone": "...",
  "pacing": "...",
  "narrative_style": "...",
  "hook_style": "...",
  "cta_style": "...",
  "rhetorical_signature": "...",
  "lyrical_signature": "...",
  "visual_signature": "...",
  "reusable_rules": {
    "hooks": [],
    "structure": [],
    "language": [],
    "pacing": [],
    "cta": []
  },
  "avoid_rules": {
    "copying_risks": [],
    "overused_patterns": [],
    "style_boundaries": []
  }
}
```

---

## 11.6 Prompt: Skriptgenerierung

```text
Erstelle ein neues, eigenständiges Video-Skript auf Basis des folgenden Briefings und der abstrakten Strukturmuster.

Wichtig:
- Kopiere keine Formulierungen aus Quellvideos.
- Imitiere keinen konkreten Creator.
- Verwende die Muster nur als abstrakte Strukturhilfe.
- Erzeuge ein neues Skript mit eigenständigen Beispielen, eigener Sprache und eigenem Aufbau.
- Falls ein Muster zu spezifisch ist, abstrahiere es stärker.

Input:

Briefing:
{{generation_brief}}

Stilprofil:
{{style_profile}}

Verfügbare Strukturmuster:
{{selected_patterns}}

Output ausschließlich als valides JSON:

{
  "title_options": [
    {
      "title": "...",
      "reason": "..."
    }
  ],
  "hook_options": [
    {
      "hook": "...",
      "pattern_used": "...",
      "why_it_works": "..."
    }
  ],
  "script": {
    "language": "de",
    "target_platform": "youtube_longform",
    "estimated_duration": "8-10 minutes",
    "segments": [
      {
        "segment_type": "hook",
        "estimated_duration_seconds": 30,
        "voiceover": "...",
        "visual_notes": "...",
        "editing_notes": "...",
        "pattern_used": "..."
      }
    ]
  },
  "pattern_usage_report": [
    {
      "pattern_id": "...",
      "how_used": "...",
      "abstraction_level": "high"
    }
  ],
  "originality_self_check": {
    "risk_level": "low|medium|high",
    "notes": [],
    "copied_phrases_detected": []
  }
}
```

---

## 11.7 Prompt: Originalitätsprüfung für generierte Skripte

```text
Prüfe das folgende generierte Skript auf Originalität und Risiko.

Vergleiche es gegen die verwendeten Strukturmuster und Quellzusammenfassungen.

Wichtig:
Strukturähnlichkeit ist erlaubt, aber direkte Textübernahme, konkrete Creator-Imitation oder zu enge Nachahmung ist nicht erlaubt.

Input:

Generiertes Skript:
{{generated_script}}

Verwendete Muster:
{{selected_patterns}}

Quellzusammenfassungen:
{{source_summaries}}

Gib ausschließlich valides JSON zurück:

{
  "status": "pass|revise|fail",
  "risk_level": "low|medium|high",
  "issues": [],
  "copied_or_too_similar_phrases": [],
  "sections_to_rewrite": [],
  "rewrite_instructions": [],
  "approved_for_use": true
}
```

---

## 12. Qualitäts- und Sicherheitsregeln

## 12.1 Grundregeln

1. Das System analysiert Strukturen, nicht Identitäten.
2. Das System kopiert keine fremden Skripte.
3. Das System imitiert keine bestimmten Creator.
4. Das System speichert keine unnötigen personenbezogenen Daten.
5. Das System abstrahiert Muster immer auf eine wiederverwendbare Ebene.
6. Das System prüft generierte Skripte auf Originalität.
7. Das System speichert Fehler und Qualitätsprobleme nachvollziehbar.

---

## 12.2 Originalitätsregeln

Erlaubt:

```text
- ähnliche dramaturgische Struktur
- abstrakte Hook-Formel
- allgemeine rhetorische Technik
- allgemeines Pacing-Muster
- allgemeiner CTA-Aufbau
```

Nicht erlaubt:

```text
- exakte Formulierungen übernehmen
- fremde Skripte paraphrasieren
- Creator-Stimmen imitieren
- Markenidentitäten nachbauen
- spezifische persönliche Erlebnisse übernehmen
- unveränderte Beispiele übernehmen
```

---

## 12.3 Abstraktionsregel

Jedes Muster muss auf diese drei Ebenen geprüft werden:

```text
Beobachtung:
Was passiert im Video?

Funktion:
Warum wirkt es?

Abstraktion:
Wie kann man dieses Prinzip neu anwenden?
```

Beispiel:

```text
Beobachtung:
Das Video beginnt mit einer unerwarteten Behauptung.

Funktion:
Die Aussage erzeugt Neugier, weil sie der Erwartung der Zielgruppe widerspricht.

Abstraktion:
Starte mit einer kontraintuitiven These, die ein bestehendes Vorurteil der Zielgruppe herausfordert.
```

---

## 13. Implementierungsplan

## Phase 1: MVP

Ziel:

Ein funktionierender Minimalworkflow, der eine YouTube-URL annimmt, ein Transkript verarbeitet, OpenClaw analysieren lässt und Ergebnisse in Supabase speichert.

Aufgaben:

1. Supabase-Projekt erstellen.
2. `pgvector` aktivieren.
3. Tabellen aus `schema.sql` erstellen.
4. n8n Webhook `/video-ingest` erstellen.
5. YouTube-URL validieren.
6. Video-ID extrahieren.
7. Metadaten abrufen.
8. Transkript abrufen.
9. Transkript bereinigen.
10. OpenClaw Analyse-Prompt aufrufen.
11. Analyse in Supabase speichern.
12. Erfolgsantwort zurückgeben.

Akzeptanzkriterien:

- Eine gültige YouTube-URL wird angenommen.
- Video wird in Supabase gespeichert.
- Transkript wird gespeichert.
- Analyse wird gespeichert.
- Mindestens 3 Strukturmuster werden extrahiert.
- Workflow gibt eine saubere JSON-Antwort zurück.

---

## Phase 2: Stabile Speicherung und Fehlerbehandlung

Ziel:

Der Workflow soll robust laufen und Fehler nachvollziehbar speichern.

Aufgaben:

1. Fehlerpfade in n8n hinzufügen.
2. `error_logs` befüllen.
3. Statusfelder in `videos` konsequent aktualisieren.
4. Retry-Logik für OpenClaw und externe APIs ergänzen.
5. Duplicate Handling für bereits bekannte Videos implementieren.
6. QA-Prüfung der Analyse ergänzen.

Akzeptanzkriterien:

- Ungültige URLs erzeugen kontrollierte Fehler.
- Videos ohne Transkript werden sauber markiert.
- OpenClaw-Ausfälle werden geloggt.
- Bereits gespeicherte Videos erzeugen keine Duplikate.

---

## Phase 3: Embeddings und Pattern Retrieval

Ziel:

Strukturmuster sollen semantisch durchsuchbar werden.

Aufgaben:

1. Embedding Provider anbinden.
2. Embeddings für Strukturmuster erzeugen.
3. Embeddings in Supabase speichern.
4. Similarity Search Query erstellen.
5. Retrieval für Skriptgenerierung testen.

Akzeptanzkriterien:

- Zu einem Thema werden passende Patterns gefunden.
- Ähnliche Hook-Muster können abgerufen werden.
- Retrieval funktioniert projektbezogen.

---

## Phase 4: Stilprofil-Generierung

Ziel:

Aus mehreren analysierten Videos sollen abstrakte Stilprofile entstehen.

Aufgaben:

1. Workflow `/style-profile-create` erstellen.
2. Analysen eines Projekts laden.
3. OpenClaw Stilprofil erstellen lassen.
4. Profil in `style_profiles` speichern.
5. Reusable Rules und Avoid Rules prüfen.

Akzeptanzkriterien:

- Aus mindestens 3 Videos wird ein Stilprofil erstellt.
- Profil enthält Tonalität, Pacing, Hook-Stil, CTA-Stil und Sprachmuster.
- Profil vermeidet Creator-Imitation.

---

## Phase 5: Skriptgenerierung

Ziel:

OpenClaw soll aus gespeicherten Mustern neue Skripte erzeugen.

Aufgaben:

1. Webhook `/script-generate` erstellen.
2. Generation Request validieren.
3. passende Patterns aus Supabase abrufen.
4. Stilprofil laden.
5. Generation Brief bauen.
6. OpenClaw Skript generieren lassen.
7. Originalitätsprüfung durchführen.
8. Ergebnis in `generation_jobs` speichern.
9. Skript zurückgeben.

Akzeptanzkriterien:

- User gibt Thema ein.
- System findet passende Muster.
- OpenClaw erstellt neues Skript.
- QA bestätigt geringes Originalitätsrisiko.

---

## Phase 6: Monitoring und Optimierung

Ziel:

Das System soll langfristig beobachtbar und verbesserbar sein.

Aufgaben:

1. Qualitätsmetriken speichern.
2. Fehlerhäufigkeiten auswerten.
3. schwache Prompts verbessern.
4. Pattern-Qualität bewerten.
5. manuelle Review-Möglichkeit ergänzen.
6. Kosten pro Analyse erfassen.

Akzeptanzkriterien:

- Fehler sind sichtbar.
- Analysequalität kann bewertet werden.
- schlechte Patterns können entfernt oder markiert werden.
- Kosten sind nachvollziehbar.

---

## 14. Testplan

## 14.1 Testfall: Gültige YouTube-URL

Input:

```json
{
  "youtube_url": "https://www.youtube.com/watch?v=abc123",
  "analysis_depth": "deep"
}
```

Erwartung:

- URL wird akzeptiert.
- Video-ID wird extrahiert.
- Workflow läuft bis Ende.
- Supabase enthält Video, Transkript, Analyse und Patterns.

---

## 14.2 Testfall: Ungültige YouTube-URL

Input:

```json
{
  "youtube_url": "https://example.com/video"
}
```

Erwartung:

- Workflow stoppt kontrolliert.
- Response enthält `INVALID_YOUTUBE_URL`.
- Fehler wird geloggt.

---

## 14.3 Testfall: Video ohne Transkript

Erwartung:

- Status wird auf `failed` oder `transcript_unavailable` gesetzt.
- Fehler wird geloggt.
- Optional wird Audio-Transkription als Fallback angeboten.

---

## 14.4 Testfall: Sehr langes Video

Erwartung:

- Transkript wird chunked verarbeitet.
- Analyse läuft abschnittsweise.
- finale Analyse fasst alle Chunks zusammen.

---

## 14.5 Testfall: Mehrsprachiges Video

Erwartung:

- Sprache wird erkannt.
- Analyse erfolgt in gewünschter Zielsprache.
- Originalsprache wird gespeichert.

---

## 14.6 Testfall: Doppeltes Video

Erwartung:

- `youtube_video_id` verhindert Duplikat.
- bestehender Datensatz wird aktualisiert oder zurückgegeben.

---

## 14.7 Testfall: Fehlerhafte OpenClaw-Antwort

Erwartung:

- JSON-Validierung schlägt fehl.
- Re-Prompt wird versucht.
- falls weiterhin ungültig: Fehlerlog.

---

## 14.8 Testfall: Supabase-Fehler

Erwartung:

- Fehler wird geloggt.
- Workflow gibt verständliche Fehlermeldung zurück.
- keine halb-validen Daten bleiben ohne Status zurück.

---

## 14.9 Testfall: Skriptgenerierung

Input:

```json
{
  "project_id": "uuid",
  "topic": "Wie du bessere Gewohnheiten aufbaust",
  "target_platform": "youtube_longform",
  "language": "de"
}
```

Erwartung:

- passende Patterns werden gefunden.
- neues Skript wird erzeugt.
- Originalitätsprüfung läuft.
- Generation Job wird gespeichert.

---

## 15. Priorisierte To-do-Liste

## Sofort erledigen

1. Supabase-Projekt erstellen.
2. Tabellen aus diesem Dokument in Supabase anlegen.
3. n8n mit Supabase verbinden.
4. OpenClaw API-Zugang klären.
5. Transcript-Quelle auswählen.
6. n8n Webhook `/video-ingest` bauen.
7. Erste YouTube-URL testen.

## Danach

8. Analyse-Prompt in OpenClaw einrichten.
9. Analyseergebnis in Supabase speichern.
10. Strukturmuster extrahieren und speichern.
11. Fehlerlogging einbauen.
12. QA-Prompt aktivieren.
13. Embeddings ergänzen.
14. Skriptgenerierungsworkflow bauen.
15. Stilprofile aus mehreren Videos erzeugen.

## Später optimieren

16. manuelles Review-Dashboard bauen.
17. Pattern-Bewertung einführen.
18. Kostenmonitoring ergänzen.
19. automatische Re-Analyse bei Prompt-Updates ermöglichen.
20. mehrere Sprachen unterstützen.

---

## 16. Prompt, den du OpenClaw zusammen mit diesem Dokument geben kannst

```text
Du bist OpenClaw und arbeitest als technischer Workflow-Architekt, n8n-Automation-Engineer, Supabase-Datenbankplaner und Prompt-Designer.

Ich gebe dir ein vollständiges Markdown-Dokument mit dem Titel:
„OpenClaw × n8n × Supabase: Kompletter Umsetzungsplan für YouTube-Videoanalyse und Skriptgenerierung“.

Bitte lies das gesamte Dokument vollständig und nutze es als Projektgrundlage.

Deine Aufgabe:

1. Prüfe den Plan auf Vollständigkeit.
2. Ergänze fehlende technische Details.
3. Erstelle daraus eine konkrete n8n-Node-für-Node-Umsetzung.
4. Erstelle finale Supabase-SQL-Dateien.
5. Erstelle finale Analyse- und Generierungs-Prompts.
6. Erstelle API-Request-Beispiele.
7. Erstelle eine priorisierte Umsetzungsreihenfolge.
8. Dokumentiere alle Annahmen.
9. Achte darauf, dass das System keine fremden Videos kopiert, sondern nur abstrakte Strukturmuster nutzt.

Beginne mit einer kurzen Zusammenfassung des Projektziels und fahre dann mit der konkreten Umsetzung fort.
```

---

## 17. MVP-Konfiguration

Für den ersten lauffähigen Stand sollten folgende Entscheidungen getroffen werden:

```text
Datenbank: Supabase Postgres
Workflow Engine: n8n
Analyse-Agent: OpenClaw
Transcript Provider: externer YouTube Transcript Service oder eigener Transcript-Workflow
Embedding Provider: zunächst optional
Sprache: Deutsch und Englisch
Outputformat: JSON
```

Empfohlener MVP-Ablauf:

```text
Webhook
→ URL validieren
→ Video-ID extrahieren
→ Video in Supabase upserten
→ Transcript holen
→ Transcript reinigen
→ OpenClaw Analyse
→ JSON prüfen
→ Analyse speichern
→ Patterns speichern
→ Success Response
```

Nicht im MVP nötig:

```text
- visuelle Frameanalyse
- komplexes Dashboard
- automatische Audio-Transkription
- Multi-Agent-System
- manuelles Review-Interface
```

Diese Funktionen können später ergänzt werden.

---

## 18. Wichtige Designentscheidung

Das wichtigste Prinzip lautet:

```text
Speichere keine fremden Skripte als kreative Vorlage.
Speichere abstrakte Wirkmechanismen.
```

Das macht das System langfristig besser, sicherer und kreativer.

Beispiel:

```text
Falsch:
„Übernimm diese Hook aus dem Video.“

Richtig:
„Nutze eine Hook-Struktur, bei der eine unerwartete These eine Wissenslücke öffnet und dann ein konkretes Ergebnisversprechen gesetzt wird.“
```

---

## 19. Finale Definition von Erfolg

Das Projekt ist erfolgreich, wenn folgende Bedingungen erfüllt sind:

1. Eine YouTube-URL kann an n8n gesendet werden.
2. Das Video wird zuverlässig erkannt.
3. Das Transkript wird gespeichert.
4. OpenClaw erzeugt eine strukturierte Analyse.
5. Die Analyse enthält wiederverwendbare Strukturmuster.
6. Die Muster werden in Supabase gespeichert.
7. Später können passende Muster semantisch gesucht werden.
8. OpenClaw kann daraus ein neues eigenständiges Skript erzeugen.
9. Das Skript kopiert keine fremden Inhalte.
10. Fehler und Qualitätsprobleme werden nachvollziehbar geloggt.

---

## 20. Kurzfassung für OpenClaw

```text
Baue ein n8n/Supabase/OpenClaw-System, das YouTube-Videos analysiert, ihre kreativen Strukturmuster abstrahiert, diese in Supabase speichert und später für neue eigenständige Video-Skripte nutzbar macht.

Wichtig:
Nicht kopieren. Nicht imitieren. Strukturen abstrahieren. JSON speichern. Patterns wiederverwendbar machen. Skripte original generieren.
```
