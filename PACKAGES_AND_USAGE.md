# Music App – Packages and Usage

All dependencies and devDependencies used in **music-frontend2.0** and **music-backend**, and how they are used in the project.

---

## music-frontend2.0

### Dependencies

| Package | Version | Where / What it's used for |
|--------|---------|-----------------------------|
| **@headlessui/react** | ^2.2.0 | **Menu, MenuButton, MenuItem, MenuItems** – artist dropdown on music page; **Listbox** – Public/Private selector in New Playlist form. Unstyled, accessible UI components. |
| **@heroicons/react** | ^2.2.0 | **CheckIcon, ChevronDownIcon** – New Playlist visibility dropdown. SVG icons. |
| **@reduxjs/toolkit** | ^2.5.0 | **createSlice, createAsyncThunk** – all Redux slices (auth, song, playlist, howler, search, album, artist, like, genre, utils). Central state management. |
| **axios** | ^1.7.9 | **axiosInstance** – HTTP client for all API calls to backend (auth, songs, playlists, search, albums, artists, likes). `withCredentials: true` for cookies. |
| **nouislider** | ^15.8.1 | Volume slider (if used in SliderMusic) or range inputs. Customizable slider UI. |
| **react** | ^18.3.1 | Core UI library. All components and hooks (useState, useEffect, useRef, etc.). |
| **react-dom** | ^18.3.1 | Renders React tree to the DOM. Used by main.jsx. |
| **react-hook-form** | ^7.54.2 | **useForm, register, handleSubmit, setValue, watch, reset** – New Playlist form (title, description, visibility). Form state and validation. |
| **react-hot-toast** | ^2.5.1 | **Toaster** in App.jsx; toasts from Redux thunks (e.g. “Song added to playlist”). Success/error notifications. |
| **react-howler** | ^5.2.0 | **ReactHowler** in LowerSide – actual audio playback (src, playing, volume, onLoad, onEnd). Wrapper around Howler.js. |
| **react-icons** | ^5.4.0 | Icons (FaPlay, CiHeart, FcLike, MdOutlinePlaylistAdd, LuThumbsUp, RxLoop, IoVolumeHighOutline, etc.) in components and `icons.js`. |
| **react-redux** | ^9.2.0 | **useSelector, useDispatch** – reading and dispatching Redux state in components. |
| **react-router-dom** | ^7.1.1 | **Routes, Route, Navigate, useNavigate, useParams, useLocation** – routing (/, /music/:id, /artist/:id, /playlist/:id, /album/:id, /search/:querry, /login). |

### DevDependencies

| Package | Version | Where / What it's used for |
|--------|---------|-----------------------------|
| **@eslint/js** | ^9.17.0 | ESLint JS config. Linting. |
| **@types/react** | ^18.3.18 | TypeScript types for React (if used in TS or IDE). |
| **@types/react-dom** | ^18.3.5 | TypeScript types for ReactDOM. |
| **@vitejs/plugin-react** | ^4.3.4 | Vite plugin for React (JSX, HMR). Build tooling. |
| **autoprefixer** | ^10.4.20 | PostCSS plugin for vendor-prefixed CSS. Used with Tailwind. |
| **eslint** | ^9.17.0 | JavaScript/React linting. |
| **eslint-plugin-react** | ^7.37.2 | React-specific ESLint rules. |
| **eslint-plugin-react-hooks** | ^5.0.0 | Enforces Rules of Hooks. |
| **eslint-plugin-react-refresh** | ^0.4.16 | HMR-safe React lint rules. |
| **globals** | ^15.14.0 | Global variables for ESLint env. |
| **postcss** | ^8.4.49 | CSS pipeline (Tailwind, autoprefixer). |
| **tailwindcss** | ^3.4.17 | Utility-first CSS. All styling (classes in JSX). |
| **vite** | ^6.0.5 | Dev server, HMR, production build. |

---

## music-backend

### Dependencies

| Package | Version | Where / What it's used for |
|--------|---------|-----------------------------|
| **axios** | ^1.8.4 | HTTP client for **JioSaavn api.php** and optional **saavn.dev** in use cases: getSongById, getPlaylistById, getSongSuggestion (fetch wrapper uses similar pattern). Fetching external API. |
| **bcrypt** | ^5.1.1 | **Hash and compare passwords** in user.controller (register, login, change password). Password hashing. |
| **cloudinary** | ^2.5.1 | **v2.uploader** in utilts/cloudinary.js – upload user avatars (and possibly other assets). Image storage. |
| **cookie-parser** | ^1.4.7 | **cookieParser()** in app.js – parses Cookie header so JWT refresh token in cookies is available as req.cookies. |
| **cors** | ^2.8.5 | **cors({ origin, credentials })** in app.js – allows frontend (localhost:5173) to call API with credentials. |
| **dotenv** | ^16.4.7 | Loads **.env** (DB URL, JWT secrets, Cloudinary, etc.) via `nodemon -r dotenv/config`. Environment variables. |
| **express** | ^4.21.2 | Web framework. app.js – routes, middleware (json, urlencoded, cookieParser, cors). All route mounting. |
| **jsonwebtoken** | ^9.0.2 | **jwt.sign, jwt.verify** in user.controller and auth.middleware – access/refresh tokens and **verifyJWT** for protected routes. |
| **mongoose** | ^8.8.4 | ODM for **MongoDB**. All models: User, Song2, Artist2, Album2, Playlist, Like, Comment, Subscription, etc. DB connection in db/index.js. |
| **mongoose-aggregate-paginate-v2** | ^1.1.2 | **aggregatePaginate** on schemas (e.g. Song2). Paginated aggregation for list endpoints. |
| **multer** | ^1.4.5-lts.1 | Used in **multer.middleware**, **songsMulter**, **song2Multer**, **artist.middleware** – file upload for avatars, songs, artist images. |
| **node-forge** | ^1.3.1 | Decrypt/process **JioSaavn media links** in common/link.helper.js (decipher). Decryption of stream URLs. |

### DevDependencies

| Package | Version | Where / What it's used for |
|--------|---------|-----------------------------|
| **nodemon** | ^3.1.7 | Restarts server on file change. Used in `npm run dev` with dotenv and experimental JSON modules. |

---

## Summary Table

| Area | Frontend | Backend |
|------|----------|---------|
| **Runtime** | React 18, react-dom | Node (Express) |
| **State / API** | Redux Toolkit, Axios | – |
| **Routing** | React Router v7 | Express Router |
| **Forms / UI** | react-hook-form, Headless UI, Heroicons | – |
| **Audio** | react-howler | – |
| **HTTP** | Axios (to backend) | Axios (to JioSaavn), fetch in use cases |
| **Auth** | Cookies + Axios credentials | JWT, cookie-parser, bcrypt |
| **Database** | – | Mongoose (MongoDB) |
| **Files / Media** | – | Multer, Cloudinary |
| **External API** | – | JioSaavn (axios/fetch), node-forge (decrypt) |
| **Styling** | Tailwind, PostCSS, autoprefixer | – |
| **Build / Dev** | Vite, ESLint | Nodemon, dotenv |

---

## Frontend slice → backend route mapping

| Slice / Feature | Frontend package (primary) | Backend route (prefix) | Backend packages |
|-----------------|----------------------------|------------------------|------------------|
| authSlice | axios, @reduxjs/toolkit | /api/v1/users | express, jsonwebtoken, bcrypt, cookie-parser, multer, cloudinary |
| songSlice | axios, @reduxjs/toolkit | /api/v1/songs2 | express, mongoose, axios (JioSaavn) |
| playlistSlice | axios, @reduxjs/toolkit | /api/v1/playlists | express, mongoose |
| howler (playback state) | @reduxjs/toolkit, react-howler | – | – |
| search (utilsSlice, search slice) | axios | /api/v1/search | express, mongoose, fetch (JioSaavn) |
| albumSlice | axios | /api/v1/albums2 | express, axios/fetch (JioSaavn) |
| artistSlice | axios | /api/v1/artists2 | express, fetch (JioSaavn) |
| likeSlice | axios | /api/v1/likes | express, mongoose |
| genreSlice | axios | /api/v1/genre | express, getPlaylistById (JioSaavn) |
| Comments | axios | /api/v1/comments | express, mongoose |
| Subscriptions | – | /api/v1/subscription | express, mongoose |

This file and **FEATURES.md** together describe what the app does and which packages power each part.
