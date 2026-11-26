# BARSUM 3.0 — Challenge Platform Prototype

Clickable mobile prototype of BARSUM, a platform where people create challenges, invite participants and confirm daily tasks with photo, video, audio or text reports.

**Live demo:** https://assckarrr.github.io/barsum-demo/ (best viewed on a phone or in mobile view)

This repository holds the production build that GitHub Pages serves. There is no backend: demo data lives in the browser's localStorage.

## What it shows

- Home with stories, "My challenges" and a filterable catalog
- 5-step challenge builder: category and visibility, description and cover, duration and start date, reward, tasks with report format and review mode
- Invites by link, code, QR and system share
- "Today" screen: day calendar, tasks, report upload including microphone recording, format and size checks
- Organizer tools: review queue (accept / reject with reason), participant filters, statistics
- Progress, coins per task, finish screen with trophy, reward and certificate
- Child profile mode with public posting disabled

## Tech stack

React 19 · TypeScript · Vite · React Router · localStorage
