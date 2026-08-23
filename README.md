# KisanLink — Smart Agricultural Market Prototype

A self-contained hackathon-ready frontend prototype inspired by public e-NAM concepts and extended for PS 132.

## Run
1. Open `index.html` in any modern browser.
2. No build step or server is required.
3. Data is demo/mock data. Lots are persisted in browser localStorage.

## AI chatbot
The chatbot's navigation shortcuts work from the static file. For genuine free-form AI replies, use Node.js 18+ and set the Gemini API key in the terminal before starting the server:

```powershell
$env:GEMINI_API_KEY="your-gemini-key"
npm start
```

Then open `http://localhost:3000`. The key stays on the server and is never placed in the webpage. `GEMINI_MODEL` can optionally select another compatible Gemini model.

## Implemented flows
- Farmer dashboard
- Market price comparison and sorting
- AI-style sell/wait recommendation
- Price trend and forecast UI
- Verified buyer marketplace
- Buyer reliability and payment history
- Digital lot creation
- Offer viewing/acceptance
- Digital quality assay with image-based AI pre-assessment demo
- Live bidding and bid history demo
- FPO aggregation and smart lot formation demo
- Logistics and storage screen
- Net realization calculator comparing sale, transport and storage costs
- Warehouse and e-NWR request demo
- Transaction/payment tracking
- Evidence-linked grievance/dispute submission
- Farmer/FPO profile
- English/Hindi hero-language toggle
- Responsive mobile layout

## Important
The "AI" recommendation and quality pre-assessment are transparent prototype scoring/demo layers, not live production ML models. Bidding, e-NWR, payments, evidence storage and dispute resolution are also local demonstrations. Replace demo data with authenticated APIs, secure file storage, verified warehouse/payment integrations and real ML services before deployment.
