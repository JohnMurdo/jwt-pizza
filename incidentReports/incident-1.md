# Incident: 2026-12-10 3-00-00

## Summary

```md
Between the hour of 8:00 AM-3:00 PM on 12/10/2026, 2 users encountered not being able to order pizza. The event was triggered by an internal change with the Pizza Facotry API anywhere from 8:00 AM to 3:00 PM.

A bug in this code caused users to not be able to order pizza. The event was detected by me poking around where I thought the attack would be. The team started working on the event by around 4 PM. This 3 incident affected 100% of users.
```

## Detection

```md
This incident was detected when I attempted to order a pizza from both Admin and regular user accounts and it wouldn't let me.

Next, I checked the inspect page of the website and started debugging. I asked a TA for a little guidence on where I should look. Delaying the response by 30 minutes.

Logging and Metrics will be set up by me so that I can catch this sooner.
```

## Impact

```md
For at least 30 minutes between 8:00 AM and 3:00 PM on 12/10/26, our users experienced this incident.

This incident affected at least 2 customers (100% OF SERVICE USERS), who experienced the inability to purchase pizza.

0 SUPPORT TICKETS AND 0 SOCIAL MEDIA POSTS were submitted.
```

## Timeline

```md
All times are UTC.

- _15:00_ - Chaos testing initiated.
- _22:00_ - Incident has happened by this point.
- _22:30_ - I check to see if I can buy pizzas. I can't.
- _23:15_ - I ask a TA for guidence.
- _23:20_ - Problem resolved.
```

## Response

```md
After receiving a page at 23:15 UTC..
```

## Root cause

```md
A bug in the Pizza Facotry API. I didn't have sufficient logging and metrics to catch the reset link for the API in a timely manner.
```

## Resolution

```md
By adding metrics and logging I'll be able to catch when the API is down sooner and get it resolved quicker.
```

## Prevention

```md
I don't know of any other systems that would be effected by this incident.
```

## Action items

```md
1. Set up Logging
1. Set up Metrics
1. Set up alerts
```
