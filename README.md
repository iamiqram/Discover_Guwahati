# Discover Guwahati 🌿 

![Discover Guwahati Banner](public/logo.png)

**Discover Guwahati** is a mobile-first "Micro-Itinerary + Local-Host" prototype designed to help short-stay visitors experience the authentic soul of Guwahati. 

It connects travelers with verified local hosts for curated 2–4 hour experiences—ranging from heritage temple walks and river sunsets to tea trails and local craft workshops.

## ✨ Key Features

### 🔍 Discovery & Exploration
*   **Curated Micro-Itineraries:** Browse diverse categories like *Heritage*, *Nature*, *Food*, *Craft*, and *Adventure*.
*   **Smart Search:** Filter experiences by location or interest (e.g., "Kamakhya", "Tea").
*   **Interactive Maps:** View meeting points and journey paths using OpenStreetMap integration.

### 🤝 Multi-Host Booking System
*   **Choose Your Guide:** Select from multiple available hosts for a single location based on price, language, and specific expertise.
*   **Transparent Profiles:** View host bios, verification badges, and languages spoken.
*   **Rich Reviews:** Read authentic user reviews and view photo galleries for every experience.

### 💼 Host Hub (Merchant Onboarding)
*   **Become a Host:** A dedicated flow for locals to list new experiences.
*   **Dashboard:** Manage bookings, view earnings, and accept/decline requests.
*   **Dynamic Updates:** New listings appear instantly in the discovery feed.

### 🔐 User Experience
*   **Role-Based Auth:** Toggle between "Traveler" and "Host" profiles.
*   **Booking Management:** Track upcoming and past trips with a digital Booking Token.
*   **Safety First:** Dedicated safety section with emergency contacts and a local phrasebook.

## 🛠️ Tech Stack

*   **Framework:** [React](https://react.dev/) (v18) + [Vite](https://vitejs.dev/)
*   **Styling:** [Tailwind CSS](https://tailwindcss.com/) (Mobile-first, responsive)
*   **Icons:** [Lucide React](https://lucide.dev/)
*   **Maps:** [React Leaflet](https://react-leaflet.js.org/) + OpenStreetMap
*   **Animations:** [Framer Motion](https://www.framer.com/motion/)
*   **State Management:** React Context API

## 🚀 Getting Started

Follow these steps to run the project locally:

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Madhunter024/Discover-Guwahati.git
    cd Discover-Guwahati
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Run the development server**
    ```bash
    npm run dev
    ```

4.  **Open the app**
    Visit `http://localhost:5173` in your browser.

## 📱 Demo Flows

1.  **Book an Experience:**
    *   Home → Select "Kamakhya Temple" → View Map → Choose "Rahul Deka" (Host) → Book Now.
2.  **Onboard as Host:**
    *   Login → Switch to "Host" → Host Hub → "+" Icon → Fill Form → Submit.
3.  **Check Bookings:**
    *   Login as User → "My Bookings" tab → View Token & Status.

## 📈 Scale Plan

For details on verification strategies, payment settlements, and footfall estimation, please refer to [SCALE_PLAN.md](./SCALE_PLAN.md).

---

*Made with ❤️ for Guwahati.*