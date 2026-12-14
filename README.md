# AI Front Desk Chatbot for a Service Business

A website chat assistant that answers questions from the business's own information, refuses to give advice it shouldn't, and turns booking requests into scored leads in the CRM.

**Live demo:** https://npiper13.github.io/ai-front-desk-chatbot/

![Front desk chat](media/screenshot.jpg)

## What it does

- **Grounded answers.** Prices, policies, aftercare and class details come only from the business's knowledge base. If it isn't there, the assistant says so.
- **Guardrails.** Medical and safety questions get the written policy and are routed to a licensed provider. The assistant never diagnoses or gives dosing advice.
- **Lead capture.** When a visitor wants to book, it collects their name, phone number and the service, then logs a lead with a hot/warm score and a one-line summary for the owner.
- **Works after hours.** Answers at 2 a.m. the same way it does at 2 p.m.

## How it's built

1. **Knowledge base.** The business's menu, policies, FAQs and aftercare, written once and kept current.
2. **Grounded answers.** The model answers only from that content.
3. **Guardrails.** Rules for topics it must hand to a person.
4. **Lead capture tool.** A function call that creates the lead.
5. **CRM and alerts.** In production, leads post to GoHighLevel, HubSpot, Salesforce or a Google Sheet, and the owner gets a text or email with the transcript.

The same pattern works for any business with a menu, policies and repeat questions: med spas, salons, clinics, gyms, home services and schools.

**This demo** runs in the browser in a simple keyword mode, so it works without an API key.

## Run it locally

Open `index.html` in a browser.

## Video

[Watch the walkthrough](media/demo.mp4)

---

*Glow Theory Med Spa & Lash Academy is a fictional business. Prices and policies are sample content.*

Built by **Nicky P.** · AI automation & product engineer
