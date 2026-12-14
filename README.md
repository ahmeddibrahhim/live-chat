# Live Chat Application

A full-stack chat application with separate React frontend and Node.js backend packages.

## Technology

| Component | Declared tools |
| --- | --- |
| Frontend | React, Vite, React Router, Zustand, Axios, Socket.IO client |
| Styling | Tailwind CSS and DaisyUI |
| Backend | Node.js, Express, Socket.IO |
| Data and media | MongoDB through Mongoose; Cloudinary |
| Authentication-related packages | bcryptjs, JSON Web Token, cookie-parser |

The packages listed here are taken from the committed package manifests.

## Repository layout

- [Application root](fullstack-chat-app-master/) — shared build/start scripts.
- [Backend](fullstack-chat-app-master/backend/) — API, authentication handlers, data models, and Socket.IO server.
- [Frontend](fullstack-chat-app-master/frontend/) — application pages, components, and client state.

## Local configuration

The backend source reads the following environment variables:

| Variable | Purpose |
| --- | --- |
| `PORT` | Backend listener port; the frontend development configuration targets `5001` |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Signing secret for authentication tokens |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary account configuration |
| `CLOUDINARY_API_KEY` | Cloudinary API credential |
| `CLOUDINARY_API_SECRET` | Cloudinary API credential |
| `NODE_ENV` | Development/production behavior, including cookie security and static serving |

The backend uses dotenv. Local credential values belong in a private environment file or environment configuration, not committed documentation.

The development frontend runs through Vite, and the backend's development CORS configuration permits `http://localhost:5173`.

## Development scripts

From the application root:

```sh
cd fullstack-chat-app-master
npm install --prefix backend
npm install --prefix frontend
```

The backend development process is started with:

```sh
npm run dev --prefix backend
```

The frontend development process is started in a separate terminal with:

```sh
npm run dev --prefix frontend
```

## Build and start

The root package defines:

| Command | Declared behavior |
| --- | --- |
| `npm run build` | Installs backend/frontend dependencies and builds the frontend |
| `npm start` | Starts the backend package |

Backend static serving of the built frontend is enabled when `NODE_ENV` is `production`.

## Validation status

This documentation reflects the committed source and npm scripts. A successful local startup, end-to-end messaging test, deployment, and application security review have not been verified as part of the portfolio review.
