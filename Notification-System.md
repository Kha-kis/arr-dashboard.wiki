# Notification System Guide

The Notification System sends alerts for important events across all Arr Dashboard features, supporting 10 notification channels with per-event subscription control.

## Overview

Arr Dashboard can notify you when:

- Hunts find content or fail
- Queue items are removed or get strikes
- TRaSH profiles are updated or deployments fail
- Backups complete or fail
- New library content is added or cleanup actions occur
- Security events happen (account lockout, failed logins)
- Service connections fail
- Plex analytics detect peaks, heavy transcoding, or new devices
- System startup or errors occur
- Validation health degrades

Each notification channel can be independently subscribed to any combination of events.

---

## Prerequisites

1. At least one configured notification service (Discord webhook, Telegram bot, SMTP server, etc.)
2. A running Arr Dashboard instance with at least one service configured

---

## Supported Channels

### Discord

Send notifications to a Discord channel via webhook.

| Setting | Description |
|---------|-------------|
| **Webhook URL** | Discord webhook URL (from channel settings -> Integrations -> Webhooks) |

**Setup:**
1. In Discord, go to your target channel's settings
2. Navigate to **Integrations -> Webhooks**
3. Click **New Webhook**, copy the webhook URL
4. In Arr Dashboard, go to **Settings -> Notifications**
5. Click **Add Channel**, select **Discord**
6. Paste the webhook URL and save

### Telegram

Send notifications to a Telegram chat via bot.

| Setting | Description |
|---------|-------------|
| **Bot Token** | Telegram bot token from @BotFather |
| **Chat ID** | Target chat/group/channel ID |

**Setup:**
1. Message [@BotFather](https://t.me/BotFather) on Telegram to create a bot
2. Copy the bot token provided
3. Add the bot to your target chat/group
4. Get the chat ID (message the bot, then check `https://api.telegram.org/bot<TOKEN>/getUpdates`)
5. In Arr Dashboard, add a Telegram channel with the bot token and chat ID

### Email (SMTP)

Send notifications via email.

| Setting | Description |
|---------|-------------|
| **Host** | SMTP server hostname |
| **Port** | SMTP port (587 for TLS, 465 for SSL, 25 for unencrypted) |
| **Secure** | Enable TLS/SSL |
| **User** | SMTP username |
| **Password** | SMTP password |
| **From** | Sender email address |
| **To** | Recipient email address |

**Setup:**
1. Gather your SMTP server credentials (Gmail, Outlook, self-hosted, etc.)
2. In Arr Dashboard, add an Email channel with the SMTP details
3. Test the connection to verify delivery

### Gotify

Send notifications to a Gotify server.

| Setting | Description |
|---------|-------------|
| **Server URL** | Gotify server URL (e.g., `http://gotify.local:8080`) |
| **App Token** | Application token from Gotify |

**Setup:**
1. In Gotify, create a new application and copy the app token
2. In Arr Dashboard, add a Gotify channel with the server URL and token

### Ntfy

Send notifications to an ntfy topic.

| Setting | Description |
|---------|-------------|
| **Server URL** | ntfy server URL (e.g., `https://ntfy.sh` or self-hosted) |
| **Topic** | Topic name to publish to |
| **Token** | (Optional) Authentication token |

**Setup:**
1. Choose or create an ntfy topic
2. In Arr Dashboard, add an Ntfy channel with the server URL and topic
3. Subscribe to the topic in the ntfy app on your devices

### Pushover

Send push notifications via Pushover.

| Setting | Description |
|---------|-------------|
| **API Token** | Pushover application API token |
| **User Key** | Your Pushover user key |

**Setup:**
1. Create an application at [pushover.net](https://pushover.net) to get an API token
2. Find your user key on the Pushover dashboard
3. In Arr Dashboard, add a Pushover channel with both keys

### Slack

Send notifications to a Slack channel via webhook.

| Setting | Description |
|---------|-------------|
| **Webhook URL** | Slack incoming webhook URL |

**Setup:**
1. In Slack, go to your workspace settings -> **Manage Apps**
2. Search for **Incoming Webhooks** and add it
3. Choose a channel and copy the webhook URL
4. In Arr Dashboard, add a Slack channel with the webhook URL

### Pushbullet

Send notifications via Pushbullet.

| Setting | Description |
|---------|-------------|
| **API Token** | Pushbullet access token |

**Setup:**
1. Go to [pushbullet.com/settings](https://www.pushbullet.com/#settings) and create an access token
2. In Arr Dashboard, add a Pushbullet channel with the token

### Webhook (Custom)

Send notifications to any HTTP endpoint.

| Setting | Description |
|---------|-------------|
| **URL** | Target webhook URL |
| **Method** | HTTP method (`POST` or `PUT`) |
| **Headers** | (Optional) Custom HTTP headers |
| **Secret** | (Optional) Signing secret for payload verification |

**Setup:**
1. Set up an HTTP endpoint to receive notifications
2. In Arr Dashboard, add a Webhook channel with the endpoint URL
3. Optionally configure custom headers or a signing secret

### Browser Push

Receive push notifications directly in your web browser.

| Setting | Description |
|---------|-------------|
| **Endpoint** | Browser push subscription endpoint (auto-configured) |
| **Keys** | Push subscription keys (auto-configured) |

**Setup:**
1. In Arr Dashboard, go to **Settings -> Notifications**
2. Click the **Browser Push** card to enable
3. Allow browser notification permissions when prompted
4. The subscription is registered automatically

---

## Event Subscriptions

Each channel can be subscribed to any combination of the following events:

### Hunting Events
| Event | Description |
|-------|-------------|
| `HUNT_CONTENT_FOUND` | Hunting found new content to grab |
| `HUNT_COMPLETED` | A hunt run completed successfully |
| `HUNT_FAILED` | A hunt run encountered an error |

### Queue Cleaner Events
| Event | Description |
|-------|-------------|
| `QUEUE_ITEMS_REMOVED` | Queue cleaner removed stuck items |
| `QUEUE_STRIKES_ISSUED` | Queue cleaner issued strikes to items |
| `QUEUE_CLEANER_FAILED` | Queue cleaner encountered an error |

### TRaSH Guides Events
| Event | Description |
|-------|-------------|
| `TRASH_PROFILE_UPDATED` | A quality profile was updated from TRaSH |
| `TRASH_SYNC_ERROR` | TRaSH cache sync failed |
| `TRASH_DEPLOY_FAILED` | Profile deployment to an instance failed |

### Backup Events
| Event | Description |
|-------|-------------|
| `BACKUP_COMPLETED` | Automated backup completed successfully |
| `BACKUP_FAILED` | Backup failed |

### Library Events
| Event | Description |
|-------|-------------|
| `LIBRARY_NEW_CONTENT` | New content added to a library |
| `CLEANUP_ITEMS_FLAGGED` | Library cleanup flagged items for review |
| `CLEANUP_ITEMS_REMOVED` | Library cleanup removed approved items |

### Security Events
| Event | Description |
|-------|-------------|
| `ACCOUNT_LOCKED` | Account locked after failed login attempts |
| `LOGIN_FAILED` | Failed login attempt detected |

### Service Events
| Event | Description |
|-------|-------------|
| `SERVICE_CONNECTION_FAILED` | A service instance connection failed |

### Cache Events
| Event | Description |
|-------|-------------|
| `CACHE_REFRESH_STALE` | A cache refresh is overdue or stale |

### Plex Analytics Events
| Event | Description |
|-------|-------------|
| `PLEX_CONCURRENT_PEAK` | Concurrent stream count hit a new peak |
| `PLEX_TRANSCODE_HEAVY` | Heavy transcoding load detected |
| `PLEX_NEW_DEVICE` | A new device connected to Plex |

### System Events
| Event | Description |
|-------|-------------|
| `SYSTEM_STARTUP` | Arr Dashboard started up |
| `SYSTEM_ERROR` | A system-level error occurred |
| `VALIDATION_HEALTH_DEGRADED` | Runtime validation health has degraded |

### Managing Subscriptions

1. Go to **Settings -> Notifications**
2. Each channel shows a subscription grid
3. Toggle individual events on/off per channel
4. Changes are saved immediately

---

## Testing Channels

Before relying on a channel for important notifications, always test it:

1. Go to **Settings -> Notifications**
2. Find the channel you want to test
3. Click the **Test** button
4. A test notification is sent to the channel
5. Verify the notification was received
6. The test result (success or failure) is recorded on the channel

---

## Notification Rules

For advanced routing, you can create notification rules that filter which notifications reach which channels based on conditions:

| Field | Description |
|-------|-------------|
| **Name** | Rule name for identification |
| **Channel** | Target notification channel |
| **Conditions** | Filter criteria (event type, title contains, metadata fields) |
| **Priority** | Rule evaluation order |

### Condition Operators

| Operator | Description |
|----------|-------------|
| `equals` | Exact match |
| `not_equals` | Does not match |
| `contains` | Substring match |
| `greater_than` | Numeric comparison |
| `in` | Value is in a list |

### Aggregation

To avoid notification storms, you can configure aggregation:

| Setting | Description |
|---------|-------------|
| **Window (seconds)** | Time window to batch notifications (60-3600) |
| **Max Batch Size** | Maximum items per batch (2-100) |
| **Enabled** | Toggle aggregation per event type |

### Quiet Hours (v2.14.0+)

Quiet hours defer non-critical notifications during a time window you choose — for example, overnight or during work meetings — without dropping them outright.

**How it works:**
- Create a notification rule with the action type **Quiet Hours**
- Set a **start time**, **end time** (both in `HH:MM` 24-hour format), and an IANA **timezone** (e.g., `America/New_York`, `Europe/London`)
- Overnight ranges are supported (e.g., `22:00` → `06:00` crosses midnight)
- During the window, non-critical notifications are held in an in-memory queue (up to 200 items)
- When the window ends, all deferred notifications are flushed in the order they arrived
- Notifications check the window every 60 seconds

**Critical events always bypass quiet hours** — these are delivered immediately regardless of the time window:

- `SYSTEM_ERROR` - System-level error
- `ACCOUNT_LOCKED` - Admin account locked
- `LOGIN_FAILED` - Failed login attempt (potential brute force)
- `SERVICE_CONNECTION_FAILED` - Service instance became unreachable
- `BACKUP_FAILED` - Automated backup failed

**Fields:**

| Field | Description |
|-------|-------------|
| **Start Time** | When the quiet window begins (`HH:MM`, 24-hour) |
| **End Time** | When the quiet window ends (`HH:MM`, 24-hour) |
| **Timezone** | IANA timezone name (e.g., `America/New_York`) |

**Gotchas:**
- Malformed config (invalid timezone, bad time format) causes the rule to **fail closed** — non-critical notifications are suppressed to protect you from unexpected behavior. Always test with a known-good timezone.
- The deferred queue is capped at 200 entries. If a long quiet window produces more than 200 notifications, the oldest entries are dropped (FIFO) to make room.
- Quiet hours are enforced in-memory. Arr Dashboard restarts will drop any pending deferred notifications — use wisely for long windows.

---

## Notification Logs

All notification deliveries are logged for auditing:

| Field | Description |
|-------|-------------|
| **Channel** | Which channel sent the notification |
| **Event Type** | The event that triggered it |
| **Title** | Notification title |
| **Status** | `sent`, `failed`, or `dead_letter` |
| **Error** | Error message if delivery failed |
| **Retry Count** | Number of delivery attempts |
| **Sent At** | Timestamp of delivery |

### Viewing Logs

1. Go to **Settings -> Notifications**
2. Click the **Logs** tab
3. Filter by channel, status, event type, or date range

### Statistics

The notification statistics view shows:

- Total sent, failed, and dead letter counts
- Success rate percentage
- Per-channel delivery breakdown
- Per-event-type frequency
- Daily trend chart

---

## Best Practices

### Start with One Channel

1. Set up one channel (e.g., Discord) first
2. Subscribe to a few important events
3. Test delivery
4. Add more channels and events as needed

### Group by Urgency

- **Discord/Slack** - General notifications (hunt results, backup status)
- **Pushover/Telegram** - Urgent alerts (security events, service failures)
- **Email** - Weekly summaries or low-priority events
- **Browser Push** - Real-time alerts while using the dashboard

### Use Aggregation for Noisy Events

Events like `HUNT_CONTENT_FOUND` can fire frequently. Enable aggregation to batch them into periodic digest notifications rather than individual alerts.

### Monitor Dead Letters

Dead letter notifications indicate permanent delivery failures. If you see dead letters accumulating:
1. Check the channel configuration
2. Test the channel manually
3. Verify the external service is operational

---

## Troubleshooting

### "Channel not receiving notifications"

**Causes:**
- Channel is disabled
- No event subscriptions configured
- External service is down
- Incorrect channel configuration

**Solutions:**
1. Verify the channel is enabled (toggle in channel list)
2. Check that events are subscribed in the subscription grid
3. Send a test notification to isolate the issue
4. Review the notification logs for error messages

### "Test notification fails"

**Causes:**
- Invalid webhook URL or API token
- Network connectivity issues
- External service rejecting the request

**Solutions:**
1. Double-check all channel configuration fields
2. Verify the URL is reachable from the Arr Dashboard host
3. Check external service status (Discord status page, etc.)
4. Review the error message in the test result

### "Notifications are delayed"

**Causes:**
- Aggregation is enabled with a long window
- Network latency to external services
- High system load

**Solutions:**
1. Check if aggregation is enabled for the event type
2. Reduce the aggregation window for time-sensitive events
3. Disable aggregation for critical events

### "Too many notifications"

**Causes:**
- Subscribed to too many events
- No aggregation configured
- Hunt or cleanup running frequently

**Solutions:**
1. Review and trim event subscriptions
2. Enable aggregation for high-frequency events
3. Adjust hunt/cleanup schedules to reduce event frequency
4. Use notification rules to filter out unwanted events

### "Dead letter notifications accumulating"

**Causes:**
- Channel configuration became invalid
- External service permanently rejecting messages
- API token expired or revoked

**Solutions:**
1. Test the channel to verify it still works
2. Update the channel configuration if credentials changed
3. Delete and recreate the channel if the service was reconfigured

---

## API Reference

### Channels

```bash
# List all channels
GET /api/notifications/channels

# Create a channel
POST /api/notifications/channels
Content-Type: application/json

{
  "name": "My Discord",
  "type": "DISCORD",
  "enabled": true,
  "config": {
    "webhookUrl": "https://discord.com/api/webhooks/..."
  }
}

# Update a channel
PUT /api/notifications/channels/:id

# Delete a channel
DELETE /api/notifications/channels/:id

# Test a channel
POST /api/notifications/channels/:id/test
```

### Subscriptions

```bash
# Get subscription grid
GET /api/notifications/subscriptions

# Update subscriptions
PUT /api/notifications/subscriptions
Content-Type: application/json

{
  "subscriptions": [
    { "channelId": "abc123", "eventType": "HUNT_COMPLETED", "enabled": true },
    { "channelId": "abc123", "eventType": "BACKUP_FAILED", "enabled": true }
  ]
}
```

### Logs

```bash
# Get notification logs (with pagination and filters)
GET /api/notifications/logs?page=1&limit=50&status=failed&channelId=abc123
```

### Statistics

```bash
# Get delivery statistics
GET /api/notifications/statistics?days=30
```

### Rules

```bash
# List rules
GET /api/notifications/rules

# Create a rule
POST /api/notifications/rules

# Update a rule
PUT /api/notifications/rules/:id

# Delete a rule
DELETE /api/notifications/rules/:id
```

### Aggregation

```bash
# Get aggregation config
GET /api/notifications/aggregation

# Update aggregation config
PUT /api/notifications/aggregation
```

### Browser Push

```bash
# Register push subscription
POST /api/notifications/push/subscribe

# Get VAPID public key
GET /api/notifications/push/vapid-key
```
