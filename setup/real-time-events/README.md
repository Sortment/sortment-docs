# Real-time Events

Real-time Events are customer actions, like a purchase or app interaction, that can trigger an action or update profile data in Sortment. Send events from your application with a Sortment SDK, or forward them from an event collection app such as RudderStack or Segment. Event ingestion is separate from your warehouse connection.

## From a mobile app

Follow [Install the Android, iOS or Flutter SDK](mobile-sdks.md) to choose a published package and configure it for your workspace.

## From a webhook or event collection app

1. [Set up an event source](setting-up-event-source.md) in Sortment.
2. Connect your event collection app using the generated POST URL and Authorization key.
3. [Whitelist the event payload](whitelist-event-payload.md).
