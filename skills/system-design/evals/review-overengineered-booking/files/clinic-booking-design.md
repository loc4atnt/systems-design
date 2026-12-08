# ClinicBook Platform: Architecture Design v0.3

## Overview
ClinicBook lets patients book appointments at our partner clinics. Launch target: 40 clinics, about 5,000 bookings per day. The architecture is designed to scale to 10 million users and provides 99.99% availability.

## Services
We follow a microservices architecture. Each service is a separate Node.js deployment on our Kubernetes cluster (3 nodes on a single cloud zone):

1. **api-gateway**: Kong, routes requests, handles JWT validation
2. **user-service**: patients, doctors, clinic staff accounts
3. **clinic-service**: clinics, doctors, working hours
4. **availability-service**: computes free slots per doctor and writes them to Redis
5. **booking-service**: creates and cancels bookings
6. **notification-service**: SMS and email reminders
7. **payment-service**: deposit payments via payment gateway
8. **analytics-service**: dashboards for clinic owners

## Data
- **PostgreSQL** (single instance, runs as a StatefulSet in the cluster): one shared database. All services connect to it and read/write the tables they need (users, clinics, doctors, bookings, payments).
- **MongoDB**: patient notes and visit history, chosen because NoSQL scales better.
- **Redis Cluster** (6 nodes): availability cache. The availability-service recomputes each doctor's free slots every 60 seconds and stores them in Redis.
- **Kafka** (3 brokers): event bus between services.

## Booking flow
1. Client asks availability-service for free slots (served from Redis).
2. Client posts to booking-service with doctor_id and slot_start.
3. booking-service checks Redis that the slot is still free.
4. If free, booking-service inserts a row into `bookings` (columns: id, doctor_id, patient_id, slot_start, status).
5. booking-service then publishes `booking.created` to Kafka.
6. notification-service consumes the event and sends the SMS confirmation. payment-service consumes it and creates the deposit charge. analytics-service consumes it for dashboards.
7. availability-service picks up the change on its next 60-second recompute.

## Reliability
- Kubernetes restarts failed pods automatically, giving us 99.99% availability.
- Backups: a cron job on the database pod runs `pg_dump` every Sunday night and saves the file to the pod's persistent volume.
- Kafka guarantees exactly-once delivery so notifications and payments are never duplicated.

## Scaling
Each service can scale horizontally with the Kubernetes HPA. When the database gets slow we will shard bookings by clinic_id.

## Open questions
- Should we add Elasticsearch for doctor search?
