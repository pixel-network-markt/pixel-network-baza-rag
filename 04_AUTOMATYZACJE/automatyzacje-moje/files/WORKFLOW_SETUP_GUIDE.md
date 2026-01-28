# 📋 Instrukcja Konfiguracji Workflow n8n - Automatyzacja Ofert

**Workflow:** Call Recording to Offer Automation  
**Dla:** Pixel Marketing (agencja freelancerska)  
**Status:** Gotowy do importu i konfiguracji

---

## 🚀 Kroki Instalacji

### 1. Importuj JSON do n8n

1. Otwórz dashboard n8n (https://your-instance.n8n.cloud)
2. Kliknij **+ Create** → **From URL** lub **Import from file**
3. Wklej zawartość `pixel-call-automation-workflow.json`
4. Kliknij **Import**

---

## 🔑 Konfiguracja Credentials (Placeholder Keys)

Zamień wszystkie `YOUR_*` na rzeczywiste klucze:

### **AssemblyAI (Transkrypcja)**
- Wejdź do https://www.assemblyai.com
- Dashboard → **API Token**
- Zamień: `YOUR_ASSEMBLYAI_API_KEY`

### **OpenAI (GPT-4o)**
- https://platform.openai.com/api-keys
- Utwórz nowy klucz API
- Zamień: `YOUR_OPENAI_API_KEY`

### **Google Sheets & Gmail**
- https://console.cloud.google.com
- Utwórz nowy projekt → OAuth 2.0
- Zaauthoryzuj Scopes: `https://www.googleapis.com/auth/spreadsheets` + `https://www.googleapis.com/auth/gmail.send`
- Zamień:
  - `YOUR_GOOGLE_CLIENT_ID`
  - `YOUR_GOOGLE_CLIENT_SECRET`
  - `YOUR_SPREADSHEET_ID` (ID Twojego arkusza)

### **PDFMonkey**
- https://www.pdfmonkey.io
- Settings → API Key
- Utwórz template HTML na PDFMonkey
- Zamień: `YOUR_PDFMONKEY_API_KEY` + `YOUR_PDFMONKEY_TEMPLATE_ID`

### **Slack Webhook (Notyfikacje)**
- https://api.slack.com/apps
- Utwórz nową aplikację
- Przejdź do **Incoming Webhooks** → Utwórz nowy webhook
- Zamień: `YOUR_SLACK_WEBHOOK_ID`

---

## 📊 Przygotowanie Google Sheets

Utwórz arkusz z nazwą **"Call Summaries"** zawierający kolumny:

| Kolumna | Typ | Notatki |
|---------|-----|---------|
| contact_id | Number | ID klienta (unique key) |
| client_name | Text | Imię i nazwisko |
| phone | Text | Numer telefonu |
| call_date | Date | Data rozmowy |
| summary | Text (long) | Podsumowanie z GPT |
| key_needs | Text (long) | JSON z potrzebami |
| budget | Text | Wspomniane budżety |
| offer_draft | Text (long) | JSON oferty |
| email_draft | Text (long) | JSON e-maila |
| status | Text | "pending" / "approved" / "sent" |
| pdf_sent_at | DateTime | Kiedy wysłano PDF |
| email_recipient | Email | Adres e-mail klienta |
| created_at | DateTime | Timestamp utworzenia |

---

## 🔗 Webhook Endpoints

Workflow ma **2 webhooki**:

### **Webhook 1: Nowe nagranie rozmowy**
```
POST https://n8n-instance.com/webhook/new-call
Content-Type: application/json

{
  "contact_id": 123,
  "client_name": "Jan Kowalski",
  "phone": "+48123456789",
  "audio_url": "https://example.com/recording.wav",
  "call_date": "2025-01-08"
}
```

**Co się dzieje:**
- ✅ Audio transkrybuje się (AssemblyAI)
- ✅ GPT analizuje i generuje ofertę
- ✅ Wynik zapisuje się do Sheets (status: **pending**)
- ✅ Slack/Email notyfikacja

### **Webhook 2: Akceptacja oferty**
```
POST https://n8n-instance.com/webhook/approve-offer?sheet_row_id=1
```

**Co się dzieje:**
- ✅ Czyta draft z Sheets
- ✅ Generuje PDF (PDFMonkey)
- ✅ Wysyła e-mail Gmail z PDF
- ✅ Aktualizuje status na "sent"
- ✅ Slack notyfikacja sukcesu

---

## 🛠️ Opis Węzłów

### **Fase 1: Transkrypcja**

1. **Webhook - New Call Recording** → Trigger, czeka na nagranie
2. **Parse Webhook Data** → Ekstraktuje JSON (contact_id, client_name, audio_url)
3. **Download & Upload Audio to AssemblyAI** → Wysyła audio do AssemblyAI
4. **Transcribe with AssemblyAI** → Inicjalizuje transkrypcję + speaker diarization
5. **Wait for Transcription** → Czeka 60 sekund na przetworzenie
6. **Get Transcription Result** → Pobiera wynik transkrypcji
7. **Check Transcription Status** → Weryfikuje sukces, wyrzuca błąd jeśli failed

### **Fase 2: AI Analiza**

8. **GPT-4o - Generate Summary & Offer** → Analizuje transkrypcję, generuje JSON:
   - summary (3-4 zdania)
   - key_needs (tablica)
   - budget_mentions (string)
   - next_steps (tablica)
   - offer_draft (struktura z title, description, price_options)
   - email_draft (subject + body)

9. **Parse GPT Response** → Parsuje JSON od GPT (walidacja)
10. **Save Draft to Google Sheets** → Zapisuje w "Call Summaries" (status: pending)

### **Fase 3: Akceptacja & PDF**

11. **Webhook - Approve Offer** → Trigger #2, czeka na akceptację
12. **Parse Approval Webhook** → Ekstraktuje row_id
13. **Get Draft from Google Sheets** → Czyta draft z Sheets
14. **Generate HTML Offer Template** → Tworzy HTML na podstawie JSON oferty
15. **Generate PDF via PDFMonkey** → Konwertuje HTML → PDF
16. **Wait for PDF Generation** → Czeka 10 sekund
17. **Get PDF Download Link** → Pobiera URL do pobranego PDF

### **Fase 4: Wysłanie & Update**

18. **Send Email via Gmail** → Wysyła e-mail z linkiem do PDF
19. **Update Sheets - Mark as Sent** → Zmienia status na "approved"

### **Notyfikacje & Obsługa Błędów**

20. **Slack Notification - Success** → Wysyła wiadomość Slack (✅)
21. **Slack Notification - Error** → Wysyła alert (❌) przy błędzie
22. **Email Notification - Error** → Wysyła e-mail tech@pixelmarketing.agency

### **RODO Compliance**

23. **Schedule Audio Cleanup (RODO)** → Notuje datę usunięcia audio (7 dni)

---

## 🤖 Prompt GPT (dokładny tekst)

```
Jesteś ekspertem w sprzedaży i komunikacji biznesowej. Analizujesz nagrania rozmów sprzedażowych 
i generujesz profesjonalne podsumowania, oferty i e-maile follow-up.

Przeanalizuj poniższą transkrypcję rozmowy telefonicznej i wygeneruj JSON z następującymi polami:

1. summary - podsumowanie rozmowy (3-4 zdania)
2. key_needs - lista głównych potrzeb klienta (tablica stringów)
3. budget_mentions - wszelkie wzmianki o budżecie (string)
4. next_steps - proponowane następne kroki (tablica stringów)
5. offer_draft - struktura zawierająca:
   - title: nazwa oferty (string)
   - description: opis (2-3 zdania, string)
   - price_options: tablica z obiektami {name: string, price: string (np. "2500 PLN"), 
     features: [lista cech]}
6. email_draft - struktura zawierająca:
   - subject: temat e-maila (string)
   - body: treść e-maila (profesjonalna, nawiązująca do rozmowy, string, max 500 słów)

Odpowiedź MUSI być prawidłowym JSON'em bez markdown'u.

Transkrypcja: [TRANSKRYPCJA]
Imię klienta: [CLIENT_NAME]
Data rozmowy: [CALL_DATE]
```

---

## 📋 Zmienne Środowiskowe (Environment)

Dodaj do n8n Environment Variables:

```bash
ASSEMBLYAI_API_KEY=sk-...
OPENAI_API_KEY=sk-...
GOOGLE_SHEETS_ID=1A2b3C4d5E6f7G8h9I0j
PDFMONKEY_API_KEY=pk_...
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
GMAIL_FROM_EMAIL=noreply@pixelmarketing.agency
TECH_EMAIL=tech@pixelmarketing.agency
```

---

## ⚠️ Błędy i Troubleshooting

### **"Transkrypcja wciąż się przetwarza"**
- ❌ AssemblyAI potrzebuje więcej czasu (audio >10 min)
- ✅ Zwiększ `waitTime` w węźle "Wait for Transcription" (z 60 na 120+ sekund)

### **"Nie można sparsować JSON od GPT"**
- ❌ GPT zwrócił markdown zamiast czystego JSON
- ✅ Zwiększ `temperature` w GPT na 0.5 (mniej kreatywności)

### **"Brak sheet_row_id w żądaniu"**
- ❌ Webhook #2 nie otrzymał parametru
- ✅ Upewnij się, że wysyłasz: `/approve-offer?sheet_row_id=2`

### **"Błąd autoryzacji Gmail"**
- ❌ Token OAuth wygasł
- ✅ Re-autoryzuj w credentials → Google OAuth2 → "Test connection"

---

## 🔒 RODO & Bezpieczeństwo

✅ **Audio Cleanup:** Workflow automatycznie notuje datę usunięcia (7 dni po uploadzie)  
✅ **Encryption:** Wszystkie API keys przechowywane są w n8n Secret Management  
✅ **Access Control:** Webhooki chronione przez n8n (Default: publiczne, możesz dodać Basic Auth)

**Dodatkowa ochrona webhooka:**
```json
{
  "options": {
    "authentication": "basicAuth",
    "basicAuthUser": "pixel-workflow",
    "basicAuthPassword": "VERY_STRONG_PASSWORD"
  }
}
```

---

## 📈 Monitoring & Logs

1. **Dashboard n8n** → Executions → Sprawdzaj status każdego uruchomienia
2. **Slack Channel** → Wszystkie sukcesy/błędy wysyłane w real-time
3. **Sheets "Logs"** (opcjonalnie) → Utwórz dodatkowy sheet na logi

---

## 🎯 Testowanie

### **Test Webhook #1:**
```bash
curl -X POST https://your-n8n.cloud/webhook/new-call \
  -H "Content-Type: application/json" \
  -d '{
    "contact_id": 999,
    "client_name": "Test Klient",
    "phone": "+48111222333",
    "audio_url": "https://www.sample-videos.com/audio/mp3/crowd-cheering.mp3",
    "call_date": "2025-01-08"
  }'
```

### **Test Webhook #2:**
```bash
curl -X POST "https://your-n8n.cloud/webhook/approve-offer?sheet_row_id=1"
```

---

## 🚀 Deployment

**Rekomendacja:** Uruchom workflow w trybie **Always Active**

Settings → Execution:
- ✅ Auto-start on server restart
- ✅ Save execution data: "all"
- ✅ Save execution progress: "false" (dla performance)

---

## 📞 Wsparcie

W razie pytań:
- 📧 hello@pixelmarketing.agency
- 💬 Tech support: tech@pixelmarketing.agency

**Last Updated:** 2025-01-08  
**n8n Version:** v1.40+
