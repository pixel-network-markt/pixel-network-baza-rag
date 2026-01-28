# 🔧 Handbook Techniczny - Alternatywy & Przykłady

## 📨 Przykłady Payload'ów

### **Webhook #1: New Call Recording**

```json
{
  "contact_id": 42,
  "client_name": "Maria Nowak",
  "phone": "+48501234567",
  "audio_url": "https://voip-provider.com/recordings/call_2025-01-08_14-30.wav",
  "call_date": "2025-01-08T14:30:00Z"
}
```

### **Response Webhook #1:**
```json
{
  "status": "received",
  "message": "Nagranie rozmowy zaakceptowane do przetworzenia"
}
```

---

### **Webhook #2: Approve Offer**

```
POST /webhook/approve-offer?sheet_row_id=5
```

Opcjonalnie z body:
```json
{
  "approved_by": "user@pixelmarketing.agency",
  "modifications": {
    "price": "3000 PLN",
    "features_added": ["Wsparcie 24/7"]
  }
}
```

### **Response Webhook #2:**
```json
{
  "status": "approved",
  "message": "Oferta zaakceptowana, generuję PDF i wysyłam e-mail"
}
```

---

## 🔄 Alternatywy dla AssemblyAI

### **1. OpenAI Whisper API (Zalecane dla polskiego)**

**Zalety:**
- ✅ Lepsza obsługa polskiego
- ✅ Tańsze (~$0.02/min vs $0.10/min AssemblyAI)
- ✅ Integracja w n8n bez dodatkowego node

**Zamiana w workflow:**

Node "Transcribe with AssemblyAI" → HTTP Request:

```json
{
  "url": "https://api.openai.com/v1/audio/transcriptions",
  "method": "POST",
  "headers": {
    "Authorization": "Bearer YOUR_OPENAI_API_KEY"
  },
  "formData": {
    "file": "{{ $node['Download & Upload Audio to AssemblyAI'].binary.audio }}",
    "model": "whisper-1",
    "language": "pl",
    "prompt": "To jest rozmowa sprzedażowa między agentem a klientem. Zachowaj dokładność transkrypcji, szczególnie nazwy własne i liczby.",
    "response_format": "verbose_json"
  }
}
```

**Output (Whisper):**
```json
{
  "text": "Transkrypcja rozmowy...",
  "language": "pl",
  "duration": 720,
  "segments": [...]
}
```

---

### **2. Google Speech-to-Text**

**Setup:**
```bash
# 1. Enable Google Cloud API
gcloud services enable speech.googleapis.com

# 2. Create service account
gcloud iam service-accounts create n8n-speech --display-name="n8n Speech"

# 3. Grant permissions
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member=serviceAccount:n8n-speech@YOUR_PROJECT_ID.iam.gserviceaccount.com \
  --role=roles/speech.client
```

**n8n HTTP Node:**
```json
{
  "url": "https://speech.googleapis.com/v1/speech:recognize",
  "method": "POST",
  "headers": {
    "Authorization": "Bearer YOUR_GOOGLE_SPEECH_TOKEN"
  },
  "body": {
    "config": {
      "encoding": "LINEAR16",
      "sampleRateHertz": 16000,
      "languageCode": "pl-PL",
      "enableSpeakerDiarization": true,
      "diarizationSpeakerCount": 2
    },
    "audio": {
      "uri": "{{ $node['Parse Webhook Data'].json.audio_url }}"
    }
  }
}
```

---

## 📄 Alternatywy dla PDFMonkey

### **1. HTML-to-PDF via n8n (Darmowe)**

Zastąp "Generate PDF via PDFMonkey" na node Code:

```javascript
const html = $node["Generate HTML Offer Template"].json.html_content;

// Zwróć base64 PDF (wymaga puppeteer)
const puppeteer = require('puppeteer');
const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.setContent(html, { waitUntil: 'networkidle0' });
const pdf = await page.pdf({ format: 'A4', margin: '10mm' });
await browser.close();

return {
  pdf_base64: Buffer.from(pdf).toString('base64'),
  filename: `Oferta_${$node['Get Draft from Google Sheets'].json[0].client_name}.pdf`
};
```

⚠️ **Problem:** n8n bezpłatny nie ma puppeteer

**Rozwiązanie:** Użyj external API:

```json
{
  "url": "https://html2pdf.app/api/v1/convert",
  "method": "POST",
  "headers": {
    "Content-Type": "application/json"
  },
  "body": {
    "html": "{{ $node['Generate HTML Offer Template'].json.html_content }}",
    "apiKey": "YOUR_HTML2PDF_API_KEY"
  }
}
```

### **2. Zapier PDF Bridge + Google Drive**

```json
{
  "url": "https://hooks.zapier.com/hooks/catch/YOUR_ZAPIER_HOOK_ID/",
  "method": "POST",
  "body": {
    "html": "{{ base64($node['Generate HTML Offer Template'].json.html_content) }}",
    "filename": "Oferta_{{ $node['Get Draft from Google Sheets'].json[0].client_name }}.pdf"
  }
}
```

Zapier → PDF.co → Google Drive upload

---

## 📊 Alternatywy dla Google Sheets

### **1. Airtable (Lepszy dla workflow)**

**Setup:**
```
1. Base: Pixel Marketing CRM
2. Table: Call Summaries
3. Fields: contact_id, client_name, summary, offer_draft, email_draft, status
```

**n8n Node zamiast Google Sheets:**
```json
{
  "type": "n8n-nodes-base.airtable",
  "operation": "append",
  "authentication": "bearerToken",
  "baseId": "YOUR_AIRTABLE_BASE_ID",
  "tableId": "YOUR_AIRTABLE_TABLE_ID",
  "fields": {
    "contact_id": "{{ $node['Parse Webhook Data'].json.contact_id }}",
    "client_name": "{{ $node['Parse Webhook Data'].json.client_name }}",
    "summary": "{{ $node['Parse GPT Response'].json.summary }}",
    "offer_draft": "{{ JSON.stringify($node['Parse GPT Response'].json.offer_draft) }}",
    "email_draft": "{{ JSON.stringify($node['Parse GPT Response'].json.email_draft) }}",
    "status": "pending"
  }
}
```

**Zaletę:**
- ✅ Lepszy UI niż Sheets
- ✅ Automations bezpośrednio w Airtable
- ✅ Lepsze collaboration

### **2. Notion Database**

```json
{
  "type": "n8n-nodes-base.notion",
  "operation": "create",
  "databaseId": "YOUR_NOTION_DATABASE_ID",
  "properties": {
    "Contact ID": { "number": "{{ $node['Parse Webhook Data'].json.contact_id }}" },
    "Client Name": { "title": "{{ $node['Parse Webhook Data'].json.client_name }}" },
    "Summary": { "rich_text": "{{ $node['Parse GPT Response'].json.summary }}" },
    "Status": { "select": { "name": "pending" } }
  }
}
```

---

## 📧 Alternatywy dla Gmail

### **1. SendGrid (Masowa wysyłka, templates)**

```json
{
  "url": "https://api.sendgrid.com/v3/mail/send",
  "method": "POST",
  "headers": {
    "Authorization": "Bearer YOUR_SENDGRID_API_KEY",
    "Content-Type": "application/json"
  },
  "body": {
    "personalizations": [
      {
        "to": [
          {
            "email": "{{ $node['Get Draft from Google Sheets'].json[0].client_email }}",
            "name": "{{ $node['Get Draft from Google Sheets'].json[0].client_name }}"
          }
        ]
      }
    ],
    "from": {
      "email": "noreply@pixelmarketing.agency",
      "name": "Pixel Marketing"
    },
    "subject": "{{ JSON.parse($node['Get Draft from Google Sheets'].json[0].email_draft).subject }}",
    "content": [
      {
        "type": "text/html",
        "value": "{{ JSON.parse($node['Get Draft from Google Sheets'].json[0].email_draft).body }}"
      }
    ],
    "attachments": [
      {
        "content": "{{ $node['Get PDF Download Link'].json.pdf_base64 }}",
        "type": "application/pdf",
        "filename": "Oferta.pdf",
        "disposition": "attachment"
      }
    ]
  }
}
```

### **2. Brevo/Sendinblue**

```json
{
  "url": "https://api.brevo.com/v3/smtp/email",
  "method": "POST",
  "headers": {
    "api-key": "YOUR_BREVO_API_KEY",
    "Content-Type": "application/json"
  },
  "body": {
    "sender": {
      "name": "Pixel Marketing",
      "email": "noreply@pixelmarketing.agency"
    },
    "to": [
      {
        "email": "{{ $node['Get Draft from Google Sheets'].json[0].client_email }}",
        "name": "{{ $node['Get Draft from Google Sheets'].json[0].client_name }}"
      }
    ],
    "subject": "{{ JSON.parse($node['Get Draft from Google Sheets'].json[0].email_draft).subject }}",
    "htmlContent": "{{ JSON.parse($node['Get Draft from Google Sheets'].json[0].email_draft).body }}"
  }
}
```

---

## 🎯 Integracja z CRM (HubSpot, Pipedrive)

### **HubSpot - Utwórz Deal**

Po wysłaniu oferty:

```json
{
  "type": "n8n-nodes-base.hubspot",
  "operation": "create",
  "resource": "deal",
  "properties": {
    "dealname": "Oferta dla {{ $node['Get Draft from Google Sheets'].json[0].client_name }}",
    "dealstage": "qualificationstage",
    "amount": "{{ parseFloat($node['Parse GPT Response'].json.offer_draft.price_options[0].price.replace(' PLN', '').replace(',', '.')) }}",
    "hubspot_owner_id": "YOUR_OWNER_ID",
    "associated_contact": "{{ $node['Get Draft from Google Sheets'].json[0].contact_id }}"
  }
}
```

### **Pipedrive - Utwórz Deal**

```json
{
  "url": "https://YOUR_SUBDOMAIN.pipedrive.com/v1/deals",
  "method": "POST",
  "headers": {
    "Content-Type": "application/json"
  },
  "body": {
    "title": "Oferta dla {{ $node['Get Draft from Google Sheets'].json[0].client_name }}",
    "value": "{{ parseFloat($node['Parse GPT Response'].json.offer_draft.price_options[0].price) * 100 }}",
    "currency": "PLN",
    "person_id": "{{ $node['Get Draft from Google Sheets'].json[0].contact_id }}",
    "status": "open",
    "api_token": "YOUR_PIPEDRIVE_API_TOKEN"
  }
}
```

---

## 🔔 Alternatywy dla Slack

### **Microsoft Teams**

```json
{
  "url": "https://outlook.webhook.office.com/webhookb2/YOUR_WEBHOOK_URL",
  "method": "POST",
  "jsonBody": true,
  "body": {
    "@type": "MessageCard",
    "@context": "https://schema.org/extensions",
    "summary": "Email oferty wysłany",
    "themeColor": "0078D4",
    "sections": [
      {
        "activityTitle": "✅ Oferta wysłana",
        "activitySubtitle": "{{ $node['Get Draft from Google Sheets'].json[0].client_name }}",
        "facts": [
          {
            "name": "Email",
            "value": "{{ $node['Send Email via Gmail'].json.recipient }}"
          }
        ]
      }
    ]
  }
}
```

### **Discord**

```json
{
  "url": "YOUR_DISCORD_WEBHOOK_URL",
  "method": "POST",
  "jsonBody": true,
  "body": {
    "content": "✅ Email oferty wysłany do **{{ $node['Get Draft from Google Sheets'].json[0].client_name }}**",
    "embeds": [
      {
        "color": 3066993,
        "fields": [
          {
            "name": "Klient",
            "value": "{{ $node['Get Draft from Google Sheets'].json[0].client_name }}",
            "inline": true
          },
          {
            "name": "Email",
            "value": "{{ $node['Send Email via Gmail'].json.recipient }}",
            "inline": true
          }
        ]
      }
    ]
  }
}
```

---

## ⏰ Zaawansowane: Scheduling Follow-up

Dodaj **Webhook #3** do wysłania follow-up reminder po 3 dniach:

```json
{
  "type": "n8n-nodes-base.wait",
  "waitTime": 3,
  "unit": "days",
  "triggerOn": "exactTime"
}
```

Po:
```json
{
  "email": "{{ $node['Get Draft from Google Sheets'].json[0].client_email }}",
  "subject": "Przypomnienie: Twoja oferta czeka 📋",
  "body": "Cześć {{ $node['Get Draft from Google Sheets'].json[0].client_name }},\n\nChciałem przypomnieć o ofercie, którą wysłaliśmy 3 dni temu...",
  "type": "n8n-nodes-base.sendEmail"
}
```

---

## 🔐 Advanced: Webhook Security

Dodaj **Basic Auth** do obu webhoków:

```json
{
  "parameters": {
    "path": "new-call",
    "authentication": "basicAuth",
    "basicAuthUser": "pixel-bot",
    "basicAuthPassword": "{{ env('WEBHOOK_PASSWORD') }}",
    "responseMode": "onReceived"
  }
}
```

**Testowanie z Basic Auth:**
```bash
curl -X POST https://your-n8n.cloud/webhook/new-call \
  -u "pixel-bot:WEBHOOK_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"contact_id": 1, ...}'
```

---

## 📊 Performance Optimization

### **Problem:** Workflow zbyt długo się wykonuje

**Rozwiązania:**

1. **Parallel Execution (Save DataBase):**
   - Usuń "Wait for Transcription" → Użyj AssemblyAI polling
   - Lub użyj **Webhook z AssemblyAI** (callback)

2. **Async Jobs:**
   - Zapisz do Sheets natychmiast (pending)
   - Uruchom transkrypcję async
   - Callback webhook aktualizuje Sheets

---

## 🐛 Debugging Checklist

```
□ API keys są prawidłowe (test credentials)
□ Google Sheets "Call Summaries" ma wszystkie kolumny
□ audio_url jest dostępny (check headers, CORS)
□ GPT zwraca valid JSON (sprawdź w n8n Logs)
□ Email recipient ma adres e-mail
□ PDF template jest aktywny na PDFMonkey
□ Slack webhook URL jest do aktywnego channel
```

---

**Last Updated:** 2025-01-08  
**Pixel Marketing - Automation Team**
