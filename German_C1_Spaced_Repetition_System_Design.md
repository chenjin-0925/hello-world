# German C1 Vocabulary Spaced Repetition Learning System — Design Document

---

## 1. Project Planning and Overall Structure

### 1.1 Project Goal
Build a German C1 vocabulary learning tool based on a **Spaced Repetition System (SRS)**. Core requirements:
- Efficient memorization: dynamically schedule reviews according to the forgetting curve
- Authentic content: cards include example sentences, common collocations, common mistakes, and idioms
- Extensibility: evolve from a Minimum Viable Product (MVP) into a full-featured learning platform

### 1.2 Recommended Tech Stack

| Layer | Recommendation | Notes |
|---|---|---|
| Frontend | React / Vue + TypeScript (or start with a CLI/spreadsheet prototype) | Component-based, easy to extend with new card types |
| Backend | Python (FastAPI) or Node.js (Express) | REST API, reusable across platforms |
| Database | SQLite initially → PostgreSQL later | Simple for a single machine, scales to multi-user later |
| Local-first | Consider a pure local CLI/desktop app first (no backend needed) | Reduces complexity in the first phase |

### 1.3 Suggested Directory Structure
```
srs-de-c1/
├── data/
│   ├── vocab_c1.csv          # Raw vocabulary data
│   └── examples.csv          # Example sentence / idiom library
├── core/
│   ├── models.py             # Data models (Card, Review, Deck)
│   ├── scheduler.py          # Spaced repetition algorithm (pluggable)
│   └── storage.py            # Persistence layer
├── api/                        # Phase 2: REST interface
├── cli/                        # Phase 1: command-line learning interface
├── web/                        # Phase 3: frontend UI
└── tests/
```

### 1.4 Extensibility Principles
1. **Algorithm abstraction layer**: `scheduler.py` defines a unified interface `schedule(card, quality) -> next_review_date`. SM-2, Leitner, and FSRS can all be swapped in without affecting upper-level code.
2. **Pluggable card types**: beyond the basic word–meaning card, future types like "fill-in-the-blank," "listening," or "sentence correction" cards can be added by implementing a common `Card` interface.
3. **Data/presentation separation**: vocabulary resources (CSV/database) are decoupled from UI logic, making it easier to plug in larger corpora or AI-generated content later.
4. **API-first**: even when starting with a CLI, design function calls as if they were future API calls, so the system can be upgraded to Web/App later with minimal rework.

---

## 2. Phased Development Plan (Simple to Complex)

| Phase | Goal | Core Deliverables |
|---|---|---|
| **Phase 0 (MVP)** | Get the "see word → self-rate → schedule next review" loop working | CLI program + SM-2 algorithm + CSV storage |
| **Phase 1** | Structure the data; support multiple decks | SQLite database; Card/Review tables |
| **Phase 2** | Enrich card content | Example sentences, collocations, common errors, proverbs go live |
| **Phase 3** | Users and statistics | Login, learning curve charts, accuracy stats, exportable reports |
| **Phase 4** | Web/App interface | React frontend + FastAPI backend, replacing the CLI |
| **Phase 5** | Intelligence features | AI-generated examples/error tips, audio playback, pronunciation scoring |
| **Phase 6** | Community and sharing | Shared decks, multi-user leaderboards, collaborative card editing |

> Recommendation: solidify Phase 0–1 first (1–2 weeks) to validate the algorithm before adding content and UI, to avoid premature optimization.

---

## 3. German C1 Vocabulary Resources (with usage, common errors, and proverbs)

Below is sample data that can go directly into `vocab_c1.csv` (common abstract/academic C1-level vocabulary):

| Word (part of speech) | Meaning | Example sentence | Common usage/collocation | Common mistake | Related proverb/idiom |
|---|---|---|---|---|---|
| **die Herausforderung** (f.) | challenge | *Der Klimawandel stellt eine große Herausforderung für die Menschheit dar.* | vor einer Herausforderung stehen; eine Herausforderung annehmen | Wrong preposition: should be *vor* ("facing a challenge"), not *für* | — |
| **gewährleisten** (v.) | to guarantee, ensure | *Die Regierung muss die Sicherheit der Bürger gewährleisten.* | Takes a direct accusative object, no preposition | Often wrongly followed by *für*: ❌ *gewährleisten für* | — |
| **sich befassen mit** (v.) | to deal with, study something | *Die Studie befasst sich mit den Ursachen der Inflation.* | Fixed construction with **mit + Dative** | Wrongly used with accusative: ❌ *sich befassen das Thema* | — |
| **im Hinblick auf** (prep. phrase) | with regard to, in view of | *Im Hinblick auf die Kosten sollten wir das Projekt überdenken.* | Takes **Accusative** | Mistakenly treated as requiring Dative | — |
| **die Auswirkung** (f.) | effect, impact | *Die Pandemie hatte weitreichende Auswirkungen auf die Wirtschaft.* | Auswirkung **auf + Akk.** | Wrongly using *für* instead of *auf* | — |
| **berücksichtigen** (v.) | to take into account | *Man sollte auch die Meinung der Minderheit berücksichtigen.* | Transitive verb, takes accusative | Confused with *rücksichtsvoll sein* | — |
| **die Voraussetzung** (f.) | precondition, prerequisite | *Gute Deutschkenntnisse sind die Voraussetzung für ein Studium in Deutschland.* | Voraussetzung **für** | — | *"Ohne Fleiß kein Preis."* (No pain, no gain) — pairs well with the idea that effort is a precondition for success |
| **ausschlaggebend** (adj.) | decisive | *Der Preis war für ihn ausschlaggebend.* | ausschlaggebend **für/sein** | Often misspelled as *ausschlagend* | — |
| **die Erkenntnis** (f.) | insight, realization | *Diese Erkenntnis hat sein Weltbild verändert.* | zu der Erkenntnis kommen, dass… | Confused with *Kenntnis* (knowledge) | *"Wer nicht wagt, der nicht gewinnt."* (Nothing ventured, nothing gained) |
| **die Bewältigung** (f.) | coping with, mastering | *Die Bewältigung des Alltags fällt vielen schwer.* | Bewältigung + Genitive | — | *"Aller Anfang ist schwer."* (All beginnings are hard) |

### Additional Common C1 Proverbs (can become a dedicated "proverb card" type)
- *"Der Apfel fällt nicht weit vom Stamm."* — Like father, like son
- *"Wer A sagt, muss auch B sagen."* — In for a penny, in for a pound
- *"Übung macht den Meister."* — Practice makes perfect
- *"Was du heute kannst besorgen, das verschiebe nicht auf morgen."* — Never put off until tomorrow what you can do today

> **Resource sourcing tip**: For authentic word frequency and example sentences, refer to the Goethe-Institut C1 word list, the DWDS corpus (dwds.de), and Duden's online dictionary example sentences, rather than inventing too many examples yourself — this ensures the language stays natural and idiomatic.

---

## 4. Data Model Diagram (ER Diagram)

```mermaid
erDiagram
    DECK ||--o{ CARD : contains
    CARD ||--o{ REVIEW : has
    CARD ||--o{ EXAMPLE : has
    USER ||--o{ DECK : owns
    USER ||--o{ REVIEW : performs

    USER {
        int id PK
        string username
        datetime created_at
    }
    DECK {
        int id PK
        int user_id FK
        string name
        string level "C1"
    }
    CARD {
        int id PK
        int deck_id FK
        string word
        string pos "part of speech"
        string meaning
        string common_error
        string proverb
        float ease_factor "SM-2 ease factor"
        int interval_days
        int repetitions
        datetime next_review_date
    }
    EXAMPLE {
        int id PK
        int card_id FK
        string sentence
        string usage_note
    }
    REVIEW {
        int id PK
        int card_id FK
        int user_id FK
        int quality "self-rated score 0-5"
        datetime reviewed_at
    }
```

---

## 5. Data Flow Diagram

```mermaid
flowchart TD
    A[User opens the learning screen] --> B[Scheduler queries today's due cards<br/>next_review_date <= today]
    B --> C[Show card: word / part of speech]
    C --> D[User recalls and flips the card]
    D --> E[Show: meaning / examples / common errors / proverb]
    E --> F[User self-rates 0-5]
    F --> G[SM-2 algorithm computes new<br/>ease_factor / interval / next_review_date]
    G --> H[Write Review record]
    H --> I[Update Card state]
    I --> J{More due cards?}
    J -- Yes --> B
    J -- No --> K[Show today's learning stats]
```

---

## 6. Rough Implementation Timeline

| Week | Task |
|---|---|
| Week 1 | Set up project structure; implement Card/Review data classes; implement SM-2 core function with unit tests |
| Week 2 | Complete CLI learning flow (load card → show → self-rate → reschedule); import 20-30 C1 words as test data |
| Week 3 | Migrate to SQLite; support multiple decks; fill in vocabulary fields (examples/common errors/proverbs) |
| Week 4 | Add learning statistics (accuracy, streak days, number of due cards) |
| Weeks 5-6 | Build FastAPI backend; build basic React frontend to replace the CLI |
| Later iterations | AI-generated examples/error hints, text-to-speech playback, shared vocabulary decks, mobile adaptation |

---

## 7. Algorithm Description: SM-2 (SuperMemo 2) Spaced Repetition

**Core idea**: review intervals grow exponentially as memory strengthens. The better you recall a card, the longer the next interval; a poor recall resets it.

**Input**: user self-rated quality `q` (0–5; 5 = perfect recall, <3 = forgotten, needs relearning)

**Three values updated after each review**:
1. **Ease Factor (EF)** (starts at 2.5, minimum 1.3):
   `EF_new = EF + (0.1 - (5 - q) * (0.08 + (5 - q) * 0.02))`
2. **Review interval**:
   - If `q < 3`: reset to 1 day (treated as forgotten, restart learning)
   - If `repetitions = 1`: interval = 1 day
   - If `repetitions = 2`: interval = 6 days
   - If `repetitions ≥ 3`: `interval = previous interval * EF`
3. **Next review date** = today + interval days

**Advantages**: simple to implement, doesn't require large amounts of historical data to run — well suited to the MVP stage.
**Future upgrade path**: the more modern **FSRS (Free Spaced Repetition Scheduler)** algorithm models two variables — memory "stability" and "retrievability" — using machine learning to fit an individual's forgetting curve, giving more accurate predictions. It can be added as an algorithm plugin in Phase 5+, and both algorithms can coexist behind the unified `scheduler` interface for A/B comparison.

---

## 8. Next Steps
1. Use the sample data in the tables above (10 words) to get the Phase 0 CLI prototype running, and verify that the SM-2 scheduling logic behaves as expected.
2. Gradually expand vocabulary resources to the full official Goethe-Institut C1 word list (roughly 2,000–2,500 words), prioritizing example sentences for high-frequency academic/current-affairs vocabulary.
3. If helpful, I can write the actual Phase 0 Python code (`models.py` + `scheduler.py` + a simple CLI), or add more C1 vocabulary CSV data next.
