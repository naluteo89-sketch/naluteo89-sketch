**English** | [한국어](README.md)

# Daun Kim | AI Service Developer

At work I build AI analysis APIs and generative video; on my own I build web and app services.
I measure what I build against public datasets, ship it as Unity apps people actually use, and keep improving speed and quality once it is in use. Three of my five company projects went through approval and delivery.

Contact naluteo89@gmail.com
Portfolio [Notion (Korean)](https://kimdaun98y.notion.site/3cd651db82fb801392cff0e96b79994c) · [One-page summary PDF (Korean)](./김다운_AI서비스개발자_요약.pdf) · [you_HOWMUCH demo](https://youhowmuch.beefalo-tiaki.ts.net/)

---

## What I can do

- Build AI analysis servers (APIs) in Python and harden them with concurrency and error handling
- Build tablet and VR headset apps in Unity and ship them as APKs
- Build web services and Android apps with Next.js, Spring Boot and Kotlin
- Produce images and video with ComfyUI, get them approved and deliver them

## How I work

### 1. I measured with public data

The skin analysis API started with no rule for what deserves which score. I first set AI Hub's public skin photos and expert grades as the answer key. Every time I changed the prompt or scoring rules I re-ran it on the same 107 people, and raised agreement with experts on blemishes from 0.55 to 0.78. When switching models I compared them on the same data and picked the cheapest one that kept the results, cutting cost to 1/20.

I used the same method to check whether we could move to an in-house local LLM: 100 face and 100 label photos through both models, compared against the public answers. Accuracy was similar but speed was slower, so I recommended switching after recalibrating the score table.

In my own project BuBot, I kept the public apartment price statistics (245 regions, 176 months) untouched and let code do every calculation. Each answer cites the source row so users can check it themselves.

### 2. I shipped Unity apps

To let real users use the skin analysis API I built SKIN LENS (working title), a Unity tablet app. Scores swung with photo quality, so the app guides the face before shooting, captures automatically, and lets the user retake blurry or distant photos. Results show the score along with what lowered it, plus saving to the gallery, QR download to a phone, server settings and clear error messages.

I built it as a tablet APK and released a trial version (v26) with a 30-second demo video and a 3-page user guide. When the layout overlapped on phones, I made it switch layouts by screen ratio and released v27.

I also built a Unity viewer for Meta Quest 3 to show 360° images at the CO-SHOW 2026 exhibition, and Silkroad, a tablet experience that turns a drawing into a painting and shares it by QR.

### 3. I kept improving it in use

After the skin analysis project closed, I stayed on for maintenance and improved it.

- Requests used to queue up; I made them run concurrently with a cap that tells clients to retry right away. Median response at 40 concurrent requests dropped from about 30 s to 14 s.
- I replaced the label OCR engine with PaddleOCR, cutting time per image from 17 s to under 4 s and greatly increasing ingredients matched to the dictionary.
- Different models answered in different formats, so I added a step that normalizes every answer before comparison.

The same in personal projects: the you_HOWMUCH product list now loads in pages, shrinking the page from 10.7 MB to 116 KB, and ImgPls moved from an on-site GPU server to the cloud so it keeps working when the hardware is down.

---

## Projects

| Type | Project | What | Outcome | When |
|---|---|---|---|---|
| Work | CO-SHOW 2026 | 360° image tool from a single photo, Quest 3 viewer | 8K exhibition images delivered | Oct – Nov 2026 |
| Work | 5·18 insert cut | Empty-classroom 4K footage with students removed | 4K footage delivered | Oct 2026 – done |
| Work | Goheung Buncheong | Museum standby cutscene (support) | Final version approved | |
| Work | Beauty AI platform | Skin and cosmetic label analysis APIs, Unity tablet app | Interim report done, trial app released | Oct 2026 – ongoing |
| Work | The Boy Who Draws the World | XR opening film from 12 illustrations (support) | Revised draft submitted after review | Dec 2026 – |
| Personal | [you_HOWMUCH](https://github.com/naluteo89-sketch/I_sell_a_store_demo) | Shop built from products in YouTube reviews, web and Android | Live demo | Nov 2026 – ongoing |
| Personal | [BuBot](https://github.com/naluteo89-sketch/BuBot) | Apartment price chatbot answering from public statistics | Public code | Oct 2026 |
| Personal | [news_Moa](https://github.com/naluteo89-sketch/news_Moa) | Tone and keyword analysis of Naver news | Public code | Oct 2026 |
| Personal | [ImgPls](https://github.com/naluteo89-sketch/ImgPls) | Photo compositing kiosk for events | Public code | Oct 2026 |
| Personal | [Silkroad](https://github.com/naluteo89-sketch/Silkroad) | Unity tablet experience that turns drawings into paintings | Public code | Oct 2026 |
| Personal | [Smart crawler](https://github.com/naluteo89-sketch/smart-crawler-extension) | Chrome extension that collects list data in one click | Public code | Nov 2026 |

Clients and source material for company work are confidential. Work notes (Korean): [work-notes](./work-notes/)

## Skills

- Languages: Python, Java, JavaScript, Kotlin, C#
- Server: Flask, FastAPI, Spring Boot, MySQL, SQLite, Docker
- UI and apps: Next.js, Android (Jetpack Compose), Unity, Meta Quest 3
- AI and video: OpenAI API, RAG, ComfyUI, OpenCV, PaddleOCR, FFmpeg

## Education

- B.S. in Convergence Software, Gwangju University
- Training course at Smart Talent Development Institute (스마트인재개발원), completed (Mar – Oct 2023)
- AI, Python and machine learning training course (Aug – Sep 2026)
