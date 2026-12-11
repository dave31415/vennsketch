# vennsketch

[![PyPI](https://img.shields.io/pypi/v/vennsketch)](https://pypi.org/project/vennsketch/)

Estimate how much two sets overlap **without either party revealing its data**.

One party hashes a random sample of its items, using a shared secret salt, into a small
text "blob" and sends it over. The other party hashes its own items with the same salt
and checks how many sampled hashes match. The result is the percent overlap with a
statistical error bar. Raw identifiers never leave either side, and the hashes are
truncated so the blob stays small.

Typical uses: checking customer-list overlap between two organizations before agreeing
to share data, or sizing a join between datasets you can't co-locate.

## Install

```bash
pip install vennsketch
```

## Usage

```python
from vennsketch import create_blob, check_overlap

# Party A: sample 3,000 of its IDs and hash them (prompts for the salt if not given)
blob = create_blob(my_ids, n_samples=3000)
# send `blob` (a plain string) to party B

# Party B: compare against its own IDs using the same salt
perc, perc_err = check_overlap(blob, their_ids)
# Percent intersect: 56.10 +/- 0.91
```

Pass `salt=...` for scripting. Otherwise you're prompted for it so it never sits in code.
`n_chars` (default 6 base64 characters) controls hash length; increase it for
billion-scale sets to keep collisions negligible.

## Tests

```bash
pytest test/test.py
```

## License

MIT
