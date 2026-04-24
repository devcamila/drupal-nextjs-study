# Drupal + Next.js — Study Project

Study project implementing a **decoupled (headless) Drupal** architecture with **Next.js** as the frontend, consuming content through JSON:API.

## Goal

Learn and document the construction of a modern headless stack from scratch, including:

- Pure Docker with custom images (no tools like DDEV or Lando)
- Drupal 10 as a content backend exposing JSON:API
- Next.js 15 (App Router) as the frontend with React Server Components
- Integration, caching, and revalidation between the two systems

## Status

🚧 **In development** — Phase 1: Docker Infrastructure

## Structure

├── docker/         # Dockerfiles and infrastructure configs
│   ├── php/        # Custom PHP-FPM + Drupal image
│   └── nginx/      # Web server configuration
├── drupal/         # Drupal backend code
├── nextjs/         # Next.js frontend code
├── docker-compose.yml
└── .env.example    # Environment variables template

## How to run

_(documentation will be added as each phase is completed)_

## Requirements

- Docker 20+ and Docker Compose v2+
- Node.js 20+ (to run Next.js outside the container, optional)
- Git
