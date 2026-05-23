# Conversation Graph & System Logic Mapping
*Last Updated: [Date] | Matches Commit: [Commit ID]*

## 📊 Interaction Flow Diagram
```mermaid
graph TD
    A[User sends /start] --> B[Bot: Welcome + Main Menu]
    B -->|Option: Make Payment| C[Bot: Ask Type → A / B / C]
    C --> D{User Selection Valid?}
    D -->|❌ Invalid / Cancel| E[Bot: "Cancelled. Returning to Menu." → Back to B]
    D -->|✅ Valid| F[Bot: Ask Amount]
    F --> G{Input is Number?}
    G -->|❌ Letters / Symbols / Empty| H[Bot: "⚠️ Please enter only numbers" → Rollback → Back to F]
    G -->|✅ Valid Number| I[Process Payment Logic]
    I --> J[Generate Unique QR Code]
    J --> K[Save All Data to Database]
    K --> L[Send Confirmation + QR to User]
    L --> M[End / Return to Menu]

    %% --- LOGIC BRANCH → CODE FILE MAPPING --- %%
    A & B -->|🔗 /bot/start.js| A
    C & F -->|🔗 /flows/payment-flow.js| C
    D & G -->|🔗 /validation/input-check.js| D
    H & E -->|🔗 /middleware/error-handler.js| H
    I -->|🔗 /services/payment-processor.js| I
    J -->|🔗 /utils/qr-generator.js| J
    K -->|🔗 /database/db-insert.js| K