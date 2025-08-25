# Book a Band

Book a Band is a full-stack web application for booking and managing music bands. The project consists of a React/TypeScript client and a Node.js/Express/TypeScript server.

## Monorepo Structure

```
book-a-band/
├── book-a-band-client/   # Frontend (React, Vite, Tailwind CSS)
├── book-a-band-server/   # Backend (Node.js, Express, PostgreSQL)
```

## Getting Started

### Prerequisites
- Node.js (v18 or higher recommended)
- pnpm (preferred) or npm/yarn
- PostgreSQL (for backend)

### Setup

1. **Clone the repository:**
   ```sh
   git clone <repo-url>
   cd book-a-band
   ```

2. **Install dependencies for both client and server:**
   ```sh
   cd book-a-band-client && pnpm install
   cd ../book-a-band-server && pnpm install
   ```

3. **Configure environment variables:**
   - Copy `template.env` to `.env` in both `book-a-band-client` and `book-a-band-server` and fill in the required values.

### Running the Apps

#### Client (Frontend)
```sh
cd book-a-band-client
pnpm dev
```
- Runs at `http://localhost:5173` by default.

#### Server (Backend)
```sh
cd book-a-band-server
pnpm dev
```
- Runs at `http://localhost:3000` by default.

### Database Setup (Server)
- Configure your database connection in the `.env` file.
- Run migrations and seed data as needed (see `seed/` directory in `book-a-band-server`).

## Project Structure
- `book-a-band-client/` - Frontend source code, components, pages, routes, context, etc.
- `book-a-band-server/` - Backend source code, routes, models, middleware, etc.

## Technologies Used
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Plop
- **Backend:** Node.js, Express, TypeScript, PostgreSQL, Plop

## Scripts
- `pnpm install` - Install dependencies
- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm lint` - Lint code

## License
MIT

## Author

[Julien Sebag](https://julien-sebag.com)