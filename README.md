# 🎫 SupportDesk Triage
**Powered by CrewAI + OpenAI**


🌐 **[View Live Application](https://crewai-support-desk-triage.vercel.app/)**

> **Intelligent support ticket triage at scale. Paste a ticket, watch three AI agents analyze it in real-time, and get instant severity assessment with actionable resolution steps—no human bottleneck.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi_Agent-purple.svg)](https://www.crewai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

SupportDesk Triage is an AI-powered support ticket analysis platform that uses a **three-agent CrewAI workflow** to:

1. **Triage Agent** — Analyzes tickets, extracts key information, and categorizes by topic
2. **Priority Agent** — Assesses severity based on business impact, urgency, and customer risk
3. **Resolution Agent** — Creates detailed, actionable step-by-step resolution plans

All agents work in concert, producing comprehensive triage results in seconds—not hours.

---

## 🎯 Core Features

### 🤖 **AI-Powered Multi-Agent Triage**
- **Real CrewAI Integration** — Three specialized agents with distinct expertise
- **OpenAI GPT-4.1-mini** — Latest model for intelligent, context-aware analysis
- **Structured JSON Output** — Consistent, parseable results every time
- **Smart Fallbacks** — Graceful degradation if parsing fails

### 📊 **Comprehensive Analysis**
- **Severity Assessment** — Low, Medium, High, Critical with detailed reasoning
- **Label Extraction** — Automatic categorization (billing, technical, urgent, etc.)
- **Resolution Steps** — 3-5 actionable steps with verification guidance
- **Agent Transparency** — See each agent's individual reasoning

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions
- **Dark/Light Mode** — Beautiful Marina theme with system preference support
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Real-time Feedback** — Agent thinking visualization during processing

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 🎯 **Quick Triage** | One-click analysis for any ticket |
| 📈 **Severity Badges** | Animated visual indicators with glow effects |
| 🔍 **Agent Breakdown** | Individual agent outputs and reasoning |
| 📋 **Bulk Triage** | Process multiple tickets simultaneously |
| 📄 **PDF Export** | Professional triage reports |
| 📋 **Copy to Clipboard** | Quick sharing of results |
| 🎤 **Voice Input** | Dictate tickets using Web Speech API |
| ⌨️ **Keyboard Shortcuts** | Power user productivity (⌘+Enter to submit) |
| 📜 **Job History** | View and compare past analyses |
| 🔔 **Slack Integration** | Post triage summaries to channels |
| 💾 **Database Status** | Real-time Supabase connectivity indicator |
| 📲 **Mobile Navigation** | Bottom nav bar for mobile users |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **next-themes** | Dark/light mode support |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **CrewAI** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1-mini** | Intelligent ticket analysis |
| **Pydantic v2** | Data validation |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **OpenAI** | GPT-4.1-mini for analysis |
| **Slack** | Post triage summaries |
| **Mock Zendesk** | Sample ticket data |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    SUPPORT TICKET INPUT                     │
│           Customer issue, bug report, or request            │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   CREWAI WORKFLOW                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Triage     │  │   Priority   │  │  Resolution  │      │
│  │   Agent      │──│    Agent     │──│    Agent     │      │
│  │  (Analyze)   │  │  (Assess)    │  │  (Plan)      │      │
│  └──────────────┘  └──────────────┘  └──────┬───────┘      │
│                                             │               │
│  • Extract summary    • Business impact     │               │
│  • Identify labels    • Urgency level       │               │
│  • Root cause         • Customer risk       │               │
│                                    ┌────────▼────────┐      │
│                                    │  Combine Results │      │
│                                    └────────┬────────┘      │
└─────────────────────────────────────────────┼───────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    TRIAGE OUTPUT                            │
│  • Concise Summary (2-3 sentences)                          │
│  • Severity Level (low/medium/high/critical)                │
│  • Category Labels (billing, technical, urgent, etc.)       │
│  • Priority Reasoning (why this severity?)                  │
│  • Resolution Steps (3-5 actionable steps)                  │
│  • Additional Notes (edge cases, follow-ups)                │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Navigate to Playground** — Click "Try Playground" on the landing page
2. **Enter Ticket Content** — Paste or type a support ticket
3. **Run Triage** — Press ⌘+Enter or click "Run triage"
4. **Watch Agents Work** — See real-time progress as each agent analyzes
5. **Review Results** — Explore summary, severity, and resolution steps

### Understanding Results

| Section | What It Shows |
|---------|---------------|
| **Summary** | 2-3 sentence overview of the ticket issue |
| **Severity** | Priority level with color-coded badge |
| **Labels** | Category tags (billing, technical, urgent, etc.) |
| **Priority Reason** | Why this severity was assigned |
| **Resolution Steps** | 3-5 actionable steps to resolve |
| **Notes** | Additional context and recommendations |

### Dashboard Features

- **Ticket Queue** — View all mock tickets from Zendesk
- **Quick Triage** — One-click analysis for selected tickets
- **Bulk Triage** — Process multiple tickets at once
- **Send to Slack** — Post triage results to a channel
- **Ticket Modal** — Detailed view with full triage results

### Pro Tips

- **Use voice input** 🎤 — Dictate tickets hands-free
- **Keyboard shortcuts** — ⌘+Enter submits, Escape clears
- **Export results** — JSON, Markdown, Text, or PDF formats
- **Job history** — Click to restore previous analyses
- **Custom rules** — Define auto-escalation criteria

---


## 🎨 Design System

### Theme: Marina

A professional, calming color palette inspired by ocean depths:

| Color | Hex | Usage |
|-------|-----|-------|
| Navy | `#335577` | Primary brand color |
| Coral | `#FF6B6B` | Accent, CTAs |
| Mint | `#6ED3C0` | Success, secondary |
| Aqua | `#C2F7F4` | Highlights |
| Pure White | `#FFFFFF` | Light backgrounds |
| Near Black | `#05070A` | Dark backgrounds |

### Theme Options
- 🌙 **Dark Mode** — Default, elegant dark interface
- ☀️ **Light Mode** — Clean, professional appearance
- 🖥️ **System** — Follows OS preference

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Triage Time | ~15-30 seconds |
| Frontend Bundle | Optimized with Next.js 16 |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes |
| Touch Targets | 44px+ (WCAG compliant) |

---

## 🛡️ Security

- ✅ **No direct database exposure** — Frontend never accesses Supabase
- ✅ **Service role protection** — Backend uses privileged key server-side only
- ✅ **Schema isolation** — Database schema hidden from frontend
- ✅ **API rate limiting** — Redis-based request throttling
- ✅ **CORS protection** — Strict origin validation
- ✅ **Environment variables** — All secrets managed securely
- ✅ **Input sanitization** — Pydantic validation on all inputs

---

## 📁 Project Structure

```
crewai-support-desk-triage/
├── api/                          # FastAPI backend
│   ├── main.py                   # API endpoints
│   ├── adapters/
│   │   └── crewai_adapter.py     # CrewAI three-agent workflow
│   ├── clients/
│   │   ├── supabase_client.py    # Database access
│   │   ├── slack_client.py       # Slack integration
│   │   └── zendesk_client.py     # Mock ticket fetching
│   └── requirements.txt
├── web/                          # Next.js frontend
│   ├── app/
│   │   ├── page.tsx              # Landing page
│   │   ├── dashboard/            # Ticket queue
│   │   └── playground/           # Interactive triage
│   ├── components/
│   │   ├── sections/             # Page sections
│   │   ├── ui/                   # shadcn components
│   │   └── ...                   # Feature components
│   └── hooks/                    # React hooks
├── db/                           # Database migrations
│   ├── 000-init.sql              # Schema setup
│   ├── 001-seed-mock-tickets.sql # Sample data
│   └── 002-create-rpc-functions.sql
└── docs/                         # Documentation
```

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates expertise in:

- 🤖 **AI/ML Integration** — CrewAI multi-agent orchestration, OpenAI GPT-4.1
- ⚛️ **Modern React** — Next.js 16, React 19.2, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic v2
- 🎨 **UI/UX Design** — Custom design system, responsive layouts, accessibility
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, multi-service deployment

---

## 🙏 Acknowledgments

- **[CrewAI](https://www.crewai.com/)** — Multi-agent orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API
- **[Supabase](https://supabase.com/)** — Database & RPC functions
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://crewai-support-desk-triage.vercel.app/)

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
