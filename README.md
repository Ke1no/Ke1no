# Chenyu Zhong

**Open to full-time software engineering roles and Summer 2027 internships.**

I study statistics at **UC Berkeley** and expect to graduate in **December 2027**. I focus on backend and full-stack development, with a particular interest in search relevance and data consistency.

[Connect on LinkedIn](https://www.linkedin.com/in/chenyu-zhong/) · [All repositories](https://github.com/Ke1no?tab=repositories)

## Selected projects

**[MealRoute](https://github.com/Ke1no/MealRoute)** · Food ordering · Java, Spring Boot, PostgreSQL, React  
I used **PostgreSQL row locks** to serialize updates to each cart. If another tab changes the order during checkout, the API returns `409 Conflict` and the app takes the shopper back to the updated cart.  
[Browser demo](https://ke1no.github.io/MealRoute/) · [Two-tab checkout test](https://github.com/Ke1no/MealRoute/blob/1417baec0b691aa9832eaa5851deee5094b8c7c3/scripts/browser_test.py#L278-L310) · [Architecture](https://github.com/Ke1no/MealRoute/blob/main/docs/ARCHITECTURE.md)

**[DocAI](https://github.com/Ke1no/DocAI)** · PDF search and Q&A · Python, FastAPI, SQLite, Next.js  
Readers can compare keyword, vector and hybrid search for the same query, then open the PDF page behind each citation. I combined BM25 and vector rankings with **reciprocal rank fusion**.  
[Search example](https://github.com/Ke1no/DocAI/blob/main/docs/assets/docai-evidence.jpg) · [Ranking code](https://github.com/Ke1no/DocAI/blob/2c9d3d4b83a60daa1cbba39517f0335632b28e1f/api/hybrid.py#L55-L96) · [Architecture](https://github.com/Ke1no/DocAI/blob/main/docs/ARCHITECTURE.md)

**[EchoSocial](https://github.com/Ke1no/EchoSocial)** · Photo and video sharing · Go, TypeScript, Next.js  
The Go API checks that each upload’s file signature matches its extension. I added support for **HTTP range requests** so viewers can skip ahead without downloading the entire video.  
[Gallery](https://github.com/Ke1no/EchoSocial/blob/main/docs/assets/echosocial-preview.jpg) · [Media handler](https://github.com/Ke1no/EchoSocial/blob/3fe7359d1ef0dcfc2092a495d6273204b14815bd/backend/handler/media.go#L173-L187) · [Architecture](https://github.com/Ke1no/EchoSocial/blob/main/docs/ARCHITECTURE.md)

**[MelodyNest](https://github.com/Ke1no/MelodyNest)** · Android music player · Kotlin, Jetpack Compose, Room, Media3  
A **shared ViewModel** keeps playback going as listeners switch screens. When I added album favorites, I wrote a Room migration test to verify that saved tracks survived the upgrade.  
[Android preview](https://github.com/Ke1no/MelodyNest/blob/main/docs/assets/melodynest-albums.png) · [Demo APK and release notes](https://github.com/Ke1no/MelodyNest/releases/tag/v1.1) · [Emulator checks](https://github.com/Ke1no/MelodyNest/blob/main/docs/VALIDATION.md) · [Architecture](https://github.com/Ke1no/MelodyNest/blob/main/docs/ARCHITECTURE.md)
