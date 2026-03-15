# 📋 Realtime Project Manager SaaS

> 🔒 **Source code is private.** This repository is a project showcase only. For inquiries, visit [my portfolio](https://geosta-engineer.github.io/gs-portfolio/) or contact giorgos.stavaras@gmail.com

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18-339933?style=flat-square&logo=node.js&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-4.x-010101?style=flat-square&logo=socket.io&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Billing-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-24-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=flat-square&logo=github-actions&logoColor=white)

## Overview

A multi-tenant SaaS project management platform with real-time collaboration at its core. Teams work on shared Kanban boards where every card move, comment, and assignment is broadcast instantly via Socket.io to all connected members. Workspaces are isolated per organization, access is governed by role-based permissions, and Stripe handles subscription billing with plan enforcement. A full CI/CD pipeline via GitHub Actions builds, tests, and deploys Docker containers on every merge to main.

## Tech Stack

- **React 18** — drag-and-drop Kanban UI with optimistic updates
- **Node.js 18 / Express** — REST API and Socket.io event server
- **Socket.io 4** — real-time bidirectional events for board collaboration
- **PostgreSQL 15** — relational storage for workspaces, boards, tasks, users
- **Stripe** — subscription plans, billing portal, usage-based limits
- **Docker 24 / Docker Compose** — containerized microservice deployment
- **GitHub Actions** — automated test, build, and deploy pipeline

## Key Features

- Real-time Kanban boards — drag tasks across columns, see changes live across all tabs
- Task assignments, due dates, labels, comments, and file attachments
- Multi-tenant team workspaces with isolated data per organization
- Role-based permissions: Owner, Admin, Member, Viewer
- Email notifications for assignments, mentions, and deadline reminders
- Stripe subscription billing with Free / Pro / Team plan enforcement
- CI/CD pipeline: lint → test → Docker build → deploy on merge to main

## Architecture

```
┌──────────────────────────────────────────────────┐
│                  React 18 SPA                    │
│       Kanban Board (react-beautiful-dnd)         │
└───────────────────────┬──────────────────────────┘
           REST API     │     Socket.io WS
           /api/v1/*    │     ws://...
                        ▼
┌──────────────────────────────────────────────────┐
│              Node.js / Express Server            │
│                                                  │
│  ┌─────────────────┐   ┌──────────────────────┐  │
│  │   REST Routes   │   │  Socket.io Namespace │  │
│  │  auth/boards/   │   │  /workspace/:id      │  │
│  │  tasks/billing  │   │  (rooms per board)   │  │
│  └────────┬────────┘   └──────────┬───────────┘  │
│           └────────────┬──────────┘              │
│                        │                         │
│              ┌─────────▼────────┐                │
│              │  PostgreSQL 15   │                │
│              │  (knex ORM)      │                │
│              └──────────────────┘                │
│  ┌──────────────┐   ┌───────────────┐            │
│  │  Stripe API  │   │ Email Service │            │
│  │  (webhooks)  │   │  (nodemailer) │            │
│  └──────────────┘   └───────────────┘            │
└──────────────────────────────────────────────────┘
         GitHub Actions CI/CD
         lint → test → build → deploy
```

## 📬 Contact

Built by [Giorgos Stavaras](https://geosta-engineer.github.io/gs-portfolio/)
