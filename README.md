# UrbanLift.AI

### AI-Powered Logistics Pooling for Delhi's MSMEs

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-181818?style=for-the-badge&logo=supabase&logoColor=3ECF8E)](https://supabase.io/)

An open logistics platform connecting Micro, Small, and Medium Enterprises (MSMEs) with carriers in Delhi. The platform features dual onboarding flows, shipment creation, live tracking, and a community hub to foster trust and efficiency.

---

###  **[View Live Demo](https://urban-lift-ai-66.vercel.app/)** 
---

## Screenshots

### Homepage
![Homepage](public/homepage.png)

### Shipper Dashboard
![Shipper Dashboard](public/shipper.png)

### Carrier Dashboard
![Carrier Dashboard](public/carrier.png)

### Our USPs
![USPs](public/novelty.png)

## The Problem (Delhi Context)

-   **For MSMEs:** Delhi's logistics landscape is fragmented, leading to unpredictable rates, unreliable last-mile delivery, and difficulty finding consistent transport.
-   **For Carriers:** Vehicle underutilization during off-peak hours and a lack of direct access to consistent contracts from MSMEs.

**Our Solution:** UrbanLift.AI bridges this gap by creating a transparent, unified marketplace. It provides clear workflows, instant quoting, simple tracking, and community-driven trust signals (like leaderboards and profiles) to benefit both shippers and carriers.

## Key Features

-   **👤Dual User Roles:** Separate, tailored onboarding and dashboards for Shippers and Carriers.
-   **📦 Shipment Management:** A complete workflow to create, pool, and manage shipments from start to finish.
-   **🗺️ Live Tracking:** Real-time vehicle tracking on an interactive Leaflet map.
-   **🏆 Community Hub:** User profiles, ratings, and a gamified leaderboard to build trust and encourage performance.
-   **💸 Instant Quotes:** Transparent and immediate pricing for all logistics needs.
-   **🔐 Secure Authentication:** Robust user authentication and session management powered by Supabase.

##  Tech Stack

-   **Frontend:** React, Vite, TypeScript
-   **UI Framework:** Tailwind CSS, shadcn/ui
-   **Backend & Database:** Supabase (Authentication, Postgres Database, Realtime)
-   **Mapping:** Leaflet & React-Leaflet
-   **Styling:** PostCSS

##  Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

-   Node.js (v18 or later)
-   npm or yarn
-   A Supabase account ([Create one here](https://supabase.com/))

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/aakritiieee7/UrbanLift.AI.git
    cd UrbanLift.AI
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env.local` file in the project root. You will need to create a new project on Supabase and find your Project URL and `anon` key in `Project Settings > API`.

    ```env
    # .env.local
    VITE_SUPABASE_URL="YOUR_SUPABASE_PROJECT_URL"
    VITE_SUPABASE_ANON_KEY="YOUR_SUPABASE_ANON_KEY"
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:5173`.

---

© 2025 Aakriti Rajhans — All rights reserved.
