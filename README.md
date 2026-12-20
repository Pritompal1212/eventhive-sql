# EventHive SQL

## Project Overview

EventHive is a PostgreSQL database exercise for managing events and ticket bookings. It stores user accounts, event details, and bookings, then uses SQL queries to report on bookings, events without bookings, available tech events, and confirmed booking revenue.

The schema and sample data use three related tables: `users`, `events`, and `bookings`. The reporting queries are in [`queries.sql`](queries.sql).

## Design Considerations

- The sample users have `organizer` or `attendee` roles; new users default to `attendee`.
- An event can reference its organizer through `organizer_id`.
- A booking connects an attendee to an event and stores the number of tickets, total price, and status.
- The schema checks that event `total_seats` is greater than zero, booking `tickets_booked` is at least one, and booking `total_price` is not negative.
- Booking status defaults to `confirmed`. The provided schema does not restrict status values with a CHECK constraint.
- `created_at` and `updated_at` default to the current timestamp when a row is inserted. The schema does not define an automatic update for `updated_at`.
- Event IDs are supplied in the sample data; unlike user and booking IDs, they are not generated with `SERIAL`.

## Database Tables

### Users

Stores organizers and event attendees.

- `id` – Primary key, generated with `SERIAL`
- `name` – User name
- `email` – Required and unique
- `role` – Defaults to `attendee`
- `created_at`, `updated_at` – Default to the current timestamp

### Events

Stores event information and its organizer reference.

- `id` – Integer primary key
- `title` – Required event title
- `category`, `date`, `location` – Event details
- `total_seats` – Must be greater than zero
- `available_seats`, `price` – Seat availability and ticket price
- `organizer_id` – Foreign key referencing `users.id`
- `created_at`, `updated_at` – Default to the current timestamp

### Bookings

Stores ticket bookings and connects users with events.

- `id` – Primary key, generated with `SERIAL`
- `event_id` – Required foreign key referencing `events.id`
- `attendee_id` – Required foreign key referencing `users.id`
- `tickets_booked` – Must be at least one
- `total_price` – Must be zero or more
- `status` – Defaults to `confirmed`
- `created_at`, `updated_at` – Default to the current timestamp

## Table Relationships

| Relationship | Meaning |
| --- | --- |
| Users → Events | A user may organize events; each event can reference an organizer. |
| Users → Bookings | A user may make multiple bookings as an attendee. |
| Events → Bookings | An event may have multiple bookings. |
| Users ↔ Events | Attendees and events have a many-to-many relationship through `bookings`. |

## Queries

All four reporting queries are in [`queries.sql`](queries.sql), in order. Create the tables and load the sample data before running them.

### Query 1: INNER JOIN

**Requirement:** Show booking details alongside the attendee's name and event title.

**How it works:** `bookings` is joined to `users` using `attendee_id` and to `events` using `event_id`. The selected columns include the ticket count, total price, and status. Results are ordered by booking ID in ascending order.

### Query 2: NOT EXISTS

**Requirement:** Find events that have no booking records.

**How it works:** For each event, the subquery checks whether a booking references its ID. `NOT EXISTS` returns events for which no such row exists. Any booking row counts, including one with a cancelled status.

### Query 3: WHERE

**Requirement:** List tech events with available seats that meet the date cutoff.

**How it works:** The query filters for category `tech`, at least one available seat, and a `date` on or after `2027-02-01 09:00:00+06`. Results are ordered by price in ascending order.

### Query 4: GROUP BY and HAVING

**Requirement:** Summarize confirmed bookings for events with more than two confirmed booking records.

**How it works:** The `WHERE` clause first keeps only bookings with status `confirmed`. The query then groups them by event ID and calculates the booking count, tickets sold, and revenue. `HAVING` keeps groups whose confirmed booking count is greater than two. Results are ordered by revenue descending, then event ID ascending.

## Running the Queries

Run the `CREATE TABLE` statements and sample `INSERT` statements in PostgreSQL first. Then execute the queries in [`queries.sql`](queries.sql).

## Viva Video

I have my publicly accessible Google Drive video link into the portal
