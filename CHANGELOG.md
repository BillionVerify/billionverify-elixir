# Changelog

## 1.1.0

- The README links the free [BillionVerify Email Checker](https://billionverify.com/email-checker): no sign-up, a live SMTP check on a single address, and unlimited runs of up to 1,000 addresses.
- New `list_file_jobs/2` (and `list_file_jobs!/2`) for `GET /v1/verify/file`: one page of file jobs, newest first, with `"items"`, `"has_more"` and `"next_cursor"`.
- `get_file_job_status` accepts `:timeout_seconds` of 0-90 (was 0-300). The server answers as soon as the job is completed, completed_with_warning, failed, cancelled or paused; the status includes `"file_name"`.
- `create_webhook` documents the `"domain_search.completed"` and `"domain_search.batch_completed"` events.

## 1.0.0

- First release.
- Covers every operation of the BillionVerify API: single and batch verification, disposable check (POST and GET), file verification (upload, status, long polling, results download, resume), credits, webhooks, domain search, batch domain search and health check.
- Typed errors, automatic retries on 429, 500, 502 and 503, and webhook signature verification.
