# VaniKhata — Bolkar Hisaab, UPI Recovery & Kaam Bridge

> **Studio1 Buildathon 2026 Submission** · Problem Statement 2: *Digital Khata for Neighbourhood Retail*

**VaniKhata** is a voice-first digital ledger and operations assistant built for neighbourhood kirana and retail shops in India—requiring zero English typing. Shopkeepers can tap the mic and speak naturally in **Hindi, Bengali, or Hinglish** (even in noisy street environments, with wet hands, or via earphones) to record daily sales, udhaar (credit), and morning milk/supply orders in seconds.

- **Live Demo:** https://vanikhata.vercel.app/
- **Source Code:** https://github.com/swayamshoubinsahoo/VaniKhata
- **Built by:** Swayam Shoubin Sahoo · Team Swayam

---

## Key Features

- **Voice Munim (Zero Typing):** Speak entries like *"Ramesh ke 40 rupaye udhaar likh de aur 20 packet doodh order karo"* directly in Hindi, Bengali, or Hinglish.
- **Today's Cash & UPI Tracker:** Real-time visibility into daily earnings (`Aaj ki Kamai`) alongside pending udhaar alerts.
- **Udhaar & UPI Recovery:** Track pending customer credits with one-click WhatsApp and Call reminders.
- **Milk & Team Management:** Manage morning milk/supply orders and recurring deliveries.
- **Kaam & Mazdoor Bridge:** Coordinate co-worker shifts, breaks, and local neighbourhood help within a 5 km radius.
- **Recent Activity Feed (`Aaj Ka Taaza Hisaab`):** Clean, scannable log of every spoken sale, payment, and shift update.

---

## Persistent Shop Memory (Geniffy Integration)

VaniKhata integrates **Geniffy** as a persistent memory layer so the shop assistant gets smarter across daily sessions instead of resetting every time:

- **Pre-Action Context (`briefing()`):** Recalls regular customers, frequent udhaar amounts, and recurring morning supply orders before parsing a spoken command.
- **Cross-Session Continuity (`remember()`):** Persists repeat customer balances, payment habits, and staff shift preferences so the shopkeeper doesn't have to repeat details.
- **Secure Key Handling:** Configured via the `GENIFFY_API_KEY` environment variable (never hardcoded in the repository).

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Web Speech API for multilingual voice input)
- **Backend:** Python (`server.py`)
- **Memory Layer:** Geniffy persistent memory (`briefing()` / `remember()`)
- **Deployment:** Vercel (`vercel.json`)

---

## Local Setup

```bash
git clone [https://github.com/swayamshoubinsahoo/VaniKhata.git](https://github.com/swayamshoubinsahoo/VaniKhata.git)
cd VaniKhata
pip install -r requirements.txt
export GENIFFY_API_KEY="your_geniffy_api_key"
python server.py
