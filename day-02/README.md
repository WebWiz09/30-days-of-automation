# Day 02: GEN Country Research & Report Agent

An n8n AI workflow that researches everything the Global Entrepreneurship Network (GEN) has done in any country and automatically saves a cited report to Google Docs.

![n8n Workflow](./agent workflow.png)

## What It Does
1. **Takes a Country Name:** You type any country (e.g., *Nigeria*) into the n8n chat window.
2. **Researches & Verifies Facts:** An AI agent powered by Gemini uses **Tavily Search** and **Tavily Extract** to look up GEN's programs, leadership, partnerships, grants, and events in that country—attaching source links to every fact.
3. **Saves to Google Docs:** Automatically creates a new Google Doc with the full report and drops the clickable link straight back into the chat.

## Live Sample Reports
- [GEN Nigeria Research Report (10 Pages)](https://docs.google.com/document/d/1fdb0KZZWHpUVLOz8OYOKl483GUeA6wCLPDYAE0UCSjk/edit?usp=sharing)
- [GEN Country 2 Research Report (3 Pages)](https://docs.google.com/document/d/1qlH6I5DnM4L7OPK4Dc9-1Z62QFEssfP_PdK0qAVh5eo/edit?usp=sharing)

## How to Run It Yourself
1. Download `workflow.json` from this folder.
2. Open n8n → create a new workflow → click **`...` → Import from File**.
3. Connect your **Gemini**, **Tavily**, and **Google Docs** accounts and open the chat panel.
