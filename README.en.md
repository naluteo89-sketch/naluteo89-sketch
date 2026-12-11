**English** | [한국어](README.md)

# Daun Kim | AI Service Developer

I build AI analysis APIs, generative video, and web and app services. Four of my five company projects are delivered, and I stay on for maintenance after delivery.

naluteo89@gmail.com · [Notion (Korean)](https://kimdaun98y.notion.site/3cd651db82fb801392cff0e96b79994c) · [Summary PDF (Korean)](./김다운_AI서비스개발자_요약.pdf) · [you_HOWMUCH demo](https://youhowmuch.beefalo-tiaki.ts.net/)

## What I can do

1. **AI analysis server (API) development** — servers that take photos and return analysis, with concurrency, errors and cost under control. [Appendix 1](#appendix-1-ai-analysis-servers)
2. **Validating AI with public data** — measuring AI judgments against public answer sets and improving them with numbers. [Appendix 2](#appendix-2-validating-ai-with-public-data)
3. **Unity app development and release** — tablet and VR headset apps shipped as APKs, with user guides. [Appendix 3](#appendix-3-unity-apps)
4. **Maintenance after delivery** — finding slow spots in use and restructuring for speed. [Appendix 4](#appendix-4-maintenance-after-delivery)
5. **Web services and Android apps** — services with login and payment, from server to UI to deployment. [Appendix 5](#appendix-5-web-and-android)
6. **Generative image and video production** — exhibition, film and museum work, delivered. [Appendix 6](#appendix-6-generative-image-and-video)

## Skills

- Languages: Python, Java, JavaScript, Kotlin, C#
- Server: Flask, FastAPI, Spring Boot, MySQL, SQLite, Docker
- UI and apps: Next.js, Android (Jetpack Compose), Unity, Meta Quest 3
- AI and video: OpenAI API, RAG, ComfyUI, OpenCV, PaddleOCR, FFmpeg

## Education

- B.S. in Convergence Software, Gwangju University
- Smart Talent Development Institute (스마트인재개발원) course, Mar – Oct 2023
- AI, Python and machine learning course, Aug – Sep 2026

---

## Appendix: evidence

### Appendix 1. AI analysis servers

- **Beauty AI platform (work)** Two APIs: skin scoring from selfies and full ingredient reading from cosmetic labels. The AI only reports what it sees and the server computes scores by rule, so the same photo always gets the same result.
- A concurrency cap tells clients to retry immediately when overloaded; abnormal files are blocked and errors share one format.
- **BuBot (personal)** Daily and monthly spending limits keep the chatbot's cost under control.

### Appendix 2. Validating AI with public data

- **Skin grading** With no scoring rule, I used AI Hub's public skin photos and expert grades (107 people) as the answer key. Re-measuring after each change raised blemish agreement from 0.55 to 0.78; comparing models on the same data cut cost to 1/20.
- **Label reading** Read all ingredients on 29 of 29 public sample labels.
- **Model switch review** Cross-checked an in-house local LLM on 100 face and 100 label photos; similar accuracy but slower, so I recommended switching after recalibration.
- **BuBot** Public apartment price statistics (245 regions, 176 months) stay untouched, code does all calculation, and each answer cites the source row.

### Appendix 3. Unity apps

- **SKIN LENS (work, tablet app)** Lets users run the skin analysis API themselves: face guide and auto capture, a retake choice for blurry or distant photos, reasons behind each score, gallery save and QR download to a phone, server settings and clear error messages.
- Released a tablet APK trial (v26) with a demo video and a 3-page user guide; fixed overlapping layouts on phones in v27.
- **CO-SHOW 2026 (work)** Unity viewer for exhibition 360° images on Meta Quest 3.
- **Silkroad (personal)** Tablet experience that turns a drawing into a painting and shares it by QR.

### Appendix 4. Maintenance after delivery

- **Beauty AI platform** Took on maintenance after delivery and raised performance.
  - Moved from queued to concurrent processing: median response at 40 concurrent requests fell from about 30 s to 14 s.
  - Switched the label OCR engine to PaddleOCR: 17 s per image down to under 4 s, with far more ingredients matched.
  - Normalized answer formats across models so comparisons line up.
- **you_HOWMUCH** Paged the product list, shrinking the page from 10.7 MB to 116 KB.
- **ImgPls** Moved from an on-site GPU server to the cloud so it works regardless of hardware.

### Appendix 5. Web and Android

- **[you_HOWMUCH](https://github.com/naluteo89-sketch/I_sell_a_store_demo) (personal, ongoing)** A shop built from products in YouTube reviews: 13,709 products collected from 2,488 videos. I built the web (Next.js), server (Spring Boot, MySQL) and Android app (Kotlin), with login, KakaoPay test payments, points and refunds, deployed with Docker as a [live demo](https://youhowmuch.beefalo-tiaki.ts.net/).
- **[news_Moa](https://github.com/naluteo89-sketch/news_Moa) (personal)** Tone and keyword analysis of Naver news, with protection against requests reaching the internal network.
- **[Smart crawler](https://github.com/naluteo89-sketch/smart-crawler-extension) (personal)** Chrome extension that collects every similar item from one click.

### Appendix 6. Generative image and video

| Project | What | Outcome |
|---|---|---|
| CO-SHOW 2026 | 360° images from a single photo | Delivered |
| 5·18 insert cut | Empty-classroom 4K footage, chalkboard kept original | Delivered |
| Goheung Buncheong | Museum standby cutscene (support) | Delivered |
| The Boy Who Draws the World | XR opening film from 12 illustrations (support) | Draft submitted with 3 review notes applied (ongoing) |

Clients and source material for company work are confidential. Work notes (Korean): [work-notes](./work-notes/)
