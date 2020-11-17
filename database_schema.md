# Database Schema

The client uses a SQLite3 database for storing the persistent data received from the satellite.

On every startup, the client opens the database at the configured path (creates it if it doesn't exist
yet) and runs the table creation commands, which create the tables if they do not exist.

## Schema

Two tables are used. The first one is used for logging all the AX.25 frames with matching `SRC` along with received timestamp. The table also includes a boolean that shows if the AX.25 needs a relay or not (1 - not relayed, 0 - relayed).

```sql
create table if not exists ax_frame (
	frame_id integer primary key autoincrement,
    frame_data blob,
    needs_relay bit,
    frame_timestamp text
);
```

The second table holds a record for each decoded telemetry packet received as JSON, along with the timestamp of when the packet was sent, taken from within the received packet.
```sql
create table if not exists telemetry_packet (
packet_id integer primary key autoincrement,
packet_json text,
frame_id integer,
packet_timestamp integer,
foreign key(frame_id) references ax_frame(frame_id)
);
```
