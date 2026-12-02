# jobs-heartbeat

A scheduled ping. Every 30 minutes it calls one private address (kept in repository secrets) so a
hosted app can run its own queued work. Nothing else lives here.
