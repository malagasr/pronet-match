# PRD: ProNet Match — Professional Networking Matchmaker
**Product Name:** ProNet Match  
**Date:** April 24, 2026  
**Status:** MVP Draft

---

## 1. Product Vision
A lightweight web app that matches professionals for 1-on-1 "professional dates" — short, structured networking conversations based on mutual availability and shared interests. Think Tinder for professional networking, but calendar-first.

## 2. Problem Statement
- Professionals know they *should* network but rarely make time for it
- Existing networking tools are event-based (conferences, speed networking), not daily
- Scheduling a coffee chat takes 3+ back-and-forth messages
- No easy way to find nearby professionals with aligned availability and interests

## 3. Target Users
- **Primary:** Mid-career professionals (25–45) in tech, consulting, finance
- **Secondary:** Remote workers looking to build local networks
- **Tertiary:** Conference attendees wanting post-event connections

## 4. Core Features (MVP)
- **Profile setup** — Name, title, industry, bio, interests (tags)
- **Availability slots** — Set "open for coffee" windows (day/time)
- **Smart matching** — Keywords + location + time overlap → match score
- **Mutual opt-in** — Both confirm interest → conversation revealed
- **In-app chat** — Simple threaded messaging after match
- **Match dashboard** — See pending, active, past matches

## 5. Tech Stack
- Pure HTML/CSS/JS (single-page app)
- LocalStorage for demo / mock data
- Chart.js for match analytics
- GitHub Pages for deployment

## 6. Competitor Landscape

| Product | Focus | 1-on-1 Matching | Calendar-first | Free |
|---------|-------|----------------|---------------|------|
| **LinkedIn** | Profile + jobs | No | No | Yes |
| **Shapr/Bumble Bizz** | Networking | Yes | No | Freemium |
| **SpeedMatchApp** | Events | Yes | Event-only | Paid |
| **Brella** | Conferences | Yes | Event-only | Paid |
| **ProNet Match** | Daily 1-on-1 | Yes | **Yes** | **Free** |

## 7. User Stories
- *As a professional, I want to set my availability so people know when I'm free*
- *As a user, I want to see matched professionals based on my industry and interests*
- *As a user, I want to swipe/opt-in so I control who I meet*
- *As a user, I want a chat so I can coordinate the meeting*

## 8. Success Metrics
- Matches created per week
- Chat-to-meeting conversion rate
- Daily active users

## 9. Roadmap
- **MVP (now):** Browser-based demo with mock data
- **V1:** Backend with real profiles + auth
- **V2:** Calendar sync (Google/Outlook), location-based matching
- **V3:** Video call integration, event mode for conferences
