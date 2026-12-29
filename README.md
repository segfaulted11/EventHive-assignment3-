# EventHive — Database Design & SQL Queries

## 1. Project Overview

EventHive is a PostgreSQL-based database design for an event management and ticket booking system.

The system allows users to register as attendees or organizers. Organizers can create events, while users can book tickets for available events.

The database is designed to manage users, events, and bookings while maintaining data consistency and relationships between these entities.

This project focuses on designing a relational database, implementing appropriate constraints, and writing SQL queries to retrieve useful information about booking history, event availability, ticket sales, and revenue.

### Technologies Used

- PostgreSQL
- DrawSQL (Entity Relationship Diagram)
- Beekeeper Studio (Database Management)

## 2. Design Considerations

The database was designed with the following considerations:

- **User Roles:** Users can have either an attendee or organizer role. The default role is attendee. Both roles can book events, but organizers cannot book their own events.

- **Unique Users:** Each user has a unique email address to prevent duplicate accounts.

- **Event Capacity:** Every event must have a positive total seat capacity. Available seats must remain between zero and the total capacity.

- **Event Pricing:** Event ticket prices cannot be negative. Free events are allowed, and monetary values are stored with two decimal places.

- **Booking Management:** Each booking must reserve at least one ticket and belongs to one user and one event.

- **Booking Status:** A booking can have either confirmed or cancelled status. Confirmed bookings reduce available seats, while cancellations restore those seats.

- **Booking History:** Cancelled bookings remain in the database for historical records but are excluded from ticket sales and revenue calculations.

- **Historical Pricing:** Each booking stores its original total price so that future changes to an event's ticket price do not affect previous bookings.

- **Timestamps:** All three tables contain `created_at` and `updated_at` fields to track record creation and modification.


## 3. Database Tables and Attributes

The EventHive database consists of three tables: `users`, `events`, and `bookings`.

### 3.1 Users Table

The `users` table stores information about all registered users, including attendees and organizers.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | INTEGER | Primary Key, Not Null, Auto Increment | Unique user identifier |
| name | VARCHAR(100) | Not Null | User's full name |
| email | VARCHAR(255) | Unique, Not Null | User's email address |
| password | VARCHAR(255) | Not Null | User's password hash |
| role | VARCHAR(20) | Not Null, Default: attendee, CHECK | User role |
| created_at | TIMESTAMPTZ | Not Null, Default: CURRENT_TIMESTAMP | Record creation time |
| updated_at | TIMESTAMPTZ | Not Null, Default: CURRENT_TIMESTAMP | Last update time |

### 3.2 Events Table

The `events` table stores information about events created by organizers.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | INTEGER | Primary Key, Not Null, Auto Increment | Unique event identifier |
| title | VARCHAR(200) | Not Null | Event title |
| description | TEXT | Not Null | Event description |
| category | VARCHAR(50) | Not Null | Event category |
| date | TIMESTAMPTZ | Not Null | Event date and time |
| location | VARCHAR(200) | Not Null | Event location |
| total_seats | INTEGER | Not Null, CHECK > 0 | Total event capacity |
| available_seats | INTEGER | Not Null, CHECK | Remaining available seats |
| price | NUMERIC(10,2) | Not Null, CHECK >= 0 | Ticket price |
| organizer_id | INTEGER | Foreign Key, Not Null | References users(id) |
| created_at | TIMESTAMPTZ | Not Null, Default: CURRENT_TIMESTAMP | Record creation time |
| updated_at | TIMESTAMPTZ | Not Null, Default: CURRENT_TIMESTAMP | Last update time |

### 3.3 Bookings Table

The `bookings` table stores ticket booking information and connects users with events.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| id | INTEGER | Primary Key, Not Null, Auto Increment | Unique booking identifier |
| event_id | INTEGER | Foreign Key, Not Null | References events(id) |
| attendee_id | INTEGER | Foreign Key, Not Null | References users(id) |
| tickets_booked | INTEGER | Not Null, CHECK >= 1 | Number of tickets booked |
| total_price | NUMERIC(10,2) | Not Null, CHECK >= 0 | Total booking price |
| status | VARCHAR(20) | Not Null, Default: confirmed, CHECK | Booking status |
| created_at | TIMESTAMPTZ | Not Null, Default: CURRENT_TIMESTAMP | Booking creation time |
| updated_at | TIMESTAMPTZ | Not Null, Default: CURRENT_TIMESTAMP | Last update time |


## 4. Table Relationships

The EventHive database uses primary keys and foreign keys to establish relationships between its three tables.

### 4.1 Users and Events (One-to-Many)

- One user (organizer) can create multiple events.
- Each event belongs to exactly one organizer.
- The `organizer_id` column in the `events` table references the `id` column in the `users` table.

**Relationship:** `users (1) → events (N)`

### 4.2 Events and Bookings (One-to-Many)

- One event can have multiple bookings.
- Each booking belongs to exactly one event.
- The `event_id` column in the `bookings` table references the `id` column in the `events` table.

**Relationship:** `events (1) → bookings (N)`

### 4.3 Users and Bookings (One-to-Many)

- One user can make multiple bookings.
- Each booking is associated with exactly one attendee.
- The `attendee_id` column in the `bookings` table references the `id` column in the `users` table.

**Relationship:** `users (1) → bookings (N)`

### Summary

| Parent Table | Child Table | Foreign Key | Relationship |
|---|---|---|---|
| users | events | organizer_id | 1:N |
| events | bookings | event_id | 1:N |
| users | bookings | attendee_id | 1:N |

The `bookings` table acts as a connecting table between users and events, allowing users to book multiple events and allowing each event to receive multiple bookings.


## 5. Entity Relationship Diagram (ERD)

The Entity Relationship Diagram (ERD) illustrates the structure of the EventHive database and the relationships between the `users`, `events`, and `bookings` tables.

The diagram shows the tables, their attributes, data types, primary keys, foreign keys, and the one-to-many relationships between them.

### ERD Diagram

![EventHive ERD](./assets/eventhive-erd.png)

**DrawSQL View Link:** [View EventHive ERD](https://drawsql.app/teams/seg-fault/diagrams/eventhive)


## 6. SQL Queries and Explanations

This section explains the purpose and functionality of the four SQL queries implemented in the `queries.sql` file.

### Query 1: Booking History

**Purpose:** Retrieve the complete booking history from the database.

**Explanation:**
- Retrieves booking information along with the associated attendee and event details.
- Uses JOIN operations to combine data from the `bookings`, `users`, and `events` tables.
- Includes both confirmed and cancelled bookings to preserve the complete booking history.
- Orders the results by booking ID in ascending order.

### Query 2: Events with No Booking History

**Purpose:** Find events that have never received any bookings.

**Explanation:**
- Uses the `NOT EXISTS` operator to identify events without any associated booking records.
- Checks whether a booking exists for each event.
- Includes events even if they have zero confirmed bookings but have previous cancelled bookings, because those events still have booking history.

### Query 3: Available Tech Events

**Purpose:** Retrieve upcoming technology events that still have available seats.

**Explanation:**
- Filters events using the `tech` category.
- Selects only events with available seats greater than zero.
- Retrieves events scheduled on or after February 1, 2027, at 9:00 AM (Bangladesh time).
- Orders the results by event date in ascending order, followed by event ID.

### Query 4: Ticket Sales and Revenue

**Purpose:** Calculate ticket sales and revenue for events with more than two confirmed tickets booked.

**Explanation:**
- Uses JOIN operations to connect the `events` and `bookings` tables.
- Considers only confirmed bookings and excludes cancelled bookings from the calculations.
- Groups the results by event ID and event title.
- Uses aggregate functions to calculate the total number of tickets sold and the total revenue generated.
- Uses the `HAVING` clause to display only events with more than two confirmed tickets sold.


## 7. Viva Video

The viva video demonstrates my understanding of the EventHive database design, table relationships, SQL queries, and the decisions made during implementation.

**Viva Video Link:** [Watch Viva Video](PASTE_YOUR_VIVA_VIDEO_LINK_HERE)


## 8. Conclusion

The EventHive project provided practical experience in relational database design and PostgreSQL.

Through this project, I designed an Entity Relationship Diagram, created tables with appropriate primary keys, foreign keys, and constraints, and implemented SQL queries to retrieve meaningful information from the database.

The project also helped me understand database relationships, data integrity, aggregate functions, joins, filtering, and the importance of maintaining accurate booking records.

Overall, this project strengthened my understanding of database management systems and practical SQL development.
