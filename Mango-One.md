# Mango One

**Mango One** is the custom natural-language processing (NLP) engine built specifically for **Lavender**. It is the core framework responsible for reading text input from the *Smart bar* and instantly translating plain sentences into actionable schedule entries, reminders, and queries.

Unlike modern calendar assistants, Mango One is **strictly not AI**. It does not use heavy machine learning models, external LLM APIs, or cloud infrastructure. Instead, it relies on high-speed, rule-based algorithmic parsing that compiles directly within your browser environment.

---

## Technical Core Advantages

By avoiding artificial intelligence and keeping the engine completely local, Mango One achieves three architectural breakthroughs:

*   **Zero-Latency Responses:** Text parsing and data schema population happen in a matter of milliseconds. Events are mapped onto the UI before you lift a finger.
*   **Absolute Privacy by Default:** There are no servers, no telemetry, and no models to train. None of your text inputs, personal names, or calendar notes ever leave your local machine.
*   **Native Multilingual Processing:** The engine contains grammatical rulesets engineered to understand four languages natively: **English, Catalan, French, and Aranese**.

---

## Functional Capabilities

Mango One drives two distinct interactive experiences within the Lavender dashboard:

### 1. The Smart Bar (Natural Scheduling)
When you type a standard sentence, Mango One strips variables like dates, time zones, multi-day ranges, contact links, and categories out of the text string to build your cards automatically.
*   *Input:* `"Dinner with Marta Friday 8pm"` Maps a regular **Event** on Friday at 20:00, automatically linking the workspace to your contacts directory.
*   *Input:* `"Ship v2, 4 days"` Automatically provisions a **Multi-day task** stretching across a 4-day block complete with its own checklist.

### 2. Natural Querying (Ask Your Calendar Anything)
Mango One allows you to audit your schedule using natural conversational questions. It reads your local database index to serve instant, clear answers inside the client:
*   *"What do I have tomorrow?"*
*   *"When is Marta's birthday?"*
*   *"When am I free on Friday?"*

---

## Language and Grammar Matrix

Mango One handles complex regional calendar syntax, date formatting, abbreviations, and numerical ranges across all supported idioms simultaneously. It handles complex linguistic equivalents seamlessly:
*   **English:** `"from Monday to Friday"` or `"tomorrow at 8"`
*   **Catalan:** `"de dilluns a divendres"` or `"demà a les 8"`

---
*See also:* **[[Lavender Calendar]]** | **[[Lavender Lite]]** | **[[Lavender International]]** | **[[Home]]**
