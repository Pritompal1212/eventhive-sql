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

## ERD
![EventHive ERD](erd.png)

Viewable link: https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=ERDiagram.drawio&dark=auto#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


## Viva Video

I have my publicly accessible Google Drive video link into the portal

1st video - 

https://drive.google.com/file/d/1yunEBBDmb3BladTmHNhqWSXxHW_cUgHQ/view?usp=drive_link

2nd video - 

https://drive.google.com/file/d/1efrIgSVvrBAqsj65Y9sQmonsOYvU5idF/view?usp=drive_link

3rd video -

https://drive.google.com/file/d/1GIwQIZACTdmFX8wkl7WmC1x5gGPIg56d/view?usp=drive_link

4th video -

https://drive.google.com/file/d/1I5sn393uD82PLk-zXv-iX7q6mwlmIgui/view?usp=drive_link