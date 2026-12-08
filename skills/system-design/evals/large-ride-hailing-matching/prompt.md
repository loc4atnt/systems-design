---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Design the driver location tracking and rider-driver matching backend for our ride-hailing service. We operate in Vietnam, Thailand and Indonesia. Current numbers: 2 million completed rides per day, about 300,000 drivers online at peak, each sending GPS every 4 seconds from the driver app. Riders should see nearby drivers on the map and get matched within a few seconds of requesting. Each country has its own data residency rule for trip and personal data. We have about 60 backend engineers across several teams and already run Kubernetes and Kafka in production.

Focus on location ingestion, the nearby-driver query, and dispatch. Trips, pricing and payments are owned by other teams.
