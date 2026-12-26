# EventHive — Database Design & SQL Queries

## About EventHive

EventHive is a simple event booking database where organizers can create events and users (both attendees and organizers) can book tickets. Each booking can include one or more tickets, and if a booking is cancelled, the seats go back to the event while the booking record stays in the history.

## Database Tables

There are three tables in the database:

1. **users** — Stores account details like `id`, `name`, unique `email`, hashed `password`, and `role` (`attendee` by default, or `organizer`).
2. **events** — Stores event details like `id`, `title`, `description`, `category`, `date`, `location`, `total_seats`, `available_seats`, `price`, and `organizer_id`.
3. **bookings** — Stores ticket booking details like `id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price` (saved at the time of booking), and `status` (`confirmed` or `cancelled`).

All three tables use `id` as the **Primary Key (PK)** and have automatic `created_at` and `updated_at` timestamps.

## Table Relationships

- **User organizes events (1:N):** One organizer can create zero or more events, and each event belongs to one organizer (`events.organizer_id` → `users.id`).
- **User makes bookings (1:N):** One user can make zero or more bookings, and each booking belongs to one user (`bookings.attendee_id` → `users.id`).
- **Event receives bookings (1:N):** One event can have zero or more bookings, and each booking is for one event (`bookings.event_id` → `events.id`).

Together, `users` and `events` have a **Many-to-Many (M:N)** attendance relationship connected through the `bookings` table.
