# Inbox for the finance-inbox orchestrator

Files routed here are **invoices** (not receipts). `ai-finance-inbox` writes flattened attachments into this folder, then runs:

```bash
python main.py incoming/inbox
```

without `--fresh` (append). Do not drop files into `Example_Invoices/`.
