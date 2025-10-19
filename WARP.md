# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Development Commands

### Core Development
- **Start development server**: `pnpm dev` (uses Turbopack for faster builds)
- **Build for production**: `pnpm build` (uses Turbopack)
- **Start production server**: `pnpm start`
- **Lint code**: `pnpm lint` (ESLint with Next.js config)

### Package Management
- **Package manager**: pnpm (version 10.18.3+sha512.bbd16e6d7286fd7e01f6b3c0b3c932cda2965c06a908328f74663f10a9aea51f1129eea615134bf992831b009eabe167ecb7008b597f40ff9bc75946aadfb08d specified in package.json)
- Always use `pnpm` for dependency management

## Project Architecture

### Technology Stack
- **Framework**: Next.js 15.5.6 with App Router
- **React**: Version 19.1.0
- **TypeScript**: Version 5+
- **Styling**: Tailwind CSS v4 (latest version with @tailwindcss/postcss)
- **Build Tool**: Turbopack (enabled for both dev and build)
- **Fonts**: Geist and Geist Mono from next/font/google

### Project Structure
- **App Directory**: `src/app/` (Next.js App Router structure)
- **Entry Point**: `src/app/page.tsx`
- **Layout**: `src/app/layout.tsx` (root layout with font configuration)
- **Global Styles**: `src/app/globals.css`
- **TypeScript Config**: Path alias `@/*` maps to `./src/*`

### Key Configuration Files
- **ESLint**: `eslint.config.mjs` with Next.js core-web-vitals and TypeScript configs
- **PostCSS**: `postcss.config.mjs` with Tailwind CSS plugin
- **TypeScript**: Strict mode enabled, ES2017 target, bundler module resolution
- **Next.js**: `next.config.ts` (minimal configuration, ready for customization)

### Personal Profile Website Context
This project is intended to be transformed into a modern, responsive single-page personal profile website for Harish Kumar Babry featuring:
- **Design Theme**: Futuristic minimalistic dark theme with gradients, glowing accents, and glassmorphism
- **Typography**: Inter and Space Grotesk fonts (currently using Geist fonts as placeholder)
- **Components**: Plan to integrate shadcn/ui components, Framer Motion animations, and next-seo
- **Sections**: Navbar, Hero, About, Experience Timeline, Skills & Technologies, Projects, Contact, Footer
- **Deployment**: Prepared for Vercel deployment

### Development Notes
- Project uses React 19.1.0 (latest stable) with Next.js 15.5.6
- Turbopack is enabled for faster development and build times
- Tailwind CSS v4 is configured with the new @tailwindcss/postcss plugin
- Dark/light theme variables are set up in globals.css
- ESLint ignores standard Next.js build directories and files