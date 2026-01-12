# AI Project Planner - Szablony Promptów

Kolekcja szablonów promptów XML do planowania i implementacji aplikacji z wykorzystaniem zespołu Agentów AI w środowisku **Antigravity IDE**.

---

## Struktura Plików

| Plik | Opis | Użycie |
|------|------|--------|
| `01_ai_project_planner_basic.xml` | Podstawowy szablon planowania | Zbieranie wymagań, tworzenie specyfikacji |
| `02_agent_team_orchestration.xml` | Orkiestracja zespołu Agentów | Tworzenie i koordynacja zespołu AI |
| `03_dynamic_team_management.xml` | Zarządzanie dynamiczne | Skalowanie zespołu, obsługa zmian |
| `04_ai_project_planner_antigravity_full.xml` | **Pełna wersja zoptymalizowana** | Kompletny workflow w Antigravity |

---

## Szybki Start

### Użycie pełnego szablonu (rekomendowane)

1. Otwórz nową konwersację w Antigravity IDE
2. Wklej zawartość `04_ai_project_planner_antigravity_full.xml`
3. Odpowiadaj na pytania AI Project Planner
4. Zatwierdź plan implementacji
5. Obserwuj postęp w `.agents/status-board.md`

---

## Opis Szablonów

### 01 - Basic Planner

Podstawowy szablon do zbierania wymagań projektu:

- 8 faz planowania (discovery → devops)
- Walidacja danych
- Wewnętrzna analiza AI
- Generowanie dokumentacji

### 02 - Agent Orchestration

Rozszerzenie o autonomiczny zespół Agentów:

- Definicje typów Agentów (frontend, backend, QA, etc.)
- Struktura folderów `.agents/`
- Protokół komunikacji file-based
- Scheduling zadań

### 03 - Dynamic Management

Zarządzanie zespołem w trakcie projektu:

- Dodawanie/usuwanie Agentów
- Obsługa zmian zakresu
- Cykl życia Agentów
- Optymalizacja kosztów tokenów

### 04 - Antigravity Full (ZALECANY)

Kompletny prompt zoptymalizowany dla Antigravity IDE:

- Integracja z narzędziami Antigravity
- Strategia Workspaces
- Równoległe wykonanie
- Wszystkie funkcje z promptów 01-03

---

## Optymalizacje dla Antigravity

### Workspaces

```
MAIN WORKSPACE (projekt)
├── Kod produkcyjny
├── .agents/ (koordynacja)
└── docs/

OPCJONALNE OSOBNE WORKSPACES (duże projekty)
├── Frontend Workspace → Frontend Agent
├── Backend Workspace → Backend Agent
└── ...
```

### Kiedy rozdzielać na Workspaces?

- Projekt > 50 plików źródłowych
- Różne technologie frontend/backend
- Microservices architecture
- Zespół > 3 Agentów

### Narzędzia Antigravity

| Narzędzie | Optymalizacja |
|-----------|---------------|
| `task_boundary` | Oznaczaj granice zadań każdego Agenta |
| `view_file_outline` | Preferuj przed pełnym odczytem |
| `grep_search` | Nawigacja zamiast ładowania folderów |
| `notify_user` | Jedyna komunikacja w trybie task |
| Parallel calls | Grupuj niezależne operacje |

---

## Struktura Projektu z Agentami

```
/project-root/
├── .agents/
│   ├── orchestrator/
│   │   ├── team-config.yaml
│   │   ├── implementation-plan.md
│   │   └── task-queue.md
│   ├── shared/
│   │   ├── project-context.md
│   │   ├── blockers.md
│   │   └── questions-for-user.md
│   ├── [agent_id]/
│   │   ├── agent-config.yaml
│   │   ├── tasks.md
│   │   └── status.md
│   └── status-board.md
├── src/
├── tests/
└── docs/
```

---

## Typy Agentów

| ID | Nazwa | Specjalizacja |
|----|-------|---------------|
| `frontend` | Frontend Developer | UI, komponenty, responsywność |
| `backend` | Backend Developer | API, logika, bazy danych |
| `uiux` | UI/UX Designer | Design system, wireframes |
| `qa` | QA Engineer | Testy, automatyzacja |
| `devops` | DevOps Engineer | Infrastruktura, CI/CD |
| `security` | Security Specialist | Bezpieczeństwo, compliance |
| `docs` | Documentation | Dokumentacja techniczna |

---

## Cykl Życia Projektu

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  PLANNING   │────▶│    SETUP    │────▶│ EXECUTION   │
│  (wymagana  │     │  team &     │     │ (parallel   │
│  akceptacja)│     │  structure  │     │  agents)    │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
┌─────────────┐     ┌─────────────┐            │
│  DELIVERY   │◀────│VERIFICATION │◀───────────┘
│  (docs,     │     │  (QA,       │
│  deploy)    │     │  security)  │
└─────────────┘     └─────────────┘
```

---

## Komunikacja

### Format statusu Agenta

```markdown
# Agent Status: Frontend Developer
- State: working
- Task: TASK-001
- Progress: 75%
- Updated: 2026-01-12T18:30:00

## Completed
- [x] TASK-000: Setup project structure

## Pending
- [ ] TASK-002: Responsive design (deps: TASK-001)
```

### Zgłaszanie blokerów

```markdown
## 2026-01-12T18:30:00 - frontend_dev
**Type:** blocker
**Task:** TASK-001
**Content:**
Brak specyfikacji API dla endpoint /users.
Wymagana decyzja: format response.
```

---

## Autorzy

Wygenerowano przez AI Project Planner w środowisku Antigravity IDE.
