# Next Steps: Adding Desktop & Mobile Support

## 1. Request Your Data Export

Go to your Claude account settings and request a full data export:
- Visit https://claude.ai (or support.anthropic.com)
- Look for "Download your data" or "Request data export"
- Wait for email with download link (may take hours to days)

## 2. Analyze the Export Format

Once you have the export file:

```bash
# Check the file size and format
ls -lh ~/Downloads/claude-export*.json

# Peek at the structure (first 50 lines)
head -50 ~/Downloads/claude-export*.json

# Pretty print a sample (first 100 lines)
head -100 ~/Downloads/claude-export*.json | python -m json.tool | head -100
```

## 3. Share the Structure

Open an issue or PR with:
- A small sanitized sample of the JSON structure
- Answer the questions in `EXPORT_FORMAT.md`
- Include any observations about Desktop/Mobile/Web differences

## 4. Implementation

Once we understand the format, we'll:

1. **Write the parser** - Add `parse_export_file()` function
2. **Add CLI command** - `claude-code-transcripts export <file>`
3. **Write tests** - Using sample data in `tests/test_export.py`
4. **Update docs** - README with new command

## 5. Testing

```bash
# Run the new tests
uv run pytest tests/test_export.py -v

# Test with your real export
uv run claude-code-transcripts export ~/Downloads/claude-export.json -o ./my-transcripts

# Verify Desktop and Mobile sessions appear
ls -R ./my-transcripts/
```

## Questions to Answer

When analyzing the export:

- [ ] Is it a single JSON object or array?
- [ ] How are conversations grouped/organized?
- [ ] What identifies Desktop vs Mobile vs Web sessions?
- [ ] Does the message format match existing `loglines` structure?
- [ ] Are there separate files for different platforms?
- [ ] What metadata is included (timestamps, platform, session IDs)?

## Quick Win Test

If the export contains `loglines` in the same format as the existing JSON files,
you might be able to test immediately:

```bash
# Extract a single session to test
jq '.sessions[0]' ~/Downloads/claude-export.json > test-session.json

# Try generating a transcript
uv run claude-code-transcripts json test-session.json --open
```

## Contact

Share your findings in the repository so we can build this feature together!
