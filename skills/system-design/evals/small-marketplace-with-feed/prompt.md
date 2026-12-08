---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

We're a team of 4 building a marketplace for local handicraft sellers in Vietnam, kind of like a small Shopee. Sellers list products, buyers browse/search, add to cart, checkout and pay via VNPay or MoMo, then track the order. We also want a community feed like Facebook: buyers follow shops, shops post updates with photos, people like and comment, and there is a home feed of posts from followed shops.

Numbers we expect in the first year: about 200 sellers, 15,000 daily visitors, around 600 orders a day. On 11.11 and Tet campaigns we expect roughly 10x traffic for a day.

Right now we have a Strapi backend with PostgreSQL running in Docker on one cloud VM (8 vCPU, 32 GB), and a Next.js frontend on Vercel. No one is on call at night.

Please design the system architecture for us. One of our devs says we should go microservices with Kafka and Redis from the start so we don't have to rewrite later. What do you recommend?
