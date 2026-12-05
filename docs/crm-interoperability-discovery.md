# Evaluating CRM enrichment interoperability

Status: discovery only. No integration or outreach feature is committed.

Compare enrichment output from Digi-Enrich with an optional external source such as [Sellbird](https://github.com/ethanplusai/sellbird). A first local evaluation can use synthetic company records and a staging instance of a CRM such as EspoCRM. Compare field coverage, source attribution and freshness, duplicate handling, and review of proposed field changes before any write. Preserve existing non-empty fields unless an operator explicitly approves a change.

Keep research, review, and CRM writes separate. Do not send email or turn on automated outreach as part of this test. Use test credentials only, and do not add customer data to samples or documentation.
