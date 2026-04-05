# Presentation Script for Judges

## INTRO 
**Person #1**

"The average person spends over an hour a day consuming online content, this includes reading articles, skimming through information, trying to stay informed of what is happening. Most of that time is wasted on reading things that could be absorbed in 30 seconds."

"We built TL;DR ; an AI-powered news digest dashboard that summarizes articles, converts them to audio, and delivers them to your inbox. Here's how it works."

THE DASHBOARD 
**Person#2**: (showing the dashboard)

"When you open TL;DR, you're greeted with a personalized dashboard. At a glance you can see how many articles you've saved, how many you've completed, total time saved, and your average reading time per article."

"Below that you can find two charts, your article activity over the week and your reading timeline — so you can actually track your information habits. The sidebar gives you three views: Digest, Articles, and Settings."

THE SUMMARIZER 
**Person #3**

"The core of the product is the summarization engine. When an article is saved, it's sent to Claude — Anthropic's large language model — which returns a concise, accurate summary."

"We specifically chose Claude for its strength in maintaining factual accuracy when condensing information. Each article card in the digest shows the source, the date, and the summary so users get the full picture without the full read."

THE AUDIO 
**Person #4**

"Every article also has a Text and Audio button. When you select Audio, the summary is sent to OpenAI's text-to-speech API and converted to a natural-sounding MP3 right there in the dashboard."

"This means users aren't locked to a screen. They can listen to their digest while commuting, exercising, or working. The audio is generated per request, stored server-side, and streamed directly through the dashboard player."

THE BACKEND + EMAIL 
**Person #1:**

"Everything runs on a Flask backend with three endpoints — summarize, TTS, and digest. The digest endpoint chains the full pipeline: Claude summarizes the content, OpenAI generates the audio, and Flask-Mail sends a formatted HTML email to the user with the summary and MP3 attached."

"From the Settings view, users configure their email address, choose their preferred format — text, audio, or both — and set a daily delivery schedule. It's fully automated from there."

LIVE DEMO (All 4 — 2:10–2:40)
someone on the laptop. Others narrate.

**Person #2** (on the dashboard)

"This is the live dashboard."

**Person #3**: (pointing at stat cards)

"Stats update in real time — articles saved, completion rate, time saved."

**Person #4**: (points at an article card)

"Each article here has already been summarized by Claude. Clicking Audio generates and plays the MP3 on the spot."

**Person #1**: (points at Settings or triggers digest)

"And running the digest triggers the full pipeline and sends the email — one request, three steps, fully automated."

**Person #2**:

"Everything you see is connected to a live backend. This isn't a prototype — it runs."

CLOSING (**Whoever** — 2:40–3:00)
:

"TL;DR combines Claude, OpenAI's TTS, and Flask-Mail into a single cohesive tool — designed to make staying informed faster, easier, and more accessible."

"The interface was built in Figma Make. The backend is production-ready. And the problem it solves is real."

* All four face forward.

"Thank you."
