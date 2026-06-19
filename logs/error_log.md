# Error Log

## 2026-06-17

- Sandbox `curl` network check failed with `Could not resolve host: yz.tsinghua.edu.cn`; will retry with escalated network permission.
- `pdfinfo` was not available in the environment; PDF verification relied on successful download plus web-side PDF parsing.
- `pdftotext` was not available in the environment; project-level PDF parsing continued through web-side PDF text extraction.
