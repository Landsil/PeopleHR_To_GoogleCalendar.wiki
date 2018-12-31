## This project aim is to be an easy to use way of syncing all employee's start date (anniversary) and birthday to google calendar.

I'm making whole think in GCP (you need a project for API to work anyway) but I'm assuming final form will work just as well from local machine (or not)

### Initial assumptions.
1. PeopleHR api.

Download employee ID, name/surname, start date, birthday

2. Modify into a form that is easy to work with / easy for Google calendar API

3. Google Calendar API

Wipe all events from custom calendar

Add all anniversaries for this and next year (recurring)

Add all birthdays for this and next year (recurring)

### Actual work
1. PeopleHR api

Will dump full employee data, no way to restrict - sanitise first.

2. Actually working with dictionary is fine.

3. Google Calendar API

Events for not primary calendars (group calendar) have to be removed one by one by ID.
You have to get all ID's first.

You can then remove them one by one.

Create events - recurring event for next year will have wrong title, has to be fixed to create 2 events and subject based on event time on creation time.

Insert events