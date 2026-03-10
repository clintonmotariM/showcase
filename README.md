# showcase
  1 - # React + Vite                                                          │
│  1 + # Property Showcase — Eagles Apartments                                 │
│  2                                                                           │
│  3 - This template provides a minimal setup to get React working in Vite     │
│    with HMR and some ESLint rules.                                           │
│  3 + A full-stack property management application with a React-based         │
│    frontend and an Express/Node.js backend integrated with Supabase.         │
│  4                                                                           │
│  5 - Currently, two official plugins are available:                          │
│  5 + ---                                                                     │
│  6                                                                           │
│  7 - -                                                                       │
│    [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/m │
│    ain/packages/plugin-react) uses [Babel](https://babeljs.io/) (or          │
│    [oxc](https://oxc.rs) when used in                                        │
│    [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh        │
│  8 - -                                                                       │
│    [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/bl │
│    ob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast   │
│    Refresh                                                                   │
│  7 + ## 🚀 Features                                                          │
│  8                                                                           │
│ 10 - ## React Compiler                                                       │
│  9 + - **Frontend:** Interactive room gallery, building showcase, and        │
│    detailed room views.                                                      │
│ 10 + - **Backend:** Express.js API managing bookings and room availability.  │
│ 11 + - **Database:** Supabase for persistent storage of bookings and room    │
│    data.                                                                     │
│ 12 + - **WhatsApp Integration:** Instant lead conversion via WhatsApp        │
│    deep-links.                                                               │
│ 13                                                                           │
│ 12 - The React Compiler is not enabled on this template because of its       │
│    impact on dev & build performances. To add it, see [this                  │
│    documentation](https://react.dev/learn/react-compiler/installation).      │
│ 14 + ---                                                                     │
│ 15                                                                           │
│ 14 - ## Expanding the ESLint configuration                                   │
│ 16 + ## 📂 Project Structure                                                 │
│ 17                                                                           │
│ 16 - If you are developing a production application, we recommend using      │
│    TypeScript with type-aware lint rules enabled. Check out the [TS          │
│    template](https://github.com/vitejs/vite/tree/main/packages/create-vite/t │
│    emplate-react-ts) for information on how to integrate TypeScript and      │
│    [`typescript-eslint`](https://typescript-eslint.io) in your project.      │
│ 17 - # property-showcase                                                     │
│ 18 + ```                                                                     │
│ 19 + ├── src/                                                                │
│ 20 + │   ├── _backend/      # Express.js Server & API                        │
│ 21 + │   ├── components/    # React Components                               │
│ 22 + │   ├── theme/        # Global styling (Midnight Theme)                 │
│ 23 + │   └── data/          # Hardcoded room data (frontend fallback)        │
│ 24 + ├── public/            # Static assets & images                         │
│ 25 + └── supabase/          # Database migrations & config                   │
│ 26 + ```                                                                     │
│ 27 +                                                                         │
│ 28 + ---                                                                     │
│ 29 +                                                                         │
│ 30 + ## ⚙️ Setup & Installation                                              │
│ 31 +                                                                         │
│ 32 + ### 1. Prerequisites                                                    │
│ 33 + - [Node.js](https://nodejs.org/) (v16+)                                 │
│ 34 + - [npm](https://www.npmjs.com/)                                         │
│ 35 +                                                                         │
│ 36 + ### 2. Backend Setup                                                    │
│ 37 + 1. Navigate to the backend directory:                                   │
│ 38 +    ```bash                                                              │
│ 39 +    cd src/_backend                                                      │
│ 40 +    ```                                                                  │
│ 41 + 2. Install dependencies:                                                │
│ 42 +    ```bash                                                              │
│ 43 +    npm install                                                          │
│ 44 +    ```                                                                  │
│ 45 + 3. Create a `.env` file in `src/_backend/`:                             │
│ 46 +    ```env                                                               │
│ 47 +    PORT=3001                                                            │
│ 48 +    SUPABASE_URL=your_supabase_url                                       │
│ 49 +    SUPABASE_ANON_KEY=your_supabase_anon_key                             │
│ 50 +    ```                                                                  │
│ 51 + 4. Start the backend:                                                   │
│ 52 +    ```bash                                                              │
│ 53 +    npm run dev                                                          │
│ 54 +    ```                                                                  │
│ 55 +                                                                         │
│ 56 + ### 3. Frontend Setup                                                   │
│ 57 + 1. Navigate back to the root directory:                                 │
│ 58 +    ```bash                                                              │
│ 59 +    cd ../..                                                             │
│ 60 +    ```                                                                  │
│ 61 + 2. Install dependencies:                                                │
│ 62 +    ```bash                                                              │
│ 63 +    npm install                                                          │
│ 64 +    ```                                                                  │
│ 65 + 3. Create a `.env` file in the root:                                    │
│ 66 +    ```env                                                               │
│ 67 +    VITE_API_URL=http://localhost:3001                                   │
│ 68 +    ```                                                                  │
│ 69 + 4. Start the frontend:                                                  │
│ 70 +    ```bash                                                              │
│ 71 +    npm run dev                                                          │
│ 72 +    ```                                                                  │
│ 73 +                                                                         │
│ 74 + ---                                                                     │
│ 75 +                                                                         │
│ 76 + ## 🛠️ Tech Stack                                                        │
│ 77 +                                                                         │
│ 78 + - **Frontend:** React, Vite, Tailwind CSS, Lucide Icons.                │
│ 79 + - **Backend:** Node.js, Express, Multer, PG.                            │
│ 80 + - **Database:** Supabase (PostgreSQL).                                  │
│ 81 + - **Icons:** Lucide React.                                              │
│ 82 +                                                                         │
│ 83 + ---                                                                     │
│ 84 +                                                                         │
│ 85 + ## 📖 Deployment                                                        │
│ 86 +                                                                         │
│ 87 + - **Frontend:** Can be deployed on Vercel, Netlify, or AWS Amplify.     │
│ 88 + - **Backend:** Can be deployed on Render, Railway, or Fly.io.           │
│ 89 + - **Database:** Hosted on Supabase.                                     │
│ 90 +                                                                         │
│ 91 + ---                                                                     │
│ 92 +                                                                         │
│ 93 + ## 📝 License                                                           │
│ 94 +                                                                         │
│ 95 + This project is private and for demonstration purposes. 
