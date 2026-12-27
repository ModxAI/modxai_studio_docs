# Inbox

> v1.2.2
> 2026-12

The Inbox centralizes background run progress, pending approvals, and notifications across application modules so you can locate and follow up on tasks even after switching pages.

## Notification Sources

| Source Module | Common Notifications |
| --- | --- |
| **Agent Workbench** | Background run completion or error alerts, and paused notifications awaiting manual tool approval or clarifying-question answers (**Decision Needed**) |
| **App Tasks & Background Jobs** | Completion or failure alerts for Data Processing, Model Training, Model Quantization, RSI Self-Improvement, and Decision Evaluation (**Evaluation results ready**) |
| **Scheduled Tasks** | Alerts for scheduled agent runs, memory curation, data updates, training jobs, and **Uncertain Threshold Checks** |

## Viewing and Managing Notifications

1. Click the **Inbox** icon in the sidebar or top bar; the unread badge displays the number of unread notifications.
2. Browse chronologically, filter by keyword with **Search sessions or tasks**, or enable **Unread only** to focus on pending items.
3. Click any notification to jump directly to its session, training evaluation view, or scheduled run record. If it indicates a pending approval or decision, review and confirm it in the target session.
4. Clicking **Mark all read** updates read status only; clicking **Clear read** removes read notifications from the Inbox list. Neither action deletes the underlying session or task history.

## Related Documentation

- [Agent Workbench](./overview.md)
- [Use Studio Features from an Agent](./app-services.md)
- [Scheduled Tasks](../scheduler/overview.md)
