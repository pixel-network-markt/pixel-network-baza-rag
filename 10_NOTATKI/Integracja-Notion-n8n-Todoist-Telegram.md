# Integracja Notion + n8n + Todoist + Telegram

## Problem
- iPhone Notes = burdel
- Notion = główny hub
- Todoist = tasków
- Telegram = komunikacja z agentami

## Rozwiązanie
Zautomatyzować przepływ danych między systemami za pomocą n8n.

## Architektura

```
┌─────────────────────────────────────────────────────┐
│                  EKOSYSTEM PRACY                     │
└─────────────────────────────────────────────────────┘

iPhone
  ├─ Notatki (usuń - chaos)
  └─ Notion (główny hub)

        ↓

Notion Database
  ├─ Notatki
  ├─ Pomysły
  ├─ Tasków (sync)
  └─ Projekty

        ↓ n8n (automatyzacja)

Telegram ←→ Agent AI ←→ Todoist
  │                        │
  └──→ Notion (log) ←───────┘

        ↓ (kontext)

BAZA RAG (procesy, szablony, wiedza)
```

## Przepływy

### 1. Telegram → Notion (notatka)
```
Ty na Telegramie:
"Zapisz ideę: nowy feature do strony"

↓

n8n:
- Przechwytuje wiadomość
- Wysyła do Claude (Notion format)
- Tworzy entry w Notion

↓

Notion:
- Nowa notatka w database
```

### 2. Notion → Todoist (task)
```
W Notion:
- Zaznaczysz "Add to Todoist"

↓

n8n trigger:
- Czyta zmianę w Notion
- Formatuje dane
- Tworzy task w Todoist

↓

Todoist:
- Nowy task na Mac/iPhone
```

### 3. Telegram → Todoist (szybki task)
```
Ty:
"#task Przygotować ofertę do jutra"

↓

Agent czyta:
- BAZA RAG (procesy)
- Notion (kontekst)
- Telegram (polecenie)

↓

n8n:
- Tworzy task w Todoist
- Loguje w Notion

↓

Todoist + Notion:
- Wszystko zsynchronizowane
```

## Potrzebne Integracje

- [ ] Notion API (zapytaj o token)
- [ ] Todoist API (✅ już skonfigurowana)
- [ ] Telegram Bot (sprawdzić istniejący)
- [ ] Claude API (✅ już skonfigurowana)

## STATUS

- Todoist Automat: Wyłączony (czeka na ulepszenie z natywnym node)
- Telegram Bot: Wyłączony (czeka na integrację z Notion)
- n8n RAG Agent: Wyłączony (czeka na podłączenie do BAZA RAG)

## NEXT STEPS

1. [ ] Wyjaśnić strukturę Notion
2. [ ] Ustawić Notion API
3. [ ] Przebudować workflow Todoist (natywny node)
4. [ ] Połączyć Telegram + Notion + Todoist
5. [ ] Testować
6. [ ] Dokumentować użycie

---

**Ostatnia aktualizacja:** 2026-01-28
**Status:** Planning phase
