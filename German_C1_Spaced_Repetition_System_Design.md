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

## 8. Classes and Modules

### 8.1 Module Overview

```
core/
├── models.py       # Pure data structures, no business logic
├── scheduler.py    # Spaced repetition algorithm (pluggable)
├── storage.py      # Data persistence (pluggable)
├── session.py       # Study session orchestration (core business logic)
├── importer.py     # Vocabulary data import
└── stats.py         # Statistics computation
cli/
└── main.py          # Command-line interface (presentation layer)
```

The core design idea: use the **Strategy Pattern** to make the algorithm swappable, and the **Repository Pattern** to make storage swappable, so the system can evolve from Phase 0 to Phase 4 without rewrites.

### 8.2 `models.py` — Data Model Layer

Implementation: use Python `dataclass` — lightweight, no ORM dependency, easy to map later directly to SQLite tables or a Pydantic schema.

```python
from dataclasses import dataclass, field
from datetime import datetime, date
from typing import Optional

@dataclass
class Card:
    id: Optional[int]
    deck_id: int
    word: str
    pos: str                 # part of speech
    meaning: str
    example: str
    usage_note: str = ""
    common_error: str = ""
    proverb: str = ""
    ease_factor: float = 2.5
    interval_days: int = 0
    repetitions: int = 0
    next_review_date: date = field(default_factory=date.today)

@dataclass
class Review:
    id: Optional[int]
    card_id: int
    quality: int              # 0-5
    reviewed_at: datetime = field(default_factory=datetime.now)

@dataclass
class Deck:
    id: Optional[int]
    name: str
    level: str = "C1"
```

`Card` stores `ease_factor / interval_days / repetitions` directly, so each card carries its own algorithm state — `scheduler` only needs to read/write these fields, no extra table lookups required.

### 8.3 `scheduler.py` — Algorithm Layer (Strategy Pattern)

Implementation: define an abstract base class (`ABC`); SM-2 is the first concrete implementation. Adding FSRS later just means adding a new class — `session.py` doesn't need to change.

```python
from abc import ABC, abstractmethod
from datetime import date, timedelta
from .models import Card

class Scheduler(ABC):
    @abstractmethod
    def schedule(self, card: Card, quality: int) -> Card:
        """Update the card's state based on self-rated quality (0-5), and return the updated Card"""
        ...

class SM2Scheduler(Scheduler):
    def schedule(self, card: Card, quality: int) -> Card:
        if quality < 3:
            card.repetitions = 0
            card.interval_days = 1
        else:
            card.repetitions += 1
            if card.repetitions == 1:
                card.interval_days = 1
            elif card.repetitions == 2:
                card.interval_days = 6
            else:
                card.interval_days = round(card.interval_days * card.ease_factor)

        card.ease_factor = max(
            1.3,
            card.ease_factor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
        )
        card.next_review_date = date.today() + timedelta(days=card.interval_days)
        return card
```

**Key point**: `session.py` only depends on the abstract `Scheduler` interface. Which concrete implementation is used is passed in via **dependency injection**, e.g.:

```python
session = StudySession(scheduler=SM2Scheduler(), repo=SQLiteCardRepository(...))
```

To A/B test FSRS later, you just swap in `FSRSScheduler()` — no other code changes needed.

### 8.4 `storage.py` — Persistence Layer (Repository Pattern)

Implementation: define an abstract interface `CardRepository` first. Phase 0 uses a CSV implementation, Phase 1 swaps in a SQLite implementation — the upper-level code stays the same.

```python
from abc import ABC, abstractmethod
from typing import List
from datetime import date
from .models import Card, Review

class CardRepository(ABC):
    @abstractmethod
    def get_due_cards(self, deck_id: int, on_date: date) -> List[Card]: ...
    @abstractmethod
    def save(self, card: Card) -> None: ...
    @abstractmethod
    def add_review(self, review: Review) -> None: ...

class SQLiteCardRepository(CardRepository):
    def __init__(self, db_path: str):
        import sqlite3
        self.conn = sqlite3.connect(db_path)
        self._init_schema()

    def _init_schema(self):
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS card (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                deck_id INTEGER, word TEXT, pos TEXT, meaning TEXT,
                example TEXT, usage_note TEXT, common_error TEXT, proverb TEXT,
                ease_factor REAL, interval_days INTEGER, repetitions INTEGER,
                next_review_date TEXT
            )
        """)
        # the review table works the same way...

    def get_due_cards(self, deck_id, on_date):
        cur = self.conn.execute(
            "SELECT * FROM card WHERE deck_id=? AND next_review_date<=?",
            (deck_id, on_date.isoformat())
        )
        return [self._row_to_card(r) for r in cur.fetchall()]

    def save(self, card: Card):
        self.conn.execute(
            """UPDATE card SET ease_factor=?, interval_days=?, repetitions=?,
               next_review_date=? WHERE id=?""",
            (card.ease_factor, card.interval_days, card.repetitions,
             card.next_review_date.isoformat(), card.id)
        )
        self.conn.commit()
```

In Phase 0, if you don't want to touch a database yet, you can write a `CsvCardRepository` first with the exact same interface — it just reads/writes a CSV file internally. That's the value of the repository pattern: **the upper-level business logic has no idea where the data actually lives.**

### 8.5 `session.py` — Business Logic Orchestration Layer (Core)

Implementation: this is the only class that "knows" both the scheduler and the repository exist. Both are injected via the constructor; the class itself doesn't care about their concrete implementations — it's only responsible for orchestrating the flow.

```python
from datetime import date
from .models import Review
from .scheduler import Scheduler
from .storage import CardRepository

class StudySession:
    def __init__(self, scheduler: Scheduler, repo: CardRepository):
        self.scheduler = scheduler
        self.repo = repo

    def get_today_cards(self, deck_id: int):
        return self.repo.get_due_cards(deck_id, date.today())

    def submit_answer(self, card, quality: int):
        updated_card = self.scheduler.schedule(card, quality)
        self.repo.save(updated_card)
        self.repo.add_review(Review(id=None, card_id=card.id, quality=quality))
        return updated_card
```

Mapping back to the data flow diagram in Section 5: `get_today_cards` = "query due cards", `submit_answer` = the entire chain of "self-rate → algorithm computes → write back to database."

### 8.6 `importer.py` — Vocabulary Import

Implementation: use the standard `csv` library to convert the vocabulary table (word/example/common error/proverb) directly into `Card` objects and batch-insert them.

```python
import csv
from .models import Card

def import_from_csv(path: str, deck_id: int) -> list[Card]:
    cards = []
    with open(path, encoding="utf-8") as f:
        for row in csv.DictReader(f):
            cards.append(Card(
                id=None, deck_id=deck_id,
                word=row["word"], pos=row["pos"], meaning=row["meaning"],
                example=row["example"], usage_note=row.get("usage_note", ""),
                common_error=row.get("common_error", ""),
                proverb=row.get("proverb", "")
            ))
    return cards
```

### 8.7 `stats.py` — Statistics Layer (only needed in Phase 3, interface reserved early)

```python
from .storage import CardRepository

class StatsService:
    def __init__(self, repo: CardRepository):
        self.repo = repo

    def accuracy_rate(self, deck_id: int) -> float:
        # Percentage of reviews with quality >= 3
        ...

    def streak_days(self, deck_id: int) -> int:
        ...
```

### 8.8 `cli/main.py` — Presentation Layer

Implementation: handles only input/output; all business logic is delegated to `StudySession`. This way, when you later switch to FastAPI/React, nothing under `core/` needs to change at all.

```python
from core.session import StudySession
from core.scheduler import SM2Scheduler
from core.storage import SQLiteCardRepository

def main():
    session = StudySession(SM2Scheduler(), SQLiteCardRepository("srs.db"))
    for card in session.get_today_cards(deck_id=1):
        print(f"\nWord: {card.word} ({card.pos})")
        input("Press Enter to see the meaning...")
        print(f"Meaning: {card.meaning}\nExample: {card.example}")
        print(f"Common error: {card.common_error}\nProverb: {card.proverb}")
        q = int(input("Self-rate 0-5: "))
        session.submit_answer(card, q)

if __name__ == "__main__":
    main()
```

### 8.9 Design Pattern Summary

| Concept | Design Pattern | Benefit |
|---|---|---|
| Swappable algorithm (SM-2 → FSRS) | Strategy Pattern | Adding a new algorithm doesn't touch business code |
| Swappable storage (CSV → SQLite → PostgreSQL) | Repository Pattern | Switching databases doesn't touch business code |
| `session` assembles `scheduler` + `repo` | Dependency Injection | Makes unit testing easy (mock objects can be passed in) |
| Future Web/App | Separation of presentation and business layers | CLI/React/FastAPI all call the same `core` |

The benefit of this structure: **every step from Phase 0 to Phase 4 is just "add a new class" or "swap an implementation" — `core/models.py` and `core/session.py` barely need to change.**

---

## 9. Current Status and Next Steps

**Implemented so far** (a runnable Phase 0/1 prototype, `srs-de-c1/`):
- All modules in Section 8 (`models.py`, `scheduler.py` with SM-2, `storage.py` with both SQLite and CSV repositories, `session.py`, `importer.py`, `stats.py`) are written and unit-tested (5/5 tests passing).
- A working CLI (`cli/main.py`) with `init` / `study` / `stats` commands.
- The vocabulary set has grown from the original 10-word sample to **70 C1 words**, covering nouns, fixed-preposition verbs, adjectives, and higher-level connectors/phrases, each with an example sentence, usage note, common mistake, and (where a natural fit exists) a related proverb.
- End-to-end flow verified manually: import → study → SM-2 reschedules cards → stats correctly reports accuracy, streak, and due-card counts.

**Next steps**:
1. Gradually expand vocabulary resources toward the full official Goethe-Institut C1 word list (roughly 2,000–2,500 words), prioritizing example sentences for high-frequency academic/current-affairs vocabulary.
2. Implement an `FSRSScheduler` alongside `SM2Scheduler` to validate that the Strategy Pattern truly allows a "zero-change" algorithm swap, and optionally A/B compare the two.
3. Wrap `StudySession` in a FastAPI backend and build a basic React frontend (Phase 4), replacing the CLI without touching `core/`.
