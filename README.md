# Next.js + TypeScript Starter

This is a starter project built with [Next.js](https://nextjs.org/) and [TypeScript](https://www.typescriptlang.org/). It comes pre-configured with the standard Next.js folder structure and essential scripts.

## Features

- **Next.js 12**: The React Framework for Production.
- **TypeScript**: Statically typed superset of JavaScript.
- **React 17**: A JavaScript library for building user interfaces.
- **CSS Modules**: For scoping CSS to specific components.

## Getting Started

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

Install the dependencies:

```bash
npm install
# or
yarn install
```

### Running the Development Server

Start the development server:

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `pages/index.tsx`. The page auto-updates as you edit the file.

## Scripts

- `npm run dev`: Runs the development server on `localhost:3000`.
- `npm run build`: Builds the application for production.
- `npm run start`: Starts the production server (after running `build`).
- `npm run lint`: Runs ESLint to check for code quality issues.

## Project Structure

- `pages/`: Contains the application's routes.
  - `index.tsx`: The main entry page.
  - `api/`: API routes (e.g., `hello.ts`).
  - `_app.tsx`: Custom App component to initialize pages.
- `public/`: Static assets like images.
- `styles/`: Global styles and CSS modules.
