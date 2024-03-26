This documentation outlines the management of events within the application. Events are organized occurrences with defined parameters such as name, description, dates, location, and capacity. The management system ensures efficient handling of participant roles, capacity constraints, and waiting lists.

## Capacity Management

Each event has minimum and maximum capacity parameters to manage participant numbers.

If the minimum capacity is not reached, the event may not proceed.

Participants beyond the maximum capacity are placed on a waiting list.

## Role-Based Participation

Events support role-based participation with two roles: Leader and Follower.

## Offset Logic:

The system employs offset logic to maintain role balance.

Organizers can set offsets to control the balance between leaders and followers.

For example, if `leader_offset = 2`, it means that the event can have 2 more leaders than followers.

When participants attempt to join an event, the system checks the current role balance against the offset limitations.

Participants exceeding the offset are placed on the waiting list until balance conditions are met.

Example:
```js
// Current situation
const participants = {
  leaders: [ // 3
    { id: "id-leader-1" },
    { id: "id-leader-2" },
    { id: "id-leader-2" }
  ],
  followers: [ // 3
    { id: "id-follower-1" },
    { id: "id-follower-2" },
    { id: "id-follower-2" }
  ]
}
const event = {
  id: "event-id",
  min_capacity: 10,
  max_capacity: 1,
  leader_offset: 2,
  follower_offset 3,
}
```

- When a new leader will join -> new leader amount = 4 & new follower amount = 3 -> Offset is 1 leader
- When a new leader will join -> new leader amount = 5 & new follower amount = 3 -> Offset is 2 leader (MAX leader offset)
- When a new leader will join -> REJECTED -> waiting list cause the offset rule is reached
- When a new follower will join -> new leader amount = 5 & new follower amount = 4 -> Offset is 1 leader -> GRAB FIRST IN in waiting list leader -> leader increase to 6 then
- When a new leader will join -> REJECTED -> waiting list cause the offset rule is reached
- When a new follower will join -> REJECTED -> min_capacity is reached -> add follower in waiting list

## Waiting List Management

Participants on the waiting list may be automatically admitted if new participants join and maintain balance according to offset rules.

## Event Management Workflow

1. Organizers create events and define parameters.
2. Participants register for events, indicating their preferred role (Leader or Follower).
3. Upon registration, the system checks current role balance against offset rules.
If the role balance meets offset limitations, participants are accepted into the event.
If the balance exceeds offset limits, participants are placed on the waiting list.
4. As new participants join the event, the system rechecks waiting list.
If conditions changes while the last participant(s) join, some participants on the waiting list may be automatically admitted if balance conditions are met.