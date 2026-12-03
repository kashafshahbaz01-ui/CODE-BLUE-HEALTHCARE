<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,12,24&height=280&section=header&text=CODE%20BLUE&fontSize=80&fontColor=ffffff&fontAlignY=36&desc=Healthcare%20Pakistan%20%E2%80%A2%20Hiring%20Platform%20for%20Healthcare%20Professionals&descSize=20&descAlignY=58&animation=fadeIn" width="100%" alt="Code Blue Healthcare Pakistan banner" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=700&size=24&duration=3000&pause=900&color=00B2E3&center=true&vCenter=true&width=700&height=50&lines=The+right+shift.;The+right+professional.;Right+now.+%F0%9F%A9%BA" alt="Typing animation tagline" />
</a>

<br/>

**Pakistan's hiring platform for healthcare professionals — connecting nurses, med techs, consultants and pharmacy staff with hospitals, clinics and private home-care patients.**

<br/>

![Next.js](https://img.shields.io/badge/Next.js-App_Router-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-UI-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styled-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Lucide](https://img.shields.io/badge/Lucide-Icons-F56565?style=for-the-badge&logo=lucide&logoColor=white)

![Status](https://img.shields.io/badge/Status-Active_Development-22C55E?style=for-the-badge&logo=githubactions&logoColor=white)
![Made in Pakistan](https://img.shields.io/badge/Made_in-Pakistan_%F0%9F%87%B5%F0%9F%87%B0-01411C?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-FF6B6B?style=for-the-badge&logo=git&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)

[✨ Features](#-features) · [🧱 Tech Stack](#-tech-stack) · [🚀 Getting Started](#-getting-started) · [📁 Project Structure](#-project-structure) · [🎨 Design System](#-design-system) · [🗺️ Roadmap](#%EF%B8%8F-roadmap)

</div>

---

## 💙 Why Code Blue?

In Pakistan, a hospital ward can be short a nurse at 8 AM while a qualified ICU nurse across town is looking for work. A family in DHA needs overnight elderly care *tonight* — and has no trusted way to find it.

**Code Blue closes that gap.** It's a live, transparent marketplace where:

- 🏥 **Hospitals & clinics** post open shifts and fill them fast
- 🏠 **Private home-care patients** find verified professionals for night and day care
- 👩‍⚕️ **Healthcare professionals** browse real openings, see the pay up front, and claim shifts in a click

No guesswork. No hidden rates. Just **clear per-8-hour pay in PKR** and a live feed of who needs help right now.

---

## ✨ Features

### 🔴 Live Medical Staffing Feed
A real-time-style feed of temporary shift openings across hospitals, clinics and private homes, with a pulsing **LIVE** indicator and **URGENT** tags on time-critical shifts.

### 🔍 Instant Search & Smart Filters
Search by **role, facility, or city**, and narrow down with one-tap category pills:

| Filter | What you'll find |
|---|---|
| 🌐 **All** | Every open shift |
| 🏥 **Hospital** | ICU, ER and ward shifts |
| 🏠 **Private Home** | Elderly care, night nursing, general care |
| 🩺 **Clinic** | OPD triage, diagnostics centers |

### 💰 Transparent Pay
Every shift card shows the **rate per 8 hours in PKR** (e.g. `Rs. 6,500`), so professionals know exactly what they'll earn before they apply.

### 🃏 Rich Shift Cards
Each card packs in everything needed to decide at a glance:

- Facility name, type icon and location
- Role required (e.g. *ICU Registered Nurse*, *ER Nurse*, *OPD Triage Nurse*)
- Shift timing and date (*Today*, *Tonight*, *Tomorrow*, or a date)
- Urgency badge and a one-click **Claim Shift** button

### 🧭 Role-Focused Navigation
A polished, multi-tier navbar built for different audiences:

- **Utility bar** → *For Hiring Managers · For Healthcare Professionals · How do I Register? · About · Careers · Login*
- **Main nav** → *Departments · Nurses Only · Med Tech · Consultants · Tests & Pharmacy*
- **Breadcrumb bar** → *Locations · Hospitals · Registered Clinics*

### 📱 Responsive by Design
Split-screen hero on desktop (filters left, live feed right) that stacks gracefully on mobile.

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [Next.js](https://nextjs.org/) (App Router, client + server components) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **State** | React hooks (`useState`) |
| **Data (current)** | Typed mock data — ready to be swapped for a real API |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18.17 or newer
- **npm**, **yarn** or **pnpm**

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** and you're live. 🎉

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Run the production build |
| `npm run lint` | Lint the codebase |

---

## 📁 Project Structure

```text
codeblue-healthcare/
├── app/                    # Next.js App Router pages & layouts
│   ├── page.tsx            # Homepage
│   └── nurses/             # Role landing pages
├── components/
│   ├── Navbar.tsx          # 3-tier navigation (utility · main · breadcrumb)
│   └── SearchHero.tsx      # Hero: search, filters & live shift feed
├── public/                 # Static assets (logos, imagery)
├── tailwind.config.ts
└── package.json
```

> 📝 *Adjust paths to match your actual folder layout.*

---

## 🧬 Data Model

Shifts are fully typed, so swapping mock data for a real backend is painless:

```ts
type FacilityType = "All" | "Hospital" | "Private Home" | "Clinic";

interface ShiftPost {
  id: string;
  facilityName: string;
  facilityType: Exclude<FacilityType, "All">;
  location: string;
  roleNeeded: string;
  payPKRPer8Hours: number;
  shiftTiming: string;
  dateRequired: string;
  isUrgent?: boolean;
}
```

---

## 🎨 Design System

A calm, trustworthy, clinical-but-friendly palette:

| Role | Color | Hex |
|---|---|---|
| 🔵 Primary (Trypan Blue) | Hero & buttons | `#1c2841` |
| 🌌 Deep Navy | Breadcrumb bar | `#001f3d` |
| 🔷 Brand Blue | Logo & nav text | `#002d58` |
| 🍦 Cream | Utility bar | `#fdf3e0` |
| 💧 Accent Cyan | Hover states | `#00B2E3` |
| 🟢 Success Green | Pay rates & live dot | `emerald-600` / `emerald-400` |
| 🔴 Urgent Red | Urgent badges | `red-100` / `red-700` |

**Principles:** bold readable typography · generous whitespace · motion with purpose (hover lifts, pulsing live dot) · accessibility-first (`aria-label`s, strong contrast).

---

## 🗺️ Roadmap

- [x] Responsive hero with search and category filters
- [x] Live shift feed with urgency tags and PKR pay rates
- [x] Multi-tier navigation for hiring managers and professionals
- [ ] 🔐 Authentication (professionals & hiring managers)
- [ ] 🗄️ Backend API and database for real shift data
- [ ] 📝 Shift posting dashboard for facilities
- [ ] ✅ Credential and license verification (PNC / PMDC)
- [ ] 🔔 Real-time notifications for urgent shifts
- [ ] 📍 Map view and distance-based search
- [ ] 💳 In-app payments and shift history
- [ ] 🌐 Urdu language support
- [ ] ⭐ Ratings and reviews for facilities and professionals

---

## 🤝 Contributing

Contributions are welcome!

1. **Fork** the repo
2. **Create** your branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m "Add amazing feature"`
4. **Push** to the branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<div align="center">

### Built with 💙 for the people who care for Pakistan.

**Code Blue Healthcare Pakistan** — *because every shift matters.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,12,24&height=140&section=footer" width="100%" alt="footer wave" />

</div>
