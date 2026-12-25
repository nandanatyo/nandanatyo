<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Nandana Tyo, fullstack engineer, backend-leaning" src="assets/banner-light.svg" width="100%">
</picture>

Hi, I'm Tyo. I work as a fullstack engineer at AdIns and I'm a final-year Informatics student at Universitas Brawijaya, Indonesia. I like the parts of a system where mistakes are expensive: payments, stock, permissions and concurrent writes.

**Open to remote roles.** [Email](mailto:nandanatyon@gmail.com) · [LinkedIn](https://linkedin.com/in/nandana-tyo)

## Selected work

### [gizirag](https://github.com/nandanatyo/gizirag)
**Does keyword search or embedding search give a language model better context?** My undergraduate thesis compares BM25 with BGE-M3 on 911 questions about Indonesian clinical-nutrition reports. Only the retriever changes between runs, and the differences are tested statistically.

`Python` `FAISS` `RAG evaluation` `paired statistical tests`

### [LinkedIn Clone API](https://github.com/nandanatyo/linkedin-clone-be)
**A REST backend for a professional network.** Revocable sessions, connections and blocking, posts, and job applications with resumes stored as private S3 objects. The tests send requests through the real router and run the SQL against PostgreSQL.

`Go` `Gin` `PostgreSQL` `Redis` `S3`

### Kulkita
**Cold-storage inventory for community kitchens.** It tells the kitchen which batch to cook first and warns staff before food spoils. Expiry dates come from an Azure ML model, with shelf-life rules as the fallback when the model is unavailable.

`Java` `Spring Boot` `PostgreSQL` `Azure ML` · *private repository*

### KerjaIn
**A freelance marketplace API with escrow for each milestone.** Payments go through Midtrans. Payouts run in one database transaction with row locks, and tests approve the same milestone in parallel to check that it is paid once.

`Go` `Fiber` `PostgreSQL` `Redis` `Midtrans` · *private repository*

### Jegeg Kebaya
**The admin system for my family's kebaya rental business in Bali.** Bookings by date with stock checks for overlapping rentals, a photo studio schedule, invoices, and separate admin and staff roles.

`TypeScript` `Next.js` `tRPC` `Prisma` `PostgreSQL` · *private repository*

## What I work with

| | |
| --- | --- |
| **Languages** | Go, TypeScript, Java, C#, Python |
| **Backend** | Fiber, Gin, Spring Boot, .NET, tRPC |
| **Frontend** | Next.js, React, Angular |
| **Data** | PostgreSQL, SQL Server, Redis, MongoDB |
| **Operations** | Docker, GitHub Actions, Nginx, AWS S3 |
