# DYNAMIS
### Digital Assistance for Rural Entrepreneurship, Financial Inclusion & Scheme Enablement

<p align="center">
  **Turning access to opportunity into informed financial decisions.**
</p>

<p align="center">
  <a href="https://dynamis-vs.vercel.app/">Live Demo</a> •
  <a href="https://github.com/sabah-thinks01/DYNAMIS-VS">GitHub Repository</a>
</p>

---

## Overview

**DYNAMIS** is a digital decision-support platform designed to improve access to financial opportunities for underserved rural entrepreneurs.

Many small and rural entrepreneurs face difficulties identifying suitable government assistance schemes, understanding financing options, assessing loan feasibility and navigating institutional support systems.

DYNAMIS brings these processes into one platform. It combines structured information, eligibility-based scheme discovery, financial planning and location-aware assistance to help entrepreneurs make more informed decisions.

The platform also provides an institutional-facing view to support application review and risk-aware decision-making.

## The Problem

Rural entrepreneurs and small business owners often encounter several barriers:

- Limited awareness of relevant government schemes and financial assistance.
- Difficulty understanding eligibility requirements and application procedures.
- Limited access to structured financial planning tools.
- Challenges identifying nearby support institutions.
- Information gaps between entrepreneurs and institutions responsible for financial assistance.

These barriers can make it difficult for eligible entrepreneurs to identify and pursue available opportunities.

## Our Solution

DYNAMIS provides a unified platform connecting entrepreneurs with financial guidance, government assistance information and institutional support.

Rather than functioning as a simple scheme directory, the platform aims to support the decision-making journey — from discovering relevant assistance to evaluating financing options.

## Key Features

### 1. Government Scheme Discovery

- Explore financial assistance and government support opportunities.
- Match schemes against relevant applicant information and eligibility conditions.
- Present relevant scheme information to simplify discovery.
- Help users understand potential next steps in the application process.

### 2. Financial & Loan Planning

- Explore loan-related financial scenarios.
- Estimate repayment obligations using configurable financial inputs.
- Evaluate affordability and financial feasibility.
- Support more informed borrowing decisions.

*Financial estimates are decision-support outputs, not loan approvals or guarantees.*

### 3. Geospatial Support Discovery

- Location-aware assistance discovery.
- District and PIN-code-oriented geographic mapping.
- Use of geographic reference data to support location-based exploration.

### 4. Institutional / Officer Console

- Dedicated interface for institutional-side review.
- Application history and decision-support information.
- Visibility into risk-related indicators.
- Designed to support more structured application assessment.

### 5. Financial Feasibility Engine

DYNAMIS includes a separate feasibility-engine component to support financial assessment workflows.

The engine is intended to complement the platform's financial planning capabilities and provide a structured basis for evaluating financial scenarios.

## How It Works

1. **Explore:** The entrepreneur accesses the platform and explores available support.
2. **Discover:** Relevant schemes and assistance opportunities are identified using applicant information.
3. **Plan:** Financial planning tools help evaluate potential borrowing and repayment scenarios.
4. **Locate:** Geographic information supports the discovery of relevant assistance.
5. **Review:** Institutional-facing tools provide structured information for application assessment.

## Technology Stack

The repository includes the following technologies and components:

| Technology | Role |
|---|---|
| Next.js | Web application framework |
| TypeScript | Application development |
| Tailwind CSS | Interface styling |
| Python | Financial feasibility engine |
| JavaScript / Node.js | Application tooling and runtime |

Additional libraries and services are documented through the project configuration files.

## Project Structure

```text
DYNAMIS-VS/
│
├── feasibility-engine/   # Financial feasibility component
├── public/
│   └── images/           # Public application assets
│
├── scripts/              # Data preparation and utility scripts
├── src/                  # Main application source
│
├── .env.example          # Environment variable template
├── package.json
└── README.md
```

## Data & Geographic Context

The repository includes data-preparation resources for geographic context, including:

- Census 2011 district-density information.
- India Post PIN-code mapping resources.

These resources support geographic organisation and location-aware features.

## Getting Started

### Prerequisites

- Node.js
- npm
- Python (for working with the feasibility engine)

### Installation

Clone the repository:

```bash
git clone https://github.com/sabah-thinks01/DYNAMIS-VS.git
cd DYNAMIS-VS
```

Install the application dependencies:

```bash
npm install
```

Configure the environment:

1. Refer to `.env.example`.
2. Create your local environment file.
3. Add the required configuration values.
4. Never commit API keys, credentials or other secrets.

Start the development server:

```bash
npm run dev
```

Open the local development URL shown in your terminal.

> The feasibility engine may have separate dependencies or startup instructions. Refer to its directory and project configuration before running it independently.

## Current Status

DYNAMIS is an evolving prototype with a deployed web application and supporting application components.

The repository contains the main application, geographic data-preparation resources and a separate financial feasibility component.

Feature availability and integrations may vary across the current prototype. Refer to the live deployment for the latest demonstration.

## Vision

Our vision is to make financial opportunities more discoverable and understandable for rural entrepreneurs.

By connecting scheme discovery, financial planning, geographic information and institutional decision support, DYNAMIS aims to reduce information barriers and support more informed financial inclusion.

## Team

**Team MythOS**

Built as a student-led innovation project focused on rural entrepreneurship and financial inclusion.

---

<p align="center">
  **DYNAMIS — Enabling informed decisions. Expanding access to opportunity.**
</p>
