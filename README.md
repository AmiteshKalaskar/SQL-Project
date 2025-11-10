The Railway Management System is a structured SQL-based database designed to efficiently manage railway operations such as user logins, passengers, trains, stations, routes, and journeys.
It demonstrates the use of relational schema design, foreign key constraints, and data normalization to ensure accuracy, consistency, and scalability within a railway management context.
| Table Name        | Description                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **user_login**    | Stores user credentials and personal details for login management.                                 |
| **passenger**     | Contains registered passenger details including contact information.                               |
| **train_type**    | Defines various train types (e.g., Express, Local) along with capacities and counts.               |
| **stations**      | Holds station information such as ID, name, city, and state.                                       |
| **train_details** | Contains specific train information including source, destination, journey time, and availability. |
| **journey**       | Records details of each passenger’s booked journey including payment and seat details.             |
| **train_routes**  | Maps trains to their station routes, order sequence, and halt durations.                           |

-- Insert a new station
INSERT INTO railway_system.stations VALUES ('ST001', 'Mumbai Central', 'Mumbai', 'Maharashtra');

-- Add a new train type
INSERT INTO railway_system.train_type VALUES ('TT001', 'Express', '20', '1000', '2025-01-01');

-- View all available trains
SELECT train_id, journey_start, journey_end
FROM railway_system.train_details
WHERE is_available = TRUE;
