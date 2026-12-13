# Azure Logic Apps – Scenario S26

This folder documents the Logic Apps workflows used in the SenseCloud project.

## 1. Humidity Alert Workflow
- Trigger: Azure Event Grid
- Event: IoT Hub Device Telemetry
- Condition: Humidity below 35% or above 70%
- Action: Send email notification through Outlook.

## 2. Silent Device Alert Workflow
- Trigger: HTTP Request
- Called by: Azure Function `silentDeviceAlert`
- Condition: No telemetry received for 10 minutes
- Action: Send an email notification.

## Security
Connection strings, access keys, SAS tokens, passwords, and private URLs are not included in this repository.
