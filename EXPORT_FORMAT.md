# Claude Data Export Format

This document describes the format of Claude's data export file for implementing transcript generation from Desktop and Mobile sessions.

## Status

**PENDING** - Waiting for actual data export file to analyze format.

## Expected Structure

When you receive your data export from Anthropic, document the structure here:

```json
{
  "// TODO": "Add actual structure from export file"
}
```

## Key Questions to Answer

1. **File format**: Single JSON file? Multiple files? JSONL?
2. **Conversation organization**: How are sessions grouped?
3. **Platform identification**: How to distinguish Desktop/Mobile/Web?
4. **Message format**: Does it match existing `loglines` structure?
5. **Compatibility**: Can we reuse `parse_session_file()` or need new parser?

## Implementation Plan

Once format is understood:

1. Add `parse_export_file()` function in `__init__.py`
2. Add `export` command to CLI
3. Add tests in `tests/test_export.py`
4. Update README with export usage instructions

## Testing

Place a sample (sanitized) export file here for testing:
- `tests/fixtures/sample_export.json`

## References

- Anthropic data export request: https://support.anthropic.com
- GDPR data portability requirements
