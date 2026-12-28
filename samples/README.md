# Sample Webhook Test Payloads

Use these `curl` commands against any n8n **Test URL** after opening the corresponding workflow and clicking **Listen for test event**.

## 01 - Inbound AI Lead Qualifier

```bash
curl -X POST http://localhost:5678/webhook-test/inbound-lead-qualifier \
  -H "Content-Type: application/json" \
  -d '{
    "name": "  Sarah   Jenkins ",
    "email": "Sarah@GrowthOps.io",
    "phone": "+1 (415) 555-0192",
    "company": "GrowthOps Studio",
    "source": "landing-page",
    "message": "We need an automated n8n pipeline connecting Tally forms to HubSpot and Telegram alerts this week. Budget approved."
  }'
```

## 06 - WhatsApp Cloud API Webhook

```bash
curl -X POST http://localhost:5678/webhook-test/whatsapp-cloud-webhook \
  -H "Content-Type: application/json" \
  -d '{
    "entry": [{
      "changes": [{
        "value": {
          "contacts": [{ "profile": { "name": "Omar Hassan" } }],
          "messages": [{
            "from": "971501234567",
            "type": "text",
            "text": { "body": "Hi, can I book a demo call and get a quote for automating our clinic bookings?" }
          }]
        }
      }]
    }]
  }'
```

## 07 - E-Commerce VIP Order / Abandoned Cart

```bash
curl -X POST http://localhost:5678/webhook-test/ecommerce-order-events \
  -H "Content-Type: application/json" \
  -d '{
    "eventType": "abandoned_cart",
    "customer": { "first_name": "Nadia", "last_name": "Mansour", "email": "nadia@example.com" },
    "currency": "USD",
    "total_price": 185,
    "abandoned_checkout_url": "https://store.example.com/checkouts/recover-123",
    "line_items": [
      { "title": "Heavyweight Oversized Hoodie", "quantity": 2 }
    ]
  }'
```

## 08 - Supabase pgvector RAG Document Ingestion

```bash
curl -X POST http://localhost:5678/webhook-test/rag-ingest-document \
  -H "Content-Type: application/json" \
  -d '{
    "docId": "onboarding-sop-v1",
    "source": "internal-wiki",
    "text": "Our support team responds to priority SLA tickets within 2 hours during business days. All webhook integrations must validate HMAC signatures on raw request bodies before parsing JSON payloads."
  }'
```
