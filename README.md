# Google Agent Orchestrator

One dashboard to run and watch AI agents across Google tools: Gmail, Calendar, Drive, Docs, Sheets, Slides, Forms, Tasks, Ads, Vids, and YouTube.

## What it does

- Shows every agent in one live grid, with what it is doing right now
- Sends a "mission" to the master orchestrator, which splits it into jobs for each agent
- Streams the message bus so you can see agents talk to each other
- Draws a map of how the agents connect
- Gives each Google tool its own workspace view

## Built with

React 19, TypeScript, Vite, Tailwind CSS, Express, Firebase, and the Gemini API (`@google/genai`).

## Run it

```bash
npm install
cp .env.example .env   # add your GEMINI_API_KEY
npm run dev
```


---

**Built by [Unmesh Gohel](https://www.linkedin.com/in/unmesh-gohel-496044a0), founder of [Versatile AI](https://www.versatileaisolutions.com).**
I build AI automation systems for growing businesses. Want something like this for your team? [Book a call](https://www.versatileaisolutions.com).
