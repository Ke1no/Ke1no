# Chenyu Zhong

I study statistics at **UC Berkeley** and build backend services and full-stack applications. I’m especially interested in search relevance and data consistency.

**Seeking a Summer 2027 software engineering internship.**  
[LinkedIn](https://www.linkedin.com/in/chenyu-zhong/) · [All repositories](https://github.com/Ke1no?tab=repositories)

## Selected projects

**[MealRoute](https://github.com/Ke1no/MealRoute)** · Food ordering · Java, Spring Boot, PostgreSQL, React  
I used **PostgreSQL row locks** to serialize cart updates. If another tab changes the cart, the API returns `409 Conflict` and the checkout page shows the revised order.  
[Live browser demo](https://ke1no.github.io/MealRoute/) · [Architecture](https://github.com/Ke1no/MealRoute/blob/main/docs/ARCHITECTURE.md) · [Two-tab checkout test](https://github.com/Ke1no/MealRoute/blob/1417baec0b691aa9832eaa5851deee5094b8c7c3/scripts/browser_test.py#L278-L310)

**[DocAI](https://github.com/Ke1no/DocAI)** · PDF research · Python, FastAPI, SQLite, Next.js  
I combined BM25 and vector search using **reciprocal rank fusion**. Readers can compare the rankings for the same query and follow each citation to the original PDF page.  
[Search example](https://github.com/Ke1no/DocAI/blob/main/docs/assets/docai-evidence.jpg) · [Architecture](https://github.com/Ke1no/DocAI/blob/main/docs/ARCHITECTURE.md) · [Ranking code](https://github.com/Ke1no/DocAI/blob/2c9d3d4b83a60daa1cbba39517f0335632b28e1f/api/hybrid.py#L55-L96)

**[EchoSocial](https://github.com/Ke1no/EchoSocial)** · Photo and video sharing · Go, TypeScript, Next.js  
The Go API checks file signatures against extensions on upload. **HTTP range requests** let viewers skip ahead in a video without downloading the entire file.  
[Gallery](https://github.com/Ke1no/EchoSocial/blob/main/docs/assets/echosocial-preview.jpg) · [Architecture](https://github.com/Ke1no/EchoSocial/blob/main/docs/ARCHITECTURE.md) · [Media handler](https://github.com/Ke1no/EchoSocial/blob/3fe7359d1ef0dcfc2092a495d6273204b14815bd/backend/handler/media.go#L173-L187)

**[MelodyNest](https://github.com/Ke1no/MelodyNest)** · Android music player · Kotlin, Jetpack Compose, Room, Media3  
A **shared ViewModel** keeps one Media3 player running as listeners switch screens. Room stores favorites, and Kotlin Flow keeps the library in sync.  
[Android preview](https://github.com/Ke1no/MelodyNest/blob/main/docs/assets/melodynest-feed.png) · [Architecture](https://github.com/Ke1no/MelodyNest/blob/main/docs/ARCHITECTURE.md) · [Emulator checks](https://github.com/Ke1no/MelodyNest/blob/main/docs/VALIDATION.md)
