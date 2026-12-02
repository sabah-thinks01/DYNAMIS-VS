# DYNAMIS

**Rural Credit & Enterprise Platform** - *Know your market. Plan your funding.*

DYNAMIS is a two-sided web platform that helps rural micro-entrepreneurs check whether a business idea is viable and find the right government loan scheme, while giving State Channelizing Agency (SCA) officers a single console to review applicants. Built by **Team MythOS** for Smart India Hackathon (**SIH26091**) around **NBCFDC / MoSJE** schemes.

**Live demo:** https://dynamis-vs.vercel.app/

<!-- Add 2–3 screenshots here (login, Market Reach map, Officer Console) -->

## Features

**Module 1 - Feasibility**
- **Market Reach:** interactive map of nearby competitors and market density, with category/radius filters, location search and "use my current location"
- **Opportunity Analysis:** evaluates the opportunity for a business idea in a given area
- **SWOT:** strengths, weaknesses, opportunities and threats for the idea
- **Product Market Value:** assesses the product's market value

**Module 2 - Financial Calculator**
Matches the user to eligible NBCFDC schemes and shows the loan structure (10% margin / 90% loan).

**Government Console** *(SCA Officers only)*
Applicant summary stats, filters and an applicant table for review.

**Platform**
- Role-based access: both roles use Modules 1 and 2; only SCA Officers see the Console
- Role-based theming (emerald for Entrepreneurs, blue for SCA Officers) with light and dark modes
- Mobile-first, responsive UI
- Mobile-number login with OTP flow and session guard

## Problem We Address

Rural entrepreneurs often struggle to assess local business opportunities
and identify suitable institutional financial support. SCA officers also
need a structured way to review applications.

DYNAMIS connects both sides through a unified platform for business
feasibility, scheme discovery and application review.

## How It Works

Eligibility, scheme matching and loan structuring are driven by fixed rules. AI is only used to explain those findings in plain language, not to produce them.

## Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Styling:** Tailwind CSS with CSS-variable theming
- **Maps:** Mappls Web Maps JS SDK + Mappls Nearby API
- **Geocoding:** OpenStreetMap Nominatim (via a server-side route)
- **Hosting:** Vercel

## Getting Started

Requires Node.js 18+ and a Mappls API key.

```bash
git clone <your-repo-url>
cd <repo-folder>
npm install
```

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_MAPPLS_KEY=your_mappls_key
```

Then run:

```bash
npm run dev
```

Open http://localhost:3000.

## Known Limitations

This is a hackathon prototype.
- Login uses a mock OTP flow (no real auth backend yet)
- Some pages still use mock/sample data
- Competitor search for agri-input categories returns limited results
- Map location search is limited to India

#Team MythOS
