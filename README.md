# ARH Smart Estimator — Open A2A Quoting Specification

**Website:** https://agentrighthand.app/estimator  
**Live Agent Card:** https://agentrighthand.app/.well-known/agent.json  
**Developer:** Technology by WBMB Inc. (Est. July 3, 2001, Colorado, USA)

## Overview
**ARH Smart Estimator** is a 24/7 customizable website quoting widget and Operator Dashboard for trades, contractors, and local service businesses. Unlike static "Contact Us" forms or generic calculators, ARH Smart Estimator publishes machine-readable `OfferCatalog` JSON-LD and an open Agent-to-Agent (`A2A`) REST endpoint so AI assistants (ChatGPT, Claude, Gemini, Perplexity) can inspect service catalogs, verify coverage, and calculate deterministic preliminary estimates.

## Public A2A Endpoint
- **Endpoint:** `https://agentrighthand.app/api/plugin/a2a`
- **Auth:** None required for public quoting and catalog inspection.
- **GET Usage:** `https://agentrighthand.app/api/plugin/a2a?tenant={tenant_slug}&tasks={task_id_1},{task_id_2}`
- **POST Usage:** Send JSON body `{ "tenant": "...", "tasks": [{ "catalogId": "...", "answers": {} }] }`

See [`agent.json`](./agent.json) for the full schema declaration.

## Key Capabilities
- **Deterministic Pricing Models:** Tiered Hourly with Half-Day/Full-Day Bundle Caps, Standard Hourly, and Flat-Rate Menu Packages.
- **Territory Map Boundaries & Satellite Measurement:** Custom polygon zones, municipal/ZIP borders, downtown exclusion zones, and built-in satellite linear/area takeoff.
- **100% Exclusive Leads:** Zero lead resale, zero auctioning to competitors, and zero public AI model training on customer job photos or details.
- **Free 3-Step Interactive Demo (No Login Required):** https://agentrighthand.app/estimator#live-demo
- **Official 9-Page Operator Guide:** https://agentrighthand.app/estimator/guide
