# Snapgram — Full-Stack Social Media App

![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Appwrite](https://img.shields.io/badge/BaaS-Appwrite-FD366E?style=flat-square&logo=appwrite&logoColor=white)
![React Query](https://img.shields.io/badge/TanStack_Query-4.36-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

A full-stack photo-sharing social media application built with React, TypeScript, Vite, TanStack React Query, Appwrite, and Tailwind CSS. Users can sign up, publish photo posts, explore trending content, like and save posts, and browse creator profiles.

---

## Architecture

```mermaid
flowchart LR
    Pages["React Pages & Components\n(src/_root/pages, src/_auth/forms)"]
    AuthCtx["AuthContext\n(Session & User State)"]
    RQ["TanStack React Query\n(queries.ts & queryKeys.ts)"]
    API["Appwrite Service Layer\n(src/lib/appwrite/api.ts)"]

    subgraph Appwrite["Appwrite Backend-as-a-Service"]
        Account["Account Auth"]
        Database["Database\n(Users, Posts, Saves)"]
        Storage["Storage Bucket\n(Media Uploads)"]
    end

    Pages --> AuthCtx
    Pages --> RQ
    RQ --> API
    API --> Account
    API --> Database
    API --> Storage
```

---

## Features

- **Authentication:** Sign up and sign in flows backed by Appwrite Account sessions and `AuthContext`.
- **Create, Edit & Delete Posts:** Drag-and-drop image uploads (`react-dropzone`) with captions, tags, and locations.
- **Interactive Feed:** Like posts, bookmark/save posts to a dedicated Saved collection, and view full post details with related posts.
- **Explore & Search:** Debounced search (`useDebounce`) and infinite scrolling (`react-intersection-observer`) on the Explore feed.
- **Creator Profiles:** Browse all creators, view user profiles, inspect liked posts, and update profile details and avatars.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, React Router DOM v6 |
| **State & Caching** | TanStack React Query v4, React Context API |
| **Backend (BaaS)** | Appwrite (Authentication, Database, Storage, Avatars) |
| **Styling & UI** | Tailwind CSS, Radix UI primitives, Lucide Icons |
| **Forms & Validation** | React Hook Form, Zod, React Dropzone |

---

## Project Structure

```text
social_media_app/
└── src/
    ├── _auth/
    │   ├── AuthLayout.tsx
    │   └── forms/            # SigninForm, SignupForm
    ├── _root/
    │   ├── RootLayout.tsx
    │   └── pages/            # Home, Explore, Saved, AllUsers, CreatePost, EditPost, PostDetails, Profile, UpdateProfile, LikedPosts
    ├── components/
    │   ├── forms/            # PostForm
    │   ├── shared/           # Topbar, LeftSidebar, Bottombar, PostCard, PostStats, GridPostList, FileUploader, ProfileUploader, UserCard
    │   └── ui/               # Reusable UI components
    ├── context/              # AuthContext.tsx
    ├── hooks/                # useDebounce.ts
    ├── lib/
    │   ├── appwrite/         # Appwrite client config & API functions
    │   ├── react-query/      # QueryProvider, queryKeys, custom hooks
    │   └── validation/       # Zod validation schemas
    ├── types/                # TypeScript interfaces
    └── main.tsx
```

---

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root with your Appwrite project credentials:

```env
VITE_APPWRITE_URL=https://cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_APPWRITE_DATABASE_ID=your_database_id
VITE_APPWRITE_STORAGE_ID=your_storage_bucket_id
VITE_APPWRITE_USER_COLLECTION_ID=your_users_collection_id
VITE_APPWRITE_POST_COLLECTION_ID=your_posts_collection_id
VITE_APPWRITE_SAVES_COLLECTION_ID=your_saves_collection_id
```

### 3. Run the Development Server

```bash
npm run dev
```
