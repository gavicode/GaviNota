# Changelog

## Unreleased

- **Security:** XML files with a DOCTYPE or entities are now refused in any encoding. The previous
  check only saw them in UTF-8, so a UTF-16 file could get through.
- An XML file with an unknown encoding is now reported as invalid instead of stopping the whole run.
- Security policy with a private contact.
- The code goes through Bandit on every push, and the check for known flaws in the libraries now
  fails when it finds one (before, it always passed).

## 1.0.0 (2026-11-24)

First release.

- `validate`: 44-digit access key check with modulo 11 check digit, text or JSON output, stdin.
- `info`: decode a key (state, year/month, issuer CNPJ/CPF, model, series, number, emission type)
  or read an NF-e/NFC-e XML (`NFe` or `nfeProc`, any namespace).
- `organize`: sort XML files into `DEST/YYYY/MM/`, dry run by default, move or copy, never
  overwrites, detects duplicates by key.
- `reconcile`: compare a folder with a `.txt` or `.csv` key list; table, JSON or CSV report and a
  non-zero exit code when keys are missing.
- Python API with the same functions; no runtime dependencies.
