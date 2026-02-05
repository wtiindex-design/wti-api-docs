# World Tension Index (WTI) API

World Tension Index (WTI) is a real-time geopolitical tension indicator derived from global news signals (GDELT).

This repository provides a Cloudflare Workers based API service.

---

## 🌍 Base URL

https://wti-api.wti-index.workers.dev

---

## 🔓 Public Endpoint (Free)

### GET /api/latest

Returns the latest WTI value.

#### Example

GET /api/latest

#### Response

{
  "ok": true,
  "ts": "2026-02-04T10:30:00.000Z",
  "index_value": 22,
  "status": "LOW",
  "tension_points": 120,
  "norm_4h": 31445,
  "ratio": 0.0038,
  "algo_version": "v2.9.1",
  "updated_at": "2026-02-04T11:31:05Z"
}

Rate limit: approx 30 requests / minute (shared public bucket).

---

## 🔐 Paid API (API Key Required)

Header:

X-API-Key: YOUR_API_KEY

### GET /api/history?hours=24

Returns historical WTI values.

### GET /api/keywords?hours=24&by=points&limit=15

Returns ranked keyword statistics.

---

## 🛡 Admin API (Internal)

/api/run-now  
/api/recalc?ts=ISO8601  
/api/backfill?hours=6  
/api/backfill-status  
/api/backfill-reset?to=ISO8601  

---

## 🔑 Authentication

API keys are stored hashed (SHA-256) in D1.

Plans:

free : /api/latest  
paid : history + keywords  
admin : all  

---

## ⚡ Rate Limits

free: 30/min  
paid: 300/min  
admin: 600/min  

---

## 📜 License

Experimental research project.

Data powered by GDELT Project.

---

WTI Project
