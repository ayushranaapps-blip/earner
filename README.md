# earner 💸
AI side-hustle CLI: find business leads, draft outreach, build micro-SaaS, launch, get paid.

## Setup
    pip install -r requirements.txt
    cp .env.example .env   # fill it in

## Use
    python earner.py leads "dentists in Delhi contact"
    python earner.py outreach "I build booking pages for clinics"
    python earner.py optout someone@example.com
    python earner.py build "GST invoice generator"
    python earner.py launch gst-invoice-generator   # needs Node.js + Vercel login
    python earner.py balance

## Safety
You approve every email and deploy. Only role inboxes (info@, sales@) are collected,
robots.txt is respected, sends are capped, opt-outs are honored. Follow your local anti-spam laws.
