# High-level design: abandoned checkout recovery

A generic design for a polite, limited reminder.

## Generic pattern

```mermaid
flowchart LR
  A["Schedule"] --> B["Find unfinished checkouts"] --> C["Filter out who should not be contacted"] --> D["Send reminder"] --> E["Record and report"]
```

## System context

```mermaid
flowchart LR
  Shop["Shopify"] --> Flow["Reminder workflow"]
  Flow <--> Store["Reminder log and chat log"]
  Flow --> WA["WhatsApp Business API"]
  Flow --> TG["Telegram report"]
```

## Flow

```mermaid
flowchart TD
  A["Schedule or manual request"] --> B{"Allowed to run now?"}
  B -->|"No"| C["Stop"]
  B -->|"Yes"| D["Fetch checkouts, recent orders, logs"]
  D --> E{"Completed, ineligible, already contacted, ordered or chatting?"}
  E -->|"Yes"| F["Skip"]
  E -->|"No"| G{"Live mode?"}
  G -->|"No"| H["Report to staff only"]
  G -->|"Yes"| I["Send reminder"]
  I --> J["Record result"]
  I -->|"Success"| K["Add to chat history"]
  I --> L["Summary to staff"]
```

Separate diagnostic requests report template status and messaging quality.

## Design decisions

- **Customer care first:** several checks run before any message is queued.
- **Traceable:** every attempt is logged, including failures.
- **Safe rollout:** a test mode reports what would be sent.
