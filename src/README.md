# Monitoring Pipeline Source

The local Python MVP is now versioned in this directory. See [setup, CLI usage and module map](../docs/monitoring-pipeline.md). Automated discovery remains a five-state pilot; manual ingestion uses the same validation and deduplication workflow. The only write destination is Google Sheets `Review_Queue`. The hosted Policy Workspace is a separate workspace, not an implementation contained in `src/`.

Never commit `.env` or service-account credentials.
