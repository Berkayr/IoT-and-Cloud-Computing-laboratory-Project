# AllWell - Business Context

## 1. In short

AllWell is our idea for a small startup. It helps families look after someone who is often alone at home: an older parent who lives alone, or a child who comes home alone after school. Small motion and door sensors send events to a hub, and the hub sends them to the Microsoft Azure cloud. The cloud learns the normal daily routine of the home and tells the family when the routine breaks, for example "usually home by 15:30, still not home at 16:15" or "no movement in the kitchen this morning". There is no camera and no microphone, so the person keeps their privacy.

## 2. Business problem

- Many older people in Poland live alone. Their children often live in another city and call once a day. If the parent falls or feels bad in the morning, nobody may notice until the evening.
- Parents who work leave children aged about 10-14 alone at home after school. They want to know that the child arrived home safely, without calling all the time.
- Cameras solve this but feel like spying. Older people and teenagers often do not accept a camera at home.
- Alarm bracelets and pendants only work if the person wears the device and presses the button. After a fall or in confusion they often do not.
- Normal smart door sensors (for example Ring or Aqara) send single events like "door opened". The family must still check the phone and guess if this is normal. Nobody tells them when something that should happen did not happen.

## 3. Our idea and why it is different

The main idea is that the system learns the routine. In the first two weeks it only collects data. After that it uses all collected days (up to the last 4 weeks) and knows for every day of the week when the person usually gets up, when the child usually comes home and when the flat is usually quiet.

So we do not send a message for every door opening. The family gets a message when the usual thing is late or did not happen at all. Before that, the hub lights up and beeps and the person can press the "I'm OK" button. We think this will cut a lot of false alarms, and the person still has control.

Other points:

- no camera, no microphone and nothing to wear, we only store "movement yes/no in a room" and "door open/closed"
- the family can also add simple rules by hand, for example "on school days the child must be home by 15:30"
- data stays in an Azure region in the EU (GDPR)

Competitors: camera systems (privacy problem), alarm pendants (must be worn and pressed), single-event smart sensors from Ring or Aqara (no routine, no "missing event" alert). In the UK there are a few similar sensor-based services for older people, so there is a market for it. In Poland we did not find a simple product like this, and none that also covers children.

## 4. Business model

- Starter kit (hub with button and light, 3 motion sensors, 1 door sensor): one-time price of about 349 zl.
- Subscription: about 19 zl per month per home. It covers routine learning, alerts, history and up to 4 family members who receive alerts.
- Customers with several homes (for example a home care company or a social care centre) pay the subscription per home.

## 5. Business goals

| ID | Goal | How we measure it |
|----|------|-------------------|
| BG1 | Tell the family fast when the routine breaks | Alert sent less than 2 minutes after the usual time window ends and nobody pressed "I'm OK" |
| BG2 | Few false alarms | Less than 1 false alert per home per week after the learning period (measured in a pilot, not promised for the first version) |
| BG3 | Never give false reassurance | If the hub sends no data for 15 minutes, the family sees "no connection", never "all OK" |
| BG4 | Protect privacy | Only motion yes/no and door state are stored; no camera, no sound; raw events deleted after 30 days |
| BG5 | Keep cloud cost low | Cloud cost per home is a small part of the subscription (see the cost calculator, Task #7) |

## 6. Stakeholders and actors

Stakeholders (people who care about the product):

| Stakeholder | What they want |
|-------------|----------------|
| Monitored person (older person or child) | Safety without a camera; for the older person also control over what is shared |
| Family member (adult child, parent) | To know the person is fine, and to be told quickly when not |
| Home care company or social care centre (later) | To watch many homes and react only where needed |
| AllWell company (owner) | A reliable product with a predictable cloud cost and no data protection problems |
| Support team | To register hubs and help customers |

Actors (people and systems outside AllWell that use it):

- **Family member** - sets up the home, receives alerts, uses the web dashboard.
- **Monitored person** - moves around the home and presses the "I'm OK" button on the hub.
- **Administrator** (AllWell staff) - registers hubs and manages accounts.
- **AllWell hub** - the device in the home. It sends events and receives commands.
- **Notification service** (email or push) - delivers alerts to the family.

The cloud parts (Azure IoT Hub, database, backend) are inside our system. They are shown in the C4 diagram (Task #2).

## 7. Use cases

### UC1 - Hub sends events

- Actor: AllWell hub
- Before: the hub is registered in Azure IoT Hub and connected.
- Main flow:
  1. When a sensor detects movement in a room or the door opens or closes, the hub sends an event at once (MQTT over TLS to Azure IoT Hub). Movement in the same room is sent at most once per minute.
  2. Every 5 minutes the hub sends a heartbeat message, also when nothing happens.
  3. The cloud checks the message and saves it.

- Other flow: the message has a wrong format. It is not saved and the error is logged.

### UC2 - System learns the routine

- Actor: (time-triggered, inside the system)
- Main flow:
  1. Every night the system looks at the events of the last 4 weeks (or of all days since the start, if there are fewer).
  2. For each day of the week that has at least 2 samples it calculates the usual time windows, for example "first movement 6:40-7:30", "door open and movement in hall 15:10-15:40".
  3. The family can see the learned routine in the dashboard and change or turn off a window.

- Other flow: there is less than 2 weeks of data. The home stays in learning mode and only manual rules and urgent alerts work.

### UC3 - Routine breaks and the person confirms they are OK

- Actors: AllWell hub, monitored person
- Main flow:
  1. The usual event did not happen in its time window (for example no movement by 8:00).
  2. The cloud opens a check with its own ID and sends a command to the hub: light up and beep (`askOk` with the check ID).
  3. The person presses "I'm OK" within 10 minutes.
  4. The hub sends an `ok-pressed` message with the same check ID. The cloud closes this check (a repeated message does not change it again) and the family only sees it in the history.

- Other flow: the hub does not answer the command (offline). The check goes straight to UC4, the family is alerted.

### UC4 - Routine breaks and the family is alerted

- Actors: family member, notification service
- Main flow:
  1. Same as UC3 steps 1-2, but nobody presses "I'm OK" within 10 minutes.
  2. The cloud creates an alert and sends it to all family members of the home.
  3. A family member opens the alert, calls the person, and marks the alert as "handled" with a short note.

### UC5 - Hub loses connection

- Actor: (time-triggered, inside the system)
- Main flow: every minute the system checks the time of the last heartbeat of every hub. When there was no heartbeat for 15 minutes, the dashboard shows "no connection since 14:05" and the family gets a message. Routine checks are paused, so nobody thinks "no alert = all OK".

### UC6 - Family member sets a manual rule

- Actor: family member
- Main flow: the parent adds the rule "Monday-Friday, child home by 15:30". From now on the system checks this rule even if it has not learned the routine yet.

### UC7 - Family member sees the day

- Actor: family member
- Main flow: the family member opens the dashboard and sees a simple timeline of today: "got up 7:05, kitchen 7:20, left the flat 8:10, came back 15:25". Only rooms and times are shown.

### UC8 - Monitored person pauses sharing

- Actor: monitored person (older adult)
- Main flow: the person presses and holds the button (or the family sets "away" mode) before going on a trip. Routine checks stop until they come back. The family sees "paused" or "away".
- Modes: in **normal** mode routine checks and the connection check work. In **away** and **paused** mode routine checks stop, but the connection check still works, so the family still knows if the hub is offline.

### UC9 - Register a new hub

- Actor: administrator
- Main flow:
  1. The administrator creates the home, links the family members, and adds the hub to the home.
  2. The system creates the device identity in Azure IoT Hub. The credentials are written only to the hub during setup, never shown in the family dashboard.
  3. The hub connects, and the home starts in learning mode.

### UC10 - Parent gets an "arrived home" message

- Actor: family member (parent)
- Main flow: the parent turns on "tell me when my child arrives" for school days. The first door event followed by movement in the hall after school creates an info message "Arrived home at 15:25". The parent gets it by email and sees it in the dashboard.

### UC11 - Family member logs in

- Actor: family member
- Main flow: the family member logs in to the dashboard. The system finds the homes this person is linked to and shows only these homes. Every API call checks that the user is a member of the home in the URL.

## 8. User stories

| ID | User story | Priority |
|----|-----------|----------|
| US1 | As an adult child, I want to get a message when my mother has not moved in the morning at her usual time, so that I can call her or ask a neighbour to check. | Must |
| US2 | As a parent, I want to get a message when my child arrives home after school, so that I do not have to call every day. | Should |
| US3 | As a parent, I want to get an alert when my child is not home by the usual time, so that I can react quickly. | Must |
| US4 | As an older person, I want to press one button to say "I'm OK", so that my family is not worried by a false alarm. | Must |
| US5 | As a family member, I want to see "no connection" when the hub is offline, so that I never think everything is fine when the system is not working. | Must |
| US6 | As an older person, I want to pause the monitoring when I travel, so that I keep control over my privacy. | Should |
| US7 | As a parent, I want to set simple rules myself, so that the system works from the first day, before it has learned the routine. | Should |
| US8 | As a family member, I want to see a simple timeline of the day, so that I know the person is active without calling. | Should |
| US9 | As a family member, I want my brother or sister to get the alerts too, so that someone always reacts. (In the first version the administrator links extra family members.) | Could |
| US10 | As an administrator, I want to register a new hub through the API, so that we can add new customers quickly. | Must |
| US11 | As the business owner, I want to know the monthly cloud cost per home, so that I can set a subscription price that makes a profit. | Must |
| US12 | As a developer, I want a Postman collection for the REST API, so that I can test the API quickly. | Must |
| US13 | As a family member, I want to see only my own family's homes after I log in, so that other people's data stays private. | Must |

### Acceptance criteria (examples)

US13:

- Given user A is a member of home-001 but not of home-002,
- when user A calls `GET /api/homes/home-002/status`,
- then the API returns 403 and no data.

US3:

- Given the rule "Monday-Friday, child home by 15:30",
- when there is no door event and no movement in the hall until 15:30 on a Tuesday,
- then the hub is asked to beep, and if nobody presses "I'm OK" until 15:40, every parent of the home gets an alert.

US4:

- Given the hub is beeping because of a routine check,
- when the person presses "I'm OK",
- then the check is closed and no alert is sent to the family.

US5:

- Given the last heartbeat came at 14:05,
- when it is 14:20 and no new message came,
- then the dashboard shows "no connection since 14:05" and routine checks are paused.

## 9. Data and interfaces (summary)

Example event from the hub to the cloud:

```json
{
  "homeId": "home-001",
  "hubId": "hub-001",
  "type": "event",
  "sensor": "door-front",
  "kind": "door",
  "value": "opened",
  "timestamp": "2026-12-14T15:24:10Z"
}
```

Other message types: `"type": "heartbeat"` every 5 minutes, `"type": "ok-pressed"` with the `checkId` when the button is pressed.
Commands from the cloud to the hub (Azure IoT Hub direct methods): `askOk` with a `checkId` (light and beep), `setMode` (normal, away, paused).
The cloud does not trust the `homeId` in the message body: it finds the home from the hub's identity in IoT Hub.

Main REST API endpoints:

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/homes/{homeId}/status` | Current state: last movement, door, connection, mode |
| GET | `/api/homes/{homeId}/timeline?date=` | Timeline of one day |
| GET | `/api/homes/{homeId}/routine` | Learned time windows |
| PATCH | `/api/homes/{homeId}/routine/{windowId}` | Change or turn off a time window |
| POST | `/api/homes/{homeId}/rules` | Add a manual rule |
| GET | `/api/homes/{homeId}/alerts` | Alerts and info messages with their state (open, confirmed OK, alerted, handled) |
| POST | `/api/alerts/{id}/handled` | Mark an alert as handled |
| POST | `/api/homes/{homeId}/mode` | Set normal, away or paused mode |
| GET | `/api/me/homes` | Homes of the logged-in user |
| POST | `/api/hubs` | Register a new hub (administrator only) |

All endpoints need a logged-in user. The API takes the user from the login token and checks the membership in the home; it never trusts only the `homeId` in the URL.

## 10. Business rules and other requirements

- BR1: Every message has a home ID, hub ID, type and timestamp. Other messages are rejected.
- BR2: Only hubs registered in Azure IoT Hub can send data.
- BR3: Only family members linked to a home can see its data and change its rules.
- BR4: The family is never told "all OK" when there is no recent heartbeat.
- BR5: Raw events are deleted after 30 days. Only the learned routine and the alert history are kept longer.
- BR6: An adult monitored person must agree to the monitoring when the home is set up. For a child, the parent agrees.
- AllWell is not a medical or emergency service. This is written in the app and in the contract.
- Load: the system must handle 1,000 hubs for 300 customers (the numbers of the cost calculation task).
- Availability: 99.5% for the cloud part as a product goal, because missed alerts matter. The student version runs on free or low tiers and does not promise this.
- Security: MQTT over TLS (port 8883), one identity per hub, HTTPS only, login for family members.
- Privacy: no camera, no sound, data in an EU Azure region (GDPR), extra care for children's data.

## 11. Assumptions for the cost calculator (Task #7)

Task #7 asks for the cost with 1,000 devices and 300 customers.

- We count one hub as one device, because each hub is one device in Azure IoT Hub (the sensors talk only to the hub).
- 300 customers with 1,000 hubs: most families have one home with one hub, and some customers (a family with several homes, a home care company) have many.
- Per hub per day: 288 heartbeats (every 5 minutes) and about 300 movement and door events, so about 588, rounded to 600 messages.
- 1,000 hubs: about 600,000 messages per day, about 18 million per month.
- One message is about 300 bytes, so it counts as one message in Azure IoT Hub (Azure counts in 4 KB blocks).
- One Azure IoT Hub S1 unit carries 400,000 messages per day, so we need 2 S1 units (800,000 per day). For development the free F1 tier (8,000 messages per day) is enough for one or two simulated homes.
- About 5.3 GB of new data per month (1,000 x 600 x 300 bytes x 30 days), less after the 30-day deletion of raw events.

## 12. Scope

In scope: hub simulator (sensors and button), Azure IoT Hub, data storage, routine learning with simple statistics, alerts in the dashboard (email if the Azure email service works on our student subscription), login for family members, REST API, Postman collection, simple web dashboard, cost estimate, and as bonus Infrastructure as Code and security.

Out of scope: real hardware, a mobile app, cameras, fall detection with special sensors, medical data, SMS and phone calls, invitations sent by users, accounts for care companies.
